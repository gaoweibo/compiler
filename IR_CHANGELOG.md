# IR 改动说明

本文档整理 `teac` 在 IR 生成阶段为“浮点类型 + 类型转换”和“多维数组”做出的改动，方便对照代码和后续回归检查。

## 已完成的 IR 能力

### 1. 浮点类型 `f32` 与类型转换 `as`

IR 层已经支持 `f32` 相关表示与生成：

- `Dtype::F32`：IR 类型系统新增单精度浮点类型，打印为 `float`
- `FloatConst`：浮点常量操作数，按 LLVM 兼容格式输出十六进制常量
- `FBiOp`：浮点二元运算，支持 `fadd` / `fsub` / `fmul` / `fdiv`
- `FCmp`：浮点比较，支持 ordered 比较谓词
- `SIToFP` / `FPToSI`：整数与浮点之间的显式转换指令

生成阶段也已经接通：

- 函数参数和返回值可以是 `f32`
- 表达式里的 `f32` 字面量可以直接生成 IR
- `as f32` / `as i32` 会在 IR 里生成对应转换指令
- 混合 `i32` / `f32` 运算会自动插入隐式转换
- 混合 `i32` / `f32` 比较会自动选择整数比较或浮点比较

### 2. 多维数组

IR 层已能递归表示多维数组，并生成对应 GEP：

- `Dtype::Array` 支持嵌套
- `conversions.rs` 支持把 AST 中嵌套数组类型递归映射为嵌套 `Dtype::Array`
- `function_gen.rs` 的数组访问可以沿着 `a[i][j][k]` 这种链式索引继续生成多级 GEP
- 数组初始化逻辑改成按元素类型递归处理，不再写死成单层 `i32`

## 关键文件改动

### IR 基础设施

- `src/ir/types.rs`
  - 新增 `Dtype::F32`
  - 函数返回类型白名单扩展到 `void` / `i32` / `f32`

- `src/ir/value.rs`
  - 新增 `FloatConst`
  - `Operand` 支持浮点常量

- `src/ir/stmt.rs`
  - 新增 `FBiOp`、`FCmp`、`SIToFP`、`FPToSI`
  - 增加对应的 `Display` 和 operand 追踪

- `src/ir/function.rs`
  - 新增 `emit_fbiop`、`emit_fcmp`、`emit_sitofp`、`emit_fptosi`
  - 记录当前函数返回类型，供 `return` 处理使用

### AST 到 IR 的映射

- `src/ir/gen/conversions.rs`
  - `f32` 映射为 `Dtype::F32`
  - 嵌套数组类型递归映射为嵌套 `Dtype::Array`

### 类型推断

- `src/ir/gen/type_infer.rs`
  - 浮点字面量类型推断为 `F32`
  - `as` 表达式根据目标类型返回结果类型
  - 混合算术时，若任一侧为 `F32`，结果类型为 `F32`
  - `i32` 与 `f32` 在赋值/返回场景下视为可转换类型

### 函数体 IR 生成

- `src/ir/gen/function_gen.rs`
  - 支持 `FloatNum`
  - 支持 `as` 生成显式转换
  - 支持浮点函数调用返回值
  - 支持浮点运算与浮点比较
  - 支持 `f32` 赋值、定义、返回值的隐式强转
  - 数组初始化与数组访问改成按元素类型递归处理

## 目前状态

已完成：

- 浮点类型 `f32`
- 类型转换 `as`
- 多维数组的 IR 生成主体

仍需注意：

- AArch64 后端对新增浮点 IR 的完整 lowering 仍然需要继续补齐
- 如果后续测试跑到最终可执行阶段，后端相关分支仍可能需要继续修

## 回归检查建议

建议按下面顺序检查：

```bash
cargo test --features float,ast-only float_basic -- --exact
cargo test --features float,ast-only float_cast -- --exact
cargo test --features float,ast-only float_func -- --exact
cargo test --features multi-dim-array,ast-only array_2d_basic -- --exact
```

如果要继续验证完整后端，再补：

```bash
cargo test --features float float_func
cargo test --features multi-dim-array array_3d
```
