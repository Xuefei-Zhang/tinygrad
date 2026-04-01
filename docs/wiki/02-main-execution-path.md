# 主执行链路：从 Tensor 到设备执行

## 一句话主线

tinygrad 的核心不是“某个单独模块”，而是一条连续的执行链：

**Tensor 表达式（lazy） → UOp 图 → schedule → lowering / codegen → runtime 执行**

---

## 第 1 步：用户写 Tensor 表达式

入口文件：`tinygrad/tensor.py`

用户写的代码通常长这样：

```python
a = Tensor.rand(4, 4)
b = Tensor.rand(4, 4)
c = (a @ b).relu()
```

重要点：

- 这时通常**不会立刻执行**
- tinygrad 是 **lazy** 的
- 操作会先积累成图，而不是马上跑 kernel

对应文档也明确强调：`a+b` 在 tinygrad 里先构图，直到 `realize()` 才真的执行。

---

## 第 2 步：Tensor 背后其实是 UOp 图

核心文件：`tinygrad/uop/ops.py`

developer docs 说得很直接：

> Tensor 的一切基本都是在构造 UOp graph。

所以，前端 Tensor API 的真正工作，本质上是把高层操作翻译成一个统一 IR：`UOp`。

你可以把它理解成 tinygrad 全栈通用的中间表示：

- 前端用它表达计算
- 调度阶段处理它
- lowering / rewrite 处理它
- 最终执行前也围绕它转换

---

## 第 3 步：realize 触发调度

关键文件：

- `tinygrad/tensor.py`
- `tinygrad/engine/schedule.py`

当你调用：

- `realize()`
- `numpy()`
- `item()`

这类需要结果的接口时，tinygrad 才开始把 lazy 图变成可执行计划。

`schedule.py` 的职责是：

- 把大的 UOp 图拆成多个 kernel
- 生成 `ExecItem` 列表
- 每个 `ExecItem` 基本可以理解成“一次要执行的 kernel + 它依赖的 buffer”

developer docs 的原话非常值得记住：

> One `ExecItem` is one kernel on the GPU.

虽然不一定所有设备都叫 GPU，但这个心智模型很好用。

---

## 第 4 步：内存规划与 buffer 复用

关键文件：`tinygrad/engine/memory.py`

调度完成后，并不是直接傻跑。tinygrad 会先做内存规划，目标是：

- 减少分配次数
- 复用 buffer
- 改善执行效率

所以 `schedule` 解决的是“做什么、按什么顺序做”，
而 `memory` 更多解决的是“这些东西放在哪、怎么复用更便宜”。

---

## 第 5 步：lowering / codegen / render

关键文件：

- `tinygrad/engine/realize.py`
- `tinygrad/codegen/__init__.py`
- `tinygrad/renderer/__init__.py`

这一层最容易让新人迷路，所以要分开看：

### `engine/realize.py`
负责把 `ExecItem` 往真正可运行的程序推进。

### `codegen/__init__.py`
负责 rewrite、lower、优化和组织生成流程。
可以把它看成“从可调度 IR 到目标程序表示”的核心加工厂。

### `renderer/__init__.py`
负责把 lowered 后的表示渲染成具体目标代码/程序文本。

---

## 第 6 步：runtime / backend 真正执行

关键文件：

- `tinygrad/device.py`
- `tinygrad/runtime/ops_*.py`

职责分工：

### `device.py`
抽象设备与 runtime 共性，比如：

- 设备选择
- buffer / allocator / compiler 的通用接口
- runtime 需要遵守的基本契约

### `runtime/ops_*.py`
每个后端的具体实现，比如：

- CPU
- CUDA
- AMD
- NV
- METAL
- WEBGPU

所以依赖方向可以粗略记为：

**frontend / engine / codegen → device abstraction → concrete runtime backend**

---

## 一张简化图

```text
User code
  ↓
Tensor API (tinygrad/tensor.py)
  ↓
UOp graph (tinygrad/uop/ops.py)
  ↓
Schedule (tinygrad/engine/schedule.py)
  ↓
Memory planning (tinygrad/engine/memory.py)
  ↓
Lower / realize (tinygrad/engine/realize.py + tinygrad/codegen/)
  ↓
Render program (tinygrad/renderer/)
  ↓
Device + runtime (tinygrad/device.py + tinygrad/runtime/ops_*.py)
  ↓
Hardware execution
```

---

## 初学者最该验证的理解

如果你已经能回答下面三个问题，就说明主线掌握得差不多了：

1. 为什么 `Tensor` 操作默认不是立刻执行？
2. `realize()` 之前和之后，代码在系统里处于什么阶段？
3. `device.py` 和 `runtime/ops_*.py` 的边界分别是什么？
