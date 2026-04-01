# 第一周阅读计划

## Day 1：建立整体印象
- `README.md`
- `docs/index.md`
- `docs/developer/developer.md`
- `tinygrad/__init__.py`

目标：
- 知道 tinygrad 是什么
- 知道最重要的入口符号有哪些
- 知道主链是 Tensor → UOp → schedule → lowering → runtime

---

## Day 2：前端与 autograd
- `tinygrad/tensor.py`
- `tinygrad/gradient.py`
- `docs/tensor/*.md`

目标：
- 看懂 lazy evaluation
- 看懂 `realize()` 是触发点
- 看懂 `backward()` 的大致位置与职责

---

## Day 3：UOp 与 IR
- `tinygrad/uop/ops.py`
- `docs/developer/uop.md`

目标：
- 接受一个事实：tinygrad 真正的核心不是 Tensor API，而是 UOp graph

---

## Day 4：调度与内存
- `tinygrad/engine/schedule.py`
- `tinygrad/engine/memory.py`
- `tinygrad/schedule/rangeify.py`

目标：
- 看懂图如何被切成执行项
- 看懂 memory planning 在执行前做什么

---

## Day 5：realize / codegen / renderer
- `tinygrad/engine/realize.py`
- `tinygrad/codegen/__init__.py`
- `tinygrad/renderer/__init__.py`

目标：
- 看懂 schedule 后如何真正走向程序生成与执行

---

## Day 6：runtime / backend
- `docs/developer/runtime.md`
- `tinygrad/device.py`
- `tinygrad/runtime/ops_cpu.py`
- 再选一个 GPU backend

目标：
- 看懂抽象边界和具体 backend 关系

---

## Day 7：真实应用与验证
- `examples/beautiful_mnist.py`
- `tinygrad/apps/llm.py`
- `test/README`
- `.github/workflows/test.yml`

目标：
- 看懂 tinygrad 在真实模型里怎么用
- 看懂这个 repo 实际如何验证正确性与性能
