# Some knowledge points on JavaScript

## JavaScript 是一门解释型编程语言

- 解释型编程语言：边编译边执行
- 编译型编程语言：先编译成机器码，再执行

### JavaScript 由谁来解释

- 浏览器嵌入了 V8 引擎
- V8 引擎将 JavaScript 代码编译成机器码，再执行

### 解释后谁来执行？

- CPU 来执行，最后在 浏览器内 渲染至页面

## JavaScript Engines

- Google V8 Engine (Focus) - Written in C++
- Apple JavaScript Core
- Mozilla Rhino + SpiderMonkey

### JavaScript V8 Engine

### V8 Engine Workflow: From Code to "010101"

The V8 engine (used in Chrome and Node.js) compiles JavaScript directly to machine code using a **Just-In-Time (JIT)** compilation strategy.

#### 1. The V8 Workflow Chart

```mermaid
flowchart TD
    A[JS Source Code] -->|Parser| B(AST - Abstract Syntax Tree)
    B -->|Ignition Interpreter| C[Bytecode]
    C -->|Run & Collect Feedback| D{Is Code 'Hot'?}
    
    D -- No --> C
    D -- Yes, run often --> E[TurboFan Optimization Compiler]
    
    E -->|Generate| F[Optimized Machine Code 010101]
    F --> G{Assumption Valid?}
    
    G -- Yes --> H[Execute High Speed]
    G -- No --> I[Deoptimization]
    I -->|Revert to| C
```

#### 2. Detailed Process

1.  **Parsing (Source → AST)**
    *   **Lexical Analysis**: Breaks code into "tokens" (e.g., `var`, `a`, `=`, `1`).
    *   **Syntax Analysis**: Arranges tokens into a tree structure called an **AST (Abstract Syntax Tree)**.

2.  **Ignition (AST → Bytecode)**
    *   The **Ignition** interpreter converts AST into **Bytecode**.
    *   Bytecode is a compact abstraction that is faster to start up than generating full machine code immediately.

3.  **Feedback Collection**
    *   As Ignition runs the bytecode, it gathers **Type Feedback** (e.g., "This function is always called with integers").

4.  **TurboFan (Bytecode → Machine Code)**
    *   If a function is "Hot" (run frequently), **TurboFan** compiles it into highly optimized **Machine Code** (010101) based on the feedback.

5.  **Deoptimization**
    *   If the assumptions (e.g., "always integers") fail (e.g., a string is passed), V8 **Deoptimizes** (bails out) back to Bytecode execution.

#### V8 工作机制 解释

1. 开始执行 `JavaScript` 代码
2. V8 解析源代码并将其转化为抽象语法树 (`AST`)
3. 基于该 AST，`Ignition` 解释器可以开始做它的事情，并产出字节码
4. 同时开始运行代码并收集类型反馈
5. 引擎可以检测到某些行为是否经常发生，以及使用的数据类型，为了使它运行得更快，字节码可以和反馈数据一起被发送到优化编译器。优化编译器在此基础上做出某些假设，然后产生高度优化的机器代码【内联缓存技术 (inline caching)】
6. 如果在某些时候，其中一个假设被证明是不正确的，优化编译器就会取消优化，并回到解释器


#### What does JavaScript compiler do?

```mermaid
flowchart LR
    Start(Code) --> A
    A[Lexer<br>词法分析] -->|tokens| B[Parser<br>语法分析]
    B -->|ast| C[SemanticAnalysis<br>语义分析]
    C -->|analyzedAst| D[CodeGeneration<br>代码生成]
    D --> End(New Code)
```

#### AST Example: `let word = "hi"`

When you write `let word = "hi"`, the V8 Parser converts it into an **Abstract Syntax Tree (AST)** structure like this:

```json
{
  "type": "Program",
  "start": 0,
  "end": 15,
  "body": [
    {
      "type": "VariableDeclaration",
      "start": 0,
      "end": 15,
      "declarations": [
        {
          "type": "VariableDeclarator",
          "start": 4,
          "end": 15,
          "id": {
            "type": "Identifier",
            "start": 4,
            "end": 8,
            "name": "word"
          },
          "init": {
            "type": "Literal",
            "start": 11,
            "end": 15,
            "value": "hi",
            "raw": "\"hi\""
          }
        }
      ],
      "kind": "let"
    }
  ],
  "sourceType": "module"
}
```
