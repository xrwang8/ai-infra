---
title: "专题导航"
description: "智算手记技术专题索引，涵盖 Kubernetes 与 GPU 部署、推理运行时、vLLM KV Cache、压测与可观测性。"
---

从基础设施到智能应用，这里逐步整理技术文章与真实案例。

## Kubernetes 与云原生

关注容器、集群调度、网络、存储和可观测性。

- [Docker 工程笔记（13 篇）]({{< relref "docker-field-notes/index.md" >}})
- [Istio 流量管理（12 篇）]({{< relref "istio-traffic-learning/index.md" >}})
- [Kubernetes 1.37：GPU Pod 不改 YAML，也能走 DRA？]({{< relref "posts/k8s-dra-extended-resource/index.md" >}})
- [GPU 满了，模型还怎么升级：滚动发布的容量与排空边界]({{< relref "posts/gpu-serving-rollout/index.md" >}})
- [双卡 Pod 已经调度，为什么 13 分 51 秒才 Ready？]({{< relref "posts/qwen-dual-gpu-cold-start/index.md" >}})

## AI Infra

关注 GPU/NPU 资源、模型服务、推理引擎与性能优化。

### 推理运行时与设备

- [同一块 GPU 开两个推理进程，两条请求快了多少，又多留了多少权重？]({{< relref "posts/mps-workers-versus-batching/index.md" >}})

- [客户端超时重试，为什么同一个推理请求会在服务端算两遍？]({{< relref "posts/inference-retry-idempotency/index.md" >}})

- [Decode 少了 23 次主机读回，为什么整段生成没有更快？]({{< relref "posts/mps-decode-host-readback/index.md" >}})

- [同样等了半秒，为什么把推理移到线程池后，健康探针还是慢？]({{< relref "posts/inference-probe-executor-isolation/index.md" >}})

- [Q/K/V 从三次投影合成一次，为什么整模型 Prefill 没有变快？]({{< relref "posts/qkv-projection-packing/index.md" >}})

- [只输出 64 个 Token，为什么 generate 的返回值能多持有 74 MiB？]({{< relref "posts/generate-score-retention/index.md" >}})

- [Top-p 只留下 3 个候选，为什么还要给 151,936 项排序？]({{< relref "posts/top-p-candidate-mass/index.md" >}})

- [512 个 Token 的 KV Cache 只存一份，为什么第一步 Decode 又涨到 96 MiB？]({{< relref "posts/kv-fanout-expand-cat/index.md" >}})

- [模型已经出了 Token，为什么流里还没有字？实测 TextStreamer 的两段开销]({{< relref "posts/stream-detokenization/index.md" >}})

- [CPU Decode 从 142 ms 降到 38 ms：PyTorch autocast 权重缓存如何生效？]({{< relref "posts/autocast-weight-cache/index.md" >}})

- [Attention mask 已经屏蔽 PAD，为什么 Qwen 还是从填充位置开始生成？]({{< relref "posts/decoder-padding-logit-index/index.md" >}})

- [同一段 Decode MLP，为什么换个批大小就重新编译？]({{< relref "posts/dynamo-shape-guards/index.md" >}})

- [采样惩罚只改 832 个分数，为什么每步要清两张 37 MiB 的表？]({{< relref "posts/sampling-penalty-history/index.md" >}})

- [同样 256 条 MoE 路由，为什么有一批要向专家送入 448 行？]({{< relref "posts/moe-expert-padding/index.md" >}})

- [同一份 INT8 权重，为什么 16 行更快，128 行反而落后？]({{< relref "posts/int8-dynamic-batch-range/index.md" >}})

- [四个词表分片各取 Top-5，为什么合起来会选错 Token？]({{< relref "posts/vocab-shard-logprobs/index.md" >}})

- [同一张图，最长边只多设 1 像素，为什么多出 266 个输入 Token？]({{< relref "posts/smolvlm-image-tiles/index.md" >}})

- [采样器已经升到 FP32，为什么贪心还是换了 Token？]({{< relref "posts/bf16-lm-head-top1/index.md" >}})

- [JSON 语法明明允许继续，为什么 top-k 会把候选删光？]({{< relref "posts/grammar-mask-before-topk/index.md" >}})

- [模型已命中 stop，为什么最后一个 Token 还会带出多余字符？]({{< relref "posts/stop-string-token-boundary/index.md" >}})

- [投机解码接受率 99.92%，为什么输出分布反而错了？]({{< relref "posts/speculative-sampling-proposal-contract/index.md" >}})
- [942 MiB 模型权重，Safetensors 加载后 RSS 为什么只涨 4 MiB？]({{< relref "posts/safetensors-mmap-first-touch/index.md" >}})
- [只投影最后一行，1K Prefill 为什么能少近 593 MiB logits？]({{< relref "posts/prefill-logits-position-selection/index.md" >}})
- [同一个 Seed，为什么插入另一条请求会改变采样结果？]({{< relref "posts/sampling-rng-request-order/index.md" >}})
- [权重文件里有这个键，vLLM-Ascend 310P 为什么还报 KeyError？]({{< relref "posts/ascend-sharded-weight-loader/index.md" >}})
- [Triton 已经卸载，vLLM-Ascend 310P 为什么还在启动时报错？]({{< relref "posts/ascend-310p-triton-namespace/index.md" >}})
- [HAMi 实测：8 张 H100 都空着，为什么还报显存不足？]({{< relref "posts/hami-stale-gpu-allocation/index.md" >}})
- [Qwen3.5 的 24 层 Gated DeltaNet，为什么核心只占约 2.2% 的 Kernel 时间？]({{< relref "posts/qwen35-gated-deltanet-prefill/index.md" >}})
- [HAMi vNPU 性能实测：从原生独占到双 Pod 共卡，性能差在哪里？]({{< relref "posts/hami-vnpu-performance/index.md" >}})
- [明明没禁用，vLLM 为什么还是关闭了 Custom AllReduce？]({{< relref "posts/vllm-custom-allreduce-selection/index.md" >}})
- [Gate/Up 合并后，TP=2 为什么不能把权重直接切成两半？]({{< relref "posts/vllm-merged-mlp-tp-layout/index.md" >}})
- [5 行补成 8 行，CUDA Graph 为什么反而更快？]({{< relref "posts/cuda-graph-padding/index.md" >}})

### KV Cache

- [KV Cache 已经释放，为什么 MPS 还显示占用 2.10 GiB？]({{< relref "posts/mps-kv-allocator-lifetime/index.md" >}})

- [KV Cache 只有 3.19 MiB，为什么还留住了 343 MiB？]({{< relref "posts/kv-autograd-lifetime/index.md" >}})

- [投机解码接受 4 个草稿，为什么 KV 要裁到 516，而文本已经有 517 个 Token？]({{< relref "posts/speculative-kv-rollback/index.md" >}})

- [动态 RoPE 只多了一个 Token，为什么旧 KV 会和新 Query 对不上？]({{< relref "posts/dynamic-rope-kv-frequency/index.md" >}})

- [同样 512 个 Token，换了 LoRA，为什么首层 KV 一样也不能直接续写？]({{< relref "posts/lora-kv-cache-identity/index.md" >}})

- [GQA 只存 2 个 KV 头，为什么一步 Decode 还复制了 336 MiB？]({{< relref "posts/gqa-decode-kv-expansion/index.md" >}})

- [明明只在末尾加了一个换行，为什么上一页 KV Cache 也要重算？]({{< relref "posts/prefix-cache-tokenizer-boundary/index.md" >}})

- [同样是 INT4 KV Cache，换个分组方向，误差为什么能差十倍？]({{< relref "posts/kv-int4-grouping-axis/index.md" >}})

- [同一段 Prompt，只返回一条结果，Beam Search 为什么用四份 KV？]({{< relref "posts/beam-search-kv-cache-reorder/index.md" >}})

- [滑窗 KV 已经只留 127 个位置，为什么还占着 24 MiB？]({{< relref "posts/sliding-window-kv-storage/index.md" >}})

- [同一段文本，位置平移后还能复用 KV Cache 吗？]({{< relref "posts/rope-kv-position-rebase/index.md" >}})

- [512 个历史 Token 都在，打开 is_causal 为什么只看见第一个？]({{< relref "posts/sdpa-cached-causal-alignment/index.md" >}})
- [请求已经生成完，为什么还在 Decode 批次里占一行？]({{< relref "posts/finished-decode-row-compaction/index.md" >}})
- [Transformers 静态 KV Cache 更新更快，为什么 Decode 反而变慢？]({{< relref "posts/transformers-static-kv-cache/index.md" >}})
- [昇腾 NPU 两次空闲显存一样，vLLM 怎么算 KV Cache 预算？]({{< relref "posts/ascend-equal-free-memory/index.md" >}})
- [32K 输入原样重放，SGLang 为什么还要算最后 256 个 Token？]({{< relref "posts/sglang-prefix-last-page/index.md" >}})
- [TP 从 4 加到 8，KV 显存为什么可能不再减半？]({{< relref "posts/vllm-tp-kv-head-replication/index.md" >}})
- [都是 10.8 GiB，vLLM 的 KV Cache 容量为什么多了近 20 万 Token？]({{< relref "posts/vllm-kv-capacity-denominator/index.md" >}})
- [同样共享 4K 前缀，为什么 vLLM 一次命中 3,696 Token，另一次命中 0？]({{< relref "posts/vllm-prefix-checkpoint-history/index.md" >}})
- [请求结束，显存却没降：vLLM 的 KV Block 释放到了哪一层？]({{< relref "posts/vllm-kv-cache-memory/index.md" >}})
- [KV Cache 命中率 64.4%，到底测到了什么？]({{< relref "posts/inference-cache-hit-coverage/index.md" >}})

### 上下文与容量验收

- [加一个全 1 的 Mask，Packed Prefill 为什么对不上逐条跑？]({{< relref "posts/packed-prefill-request-boundary/index.md" >}})

- [Prefill 长短请求混批，为什么 128 Token 也要等 2.58 秒？]({{< relref "posts/prefill-length-batching/index.md" >}})
- [SGLang 64K 到 128K 只输出 1 个 Token，首段等待为何变成 2.73 倍？]({{< relref "posts/sglang-long-prefill-scaling/index.md" >}})
- [256K 上下文请求成功，为什么仍出现 `truncated=1`？]({{< relref "posts/sglang-context-truncated-boundary/index.md" >}})

### 压测与可观测性

- [慢客户端停止读取，为什么另一条流也会卡 204 ms？]({{< relref "posts/stream-backpressure-isolation/index.md" >}})

- [同一模型的 PPL 从 12.68 涨到 20.97，切成小窗口改变了什么？]({{< relref "posts/perplexity-window-accounting/index.md" >}})

- [服务端逐条输出，为什么 gzip 让客户端等到最后才收到 SSE？]({{< relref "posts/sse-gzip-flush/index.md" >}})

- [四路并发的 Embedding 先算完，为什么 Batch=4 反而更省 CPU？]({{< relref "posts/cpu-embedding-thread-batch/index.md" >}})

- [只取 Attention 最后一行，为什么还占着 336 MiB？]({{< relref "posts/attention-output-retention/index.md" >}})

- [8 张 H100 平均活跃 78.6%，为什么还会一起低活跃 718 毫秒？]({{< relref "posts/h100-joint-gpu-activity/index.md" >}})
- [SGLang 流式推理实测：TPOT P95 只有 15 毫秒，为什么两段输出能隔 263 毫秒？]({{< relref "posts/sglang-sse-verify-boundaries/index.md" >}})
- [SGLang Goodput 实测：总吞吐涨了 18%，达标输出为何从 523 掉到 30 Token/s？]({{< relref "posts/sglang-joint-slo-goodput/index.md" >}})
- [SGLang 压测：128 条请求全超时，服务端为什么仍记了 128 条完成？]({{< relref "posts/sglang-client-timeout-counters/index.md" >}})
- [SGLang 流式推理实测：首段不到 1 秒，为什么第二段等了 32 秒？]({{< relref "posts/sglang-stream-first-gap/index.md" >}})
- [客户端并发从 1 提到 4，首 Token 等待为何从 1.3 秒升至 31.6 秒？]({{< relref "posts/evalscope-single-slot-concurrency/index.md" >}})
- [128 个请求同时发出，为什么服务端平均只运行 38 个？]({{< relref "posts/sglang-queue-counter-sampling/index.md" >}})
- [八卡推理里，NCCL 占了 85% 的 Kernel 时间，能说明什么？]({{< relref "posts/sglang-nccl-kernel-time/index.md" >}})
- [DeepSeek-V4.1-Flash-1017 实测：SGLang 日志只有 50 Token/s，压测报告为什么有 464 Token/s？]({{< relref "posts/sglang-token-throughput-measurement/index.md" >}})
- [并发越高，为什么大模型总输出吞吐可能增加？]({{< relref "posts/inference-concurrency-output-throughput/index.md" >}})
- [8 卡 H100 上压测 SGLang，为什么加并发，首 token 反而慢了]({{< relref "posts/sglang-h100-prefill-profiling/index.md" >}})
- [EvalScope 多轮压测，请求成功率 99.1%，为什么 12% 的会话仍有失败？]({{< relref "posts/evalscope-multiturn-latency-population/index.md" >}})
- [Prefill 切成 128 Token，为什么 Decode 反而等得更久？]({{< relref "posts/prefill-chunk-decode-gap/index.md" >}})
- [Prompt Lookup 把 32 次前向减到 4 次，为什么先核对多出的 Token？]({{< relref "posts/prompt-lookup-verification/index.md" >}})
- [vLLM 分块 Prefill 已经采样四次，为什么只输出一个 Token？]({{< relref "posts/vllm-chunked-prefill-sampling/index.md" >}})
- [请求全部成功，停发后却还要等 86 秒]({{< relref "posts/inference-open-loop-drain/index.md" >}})
- [P99 算出 2.49 秒，但样本上限不到 1.62 秒]({{< relref "posts/vllm-histogram-quantile/index.md" >}})
- [vLLM 跑出 3753 Token/s，为什么换个分子，成绩就变了？]({{< relref "posts/vllm-throughput-goodput/index.md" >}})
- [并发从 1 到 4，为什么 vLLM 已经开始输出，还会一顿一顿地到？]({{< relref "posts/vllm-streaming-concurrency/index.md" >}})

## AI Agent

关注智能体架构、工具调用、上下文、记忆及工程实践。相关内容正在整理。

## 实践与思考

记录故障排查、性能测试、开源贡献和架构设计。具体案例的测试条件和适用范围见各篇正文。
