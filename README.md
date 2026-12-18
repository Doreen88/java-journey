<p align="center">
  <img src="assets/banner.svg" width="100%" alt="java-journey — Java 基础学习笔记与代码练习 · Notes & practice on my Java journey" />
</p>

## 简介 · About

<table>
<tr>
<td width="50%" valign="top">

**中文**

`java-journey` 是我学 Java 的学习日志：每学一个知识点，就写一段能跑起来的代码，再记一句自己的理解。

代码按知识点分包放在 `src/com/idheima/` 下，从变量、运算符、分支、循环、方法一路写到数组，共 **7 个包、28 个可运行的示例**。不追求写得漂亮，只追求「自己真的懂了」。

</td>
<td width="50%" valign="top">

**English**

`java-journey` is my learning log for Java: for every topic I cover, I write a small program that actually runs and keep a note in my own words.

Code is grouped by topic under `src/com/idheima/` — variables, operators, conditionals, loops, methods and arrays — **7 packages, 28 runnable examples** in total. The goal isn't pretty code; it's making sure I truly understand it.

</td>
</tr>
</table>

<p align="center">
  <img src="assets/divider.svg" width="100%" alt="" />
</p>

## 学习地图 · Learning Map

| 包 · Package | 主题 · Topic | 示例 · Examples | 数量 |
| :--- | :--- | :--- | :---: |
| [`literalandvariable`](src/com/idheima/literalandvariable) | 字面量、变量、数据类型与类型转换 | `LiteralDemo1` · `VariableDemo1–8` | 9 |
| [`operator`](src/com/idheima/operator) | 算术、赋值、关系与逻辑运算符 | `OperatorDemo2–4` | 3 |
| [`ifdemo`](src/com/idheima/ifdemo) | `if` / `else if` / 嵌套判断 | `ifdemo1–4` | 4 |
| [`switchdemo`](src/com/idheima/switchdemo) | `switch`、case 穿透、`yield` 表达式 | `switchdemo1–2` | 2 |
| [`controlloop`](src/com/idheima/controlloop) | `while` / `for` 循环与跳转 | `Test1–3` | 3 |
| [`method`](src/com/idheima/method) | 方法的定义与调用 | `MethodDemo1` | 1 |
| [`array`](src/com/idheima/array) | 数组、遍历、去重与随机数练习 | `ArrayDemo1–6` | 6 |

<p align="center">
  <img src="assets/divider.svg" width="100%" alt="" />
</p>

## 代码片段 · Snippet

从 [`ArrayDemo4.java`](src/com/idheima/array/ArrayDemo4.java) 里摘一段：生成 10 个 **不重复** 的随机数，遇到重复就 `i--` 重新抽。

```java
int[] arr = new int[10];
Random r = new Random();
for (int i = 0; i < 10; i++) {
    int num = r.nextInt(101);
    boolean flag = false;
    for (int j = 0; j < i; j++) {
        if (arr[j] == num) flag = true;
    }
    if (!flag) arr[i] = num;
    else {
        i--;
        continue;
    }
}
```

另一个很喜欢的小练习是 [`controlloop/Test1.java`](src/com/idheima/controlloop/Test1.java) 的猜数字：猜了 3 次会提示数字范围，第 10 次直接公布答案。

## 学习进度 · Progress

| 阶段 | 内容 | 状态 |
| :---: | :--- | :---: |
| 01 | 字面量、变量与运算符 | ✅ 已整理 |
| 02 | 分支：`if` / `switch` | ✅ 已整理 |
| 03 | 循环与方法 | ✅ 已整理 |
| 04 | 数组基础 | ✅ 已整理 |
| 05 | 面向对象：类与对象 | ⏳ 接下来 |
| 06 | 集合与常用 API | ⏳ 计划中 |

<p align="center">
  <img src="assets/divider.svg" width="100%" alt="" />
</p>

## 目录结构 · Structure

```text
java-journey/
├── src/com/idheima/
│   ├── literalandvariable/   # 字面量与变量
│   ├── operator/             # 运算符
│   ├── ifdemo/               # 分支判断
│   ├── switchdemo/           # switch 与 case 穿透
│   ├── controlloop/          # 循环控制
│   ├── method/               # 方法
│   └── array/                # 数组
└── basic-code.iml            # IntelliJ IDEA 模块文件
```

## 如何运行 · How to Run

- **环境**：JDK 25（`.idea/misc.xml` 中的 `languageLevel="JDK_25"`）。示例使用了简化的 `static void main()` 写法，JDK 25 可以直接运行；如果你用的是更低版本，把 `main` 补成 `public static void main(String[] args)` 即可。
- **在 IDEA 里**：克隆仓库后用 IntelliJ IDEA 打开 `java-journey` 目录，直接运行任意 `*Demo*.java` 或 `Test*.java`。
- **在命令行**：

```bash
git clone https://github.com/Doreen88/java-journey.git
cd java-journey
javac -d out src/com/idheima/array/ArrayDemo4.java
java -cp out com.idheima.array.ArrayDemo4
```

> 部分示例（如 `switchdemo1`、`Test1`、`ArrayDemo4`）使用 `Scanner` 读取控制台输入，按提示输入即可。

## 写在最后 · A Note

> 慢慢来，比较快。每一个能跑起来的 Demo，都是一次小小的确认。

<p align="center">
  <img src="assets/divider.svg" width="100%" alt="" />
</p>

<p align="center"><sub><a href="https://github.com/Doreen88">Doreen88</a> · Repo Series 01 / 04 · <a href="https://doreen88.github.io/Doreen88/">交互版主页 Interactive Profile</a></sub></p>
