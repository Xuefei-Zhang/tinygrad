# Repo 地图：这个仓库主要部分都在哪

## 顶层目录怎么理解

### `tinygrad/`

核心实现都在这里。真正值得长期阅读和修改的核心代码也主要在这里。

核心子目录：

- `tinygrad/tensor.py`：前端 Tensor API
- `tinygrad/gradient.py`：自动求导
- `tinygrad/function.py`：函数 capture / precompile
- `tinygrad/uop/`：统一 IR（UOp）与模式系统
- `tinygrad/engine/`：schedule / memory / realize / jit
- `tinygrad/codegen/`：lowering 与优化
- `tinygrad/renderer/`：把 lowered IR 渲染成目标代码
- `tinygrad/runtime/`：各后端 runtime 实现
- `tinygrad/nn/`：层、优化器、state 管理
- `tinygrad/apps/`：更完整的应用入口，例如 LLM

### `docs/`

官方文档源码，`mkdocs.yml` 里定义了导航结构。

文档分两条线：

- 面向使用者：
  - `docs/index.md`
  - `docs/quickstart.md`
  - `docs/tensor/*.md`
  - `docs/nn.md`
  - `docs/runtime.md`
- 面向开发者：
  - `docs/developer/developer.md`
  - `docs/developer/layout.md`
  - `docs/developer/speed.md`
  - `docs/developer/uop.md`
  - `docs/developer/runtime.md`
  - `docs/developer/hcq.md`

### `examples/`

偏“最小到中等规模”的例子，适合看 tinygrad API 和常见训练/推理写法。

### `test/`

测试主目录。`test/README` 很短，但很关键：

- `backend`：每个 backend 都要跑的测试
- `null`：不需要真实 backend 的测试
- `unit`：CI 里只在单 backend 上跑的单元测试

### `.github/workflows/`

这里不是杂项，而是“仓库真实标准答案”的一部分。

尤其是：

- `.github/workflows/test.yml`
- benchmark 相关 workflow

如果你想知道“这个项目真正重视什么验证方式”，看这里比看口头约定更可靠。

---

## 关键文件地图

### 前端与入口
- `tinygrad/__init__.py`
- `tinygrad/tensor.py`
- `tinygrad/gradient.py`
- `tinygrad/function.py`

### IR 与图变换
- `tinygrad/uop/ops.py`
- `tinygrad/uop/spec.py`
- `tinygrad/uop/symbolic.py`

### 调度 / 内存 / 执行
- `tinygrad/engine/schedule.py`
- `tinygrad/engine/memory.py`
- `tinygrad/engine/realize.py`
- `tinygrad/engine/jit.py`

### lowering / codegen / renderer
- `tinygrad/codegen/__init__.py`
- `tinygrad/renderer/__init__.py`

### 设备与 runtime
- `tinygrad/device.py`
- `tinygrad/runtime/ops_cpu.py`
- `tinygrad/runtime/ops_cuda.py`
- `tinygrad/runtime/ops_nv.py`
- `tinygrad/runtime/ops_amd.py`
- `tinygrad/runtime/ops_metal.py`
- 其他 `ops_*.py`

### nn / state / app
- `tinygrad/nn/__init__.py`
- `tinygrad/nn/optim.py`
- `tinygrad/nn/state.py`
- `tinygrad/apps/llm.py`

---

## 一个简单的定位法

如果你看到一个用户态调用：

```python
from tinygrad import Tensor, TinyJit, Device
```

追踪顺序建议是：

1. 从 `tinygrad/__init__.py` 看符号来自哪
2. 去对应实现文件
3. 只顺着“下一跳”读，不在当前层深挖所有细节
4. 先画出主链，再回头补局部细节
