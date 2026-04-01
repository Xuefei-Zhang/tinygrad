# 分层导读：每层只看“职责、输入、输出、下一跳”

## 1. Frontend：`Tensor` / autograd / function

### 关键文件
- `tinygrad/tensor.py`
- `tinygrad/gradient.py`
- `tinygrad/function.py`

### 这一层负责什么
- 给用户提供类似 PyTorch 的 Tensor API
- 构造 lazy 图
- 管理 autograd
- 提供函数级 capture / precompile 机制

### 输入是什么
- Python 侧的张量表达式、训练逻辑、函数调用

### 输出是什么
- UOp 图及其相关结构
- 在需要时，把图交给调度器

### 下一跳去哪
- `tinygrad/uop/ops.py`
- `tinygrad/engine/schedule.py`

---

## 2. IR 层：UOp

### 关键文件
- `tinygrad/uop/ops.py`

### 这一层负责什么
- 定义统一 IR
- 表达计算节点、依赖关系、图遍历
- 支撑图 rewrite / symbolic / lowering

### 输入是什么
- 前端 Tensor API 构出来的 lazy 计算图

### 输出是什么
- 可被 scheduler / codegen 继续处理的统一图表示

### 下一跳去哪
- `tinygrad/engine/schedule.py`
- 以及 codegen / symbolic 相关逻辑

---

## 3. Schedule / memory

### 关键文件
- `tinygrad/engine/schedule.py`
- `tinygrad/engine/memory.py`
- `tinygrad/schedule/rangeify.py`

### 这一层负责什么
- 把大图拆成可执行 kernel
- 决定执行顺序
- 进行内存规划与 buffer 复用
- 做部分中间重写

### 输入是什么
- UOp 图

### 输出是什么
- `ExecItem` 列表
- 更接近执行期的数据与 buffer 计划

### 下一跳去哪
- `tinygrad/engine/realize.py`

---

## 4. Lowering / codegen / render

### 关键文件
- `tinygrad/engine/realize.py`
- `tinygrad/codegen/__init__.py`
- `tinygrad/renderer/__init__.py`

### 这一层负责什么
- 把 schedule 中的执行项进一步 lower
- 做 rewrite / opt / linearize
- 生成目标 backend 可接受的程序表示或源码

### 输入是什么
- `ExecItem`
- kernel AST / UOp 变体

### 输出是什么
- 可编译/可加载的程序
- runner 可调用的执行对象

### 下一跳去哪
- `tinygrad/device.py`
- `tinygrad/runtime/ops_*.py`

---

## 5. Runtime / backend

### 关键文件
- `tinygrad/device.py`
- `tinygrad/runtime/ops_*.py`
- `docs/developer/runtime.md`

### 这一层负责什么
- 初始化设备
- 分配内存
- 编译或加载程序
- 启动程序执行
- 同步设备

### 输入是什么
- 渲染/编译好的程序
- buffer / launch 相关信息

### 输出是什么
- 真正的设备执行结果

---

## 6. JIT

### 关键文件
- `tinygrad/engine/jit.py`

### 这一层负责什么
- capture 一次函数执行过程
- 将重复调用路径缓存下来
- 后续复用已生成的执行计划/图

### 为什么重要
tinygrad 不像 PyTorch 那样把普通 dispatch 路径做得极致快，所以官方文档明确说过：

> tinygrad requires `@TinyJit` to be fast

这不是小优化，而是理解性能路径的关键。

---

## 7. NN / state / app

### 关键文件
- `tinygrad/nn/__init__.py`
- `tinygrad/nn/optim.py`
- `tinygrad/nn/state.py`
- `tinygrad/apps/llm.py`

### 这一层负责什么
- 提供训练与模型使用的高层 building blocks
- optimizer 更新
- 参数加载保存
- 更接近真实工作负载的端到端用法

### 阅读建议
不要一开始深挖所有 `nn` 细节。
先把它当成“验证主执行链在真实模型里怎么被使用”的观察窗口。
