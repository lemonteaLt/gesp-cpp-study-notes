# GESP C++ 1–8 级 & CSP-J/S 备考速查手册（含 C++11 代码模板）

一份面向中小学生、家长与指导老师的 **CCF-GESP C++ 编程能力等级认证（1–8 级）与 CSP-J/S 信息学奥赛** 开源学习索引，整理了各级别核心考点、考场高频避坑指南、常用 C++11 代码模板以及历年真题在线练习入口。

> 📘 **在线模拟与评测工具**：文中涉及的 142 套历年真题在线计时模拟考试、逐题解析与 C++11 在线 OJ 编程评测均可在 **[信奥舱（oicang.com）](https://oicang.com/)** 浏览器直接打开使用，无需本地安装配置编译器。

---

## 目录

- [一、GESP C++ 1–8 级 & CSP-J/S 核心考点与真题目录](#一gesp-c-18-级--csp-js-核心考点与真题目录)
- [二、考场常用 C++11 模板速查](#二考场常用-c11-模板速查)
- [三、新手高频丢分避坑清单](#三新手高频丢分避坑清单)
- [四、免费公开原创考纲与真题题解](#四免费公开原创考纲与真题题解)
- [五、版权说明](#五版权说明)

---

## 一、GESP C++ 1–8 级 & CSP-J/S 核心考点与真题目录

| 级别 | 核心考点概览 | 真题套数 | 在线模考与解析入口 |
|---|---|---:|---|
| **GESP C++ 一级** | 计算机基础、变量与数据类型、顺序/分支/循环结构、基础输入输出与简单模拟 | 15 套 | [一级真题题库](https://oicang.com/gesp/L1) |
| **GESP C++ 二级** | 嵌套循环、ASCII 编码、常用数学函数、数据范围与基础枚举模拟 | 15 套 | [二级真题题库](https://oicang.com/gesp/L2) |
| **GESP C++ 三级** | 一维数组、字符串处理、进制转换、位运算、枚举模拟与基础算法 | 14 套 | [三级真题题库](https://oicang.com/gesp/L3) |
| **GESP C++ 四级** | 函数与结构体、指针基础、二维数组、递推与排序算法、文件操作 | 13 套 | [四级真题题库](https://oicang.com/gesp/L4) |
| **GESP C++ 五级** | 初等数论（质数筛/GCD）、高精度运算、链表、二分查找、贪心与分治递归 | 13 套 | [五级真题题库](https://oicang.com/gesp/L5) |
| **GESP C++ 六级** | 树与二叉树遍历、哈夫曼编码、格雷码、DFS/BFS 搜索、基础 DP 与面向对象 | 13 套 | [六级真题题库](https://oicang.com/gesp/L6) |
| **GESP C++ 七级** | 复杂动态规划（背包/区间 DP）、图论基础与遍历、哈希表、常用数学函数 | 12 套 | [七级真题题库](https://oicang.com/gesp/L7) |
| **GESP C++ 八级** | 排列组合与计数原理、最短路、最小生成树、拓扑排序、倍增/LCA 综合 | 12 套 | [八级真题题库](https://oicang.com/gesp/L8) |
| **CSP-J 入门级** | 初赛选择/阅读/完善程序 + 复赛四道编程题与考场策略 | 16 套 | [CSP-J 真题题库](https://oicang.com/gesp/CSP-J) |
| **CSP-S 提高级** | 提高级初赛与复赛历年真题、高阶算法专题与在线 OJ 评测 | 11 套 | [CSP-S 真题题库](https://oicang.com/gesp/CSP-S) |

> 查看全部 **142 套**真题索引：[信奥舱真题总目录](https://oicang.com/gesp)

---

## 二、考场常用 C++11 模板速查

### 1. 基础输入输出与小数精度控制（L1–L2）

```cpp
#include <iostream>
#include <iomanip>
#include <cmath>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    double a, b;
    cin >> a >> b;

    // 浮点数判相等：避免直接使用 ==
    if (fabs(a - b) < 1e-9) {
        cout << "equal\n";
    }
    // 固定保留两位小数（必须同时使用 fixed）
    cout << fixed << setprecision(2) << a << "\n";
    return 0;
}
```

### 2. 最大公约数与最小公倍数（L4–L5）

```cpp
long long gcd_ll(long long a, long long b) {
    while (b != 0) {
        long long t = a % b;
        a = b;
        b = t;
    }
    return a;
}

long long lcm_ll(long long a, long long b) {
    return a / gcd_ll(a, b) * b; // 先除后乘，防止溢出
}
```

### 3. 埃氏筛求素数（L5）

```cpp
#include <vector>
using namespace std;

vector<bool> sieve(int n) {
    vector<bool> is_prime(n + 1, true);
    if (n >= 0) is_prime[0] = false;
    if (n >= 1) is_prime[1] = false;
    for (int i = 2; 1LL * i * i <= n; ++i) {
        if (is_prime[i]) {
            for (long long j = 1LL * i * i; j <= n; j += i) {
                is_prime[j] = false;
            }
        }
    }
    return is_prime;
}
```

### 4. 二分查找标准写法（L5–L6）

```cpp
// 在升序数组 a[0..n-1] 中查找第一个 >= target 的下标
int lower_bound_idx(const vector<int>& a, int target) {
    int l = 0, r = (int)a.size();
    while (l < r) {
        int mid = l + (r - l) / 2;
        if (a[mid] >= target) r = mid;
        else l = mid + 1;
    }
    return l;
}
```

---

## 三、新手高频丢分避坑清单

1. **整数溢出**：答案超过 `2.1 × 10⁹` 时必须用 `long long`；像 `2⁶⁴ - 1` 这种边界要使用 `unsigned long long`。
2. **整数除法截断**：`7 / 2` 的结果是 `3` 而非 `3.5`，需要浮点结果请写 `7.0 / 2`。
3. **`setprecision(2)` 漏写 `fixed`**：只写 `setprecision(2)` 表示“保留 2 位有效数字”，不是“小数点后 2 位”。
4. **浮点数直接用 `==` 比较**：建议统一使用 `fabs(a - b) < 1e-9`。
5. **条件判断误写赋值**：`if (a = 5)` 永远为真，判等务必写 `==`。
6. **避免使用 VLA（变长数组）**：`int a[n];` 在严格 C++11 标准下会编译报错，建议改用 `vector<int> a(n);` 或开足够大的静态数组。

---

## 四、免费公开原创考纲与真题题解

- **考纲与专题总览**
  - [GESP 1–8 级原创考纲目录](https://oicang.com/offline/syllabus/index.html)
  - [CCF-GESP C++11 新考纲标准与考场规范详解](https://oicang.com/offline/syllabus/gesp-cpp11-new-syllabus.html)
  - [57 篇原创算法专题目录](https://oicang.com/offline/topics/index.html)
  - [NOI Linux 2.0 考场环境上手与终端编译调试指南](https://oicang.com/offline/csp-exam/exam-01-noi-linux.html)
- **精选真题原创题解（2026-09 场次）**
  - GESP 1级：《新龟兔赛跑》— [阅读题解](https://oicang.com/offline/solutions-original/orig-2026-09-prog-1.html) ｜ 《棋盘上的奖赏》— [阅读题解](https://oicang.com/offline/solutions-original/orig-2026-09-prog-2.html)
  - GESP 2级：《直角三角形》— [阅读题解](https://oicang.com/offline/solutions-original/orig-L2-2026-09-prog-1.html)
  - GESP 3级：《公共二进制位》— [阅读题解](https://oicang.com/offline/solutions-original/orig-L3-2026-09-prog-1.html)
  - GESP 4级：《新汉诺塔》— [阅读题解](https://oicang.com/offline/solutions-original/orig-L4-2026-09-prog-1.html)
  - GESP 5级：《哥德巴赫猜想》— [阅读题解](https://oicang.com/offline/solutions-original/orig-L5-2026-09-prog-1.html)
  - GESP 6级：《数组划分》— [阅读题解](https://oicang.com/offline/solutions-original/orig-L6-2026-09-prog-1.html)
  - GESP 7级：《必经之路》— [阅读题解](https://oicang.com/offline/solutions-original/orig-L7-2026-09-prog-1.html)
  - GESP 8级：《生成树计数》— [阅读题解](https://oicang.com/offline/solutions-original/orig-L8-2026-09-prog-1.html)
  - CSP-S 2021 T1：《廊桥分配》— [阅读题解](https://oicang.com/offline/csp-s/csps-2021-t1-airport.html)

---

## 五、更多专题速查页面（GitHub Pages 在线直读）

- 🔥 **[2026年12月 GESP C++ 1–8 级编程真题考点全盘点（16道大题拆解与在线模考直达）](./gesp-2026-12-review.html)**
- [GESP C++ 1–8 级 6 大高频丢分代码陷阱与 C++11 自检清单](./pitfalls-cpp11.html)
- [GESP C++ 1–4 级核心考点速查与考前 7 天冲刺清单](./gesp-l1-l4-cheatsheet.html)

---

## 六、版权说明

- 官方真题、竞赛大纲与题目原始版权归 **中国计算机学会（CCF）** 所有，本仓库不包含任何官方原始 PDF 文件。
- 本仓库中的学习路线整理、C++11 代码模板与避坑清单遵循 **MIT License** 开源，欢迎 Star、Fork 或提交 PR 补充更多常用算法模板。
- 在线模考平台与更多版权说明见：[信奥舱（oicang.com）版权声明](https://oicang.com/notices.html)
