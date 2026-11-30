---
title: "学习Nsight System 01"
date: 2026-11-30 11:01:27 +0800
categories: [思考, 工作]
tags: [工作]
---

> 最近忙于工作，每月一篇的博客，一直到11月最后一天才有空写，流汗

我的目标是在2026年实现CUDA,DeepLearning技术栈的补全。

最近抽空请教同事，学习了一下Nsight System东西，是用来分析一些性能相关的信息的，这其中就可以分析GPU相关的信息

这种东西非常有用，因为涉及到一些性能瓶颈的时候，需要抽丝剥茧，找到出现问题的根本原因，进而采取优化措施

中间有些过程稍有曲折，因此记录一下，方便以后我再次需要分析性能瓶颈

## 先看效果

如下图，双击打开一个.nsys-rep文件之后，可以看到所有CUDA API的调用情况，还有NVTX这个预埋的代码标记信息在时间轴上的耗时情况

![alt text](/assets/img/post/2026-11-30-NsightSystem-01/image.png)


## 如何生成一个nsys-rep文件

很简单：

```bash
nsys profile -o my_profile ./your_application
```

但是我现在没有使用这个命令，我用的是

```bash
nsys profile -t nvtx -o my_profile ./your_application
```

因为加上 -t nvtx 参数，告诉 nsys 要收集 NVTX 标记


## NVTX 是什么

NVTX（NVIDIA Tools Extension）是 NVIDIA 的 C 语言 API，用来在你的代码里“做记号”。**它本身几乎不消耗性能**，但当使用 Nsight Systems 这类工具抓取程序运行时，这些记号会被记录下来，并显示在时间轴上。

它主要做两件事：

标记代码范围：比如 nvtxRangePushA("Infer") 和 nvtxRangePop() 包住一段代码，时间线上就会出现一个对应的色块，直观展示这段代码的耗时。

给资源命名：比如 nvtxNameOsThreadA 可以把枯燥的线程 ID 换成你设定的名字（如 algo-model-0），方便在时间线上识别。

如果还想看 CUDA 内核和 API，可以写 -t nvtx,cuda


## NVTX的包装与使用

### 包装

为了更方便的时候nvtx，我们使用RAII方式对nvtxRangePushA与nvtxRangePop进行包装

```c++
#pragma once

#if ENABLE_NVTX

#ifndef NOMINMAX
#define NOMINMAX
#endif

#ifndef WIN32_LEAN_AND_MEAN
#define WIN32_LEAN_AND_MEAN
#endif

#include <nvtx3/nvToolsExt.h>
#include <windows.h>

#ifdef min
#undef min
#endif

#ifdef max
#undef max
#endif

#ifdef CopyFile
#undef CopyFile
#endif

#include <atomic>
#include <cstdint>
#include <cstdio>

namespace profile
{
class NvtxRangeGuard
{
public:
  explicit NvtxRangeGuard(const char* name) { nvtxRangePushA(name); }
  ~NvtxRangeGuard() { nvtxRangePop(); }

  NvtxRangeGuard(const NvtxRangeGuard&)            = delete;
  NvtxRangeGuard& operator=(const NvtxRangeGuard&) = delete;
};

inline bool
ClaimNvtxOsThreadName()
{
  thread_local bool named = false;
  if (named)
  {
    return false;
  }
  named = true;
  return true;
}

inline void
NameAlgoThreadOnce()
{
  static std::atomic<int> nextIndex{ 0 };
  if (!ClaimNvtxOsThreadName())
  {
    return;
  }

  const int index = nextIndex.fetch_add(1, std::memory_order_relaxed);
  char threadName[32];
  sprintf_s(threadName, "algo-model-%d", index);
  nvtxNameOsThreadA(static_cast<std::uint32_t>(::GetCurrentThreadId()), threadName);
}

class NvtxModelScope
{
public:
  explicit NvtxModelScope(const char* rangeName) : m_range(rangeName) { NameAlgoThreadOnce(); }

  NvtxModelScope(const NvtxModelScope&)            = delete;
  NvtxModelScope& operator=(const NvtxModelScope&) = delete;

private:
  NvtxRangeGuard m_range;
};
} // namespace profile

#else // do nothing

namespace profile
{
class NvtxRangeGuard
{
public:
  explicit NvtxRangeGuard(const char*) {}
  NvtxRangeGuard(const NvtxRangeGuard&)            = delete;
  NvtxRangeGuard& operator=(const NvtxRangeGuard&) = delete;
};

class NvtxModelScope
{
public:
  explicit NvtxModelScope(const char*) {}
  NvtxModelScope(const NvtxModelScope&)            = delete;
  NvtxModelScope& operator=(const NvtxModelScope&) = delete;
};
} // namespace profile

#endif

```

这段代码是对 NVTX 的 C++ 封装，核心是 RAII（资源获取即初始化） 机制。

- NvtxRangeGuard：构造函数里调用 nvtxRangePushA(name) 开始标记，析构函数里调用 nvtxRangePop() 结束标记。这样就不需要手动配对 push/pop，对象离开作用域时自动收尾，避免遗漏。

- NvtxModelScope：在构造时除了开启 range，还会调用 NameAlgoThreadOnce()。

- NameAlgoThreadOnce：利用 thread_local 保证每个线程只命名一次。它通过原子计数器给线程分配一个序号，然后用 sprintf_s 拼出 algo-model-%d 这样的名字，最后调用 nvtxNameOsThreadA 把当前 Windows 线程 ID 和这个名字绑定。这样在 nsys 里，就不会只看到一堆十六进制的 TID，而是能直接看到 algo-model-0、algo-model-1 这样的名字。

当 ENABLE_NVTX 未定义时，代码走 #else 分支，这些类都变成了空壳（构造函数为空），编译器会直接优化掉，没有任何运行时开销。

### 使用


```c++

void
ClassificationModel::Infer()
{
  profile::NvtxModelScope nvtxModel("Classification");

  PreProcess();
  std::vector<int64_t> inputDims = { kBatchSize, kChannels, kInputH, kInputW };
  auto memoryInfo                = Ort::MemoryInfo::CreateCpu(OrtDeviceAllocator, OrtMemTypeCPU);
  Ort::Value inputTensor         = Ort::Value::CreateTensor<float>(
    memoryInfo, m_inputData.data(), m_inputData.size(), inputDims.data(), inputDims.size());

  std::vector<Ort::Value> ortOutputs;
  try
  {
    ortOutputs = m_session->Run(Ort::RunOptions{ nullptr },
                                m_inputNodeNamesCstr.data(),
                                &inputTensor,
                                1,
                                m_outputNodeNamesCstr.data(),
                                m_numOutputNodes);
    if (!SynchronizeStream())
    {
      return;
    }
  }
  catch (const Ort::Exception& e)
  {
    LOG_ERROR("Error during inference: {}", e.what());
    return;
  }

  std::vector<int64_t> outputShape = ortOutputs[0].GetTensorTypeAndShapeInfo().GetShape();
  int size                         = 1;
  for (int i = 0; i < outputShape.size(); ++i)
  {
    size *= outputShape[i];
  }
  float* outputValues = ortOutputs[0].GetTensorMutableData<float>();
  float sumExp        = 0.f;

  for (int i = 0; i < size; ++i)
  {
    float value = outputValues[i];
    sumExp += exp(value);
  }

  for (int i = 0; i < size; ++i)
  {
    float value                   = outputValues[i];
    float curV                    = exp(value) / sumExp;
    m_category[i] = curV;
  }
}
```
在 Infer 函数里 `profile::NvtxModelScope nvtxModel("Classification");` 做了两件事:

1. 给线程命名：如果是该线程第一次进入，会把它在 nsys 中标记为 algo-model-N。

2. 插入时间范围：在 Infer 函数入口处“开始”一个名为 Classification 的 range，函数结束时（哪怕是因为异常或 return 提前退出）自动“结束”这个 range。

在 nsys 时间线上，会看到：名为 algo-model-0 的线程行上，出现了一个标着 Classification 的色块，色块的宽度就是 Infer 函数的总耗时（包括 PreProcess、m_session->Run、后处理等全部步骤）。另一个 SegmentationModel::Infer 会显示 NvtxModelName() 返回的名字。


## 采集nsys-rep的命令

对于普通的可执行程序很简单，但是对于下面这种场景就需要稍微注意一下：

我的程序Helios.exe是需要Helios center.exe去调用起来，单独运行Helios.exe会提示必须先运行Helios center.exe，从Helios center.exe中建一个单子，然后执行Helios.exe

```powershell
$nsys = "C:\Program Files\NVIDIA Corporation\Nsight Systems 2025.4.1\target-windows-x64\nsys.exe"
$args = @(
    "profile"
    "--sample=none"
    "--backtrace=none"
    "--cpuctxsw=process-tree"
    "--trace=cuda,nvtx"
    "--gpuctxsw=false"
    "--gpu-metrics-devices=all"
    "--gpu-video-device=none"
    "--isr=false"
    "--capture-range=hotkey"
    "--hotkey-capture=F12"
    "--capture-range-end=repeat-shutdown:1"
    "--force-overwrite"; "true"
    "--output=D:\work\nsysSpace\feature-breakdown.nsys-rep"
    "D:\Program Files (x86)\Helios1012_1.2.3.1\Helios Center.exe"
)
& $nsys @args

```

### 命令中各选项的作用

`--sample=none`
关闭 CPU IP/调用栈采样。这会显著降低采集开销，适合当前只关心 CUDA 和 NVTX 时间线的场景。

`--backtrace=none`
不收集回溯信息。与 `--sample=none` 配合，进一步减少额外开销，让记录更聚焦于埋好的 NVTX 标记。

`--cpuctxsw=process-tree`
收集整个进程树的 CPU 上下文切换事件。`Helios Center.exe` 会拉起 `Helios.exe`，用 `process-tree` 能同时覆盖父进程和子进程的调度情况，帮判断子进程是否被及时调度、有没有因为等待 CPU 而产生延迟。

`--trace=cuda,nvtx`
只追踪 CUDA API/内核和 NVTX 标记。代码里的 `NvtxModelScope` 产生的 range 就属于 `nvtx` 追踪范围，这是能在时间线上看到 `Classification` 等色块的前提。

`--gpuctxsw=false`
不收集 GPU 上下文切换数据。在当前的需求下（看模型推理的 NVTX 范围），这个信息不是必需的，关闭可以减小报告体积。

`--gpu-metrics-devices=all`
采集所有 GPU 的硬件指标（如 SM 占用率、显存带宽等）。如果只关心“推理花了多久”而不关心“GPU 内部哪个单元是瓶颈”，这一项其实可以省略；保留的话会增加采集开销和报告大小。

`--gpu-video-device=none`
不使用 GPU 视频编解码设备做辅助采集。这通常是为了避免与某些图形/视频驱动产生冲突，保持采集路径干净。

`--isr=false`
不收集中断服务例程（ISR）事件。减少与的推理逻辑无关的系统级噪声。

`--capture-range=hotkey`
**采集触发方式设为热键**。程序启动后 nsys 处于“待命”状态，不实际记录数据，直到按下热键才开始。

`--hotkey-capture=F12`
指定 `F12` 为触发采集的热键。在 `Helios Center` 里建好单、准备执行、或者看到 `Helios.exe` 已经启动后，按下 `F12`，nsys 才开始记录。

`--capture-range-end=repeat-shutdown:1`
采集范围结束后的行为：只接受 **1 次**采集，第 1 次采集结束后自动关闭 nsys 会话。也就是说，按一次 `F12`，记录完这一段，nsys 就停止等待并准备收尾，不会一直挂着。

`--force-overwrite true`
如果输出路径已有同名文件，直接覆盖，不询问。

`--output="...\.nsys-rep"`
指定报告输出路径 每次输出文件名会一样，靠`--force-overwrite` 覆盖。

`"D:\...\Helios Center.exe"`
被启动的目标程序。nsys 会以它为根进程，按 `--cpuctxsw=process-tree` 跟踪它派生出来的 `Helios.exe`。

### 这条命令的实际使用节奏

1. 运行这条命令，`Helios Center.exe` 被启动，nsys 在后台待命（不记录数据）。
2. 在 Helios Center 里正常建单、点击执行，让它把 `Helios.exe` 拉起来。
3. 当确认推理即将发生、或已经开始执行时，**按下 `F12`**。nsys 从这一刻开始记录 CUDA 和 NVTX 数据。
4. 推理执行完毕，再次按键或等待 range 结束（取决于 `--capture-range-end` 的收尾逻辑）。因为设置了 `repeat-shutdown:1`，第一次采集结束后 nsys 会关闭会话。
5. 在输出路径拿到 `.nsys-rep` 文件，用 `nsys-ui` 打开，查看 `algo-model-*` 线程上的 NVTX 色块。


> 其中--gpu-metrics-devices=all需要用管理员方式启用pwsh7才能正常运行，并且Nsight Systems 2024.6.2是没有这个选项的


以上就是正常使用nvtx追踪可能的性能瓶颈的使用流程了。

另外ai补充了一些常用的其他命令行选项：

### 没有用到的常用选项

下面这些是条命令里没有出现、但在其他场景可能用到的选项：

| 选项 | 作用 | 何时可能需要 |
|---|---|---|
| `--duration=<秒>` | 固定采集时长，到点自动停止 | 不想手动按键，且能预估推理发生的时间窗口 |
| `--delay=<秒>` | 启动后延迟指定秒数再开始采集 | 程序启动到推理之间有固定等待时间 |
| `--capture-range=nvtx` | 用 NVTX range 名触发采集，而非热键 | 想完全自动化，但需要 NVTX 字符串能被子进程的 profiler 识别（前文讨论过的注册字符串问题） |
| `--cuda-memory-usage=true` | 采集 CUDA 显存使用量 | 想同时看显存分配与推理时间的关系 |
| `--cuda-graph-trace=node` | 展开 CUDA Graph 内部节点 | 推理使用了 CUDA Graph 且需要看图内各节点耗时 |
| `--trace=cudnn,cublas` | 额外追踪 cuDNN/cuBLAS 调用 | 想区分时间花在 cuDNN 卷积上还是 cuBLAS 矩阵乘上 |
| `--stats=true` | 采集结束后自动在终端输出统计摘要 | 不想每次手动跑 `nsys stats`，想快速看一眼 NVTX 汇总 |
| `--kill=true/false` | 会话关闭时是否终止目标程序 | 默认行为不确定时，显式控制 nsys 收尾后 Helios 进程是否保留 |

