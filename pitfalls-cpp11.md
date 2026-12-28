# GESP C++ 1–8 级 6 大高频丢分代码陷阱与 C++11 自检清单

> 📘 **配套在线评测工具**：本文所有示例代码均可在 **[信奥舱（oicang.com）](https://oicang.com/)** 的浏览器端 C++11（`-std=c++11 -O2`）在线 OJ 环境中直接编译、测样例与自动判题。返回 [速查手册首页](./) ｜ 查看 [134 套历年真题总目录](https://oicang.com/gesp)。

每次 CCF-GESP C++ 等级认证与 CSP-J/S 考完，很多同学最痛心的不是题目完全不会，而是**考场上样例一遍过，出分后编程题却只有 20 分甚至 0 分**。以下 6 个高频陷阱覆盖了 80% 以上的非算法性丢分。

---

## 陷阱一：中间计算溢出 `int`（只改了答案变量，没改乘法表达式）

- **高频重灾区**：[GESP 二级](https://oicang.com/gesp/L2) ～ [GESP 八级](https://oicang.com/gesp/L8)、[CSP-J](https://oicang.com/gesp/CSP-J) T1/T2

```cpp
// ❌ 错误写法：a * b 先按 32 位 int 计算，溢出截断后才赋值给 long long
int a = 100000, b = 100000;
long long area = a * b;

// ✅ 正确写法：使用 1LL 提前提升表达式类型
long long area_ok = 1LL * a * b;
```

## 陷阱二：使用变长数组（VLA）在标准 C++11 下编译报错或栈溢出

- **高频重灾区**：[GESP 一级](https://oicang.com/gesp/L1) ～ [GESP 四级](https://oicang.com/gesp/L4)

变长数组 `int a[n + 5];` 属于非标准扩展，严格 `-std=c++11 -Werror=vla` 会直接 CE，且大数组放在栈上容易 RE：

```cpp
// ✅ 标准 C++11 写法一：全局静态常量数组
const int MAXN = 100005;
int a[MAXN];

// ✅ 标准 C++11 写法二：std::vector 动态容器（默认 0 初始化）
vector<int> vec(n + 1, 0);
```

## 陷阱三：浮点数直接用 `==` / `<` 比较大小

- **高频重灾区**：[GESP 一级](https://oicang.com/gesp/L1) ～ [GESP 三级](https://oicang.com/gesp/L3) 行程、折扣、几何题

```cpp
const double EPS = 1e-9;
if (fabs(t1 - t2) < EPS) {
    cout << "tie\n";
} else if (t1 < t2) {
    cout << "first\n";
} else {
    cout << "second\n";
}
cout << fixed << setprecision(2) << t1 << "\n";
```

## 陷阱四：`cin >> n` 后紧跟 `getline(cin, s)` 读到空串

`cin >> n` 会把行尾换行符 `\n`（或 `\r\n`）留在缓冲区中，需先清理空白再读整行：

```cpp
int n;
cin >> n;
string dummy;
getline(cin, dummy); // 或使用 cin >> ws;
for (int i = 0; i < n; ++i) {
    string line;
    getline(cin, line);
    if (!line.empty() && line.back() == '\r') line.pop_back();
}
```

## 陷阱五：`lower_bound` 返回 `end()` 未判越界直接解引用

- **高频重灾区**：[GESP 五级](https://oicang.com/gesp/L5) ～ [GESP 八级](https://oicang.com/gesp/L8)、[CSP-S](https://oicang.com/gesp/CSP-S)

```cpp
auto it = lower_bound(v.begin(), v.end(), x);
if (it != v.end()) {
    cout << *it << "\n";
} else {
    cout << -1 << "\n";
}
```

## 陷阱六：多组测试数据（`while (T--)`）漏清状态或全量 `memset` 超时

```cpp
// ✅ 按当前组实际规模 n 精确清空，复杂度 O(n)
for (int i = 1; i <= n; ++i) {
    adj[i].clear();
    vis[i] = false;
}
```

---

## 交卷前 2 分钟自检清单

| 检查项 | 自检标准 |
| :--- | :--- |
| **1. 编译标准** | 开启 `-std=c++11 -O2 -Wall -Wextra`，无未初始化变量与非 `void` 漏 `return` 警告 |
| **2. 极端边界** | `n = 1`、全 `0`、全负数、最大值 `1e9` 是否越界、除零或溢出 `int` |
| **3. 时间与空间** | 最深层循环总次数 ≤ `1e7 ~ 1e8`，大数组均放全局或 `vector` |
| **4. 输入输出** | `n >= 1e5` 加 `ios::sync_with_stdio(false); cin.tie(nullptr);` 且不混用 `scanf`/`printf` |
| **5. 浮点与换行** | 保留小数用 `fixed << setprecision(k)`；`getline` 前清残留换行并剥离行尾 `\r` |

---

继续阅读：[GESP C++ 1–4 级核心考点速查与考前 7 天冲刺清单](./gesp-l1-l4-cheatsheet.html) ｜ 前往 **[信奥舱在线模拟考场](https://oicang.com/)** 限时实战。
