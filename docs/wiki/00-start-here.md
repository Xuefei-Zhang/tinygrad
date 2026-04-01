# tinygrad 快速上手：先从这里开始

## tinygrad 是什么

tinygrad 是一个端到端的深度学习栈，目标是在 **PyTorch 的易用性** 和 **micrograd 的可读性** 之间找到一个非常“可 hack”的平衡点。

从顶层 `README.md` 看，它同时包含：

- `Tensor` + autograd
- IR / compiler
- JIT + graph execution
- `nn / optim / datasets`

它受 PyTorch、JAX、TVM 启发，但核心特点不是“像谁”，而是：**整条执行链都能读、都能改**。

---

## 你应该先记住的 6 个入口符号

`tinygrad/__init__.py` 暴露了最重要的入口：

- `Tensor`
- `TinyJit`
- `function`
- `Variable`（来自 `UOp.variable`）
- `dtypes`
- `Device`

对应关系：

- `Tensor`：用户最常接触的前端 API，定义在 `tinygrad/tensor.py`
- `TinyJit`：JIT 入口，定义在 `tinygrad/engine/jit.py`
- `function`：函数级 capture / precompile 抽象，定义在 `tinygrad/function.py`
- `Variable`：符号变量入口，用于动态 shape / symbolic flow
- `Device`：设备选择与 runtime 抽象入口，定义在 `tinygrad/device.py`
- `dtypes`：dtype 系统入口，定义在 `tinygrad/dtype.py`

---

## tinygrad 的四层心智模型

官方 developer docs 把 tinygrad 拆成四块：

1. frontend
2. scheduler
3. lowering
4. execution/runtime

更实用的记法是：

**Tensor 表达式 → UOp 图 → schedule → lowering/codegen → runtime/backend 执行**

这条线是你读 repo 时最重要的主线。

---

## 新人推荐阅读顺序

### 第一轮：先建立地图
1. `README.md`
2. `docs/index.md`
3. `docs/developer/developer.md`
4. `tinygrad/__init__.py`

### 第二轮：沿主链路读
5. `tinygrad/tensor.py`
6. `tinygrad/gradient.py`
7. `tinygrad/uop/ops.py`
8. `tinygrad/engine/schedule.py`
9. `tinygrad/engine/memory.py`
10. `tinygrad/engine/realize.py`
11. `tinygrad/codegen/__init__.py`
12. `tinygrad/renderer/__init__.py`
13. `tinygrad/device.py`
14. `tinygrad/runtime/ops_*.py`
15. `tinygrad/engine/jit.py`

### 第三轮：看“怎么被真实使用”
16. `examples/beautiful_mnist.py`
17. `tinygrad/apps/llm.py`
18. `test/README`
19. `.github/workflows/test.yml`

---

## 最重要的阅读原则

一开始不要按“目录树”读，而要按“数据怎么流动”读。

如果你只问一个问题，那应该是：

> 一个 `Tensor` 表达式，最后是怎么变成某个设备上的程序并执行的？

理解这条链，tinygrad 就通了大半。
