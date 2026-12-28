---
title: "KV Cache 只有 3.19 MiB，为什么还留住了 343 MiB？"
date: 2026-12-27
categories: ["AI Infra 实测"]
tags: ["KV Cache", "PyTorch", "Autograd", "模型推理"]
description: "通过 Qwen CPU 对照，分析 eval、no_grad 与 inference_mode 的区别，以及 KV Cache 和张量视图如何保留 Autograd 依赖。"
---

![同一份 KV 的直接存储与计算图继续持有的字节](images/01-cache-only.png)

*图 1｜本机 Qwen2.5-0.5B-Instruct，128 个输入位置与 8 步固定 Decode。每步丢掉前向返回对象，保留缓存。通过 PyTorch autograd 保存张量的 hook 观察仍被持有的存储，按地址去重，扣除模型参数与 buffer，额外项再扣除直接 KV。数字描述可达的张量载荷。*

同一个 Qwen，模型已经设成 eval。128 个输入位置之后再跑 8 步 Decode，最后把 logits 丢掉，只保留 KV Cache。缓存自己的 K、V 加起来是 **3.19 MiB**。但只要前向还在默认梯度模式，48 个 K/V 张量就带着 grad_fn，能让约 **342.97 MiB** 的额外非模型存储保持可达。把梯度记录关在前向入口，KV 仍是同样的 **3.19 MiB**，被观测到的反向保存张量归零，所有对照位置的 logits 也一致。

发布前在同一台 CPU 上复跑主审计：默认梯度组再次记录到 7,983 个存活槽，直接 KV 为 3.1875 MiB，扣除直接 KV 后的额外可达存储约 342.97 MiB；关闭梯度的对照为零。这是相同机器和软件条件下的复核，不是独立设备验证。

小缓存能留住大激活，原因在于它同时也是计算图的引用。只删 logits、只重看 KV 的 numel，或者只看模型是否处在 eval，都查不出这笔账。本文把直接存储、反向保存槽和真正持有计算图的对象分别打开来看。

## 一、明明已经 eval，前向为什么还会记录梯度？

PyTorch 的 eval 会把模块切换到评估模式。模块可据此决定是否执行 Dropout，或让 BatchNorm 使用评估状态。Autograd 的梯度模式控制另外一件事。默认模式下，只要参与计算的输入需要梯度，对应计算就可以被反向图记录。模型的权重仍可能有 requires_grad=True。即使送入的是整型 Token ID，经过词嵌入及其它有梯度参数的算子之后，隐藏状态也会进入可求导的链。如果应用直接用 model.forward 做推理，外层没有 no_grad 或 inference_mode，根本没有显式做 backward 并不能阻止前向记录。 [PyTorch 2.10 Autograd mechanics](https://docs.pytorch.org/docs/2.10/notes/autograd.html)

这次在 Apple M2 Pro CPU、32 GiB 内存、macOS 15.7.9 的共享机器上实测。Python 3.12.12，PyTorch 2.10.0，Transformers 4.57.6，Qwen2.5-0.5B-Instruct 固定权重修订 7ae5576，FP32、SDPA，算子内线程 2、算子间线程 1。固定种子产生 128 个初始 ID 和 8 个后续 ID。全程保持 eval，各条路径接收相同输入，后续位置不依赖自己的 top-1。每条从空的 DynamicCache 开始，模型一次输出最后位置的词表分数，随后把可持有反向图的原输出对象删掉。用单独复制的无图 logits 比较语义，比较所用副本没有计入跟踪的保存槽。 [Qwen 固定模型配置](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct/blob/7ae557604adf67be50417f59c2c2f167def9a775/config.json)

主窗口逐一比较六种调用方式。参数有梯度时直接做前向、每次前向关闭梯度、采用 inference_mode、默认梯度模式下每步事后 detach KV、只在 Prefill 保留梯度但 Decode 关梯度，以及冻结所有模型参数后直接前向。各方式做一次完整的对象生命周期采样，每步先在前向输出仍在时读取一份数据，再释放原输出，只留缓存采第二份。六条的输出逐元素对照通过，所检验的最大绝对差为 0，top-1 均相同。额外的耗时数据在关闭 hook 后各做五轮，观察的是本机模型调用墙钟，不使用带 hook 的那轮时间去作服务性能估计。

这里特意使用手写前向循环，因为调用链不同，梯度默认值的后果就不同。另一个入口对照直接调用同版本原生 generate。本机在全局默认梯度开启时运行，它返回的缓存仍没有任何 K/V grad_fn，反向保存槽也是 0。源码在 GenerationMixin.generate 外已经加了 no_grad。这一结果不能类推到自定义流式循环、直接调用模型的适配器、手写 Prefill 等其它入口。排查时先查框架及版本、真实线程和真实入口，而不是看到代码里某一处没有写装饰器就宣称整个引擎在建图。 [Transformers v4.57.6 GenerationMixin.generate](https://github.com/huggingface/transformers/blob/v4.57.6/src/transformers/generation/utils.py)

下面是缩小后的入口检查示例。它只检查是否记录反向图，不统计额外存储；实际实验使用文中所述的 hook、去重和对象生命周期对账。模型及输入需要事先准备好，运行在真正执行 forward 的线程中。

```python
model.eval()
with torch.no_grad():
    result = model(input_ids, use_cache=True)
    cache = result.past_key_values

print(torch.is_grad_enabled())  # 已退出上下文，显示此时线程状态
print(cache.layers[0].keys.requires_grad, cache.layers[0].keys.grad_fn)
```

固定后续 ID 的另一个价值是把检查点对应到同一位置。Prefill 读入 128 项，给出的那行分数用来预测后续 ID。随后每次只送一个位置，缓存长度与被检验的输入位置一一对应。最后一次只保留 KV 时，缓存中已经处理过初始的 128 加上额外输入的 8 个位置。这与高层生成 API 返回 8 个新 Token 时最后一个可能尚未送回模型是不同口径。这里不按输出文本字符数记缓存长度，也不以采样结果分叉后的延迟比较梯度模式。固定 ID 让每个观测点的输入形状、历史长度和模型分值都可以核对。

一个有误导性的对照是先调用默认路径，再换到输入更短的 no_grad。这样即使低层算子或图对象仍然储存一份请求历史，第二条路也会天然更小。本机同形状下，六条路径的 KV 张量都实际查到同样的存储规模，差别才由可追踪的反向保存解释。对于生产告警也可以做很窄的单步求值，从同一份权重和固定输入起步，同比显式开关。若差异只在关闭梯度时消失，再继续查入口，效率比一开始同时改批大小、模型加载精度和缓存策略高。

## 二、保存槽、直接 KV 与额外字节怎样分开量？

![不同 Prompt 长度下 KV 与梯度依赖的实际载荷](images/02-length.png)

*图 2｜独立 Prefill 对照，固定种子输入的三个长度，每个长度和模式各一次。默认模式下丢掉 logits 后只留 KV。统计直接 KV 与仍存活的非模型保存张量的去重并集。*

这个模型有 24 层、2 个 KV 头、每头 64 个值。K 和 V 分成两份，每个元素 4 字节。按形状折算，每个历史位置的普通 KV 载荷为 24×2×2×64×4 字节，即 **24 KiB**。128 个位置就是 3 MiB，136 个位置就是 3.1875 MiB。主窗口直接读取每层 K/V 的底层地址与 storage.nbytes，这两个数字与实际的缓存存储一致。它给出了“缓存的字节数”这条口径，只回答有多少 K/V 数据，并不追踪持有者还能访问其它哪块内存。

为了量第二笔账，在前向外加 saved_tensors_hooks。某个算子需要为 backward 保存张量时会触发 pack。记录存储地址和容量，让 hook 返回一个封装了 detach 视图的对象。这个视图共享原数据，避免为观察对象再复制一份 tensor，也避免记录器自己通过普通引用把图留住。观察列表只对封装持弱引用。到某个观察点检查弱引用是否仍然可访问，得到当时存活的保存槽。若多个槽指向同一块底层存储，只计一次。这个对照从未执行反向，测的是在不存在主动 backward 释放时的生命周期。 [PyTorch 2.10 saved_tensors_hooks](https://docs.pytorch.org/docs/2.10/autograd.html#torch.autograd.graph.saved_tensors_hooks)

反向保存槽可能出现当前 KV 本身，也可能指向已经一直常驻的模型参数与 buffer。把各槽的容量直接相加会重复数同一份权重。实验按实际底层地址去重，先将模型参数和 buffer 地址排除，再把仍存活的这些张量与当前 K/V 的地址取并集。默认梯度组，在最后一步丢掉原输出之后，有 **7983 个**存活槽。去重后的保存张量里约 1309.16 MiB 与已有模型地址重叠，不作为请求独自新增的内存计入。保存张量的非模型部分约 **346.02 MiB**，其中也有一些就是直接 KV。再和直接 KV 去重合并，非模型并集约 **346.16 MiB**。减去缓存自身的 3.1875 MiB，才得到开头所说的约 **342.97 MiB**。

这个数字也有明确的上限和下限口径。它只覆盖被 hooks 捕获、并且在指定时刻仍存活的保存张量和直接 KV，不包括 Autograd 节点、Python 对象、其它算子还未释放的临时工作区，或进程分配器保留而无人引用的页面。源张量若来自某个底层数组的切片，按 backing storage 计的是该引用仍可保留的存储，而不只是这个切片的逻辑元素。它不是 RSS、设备显存峰值，更不等于有多少页立即还给操作系统。将图二这笔可达载荷与系统级内存监控同时看，才能区分对象仍活着与对象已死但分配器保留空间。

输入长度对照说明槽的数量也不能独立解释开销。32、128、256 个位置只做一次 Prefill，默认模式留下的槽都为 **887**，但非模型并集分别约 **75.89、303.56 和 607.11 MiB**。关闭梯度时同一三档只观测到直接 KV 的 **0.75、3.00、6.00 MiB**。当前配置下算子数量一致，保存激活的序列维在变长。三档的这个比例近似线性，只描述本机 SDPA 路径，不应推广到需要完整 Attention 矩阵、不同 dtype 或不同模型结构的路径。要知道哪类程序更容易达到容量边界，可以沿相同采样方法提高长度和并发，先看张量形状，再看存储总量。

字节账也有一个便于操作的判定。若只在缓存里存几个对原数据的视图，缓存行相加会多算共享语义；若保留者的视图逻辑元素很小，只看 numel 又会漏掉被它持有的大块。以当前的测量步骤，先对直接 KV 做地址集合，再把 hook 保存的集合并进来，最终问两者是否指向相同底层地址。模型参数与 buffer 也使用相同地址定义。如果算子另外产生了权重派生张量，只要它不是同一个 storage，就仍可能属于非模型保存。这个归类只解决“是否重复记现有地址”，不区分派生存储是原始激活、权重预处理还是其它副本。要继续归因，就需要记录哪些算子或模块率先保存了该块。

统计时刻要固定在释放原输出之后。若两个实现只比较前向返回瞬间与释放之后的数值，很容易误把不同阶段当成梯度模式的效果。某些临时张量和别名只在返回对象存在时可达。已经记录的活跃保存槽、过去累计的 pack 调用次数和分配器的历史分配次数，也是三个不同统计点。比如事后 detach 版本的累计保存调用与默认组相同，但末尾活跃槽为零。前者说明这些存储曾参与过保存，后者说明这些对象当前不再因该条路径被持有。两者可以同时成立。

![SDPA 与 eager 的额外保存张量按所属模块对照](images/03-backends.png)

*图 3｜独立的 128 位置 Prefill。只统计移除直接 KV 和模型存储后仍存活的张量。按每块底层存储第一次在存活保存槽中出现时的模块分组，并保留一次归类。*

再加一组有模块作用域的 hook，把相同权重和 128 位置的输入分别送进 SDPA 与 eager。SDPA 下 300.56 MiB 的额外非模型存储中，约 **228.56 MiB** 首次归到 MLP 作用域，归到 Attention 的约 **30.84 MiB**。eager 的 MLP 一栏和这次 SDPA 一样，Attention 则约 **70.94 MiB**。eager 记录里还出现了 [1,14,128,128] 的保存张量，所归属底层存储累计约 **20.13 MiB**。Qwen2 的 eager 路径显式构造分数和归一化权重，这给额外序列维提供了与源码一致的解释。归类使用的是保存边界，某块存储可能在多个模块被访问。不能把这列读成某模块独有的算子峰值。 [Qwen2Attention eager 路径](https://github.com/huggingface/transformers/blob/v4.57.6/src/transformers/models/qwen2/modeling_qwen2.py) · [PyTorch 2.10 SDPA 文档](https://docs.pytorch.org/docs/2.10/generated/torch.nn.functional.scaled_dot_product_attention.html)

另一组同形状复算里，256 位置时 SDPA 保存及缓存并集约 **607.11 MiB**，eager 为 **727.55 MiB**。长度翻倍时，显式注意力中二维序列矩阵的元素数可按四倍增长，其它激活大多还随单个序列维变化。实测差值也不只来自一个矩阵。即使用 SDPA 让这笔账变小，MLP 与其它非 Attention 的保存依赖仍然存在。更换 Attention 后端和关闭梯度是不同的改动，需要分别投隔离对照。没有测这一窗口的后端性能，也没有由这些保存张量反推 GPU 峰值。

## 三、已经删掉 logits，图为什么仍然可达？

在 Qwen 的注意力层，当前 K/V 来自可求导的线性投影与位置处理。它们先进入 past_key_values.update。在 Transformers 4.57.6 的 DynamicLayer.update，历史 K 与当前 K、历史 V 与当前 V 分别通过 cat 形成新张量。默认梯度模式下，如果输入来自反向图，更新之后的 K/V 也可以带着 grad_fn。缓存持有这些结果，它们就成了能追溯上游的引用点。直接从 KV 看内存布局，只能看到经过投影后的小矩阵。它们计算时用到的隐藏状态、归一化和更早层的前馈网络则可能被 Autograd 保留。 [Transformers v4.57.6 Qwen2Attention](https://github.com/huggingface/transformers/blob/v4.57.6/src/transformers/models/qwen2/modeling_qwen2.py) · [DynamicLayer.update](https://github.com/huggingface/transformers/blob/v4.57.6/src/transformers/cache_utils.py#L84-L124)

删除最终输出确实会释放一部分上游所需数据。只做 Prefill 的默认组，输出还在时观测到 **921 个**保存槽。删除输出后减少到 **887 个**，其余仍因 KV 可达。到第八步，输出在时是 **8017 个**，只留缓存变为 **7983 个**。这里少了 34 个槽，不代表已归还整个 Decoder 的激活。可验证这种引用路径还有一个线索。默认组最后有 48 个带 grad_fn 的 K/V，关闭记录或把分支全部 detach 后，48 个根都没有 grad_fn。在主窗口最终完全删除缓存时，存活槽数也回到 0。这组因果对照抓到的是对象生命周期随保留者变化，与某次未归还的 RSS 波动不同。

随着生成继续，图可以向两个方向变长。一方面高层 K/V 依赖同一步的低层隐藏状态。另一方面动态层把本轮新结果和上次缓存拼接，旧图可能仍位于下一步的依赖上。主序列默认组在只留 KV 时，Prefill 后并集约 **303.56 MiB**，跑 4 步后约 **324.68 MiB**，跑 8 步后约 **346.16 MiB**。对应直接 KV 只从 3 MiB 到 3.1875 MiB。每次 forward 的保存调用重复出现，所以生成步推进时已有图还能留住之前的存储。当前观察不能给出任意上下文、任意 Decode 长度下的拟合公式。它提示容量模型若只有每步新增 24 KiB 的 KV，可能漏掉一类数量级更大的请求状态。

![一个外部 K 视图仍可保留反向依赖的实际对照](images/04-external-root.png)

*图 4｜两个独立 Prefill 对照。将所有缓存张量替换成 detach 结果，仅留第 1 层或第 24 层的旧 K 单位置视图。按同一方法量仍活着的反向保存槽与非模型并集。*

外部多留一个引用也足以改变回收结果。用同一模型做一次 128 位置 Prefill，选某一层原 K 的一个位置，逻辑上只有 **512 字节**，将这个旧视图另存。随后把全部缓存字段换成 detach 结果。留下第 1 层视图时，仍有 11 个保存槽，非模型并集约 **4.38 MiB**。留下第 24 层视图时，槽数是 **885**，并集仍约 **303.56 MiB**。两种情况删除最后的旧视图后都回到 3 MiB。这说明引用的风险跟它在依赖链上的位置有关。遥测要留值时，记录旧 tensor 视图与记录已经 detach 或复制的统计量，其生命周期不一样。单看 512 字节，会低估高层视图关联的上游对象。

这也回答“我只取一个均值会怎样”。如果在默认梯度模式把某段 logits 或隐藏状态做成一个平均值，输出很小，但这个新的值也可能通过 grad_fn 引回原来的运算。用 Python 标量或在明确无图边界复制所需结果，可以让观测端保留值，原模型仍按自己的生命周期释放。若只调用切片或只拿到张量容器中的一个视图，形状缩短仍保留与底层数组的关系。需要观测的是旧引用是否继续可达，涉及张量值、视图共享和计算图三个不同层面。本文的单位置 K 对照专门保留一个旧的可导视图，其根原因可在实验里复核。它不能证明某一现有线上指标已经触发同类问题。

## 四、事后 detach 和一开始关梯度，有哪些差别？

![每步事后切断或前向入口关梯度的真实保存槽和字节](images/05-boundaries.png)

*图 5｜主试验相同的 128 输入与 8 步 Decode。保存调用是全过程的累计，存活槽与非模型并集取最后一个缓存状态。*

将每层缓存中的 K、V 换成 detach 结果，可以切断从这些字段出发的反向追踪，底层 K/V 值仍共享原存储。如果没有其它旧图引用，非模型存储回到直接缓存规模。本机在结束时给整个有图缓存做一次 detach，7983 个存活保存槽降到 0，3.1875 MiB 的直接缓存仍在。这是切断引用的对照。真实代码若保留了旧 view、原模型输出、有图的采样张量或某个调试 hook，执行同样的字段替换不保证其它保留者也释放。上一节只留下一个高层 K 视图，就是这个风险的实测反例。 [PyTorch 2.10 Tensor.detach](https://docs.pytorch.org/docs/2.10/generated/torch.Tensor.detach.html)

逐步事后 detach 与每步从一开始不记录，最终存活数字可以一样，过程不同。逐步 detach 的实验全过程仍有 **8289 次**保存调用，和正常建图路径相同。每步输出在时仍发生记录，随后替换缓存并删除原输出，快照才回到 0。no_grad 与 inference_mode 两种在本次范围内都没有保存调用。若因为激活暂时物化而触发临时峰值，事后 detach 仍然要先支付这次开销。它适合做定位或在允许的边界接过既有状态；应用若确定只做推理，从满足语义的前向入口就关闭梯度更直观。

另一个窗口只在 Prefill 中建图，随后每步在 no_grad 中运行。这次 Prefill 后仍留下 887 个槽，第一次 Decode 后存活槽归零。当前 DynamicLayer 用 cat 产生了新的无图 K/V，缓存更新覆盖原引用，实验中也没有外部保留者。它说明晚开的 no_grad 在某些代码路径可以阻止旧图继续进入下一步，却不能让已经发生的 Prefill 保存开销消失。换成就地写入、持久化前缀或外部对象还存原 tensor 时，边界可能不同。不能把一次缓存替换通过当成所有类型缓存都能自动清理旧引用。

no_grad 与 inference_mode 都能避免本文这条反向图路径。后者还对视图追踪、版本计数以及之后如何参与 autograd 有更强约束。若结果需要再交给某条有梯度的计算，不能一概把两种路径互换。本机只测 FP32 推理的数值与可达存储，没有把 inference_mode 宣称为任意服务都更快。额外的无 hook 墙钟对照，五轮的 Decode 中位数约 **45.52、43.55、42.22 ms**，依次为默认模式、no_grad、inference_mode。少量 CPU 样本只能描述这里的量级，不能与带 hook 的存储观察叠加成目标设备性能判断。 [PyTorch 2.10 no_grad](https://docs.pytorch.org/docs/2.10/generated/torch.no_grad.html) · [inference_mode](https://docs.pytorch.org/docs/2.10/generated/torch.autograd.grad_mode.inference_mode.html)

## 五、冻结参数或在入口装饰一下，为什么仍要检查 worker？

只冻结参数也可能阻止当前前向建图。本机用整型 ID 输入，全部模型参数 requires_grad=False，默认梯度开启也没有触发保存。这个对照的关键条件是没有其它需要梯度的参与者。若嵌入由上游计算得到，或合并了仍需梯度的适配器，仍可记录计算。独立的 32 位置实验将所有参数冻结，改用 requires_grad=True 的 inputs_embeds 调用模型。删除 logits 后，缓存根仍有 grad_fn，保留 **676 个**保存槽，非模型并集约 **51.95 MiB**。同样的输入在 no_grad 里，仍然只留下 **0.75 MiB** 的直接 KV。这个差异说明仅看模型参数配置不足以判断一次调用是否真的关闭梯度。

线程边界也有同样的问题。将单次真实 Qwen 前向提交给单 worker 的线程池，在线程池的调用方开启 no_grad。新线程工作函数入口的梯度模式仍开启。如果工作函数不设护栏，第一层 K 的 requires_grad 为 True，grad_fn 是 CatBackward0。把 no_grad 放进工作线程，第一层 K 无 grad_fn。这次检查用两条相同调用，没有试图从模型是否在 GPU worker 等其它系统条件推断。部署时如果改了执行池，检查不应停在 Web handler 的装饰器。要抓到真正调模型的执行对象，在该入口打印 torch.is_grad_enabled，再读取模型实际产出的 KV 是否挂图。 [PyTorch 2.10 no_grad 的线程局部语义](https://docs.pytorch.org/docs/2.10/generated/torch.no_grad.html)

对异步实现，护栏作用范围还要兼顾是否跨 await。PyTorch 的梯度状态随着执行线程维护。把上下文跨过一个可让出控制的长异步等待，可能让同一线程的其它任务观察到它。本实验工作函数在同步 forward 内开启并退出，线程池切换发生在更外层。调用方如果有复杂的逐步生成或混合推理训练，应该把上下文放在确实负责该次普通模型求值的函数中，再核验退出后其它任务是否仍得到自己的计算模式。每次将模式从默认改为禁止梯度，也要知道该入口是否同时被需要训练或梯度查询的业务复用。

这个边界还有资源隔离上的含义。一个入口如果交替运行需要梯度的作业与只前向的作业，即使同一模型同时服务两者，也应把该请求的执行模式作为显式输入条件。冻结全局参数既可能改变另一条路径的梯度，还不能解决有图输入的情况。更安全的操作是在具体前向调用内进入所需模式，测试完该请求之后检查耗时与数值是否对照得上。用 inference_mode 的话，还要检查下游是否会复用这些 tensor 到需要 autograd 的路径。不能在一个入口关闭模式，却从另一个打开模式的入口传入带图缓存而不检查其引用来源。适合切断的边界应和状态消费合在同一个任务内描述。

## 六、怎样在服务中查明增长来自哪一份引用？

可以先将单个请求拆成三个检查点。刚完成模型前向但完整输出仍在，只留下该请求应持有的 KV，以及请求结束或取消后缓存和其它返回对象均正常解除。逐点记录 KV 的形状、有效长度、dtype 和底层存储去重值，并检查 K 和 V 的 requires_grad 和 grad_fn。验证的一步是重复同一输入，把适用的 no_grad 或 inference_mode 放在实际执行入口，比较这三个检查点的根是否消失。若结果显示 KV 仍小、梯度相关的额外存储明显缩短生命周期，就有直接依据继续查该入口。若两组根都干净，还要沿其它返回对象与内存池调查。

实际服务可以将诊断分成一次语义审核与一次目标设备压测。语义审核先用短序列和可回收的本机负载，保存每步和请求结束时的可达对象记录，避免在高并发直接开启可能有额外 CPU 负担的所有 hook。目标设备压测再比较相同的到达率、批形、请求长度与 dtype 下，设备 allocator 的 allocated、reserved、峰值、KV 页占用和真实完成率。allocator 仍保留但无人引用的字节，与让一个长会话持续握着整个图的活跃张量是不同的工程问题。前者需要排查缓存池与内存回收的策略，后者先找所有者。对于每一步生成之后主动缓存前缀或缓存模型返回的服务，还可以给对象加请求年龄，检查完成与取消后是否仍有长生命周期引用。

本机结果给出的判断是可操作的。直接 KV 的容量随新增历史增长，Autograd 引用则能让一部分过去前向跟着缓存跨步存活。先在实际运行模型的线程阻止不需要的记录，再核对缓存与外部视图是否仍带图。只要把同一请求的形状、存活槽与直接和间接存储逐项对上，就能在看到显存上升之前确认这笔额外开销是否真的由推理路径保留。

在容量告警里可以做一个容易复算的反事实。若同形状的一条会话实际只持有三兆字节 KV，看上去多接几个请求仍有余量。但如模型端未关梯度，每条独立会话还各自保留本文的额外约 343 MiB，十条同时保留就接近 3.35 GiB。这里仅是用实测单会话形状换算的逻辑载荷，不包含并发时算子工作区、参数共享、调度变化或碎片，不能当成集群容量结论。它能说明为什么诊断时先要获取一个请求里实际持有者的类别，再决定是否减少 KV 配额。若根因落在梯度状态，单纯降低最大缓存长度只会压低表面数字，短请求和其它执行入口仍可能带着图。

请求结束检查也应允许异步交付仍未完成。比如模型已经发回最后一条消息，但某段带图的状态还在调试队列中，已结束请求可能继续占着存储。可以把任务完成时、输出被下游确认时、回复与调试对象放弃引用时分别记录。若只有最后一点之后活跃保存槽才降，治理重点会在对象传递与生命周期。若两个阶段都干净而设备视图仍偏高，才转而分析分配器、共享内存池或其它工作负载。借助这样的分段，对应到真实错误才有办法缩小到创建、保留和发布中的某一个路径。

相关阅读：[Transformers 静态 KV Cache 更新更快，为什么 Decode 反而变慢？]({{< relref "posts/transformers-static-kv-cache/index.md" >}}) 讨论另一种缓存实现的分配与计算边界。

相关阅读：[KV Cache 已经释放，为什么 MPS 还显示占用 2.10 GiB？]({{< relref "posts/mps-kv-allocator-lifetime/index.md" >}}) 对照张量活跃量、驱动计数和缓存池。

## 资料来源

- [PyTorch 2.10 Autograd mechanics](https://docs.pytorch.org/docs/2.10/notes/autograd.html) · [saved_tensors_hooks](https://docs.pytorch.org/docs/2.10/autograd.html#torch.autograd.graph.saved_tensors_hooks) · [Tensor.detach](https://docs.pytorch.org/docs/2.10/generated/torch.Tensor.detach.html)
- [PyTorch 2.10 no_grad](https://docs.pytorch.org/docs/2.10/generated/torch.no_grad.html) · [inference_mode](https://docs.pytorch.org/docs/2.10/generated/torch.autograd.grad_mode.inference_mode.html)
- [Transformers v4.57.6 DynamicLayer.update](https://github.com/huggingface/transformers/blob/v4.57.6/src/transformers/cache_utils.py#L84-L124) · [Qwen2Attention](https://github.com/huggingface/transformers/blob/v4.57.6/src/transformers/models/qwen2/modeling_qwen2.py) · [GenerationMixin.generate](https://github.com/huggingface/transformers/blob/v4.57.6/src/transformers/generation/utils.py) · [Qwen 固定模型配置](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct/blob/7ae557604adf67be50417f59c2c2f167def9a775/config.json)
