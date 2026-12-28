# GESP C++ 1–4 级核心考点速查与考前 7 天冲刺清单

> 📘 **在线计时模考入口**：本文对应 **[信奥舱（oicang.com）](https://oicang.com/)** 收录的 GESP C++ 1–4 级历年真题库，支持浏览器端在线计时模考、自动判分、逐题解析与错题本复盘。返回 [速查手册首页](./) ｜ 查看 [134 套真题总目录](https://oicang.com/gesp)。

---

## 一、1–4 级核心考点与在线真题入口对照

| 级别 | 核心必考知识点 | 典型失分点 | 历年真题入口 |
| :--- | :--- | :--- | :--- |
| **GESP C++ 一级** | 计算机基础与 IDE、变量/常量/标识符规则、算术与逻辑运算符优先级、`cin`/`cout`/`printf`/`scanf`、分支 `if`/`switch`、循环 `for`/`while` | 整数整除截断、浮点保留小数、循环边界差 1、`=` 与 `==` 混写 | [GESP 一级历年真题（15套）](https://oicang.com/gesp/L1) |
| **GESP C++ 二级** | 存储体系（RAM/ROM/Cache）与网络基础、流程图、ASCII 编码、类型转换、多层嵌套循环、数学函数 `cmath`、一维数组基础模拟 | 字符 `'0'`/`'A'` ASCII 偏移、`double` 直接判等、嵌套循环超时 | [GESP 二级历年真题（15套）](https://oicang.com/gesp/L2) |
| **GESP C++ 三级** | 二/八/十/十六进制互转、原码/反码/补码、位运算（`&` `|` `^` `~` `<<` `>>`）、一维数组与字符串综合、枚举与模拟 | 负数补码与右移、运算符优先级（`==` 高于 `&`）、`cin` 后 `getline` 吞回车 | [GESP 三级历年真题（14套）](https://oicang.com/gesp/L3) |
| **GESP C++ 四级** | 函数值传递/引用传递、指针与结构体、二维数组、冒泡/选择/插入排序及稳定性、递推、简单时间复杂度与异常处理 | 排序越界与稳定性判断、结构体排序 `cmp` 严格弱序、局部大数组爆栈 | [GESP 四级历年真题（13套）](https://oicang.com/gesp/L4) |

> 进阶级别入口：[GESP 五级](https://oicang.com/gesp/L5) ｜ [六级](https://oicang.com/gesp/L6) ｜ [七级](https://oicang.com/gesp/L7) ｜ [八级](https://oicang.com/gesp/L8) ｜ [CSP-J 入门级](https://oicang.com/gesp/CSP-J) ｜ [CSP-S 提高级](https://oicang.com/gesp/CSP-S)

---

## 二、考前 7 天高效冲刺安排

- **第 1–2 天（摸底与补漏）**：选近 2 场真题按正式考试时长在线计时模拟，把错题分类归入「概念盲区 / 审题粗心 / 代码边界」。
- **第 3–4 天（专项强化）**：集中重做错题本里的客观题，并对前两道编程题分别手写 3 组极端边界测试数据（最小值、最大值、平局/全零）。
- **第 5–6 天（近 1 年真题全真模考）**：严格按 `-std=c++11 -O2` 规范限时完卷，重点训练 **选择题 25 分钟 + 判断题 10 分钟 + 两道编程题 85 分钟** 的考场时间分配。
- **第 7 天（轻装复盘）**：只看考纲速查与 [C++11 6 大高频丢分代码陷阱](./pitfalls-cpp11.html)，不再刷陌生难题，保持手感与心态平稳。

---

## 三、常用代码骨架（1–4 级万能起手模板）

```cpp
#include <algorithm>
#include <cmath>
#include <iomanip>
#include <iostream>
#include <string>
#include <vector>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    // 在此处编写解题逻辑

    return 0;
}
```

更多原创考纲精讲与真题解析见 **[信奥舱（oicang.com）](https://oicang.com/)** 与 [GESP 1–8 级原创考纲目录](https://oicang.com/offline/syllabus/index.html)。
