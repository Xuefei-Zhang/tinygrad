# 测试、CI 与贡献：怎么验证你真的理解并改对了

## 先看测试分组

`test/README` 很短，但极其重要：

- `backend`：每个 backend 都会跑
- `null`：不需要 backend
- `unit`：CI 里只在单 backend 上跑

这个划分其实已经告诉你 tinygrad 的测试哲学：

- 有些测试验证纯逻辑
- 有些测试验证跨 backend 行为
- 有些测试只做更局部的单点覆盖

---

## 为什么 `.github/workflows/test.yml` 必看

因为它展示了仓库实际认定的验证方式，而不是抽象建议。

从当前 workflow 可以直接看出：

### 1. 文档不是摆设
CI 会检查：

- wheel 能否构建
- docs 能否 `mkdocs build --strict`
- README / quickstart 里的 Python 代码能不能跑
- `beautiful_mnist.py` 能不能在“外部包使用场景”下跑起来

### 2. 性能也是一等公民
CI 里有：

- `test/speed/external_test_speed_v_torch.py`
- LLVM 速度对比
- BEAM 配置下的速度测试

### 3. backend 行为被大量覆盖
尤其 Python emulator 路径会跑很多 backend / symbolic / renderer / tensor core 相关测试。

### 4. 类型与 lint 是正式门槛
workflow 里包含：

- `pre-commit`
- `ruff`
- `mypy`
- `TYPED=1`

这说明这个 repo 虽然强调 tiny / hackable，但并不意味着“随便写”。

---

## 新人第一周最值得跑的东西

### 最小验证
```bash
python3 -m pip install -e '.[testing]'
python3 test/backend/test_ops.py
python3 -m pytest test/
```

这些命令来自 README。

### 文档/示例路径
你还应该知道 CI 会跑：

- README 代码块
- `docs/quickstart.md` 代码块
- `examples/beautiful_mnist.py`

这意味着如果你改坏了“新用户第一体验”，CI 是会发现的。

---

## 贡献时要记住的 repo 风格

README 的贡献说明非常明确：

- 不要 code golf
- 所有“speedup”都要 benchmark
- core 外目录通常测试没那么强，不要随便动
- 大 diff / 复杂 PR 不受欢迎
- bug fix 最好带 regression test
- feature 最好 API 对齐 torch / numpy
- refactor 要是 clear win

这背后的真实含义是：

> tinygrad 鼓励可读、可验证、差异小而清晰的改动。

---

## 实用导航建议

### 如果你改的是 Tensor / autograd 行为
优先看：
- `tinygrad/tensor.py`
- `tinygrad/gradient.py`
- `test/backend/`
- `test/unit/`

### 如果你改的是 schedule / codegen / runtime
优先看：
- `tinygrad/engine/`
- `tinygrad/codegen/`
- `tinygrad/renderer/`
- `tinygrad/device.py`
- `tinygrad/runtime/ops_*.py`
- `test/backend/`
- `test/null/`

### 如果你改的是文档或 onboarding 体验
优先看：
- `docs/`
- `mkdocs.yml`
- README
- docs/quickstart
- docs CI steps

---

## 一个很重要的习惯

在 tinygrad 里，不要只问“测试过了吗”，还要问：

1. 这个改动是否影响不同 backend？
2. 是否影响 process replay / speed / docs example？
3. 是否会让新用户入口变坏？

如果你按 CI 的真实结构来思考，很多误判会自然减少。
