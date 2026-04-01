# Runtime 与后端：最容易混淆的一层

## 先讲结论

新人最容易把下面几层混成一团：

- `codegen`
- `renderer`
- `device`
- `runtime/ops_*.py`

更稳定的理解方式是：

- **codegen**：怎么把 IR 变成目标程序表示
- **renderer**：怎么把它写成具体代码/程序文本
- **device**：通用设备抽象与 runtime 契约
- **runtime/ops_*.py**：某个具体硬件/后端的实现

---

## `device.py` 是什么

`docs/developer/runtime.md` 给了官方说法。一个典型 runtime 主要由这些部分组成：

- `Compiled`
- `Allocator`
- `Program`
- `Compiler`

所以 `device.py` 不是某个具体后端，而是：

- 定义设备侧抽象
- 定义 allocator / compiler / compiled device 等通用接口
- 让不同 runtime 以统一方式接入系统

---

## `runtime/ops_*.py` 是什么

这些文件是每个 backend 的具体落地实现。

例如 README 提到的支持项包括：

- OpenCL
- CPU
- METAL
- CUDA
- AMD
- NV
- QCOM
- WEBGPU

这些实现通常要处理：

- 设备初始化
- 程序加载
- kernel 启动
- buffer 管理
- 同步与后端特有行为

---

## `renderer` 和 `runtime` 的分界

### `renderer`
更偏“生成什么程序文本/代码表示”。

### `runtime`
更偏“把这个程序真的放到设备上跑起来”。

一句话：

- `renderer` 决定“长什么样”
- `runtime` 决定“怎么执行”

---

## HCQ 是什么位置

developer docs 里单独提到 **HCQ-compatible runtimes**，比如 NV 和 AMD。

这说明 tinygrad 的后端层不仅仅是“调用现成高层 API”，有些 backend 已经更接近低层硬件队列/用户态 driver 的风格。

对新人来说，这意味着：

- 不同 backend 的抽象层次不完全一样
- 但你仍然应该先抓住统一边界：`device.py` → `runtime/ops_*.py`
- 不要一上来就陷进某个后端特有细节

---

## 阅读建议

### 如果你只想理解“后端如何接入”
先看：

1. `docs/developer/runtime.md`
2. `tinygrad/device.py`
3. `tinygrad/runtime/ops_cpu.py`

### 如果你想理解更激进的低层后端
再看：

4. `tinygrad/runtime/ops_nv.py`
5. `tinygrad/runtime/ops_amd.py`
6. `docs/developer/hcq.md`

---

## 新人的常见误区

### 误区 1：直接从某个 backend 文件开读
问题：你会看到一堆具体细节，但不知道它在整个系统里扮演什么角色。

### 误区 2：把 `device.py` 当成普通工具类
问题：它其实是 runtime 抽象边界的一部分，不只是一个小 helper。

### 误区 3：把 codegen 和 runtime 混为一谈
问题：前者解决“生成什么”，后者解决“怎么跑”。
