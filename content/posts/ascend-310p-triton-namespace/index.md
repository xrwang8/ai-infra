---
title: "Triton 已经卸载，vLLM-Ascend 310P 为什么还在启动时报错？"
date: 2026-12-03
categories: ["AI Infra 实测"]
tags: ["vLLM-Ascend", "310P", "Triton", "Python", "Docker"]
description: "四个空目录让卸载后的 Triton 仍能被 Python 导入。对照旧镜像、PEP 420、PyTorch 2.10.0 调用点和七组 CPU 实验，复核 Ubuntu 与 openEuler 的 310P3 实测边界。"
---

受影响的 amd64 vLLM-Ascend 310P 镜像没有 Triton 的安装记录，Python 却依然能导入 `triton`。结果是模型权重还没开始加载，CLI 就在 PyTorch 的初始化阶段报错。镜像里真正剩下的是 **四个目录，零个文件**。在旧镜像的一次性容器里清掉空树后，新的 Python 进程不再找到 `triton`。另用候选提交构建的 Ubuntu 和 openEuler 镜像都通过了单卡 310P3 的图模式用例，各自也在 eager HTTP 探针中交付了 8 个 Token。这次排查最容易踩的坑，是用「卸载成功」替代了「运行进程已经看不见这个可选依赖」。[原始 Issue 与镜像记录](https://github.com/vllm-project/vllm-ascend/issues/22236) · [构建修复 PR](https://github.com/vllm-project/vllm-ascend/pull/22239)

![Ubuntu 与 openEuler 修复镜像的 Ascend 310P3 实机记录](images/01-npu-validation.png)

*图 1｜两种镜像均由同一修复提交构建。每列包含一次独立的 ACLGraph pytest 用例和一次 eager HTTP 探针。秒数是 pytest 记录的整个用例耗时，HTTP 探针另外记录探活、完成请求状态及响应里的输出 Token 数。*

## 一、从最外层的 NPU 错误，追到 OCI 镜像里的四个目录

先看出错的准确位置。问题记录来自公开发布的 x86_64 `v0.30.0rc1-310p`，基于 Ubuntu 22.04 和 CANN 9.1.0。镜像里的 Python 是 3.12.13，PyTorch 是 2.10.0+cpu，torch-npu 是 2.10.0.post4。复现记录固定了 Linux amd64 的 manifest，摘要以 `fc3e3d52` 开头。这里把架构和摘要一起记下很重要。相同的标签可能指向不同平台的镜像，两个团队口中的同一个版本，有时根本没在运行相同的文件。压缩后的镜像大小、容器 ID 和启动时间也不能替代这个标识。[旧镜像的完整标识和版本](https://github.com/vllm-project/vllm-ascend/issues/22236)

最外层异常写的是 `Failed to load the backend extension: torch_npu`。正常排障会想到宿主驱动、CANN 动态库和设备挂载，这些是 310P 部署的必要条件。但沿着这次 traceback 下钻，看到的是另一条链。CLI 导入 vLLM，vLLM 的环境初始化导入 PyTorch。PyTorch 加载设备扩展时进入 torch_npu，它的确定性工具又从 Dynamo 导入装饰器。Dynamo 初始化常量类型集合时读取了 `triton.language.dtype`，此处抛出 `AttributeError`，随后才被 PyTorch 外层包装成设备扩展加载失败。沿这条链找到第一个异常，就能把排查移到容器里的 Python 文件系统上。[启动 traceback](https://github.com/vllm-project/vllm-ascend/issues/22236) · [PyTorch 2.10.0 的 Dynamo 调用点](https://github.com/pytorch/pytorch/blob/v2.10.0/torch/_dynamo/utils.py#L2499-L2503)

旧镜像的最小探针只启动一个 Python 进程，执行 `importlib.util.find_spec("triton")`。它不导入 vLLM 或 torch，也不挂模型和 NPU。结果是一个有搜索位置的 spec。独立查询已安装分发的元数据时，`triton` 与 `triton-ascend` 都查不到记录。这两条观察在同一个镜像里同时成立，说明接下来应该检查 Python 实际会扫描哪些位置。直接把错误归到某一版 torch-npu 时，很容易漏掉一个更小、更容易对照的变化量。

检查对应镜像层后，发现安装 vLLM-Ascend 并执行卸载的构建步骤，留下了 `triton/`、`triton/backends/`、`triton/language/` 和 `triton/language/extra/` 四个目录条目。这个路径下没有普通文件，后续镜像层也没有重新往里面放文件。OCI layer 是相对父层的文件系统变化，解释层记录时要以最终合并后的视图为准。下层可能有同名路径，后续层可能遮蔽它。这个案例既有镜像层证据，也在启动后的合并文件系统里实际查到了 Python spec，因此可以把目录和运行时的导入结果对应起来。[镜像层与容器探针记录](https://github.com/vllm-project/vllm-ascend/issues/22236) · [OCI 镜像层规范](https://github.com/opencontainers/image-spec/blob/v1.1.1/layer.md)

同一个受影响镜像还有一个更直接的对照。在一次性容器里移除这些空目录，替换为新 Python 进程执行同样的查找，结果变成 `None`。对照没有经过模型加载，所改变的是 Python 能看到的目录。旧镜像的启动堆栈说明故障在哪里，目录删除前后的查找结果说明具体目录怎样让 Python 走进那条分支。后面的 NPU 验证使用更晚的构建基线，回答的是修复后的候选镜像能不能真正服务请求。这两组证据有不同的边界，把它们顺着执行顺序摆出来，比把两种镜像的启动现象合成一张前后性能表更准确。

这个定位顺序也能缩短实际排障。如果错误只在读取权重后出现，应该保留模型路径、加载日志和设备事件。如果进程连 CLI 入口都过不去，先检查第一个抛异常的模块及它访问的名字。此时用模型换量化格式、缩短最大上下文或扩大显存预算，几乎没有触及当前失败的位置。对控制面来说，CrashLoop 中的副本尚无可服务容量，离判断单请求延迟还有几层关要过。

这条链路还揭示了镜像审计的一个细节。若只剩镜像仓库与构建日志，可以先记录实际运行的 manifest，按该 manifest 的层序查找目标目录的条目，最后在合并后的文件系统里确认状态。层里出现空目录只是变化证据，如果后续层删除了目录，结果就应以合并后的视图为准。如果最终目录存在但无法从默认查询找到，就检查该目录的父路径是否出现在启动进程的搜索列表里。反过来，镜像层没有这条目录、运行中却能导入时，优先查运行时新增的路径与挂载。这一顺序给每个假设都有一个可以让它失效的观察条件。原始案例里，层内容和进程观察沿相同路径对上，所以问题从「某些环境可能装错了依赖」收窄到可单独改变的目录状态。

## 二、没有安装记录，为什么 Python 还会执行依赖分支？

Python 打包有两个彼此独立的视图。`pip` 管理的是分发包，典型 wheel 会留下一个 `.dist-info` 目录描述安装状态。Python 导入的是模块名，它在 `sys.path` 及配置好的查找器里匹配。一个分发包可以提供多个模块，多个分发包也可以共同提供一个命名空间。开发源码目录、可编辑安装或手工放进镜像的模块，同样可能被 Python 找到。于是分发包元数据消失后，能不能导入某个名字，仍取决于新进程具体看见什么。[Python 的分发元数据与导入包说明](https://docs.python.org/3.12/library/importlib.metadata.html)

这里用的是 Python 3.3 起支持的隐式命名空间包。默认路径查找器扫描同名项时，如果找到一个含 `__init__.py` 的包，就能按普通包处理。扫描过程中遇到只有目录而没有该文件的候选项，会先记下这一段命名空间位置，再继续向后找。直到用尽路径仍没找到常规包或模块，才把收集到的目录组成命名空间。空目录本身就可能成为一段，没有最低文件数。这设计原本用于让多个位置共享一个包名，310P 镜像正好遇到了另一种结果：没有代码，名字却依旧存在。[PEP 420 的查找规则](https://peps.python.org/pep-0420/#specification)

举一个更完整的对照。先给 Python 两个搜索位置。前面的路径只有空的 `triton/`，后面的路径有常规包，且它的 `__init__.py` 导入了真正的 `language`。结果会使用后面的常规包。同样的前路径，若后面也只剩空目录，两处就会被合为一个命名空间，根对象没有自动挂上的 `language` 属性。于是修复不能只证明「第一个位置没有空目录」，还要看其他路径供给了什么。反过来，直接删掉所有同名路径，有可能把仍然合法提供 API 的包一起移除。

故障点还需要对照源码里的那个谓词。PyTorch 2.10.0 的 `has_triton_package()` 尝试顶层 `import triton`，成功就返回真，遇到 `ImportError` 则返回假。Dynamo 用这个布尔值决定是否把 `triton.language.dtype` 纳入常量类型。这里真正依赖的是一个具体属性链，而检查的范围只到顶层导入。空命名空间满足了前者的进入条件，却没有提供后面的对象。调用失败发生在定义 Dynamo 全局状态时，甚至还没走到启动某个 Triton kernel 的位置。[PyTorch 2.10.0 的依赖判断](https://github.com/pytorch/pytorch/blob/v2.10.0/torch/utils/_triton.py#L6-L13) · [Dynamo 的常量类型初始化](https://github.com/pytorch/pytorch/blob/v2.10.0/torch/_dynamo/utils.py#L2499-L2503)

`find_spec()` 是合适的诊断工具，因为可以先看 `origin` 和 `submodule_search_locations`，少触发一层有副作用的模块初始化。在这个默认路径查找场景中，`origin` 为空且有搜索位置指向命名空间。要留意打印 spec 和正式导入后的对象可能显示不同的 loader。已经加载的模块还会从 `sys.modules` 返回，别在同一解释器里删目录、再次 import，就直接拿结果当容器重启的表现。复跑时每次用新进程，既避开模块缓存，也避开 PyTorch 那个布尔判断上的缓存。

还有一个容易误诊的细节。目录树里出现 `language/`，只说明有同名候选目录。Python 执行 `import triton` 时不会遍历所有子目录并给父模块自动加上属性。如果再显式导入 `triton.language`，空的子目录可能同样被识别为命名空间，依然没有 `dtype`。因此诊断项可以有三个层次：顶层名可解析，相关子模块可导入，调用点需要的 API 可访问。不同层次提供的证据不同，错误也会从模块不存在变成属性缺失。只读到某一层成功，不能推断整条初始化链已经可用。

这个错误不需要 Triton 或 CUDA 真正工作才会触发。把观察时点分开就容易理解：安装工具退出时，观察的是包管理器跟踪的内容。新进程开始解析依赖时，观察的是模块名和可见路径。Dynamo 碰到属性链时，才观察到接口。设备初始化成功、权重已加载或模型已生成，又都属于更晚的观察点。工程上可以按这个顺序布置探针。若 `find_spec()` 已经是空但错误仍是同一个属性访问，应确认探针和服务引导的是同一解释器，还要确认错误进程是否早已导入过同名的模块。若文件系统探针拿到的是普通包且属性确实缺失，则需转向核对实际模块的版本和来源，空目录清理对这个分支没有影响。

下面的最小示例用当前 Python 派生两个新进程。它只在临时目录里创建一棵空树，可以在装有 Triton 的机器上复算。子进程通过 `-I -S` 隔离环境和 site-packages。

```python
from pathlib import Path
import subprocess
import sys
from tempfile import TemporaryDirectory

probe = """
from importlib.util import find_spec
import sys

sys.path.insert(0, sys.argv[1])
spec = find_spec("triton")
print("absent" if spec is None else
      "namespace" if spec.origin is None else "regular")
"""

with TemporaryDirectory() as path:
    root = Path(path) / "triton"
    (root / "language").mkdir(parents=True)
    subprocess.run([sys.executable, "-I", "-S", "-c", probe, path], check=True)
    (root / "language").rmdir()
    root.rmdir()
    subprocess.run([sys.executable, "-I", "-S", "-c", probe, path], check=True)
```

本地运行按顺序输出 `namespace` 和 `absent`。这一段只验证模块解析，下一节才验证两个 Dockerfile 的实际清理逻辑。

## 三、把 Dockerfile 的清理命令放进七个对照场景

![七组 CPU 回归用例在清理前后的模块解析结果](images/02-import-replay.png)

*图 2｜使用 macOS arm64 的 CPython 3.12.12、新进程与临时目录执行七组 CPU 语义验证。测试替换安装路径查询以构造路径布局，文件操作和 shell 错误处理执行两份 Dockerfile 共有的原始命令。最后两行的非零值来自故障注入。*

候选修复保留两份 Dockerfile 已有的卸载步骤，在镜像构建末尾收尾。它依次查询当前 Python 的 `purelib` 与 `platlib`，在对应的 `triton` 路径下，用 `find -depth -type d -empty -delete` 自底向上移除空目录。用 `sysconfig` 可以让路径跟随构建解释器的安装方案，避免假定一个发行版一定只有 `lib`，或一定用 `lib64`。两个实机构建产物的两项返回值恰好相同，分离路径则在回归实验里单独构造。安装目录的选择还受解释器和虚拟环境影响。同一容器里即便只有一套系统 Python，也不能假设入口脚本与构建命令都使用它，验收应把实际解释器路径记下来。[Ubuntu 构建配方](https://github.com/xrwang8/vllm-ascend/blob/ca4764b2e8b8a5c64c2dc9f67a927faed5200538/Dockerfile.310p#L121-L128) · [openEuler 构建配方](https://github.com/xrwang8/vllm-ascend/blob/ca4764b2e8b8a5c64c2dc9f67a927faed5200538/Dockerfile.310p.openEuler#L118-L125) · [Python 安装方案](https://docs.python.org/3.12/library/sysconfig.html#installation-paths)

为什么需要自底向上？回到旧镜像那棵树。叶子 `extra` 先消失，`language` 才满足为空的条件，最后才轮到顶层 `triton`。如果只对顶层执行一次 `rmdir`，即使整棵树零个文件，顶层仍包含两个子目录，操作也会失败。如果遍历顺序先检查父节点，删完叶子后又不回头，同样可能留下一个新变空的父目录。自底向上的遍历使得检查父目录时，它的可删除子目录已经处理完。只要树里留下任意普通文件，它的所在目录与祖先目录自然会保留，界限由当前文件系统状态决定。

本地从固定提交提取两份 Dockerfile 的 shell 片段，先比较是否完全一致，再直接运行片段。每组输入在临时目录里单独创建，开始和结束分别起新的 Python 进程。两个位置都不存在时，命令成功结束，查找仍为空。只有一个安装路径时，空树在第一次执行后消失。两个位置各有一棵空树时，初始 spec 包含两段位置，清理后同样查不到包。五组正常场景都额外执行第二次，并比较查找结果，确认重复执行不会重新制造目录或改变包的归属。

另一组把可用的常规包放在后一个位置，前面留一棵空树。清理前后，真实负责提供名字的常规包都可见，`language.dtype` 仍能访问。这里用的是最小 Python 文件模拟属性链，目的是验证删除条件，跟 Triton 编译器或实际 kernel 的正确性无关。旁边一组故意在空命名空间里加一个文件。清理能够去掉无关的空分支，包含文件的路径仍存在，顶层依旧可被识别成命名空间，访问 `language.dtype` 仍失败。这是修复边界的一个实测反例：命令负责空树，镜像是否满足可选依赖完全缺席，需要另外验收。

最后两组故障注入分别让路径查询退出 43、目录扫描退出 47。原脚本都返回了对应的非零状态，查找结果也没有被误记为已经清完。路径由命令替换生成，赋值的退出状态会跟随查询命令。查询与扫描的位置都属于这里会触发 `set -e` 的命令位置，目录是否存在的测试则允许按条件跳过。实际构建如果在第一处已经删完、第二处失败，前者不会由 shell 回滚。Docker 构建此步整体失败，验收方应依靠失败状态拒用产物，把它理解为事后检查的前提，不能把这几行当可回滚的事务。

这个清理检查的成本主要是启动两次短 Python 进程，并遍历目标树中的条目。假设第一个位置有 `n₁` 个条目、第二个有 `n₂` 个，分离路径时要检查的条目总量近似随 `n₁+n₂` 变化。两路径重合时，如果第一次完全删掉，第二次只检查根目录是否存在。若树内有文件使路径仍然存在，第二次可能再次遍历保留部分。这个复杂度估计描述构建时的文件系统操作，实验没有在生产镜像上单独计时，因此不拿它预估构建节约了多少秒。可把清理放在依赖安装的同一层以缩小后续层的遗留状态，也可以保留在最终阶段以防后续安装重新引入目录。二者怎么选，应该看异常目录会由哪一步产生、后续还有几步会改动 Python 环境。

只清理 `purelib` 和 `platlib` 也有一个明确假设：异常目录出自构建解释器的安装布局。对镜像内置的默认 Python，这个范围通常足以建立清晰的构建所有权。若把删除范围扩大到所有 `sys.path`，工作目录、外部挂载和其他团队交付的 Python 包也可能进入候选，操作风险会变成运行环境的函数。对于放在镜像构建里的维护动作，先选定自己拥有的目录，再在最终产物上测试名字是否缺席，能避免把检测范围和删除权限绑在一起。组装多阶段镜像时还需考虑复制的时点。如果 Python 环境从另一个 stage 拷入，清理与验收必须作用在最终进入运行镜像的文件树上。一份中间镜像的通过记录无法覆盖后续复制。这个原则也适用于运行时挂载的新 Python 环境。

## 四、两种修复镜像分别过了哪些实机关？

修复候选固定在 `ca4764b2e8b8a5c64c2dc9f67a927faed5200538`，两个发行版按社区原始 Dockerfile 各成功构建一份。Ubuntu 产物为 22.04.5，openEuler 为 24.03 LTS-SP4，使用 CANN 9.3.0 基线。归档记录的公共软件栈是 Python 3.12.13、PyTorch 2.10.0+cpu、torch-npu 2.10.0.post7、vLLM 0.33.0+empty，插件记录带有 `gca4764b2e`。平台是 x86_64 宿主机，驱动 26.1.1，测试设备 Ascend 310P3。构建产物 OCI manifest 分别以 `73dbd2aa` 和 `07e5a4b9` 开头。两种产物导入独立容器运行时测试，模型权重来自本地缓存。测试是单卡执行，记录不包括共享负载下的容量观察。

镜像内先做解释器和 CLI 验证。两个产物里的 Triton spec 都为空，torch_npu 及 vLLM 导入通过，CLI help 正常退出。这个阶段用来查可选依赖、模块解析与入口初始化。它还能提前发现某些 Python 依赖退化，但读取 GPU 或 NPU 设备信息、加载权重、申请缓存、执行算子，都不是仅凭 CLI 帮助就能覆盖的步骤。它适合放在每个镜像构建后做低成本验证，目标架构的上机环节仍然要继续。

实机第一条证据来自 `test_qwen3_5_dense_tp1_fp16_aclgraph`。源码配置 Qwen3.5-4B、TP1、FP16、最大模型长度 16,384，生成负载是八条相同短 prompt，每条最多生成两个 Token，图模式为 `FULL_DECODE_ONLY`，捕获形状包括 1、2、4、8、16。用例按这些参数初始化并运行生成。Ubuntu 的 pytest 报 1 个用例通过，193.49 秒。openEuler 同样通过一个，190.23 秒。这个函数是图模式下的执行冒烟，在函数体里没有对每条输出做逐 Token 断言。同一个测试文件还有单独的前缀缓存语义测试，所以不能把它的断言计进这次所运行的图模式用例。[固定提交的图模式测试](https://github.com/xrwang8/vllm-ascend/blob/ca4764b2e8b8a5c64c2dc9f67a927faed5200538/tests/e2e/pull_request/one_card/_310p/test_qwen35_dense_model_310p.py#L70-L104)

第二条证据来自每个镜像各一次独立的 HTTP 服务测试。同一模型 FP16、eager，最大模型长度 256，并行序列上限为 1，调度的批次 Token 上限 256。探针在容器回环网络里先请求 `/health`，再向 `/v1/completions` 发单条短 prompt，温度为零，`max_tokens=8`。两组状态都为 200，响应的 `usage.completion_tokens` 都是 8。该窗口证明 API 处理、引擎调用和实际输出走通。它使用 eager，所以不能拿这条 HTTP 请求证明线上 API 图模式下的行为。同样，第一条的 pytest 时间包含用例的资源等待、模型初始化、捕获配置下的生成和退出等步骤，不能当作 TTFT，也不支持拿相差的三秒多给两个发行版排性能名次。

这三关能排除不同的问题。假如解释器探针通过而 CLI 失败，要继续找设备扩展或入口导入。CLI 通过后，假如图模式测试失败而 eager 能生成，排查范围会收敛到图相关配置、具体形状和图执行路径。两条模型路径都能跑，HTTP 却无法交付时，还要区分服务是否正确对外监听、模型名是否匹配、请求能否进入引擎、响应是否完整。容器内回环覆盖了进程之间和协议的基本边界，跨宿主机转发、Ingress 流式缓冲、服务网格超时都不在这次实验路径里。

还要分清「为什么坏」和「候选现在能不能用」。旧的发布镜像和新的候选镜像跨了 CANN 与 vLLM/插件版本。四个目录的因果验证来自同一旧镜像的目录删除对照，外加可独立重跑的 Python 实验。310P3 上的新镜像记录说明这份提交在两种构建产物里走通了具体验证窗口。要证明这个补丁给旧版完整服务带来的单因素变化，实验需要构建旧基线在相同依赖下的两份镜像，只切换清理层，再重跑同一组测试。现有记录已经足够定位旧故障并给候选构建留下一条验证链，用不到把跨版本实机测试解释成单因素性能对照。

为什么还要看生成接口响应里的 `usage` 字段？一次健康探针服务端可以很快答复，对外却仍可能没有完整的推理模型路径。只查 completions 的 HTTP 状态也只看到一次协议层成功，返回的选择列表可能格式不符合下游预期，响应甚至可能没有实际生成内容。这里把状态码与新增 Token 数写在同一窗口，能够确认端点确实给这条请求交付了输出。两个系统返回相同 Token 数不能证明内容等价，若要签署发布验收，另加固定输入、解码配置和输出断言，会比重复请求一个健康接口更接近业务。归档里两次 pytest 都记录了 EngineCore 被强制终止和 30 个信号量泄漏警告。两次 HTTP 探针在成功完成请求、收到关停信号之后均记录了 `EngineDeadError` 和 31 个信号量泄漏警告。生成和交付已经核实，退出异常的根因和反复启停的表现仍待验证。这应该由独立的生命周期用例覆盖。

截至 2026 年 12 月 3 日，[PR #22239](https://github.com/vllm-project/vllm-ascend/pull/22239) 仍开放。当天核对的 [Ubuntu 主线 Dockerfile](https://github.com/vllm-project/vllm-ascend/blob/18a3175db5d543ae4a9095ecbc8c8dde4e49d64b/Dockerfile.310p) 和 [openEuler 主线 Dockerfile](https://github.com/vllm-project/vllm-ascend/blob/18a3175db5d543ae4a9095ecbc8c8dde4e49d64b/Dockerfile.310p.openEuler) 仍有卸载步骤，未包含此候选清理。以上结果绑定到归档中的两份镜像，其他标签以实际产物检查为准。

## 五、给推理镜像写验收项时，把判断放在真正的进程边界

对于明确要求移除 Triton 的 310P 构建，一条便宜又直接的验收是：在最终产物里，启动与服务相同的解释器和环境，让默认路径查找得不到 `triton`。公开镜像的只读检查可以这样做。镜像名应替换成目标产物的确切版本或摘要，取证时同时记下所选平台。先只跑探针，再做需要设备和模型的实机验证。

```bash
docker run --rm --platform linux/amd64 --entrypoint python3 "$IMAGE" -c '
import importlib.util
import sys
spec = importlib.util.find_spec("triton")
print(sys.executable, spec)
if spec is not None:
    print("origin:", spec.origin)
    print("locations:", list(spec.submodule_search_locations or ()))
    raise SystemExit(1)
'
```

这条验收的前置条件是镜像确实选择了 Triton 缺席的设计。支持 Triton 的其他镜像应测所需 API、版本和目标设备能力。遇到同名项来源不明时，先记录解释器、当前目录、搜索路径和每个命名空间位置，再决定是卸载分发、清理构建残留，还是撤销运行阶段增加的路径。若线上容器通过 `PYTHONPATH`、用户 site-packages 或挂载覆盖了镜像环境，构建里通过的探针，部署后可以得到不同结果。普通网络探针看不见这类差异，应该在真实 entrypoint 使用的解释器里再确认一次。

修复位置也决定了减少的失败面。空树由镜像构建留下，修镜像可以在所有同类副本启动前清掉具体触发物，无需每个进程处理退化环境。改上游依赖判断可以让调用点检验真正需要的 API，适合防御来自其他路径的同名对象，但如何处理半安装的依赖，应由调用点决定。广泛吞掉 `AttributeError` 会同时掩盖真实版本不兼容，并可能让错误延后到算子执行。仅关闭 PyTorch 后端自动加载能作为隔离导入的诊断步骤，作为推理服务的验收却会跳过当前需要的设备扩展链路。只删除空目录比强制删除整个包树更保守，但碰上有文件的命名空间，就该交给构建验收明确失败并继续查来源。

如果要把这类检查放进发布流水线，可以先按构建平台收集 `sys.executable`、安装方案和查找结果。用新进程运行 import 或 CLI 校验，再将通过的不可变镜像交给硬件队列。硬件队列至少区分 eager 与实际部署使用的图模式，每种测试记录输入规模、请求数、返回值以及失败发生在初始化、模型加载还是请求阶段。最小 HTTP 用例除了 200，还应解析 JSON，检查新增 Token 数或使用更贴近业务的输出条件。否则一个只返回空 JSON 的处理器也可能看起来「已恢复」。

发布后如果只能保留一份排障材料，优先留一个能把这些边界串起来的记录：同一个 manifest 对应哪份查找结果、哪条 CLI 日志、哪个单卡用例、哪次实际 HTTP 请求。实例告警发生时，先看首个失败的环节，再决定是否需要加卡、换图模式或者改镜像。这个案例里，重跑最有区分度的动作只是删掉空树、换新解释器、看 spec；确认服务恢复时，则要一路验到真实的输出。

把故障归类到启动阶段还有一个运维上的直接收益。假设一个上线窗口同时更换几十个副本，所有新副本都在 backend 导入之前失败，反复拉起只会重复加载相同的解释器和目录。替换底层加速卡不会改动容器中的搜索路径，增大调度容忍也只会推迟问题暴露。若滚动过程允许健康旧副本继续服务，可以先在单个候选镜像上演练上述三层检查，再用真实流量形状扩大验证窗口。这样「候选不再因空目录触发错误」和「值班能接住上线后的真实负载」分别有可观测的验收条件。两者都通过，才适合讨论把旧副本完全替换掉。

## 延伸阅读

- 如何在构建阶段与最终产物之间验证运行时依赖。[多阶段构建打包成功了，为什么最终镜像起不来？]({{< relref "posts/docker-multi-stage-runtime-image/index.md" >}})
- 模块导入通过后，启动阶段怎样计算 KV Cache 额度。[昇腾 NPU 两次空闲显存一样，vLLM 怎么算 KV Cache 预算？]({{< relref "posts/ascend-equal-free-memory/index.md" >}})

## 资料来源

- [vLLM-Ascend Issue #22236：受影响镜像、镜像层和启动 traceback](https://github.com/vllm-project/vllm-ascend/issues/22236)
- [vLLM-Ascend PR #22239：两个 310P 构建配方的空目录清理](https://github.com/vllm-project/vllm-ascend/pull/22239)
- [PEP 420：隐式命名空间包](https://peps.python.org/pep-0420/#specification) · [Python 3.12 安装方案](https://docs.python.org/3.12/library/sysconfig.html#installation-paths)
- [PyTorch 2.10.0：依赖检测](https://github.com/pytorch/pytorch/blob/v2.10.0/torch/utils/_triton.py#L6-L13) · [Dynamo 调用点](https://github.com/pytorch/pytorch/blob/v2.10.0/torch/_dynamo/utils.py#L2499-L2503)
- [候选提交的 310P Qwen3.5-4B 测试](https://github.com/xrwang8/vllm-ascend/blob/ca4764b2e8b8a5c64c2dc9f67a927faed5200538/tests/e2e/pull_request/one_card/_310p/test_qwen35_dense_model_310p.py#L84-L104)
