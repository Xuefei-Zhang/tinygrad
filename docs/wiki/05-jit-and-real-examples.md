# JIT 与真实例子：看 tinygrad 如何在真实代码里串起来

## 为什么 JIT 是主角

官方文档已经明确写了：

> tinygrad requires `@TinyJit` to be fast

这句话的意思不是“有空可以加一下”，而是：

- tinygrad 默认 Python 路径并不追求极致 dispatch 性能
- 真正高性能的使用方式，通常要靠 `TinyJit` 把重复执行路径 capture / replay 起来

关键文件是：

- `tinygrad/engine/jit.py`

---

## `TinyJit` 在 repo 里的实际位置

它从 `tinygrad/__init__.py` 直接暴露出来，说明它不是“底层内部细节”，而是用户和开发者都应该知道的主入口之一。

---

## 为什么 `tinygrad/apps/llm.py` 值得看

这个文件不是一个普通 demo，它很适合作为“全栈索引样本”。

你会看到它同时触达：

- `Tensor`
- `nn`
- `TinyJit`
- `function`
- `UOp.variable`
- state loading

这意味着它把很多关键层串在了一起。

---

## 从 `apps/llm.py` 可以观察到什么

### 1. 前端层
模型逻辑是用普通 `Tensor` / `nn.Linear` / `nn.RMSNorm` 写的。

### 2. function capture
`TransformerBlock.__call__` 里有：

- `@function(precompile=True, allow_implicit=True)`

这能帮你理解 tinygrad 不只是“Tensor eager/lazy”，还有函数级的 capture / precompile 机制。

### 3. JIT
`Transformer` 里有：

- `self.prefill_jit = TinyJit(self.forward)`
- `self.rollout_jit = TinyJit(self.forward)`

也就是说，真实应用会为不同路径单独 JIT specialize。

### 4. symbolic variables
`generate` 里使用了：

- `UOp.variable("start_pos", ...)`
- `UOp.variable("toks", ...)`

这让 `apps/llm.py` 也成为理解 dynamic shape / symbolic execution 的一个现实入口。

---

## 推荐怎么读 `apps/llm.py`

不要从头到尾死读。

推荐顺序：

1. 看 imports：它依赖了哪些系统核心入口
2. 看 `Transformer` 类：
   - `forward`
   - `__call__`
   - `from_gguf`
   - `generate`
3. 再回到 `TransformerBlock`
4. 最后再补 tokenizer 等外围逻辑

这样你能先抓住“模型如何通过 tinygrad 跑起来”，再看实现细节。

---

## 另一个更轻量的例子：`examples/beautiful_mnist.py`

如果你现在还不想读 LLM 这种较大样例，先看 `beautiful_mnist.py` 更适合。

它更适合作为：

- Tensor API
- 训练 loop
- optimizer
- realize / loss / backward

这些基础路径的第一入口。
