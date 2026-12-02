来自 idelz@qq.com
![[图片.png|192]]

# 基础算法
## 快读
```cpp
ios::sync_with_stdio(false);
cin.tie(nullptr);
```
## 叉积
```cpp
cross(ux, uy, vx, vy)
u × v > 0，则从u逆时针旋转到v的角度小于180
u × v < 0，则从u顺时针旋转到v的角度小于180
u × v==0，则从u顺时针旋转到v的角度小于180
```
## 二分函数
| 函数                  | 返回值                 | 升序下（降序加greater）                                   |
| ------------------- | ------------------- | ------------------------------------------------- |
| **`binary_search`** | **`bool`**          | 只问 **“在不在”**（是否存在）。                               |
| **`lower_bound`**   | **迭代器**             | 找 **第一个 `>=` 目标** 的位置（下界）。                        |
| **`upper_bound`**   | **迭代器**             | 找 **第一个 `>` 目标** 的位置（上界）。                         |
| **`equal_range`**   | **`pair<迭代器,迭代器>`** | 同时返回 `lower_bound` 和 `upper_bound`，即 **等于目标的区间**。 |
## 离散化
![[2.png]]
## 排序

 ```cpp
//快速排序
 void quicksort(vector<ll>& a, ll l, ll r) {
    if (l >= r) return;
    ll i = l - 1, j = r + 1,x = a[(l + r) / 2];
    while (true) {
        do { i++; } while (a[i] < x);
        do { j--; } while (a[j] > x);
        if (i >= j) break;
        swap(a[i], a[j]);
    }
    quicksort(a, l, j);
    quicksort(a, j + 1, r);
}
//归并排序
void merge_sort(int l, int r) {
    if (l >= r) return;
    
    int mid = (l + r) >> 1;
    merge_sort(l, mid);
    merge_sort(mid + 1, r);
    
    int i = l, j = mid + 1, k = 0;
    while (i <= mid && j <= r) {
        if (a[i] <= a[j]) tmp[k++] = a[i++];
        else tmp[k++] = a[j++];
    }
    while (i <= mid) tmp[k++] = a[i++];
    while (j <= r) tmp[k++] = a[j++];
    
    for (i = l, j = 0; i <= r; i++, j++) {
        a[i] = tmp[j];
    }
}
 ```


# 数学
## 模运算法则
- 加法法则：$(a + b) \% p = (a \% p + b \% p) \% p$
- 减法法则：$(a - b) \% p = (a \% p - b \% p) \% p$
- 乘法法则：$(a * b) \% p = (a \% p * b \% p) \% p$
- 幂运算法则：$a^b \% p = ((a \% p)^b) \% p$
- $a \% b=a−⌊a/b⌋⋅b$

## 位运算法则
```
a | b = (a ^ b) + (a & b)
a + b = (a ^ b) + 2*(a & b)
a + b = (a | b) + (a & b)
```

## Raney引理
若整数序列每一项不超过 1 ，总和为正整数 n ，则它的 m 个循环移位中恰有 n 个移位的 所有非空前缀和为正。
```cpp
#include <iostream>
#include <vector>
using namespace std;
using ll = long long;

const ll MOD = 998244353;
const int MAXN = 2e6;

vector<ll> fac(MAXN + 1), invfac(MAXN + 1);
//注意：本代码是idealize在补题https://ac.nowcoder.com/acm/contest/133878/B之后将自己的代码丢给DeepSeek V4重新格式化语义化后的结果，仅供板子使用

// 快速幂
ll qpow(ll a, ll b) {
    ll res = 1;
    a %= MOD;
    while (b) {
        if (b & 1) res = res * a % MOD;
        a = a * a % MOD;
        b >>= 1;
    }
    return res;
}

// 预处理阶乘与阶乘逆元
void preprocess() {
    fac[0] = 1;
    for (int i = 1; i <= MAXN; ++i)
        fac[i] = fac[i - 1] * i % MOD;

    invfac[MAXN] = qpow(fac[MAXN], MOD - 2);          // 费马小定理求逆元
    for (int i = MAXN - 1; i >= 0; --i)
        invfac[i] = invfac[i + 1] * (i + 1) % MOD;
}

// 组合数 C(n,k) = n! / (k! (n-k)!)
ll C(int n, int k) {
    if (k < 0 || k > n) return 0;
    return fac[n] * invfac[k] % MOD * invfac[n - k] % MOD;   // 边乘边取模，防止溢出
}

int main() {
    preprocess();
    int T;
    scanf("%d", &T);
    while (T--) {
        int n, m, c, a, b;
        scanf("%d %d %d %d %d", &n, &m, &c, &a, &b);

        // 无解情况：钱不够买 m 瓶，或获奖次数不是整数
        if (m < n || (m - n) % c != 0) {
            printf("0\n");
            continue;
        }

        int k = (m - n) / c;                     // 必须获奖的次数
        ll inv_b = qpow(b, MOD - 2);             // b 的逆元
        ll p = a * inv_b % MOD;                  // 获奖概率 = a/b
        ll q = (b - a) * inv_b % MOD;            // 未获奖概率 = (b-a)/b
        ll inv_m = qpow(m, MOD - 2);             // m 的逆元

        // 答案 = (n/m) * C(m, k) * p^k * q^{m-k}
        ll base = n * inv_m % MOD * C(m, k) % MOD;
        ll ans = base * qpow(p, k) % MOD * qpow(q, m - k) % MOD;
        printf("%lld\n", ans);
    }
    return 0;
}
```

## 分解质因数
$𝑂(\sqrt 𝑁)$![](data:image/gif;base64,R0lGODlhAQABAIAAAAAAAP///yH5BAEAAAAALAAAAAABAAEAAAIBRAA7 "O(\sqrt N)")
```cpp
vector<int> breakdown(int N) {  
    vector<int> result;  
    for (int i = 2; i * i <= N; i++) {  
        if (N % i == 0) {  
            while (N % i == 0) N /= i;  
            result.push_back(i);  
        }  
    }  
    if (N != 1) result.push_back(N);  
    return result;  
}
```

## 扩展欧几里得

![[1.png]]
```cpp
ll exgcd(ll a, ll b, ll &x, ll &y) {  
    if (b == 0) {  
        x = 1;  
        y = 0;  
        return a;  
    }  
    ll sx, sy;  
    ll res = exgcd(b, a % b, sx, sy);  
    x = sy;  
    y = sx - (a / b) * sy;
    return res;  
}
```

## 快速幂
```cpp
ll ppow(ll a, ll n, ll m) {  
    ll res = 1 % m;  
    a %= m;  
    while (n) {  
        if (n & 1) {  
            res = res * a % m;  
        }  
        a = a * a % m;  
        n >>= 1;  
    }  
    return res;  
}
```

## 组合数
### 定义

对非负整数 $n,k$：

$$
\binom{n}{k}=
\begin{cases}
\dfrac{n!}{k!(n-k)!}, & 0\le k\le n,\\[4pt]
0, & k<0\ \text{或}\ k>n.
\end{cases}
$$
### 帕斯卡递推

$$
\binom{n}{k}=\binom{n-1}{k}+\binom{n-1}{k-1}.
$$

### 乘积恒等式

$$
\binom{n}{k}\binom{k}{m}=\binom{n}{m}\binom{n-m}{k-m}.
$$


### 二项式定理

$$
(x+y)^n=\sum_{k=0}^{n}\binom{n}{k}x^k y^{n-k}.
$$

令 $x=y=1$：

$$
\sum_{k=0}^{n}\binom{n}{k}=2^n.
$$

所以：

$$
\sum_{k=1}^{n}\binom{n}{k}=2^n-1.
$$

令 $x=1,\ y=-1$：

$$
\sum_{k=0}^{n}(-1)^k\binom{n}{k}=0,\qquad n\ge 1.
$$

带权求和：

$$
\sum_{k=0}^{n}k\binom{n}{k}=n2^{n-1}.
$$

$$
\sum_{k=0}^{n}k^2\binom{n}{k}=n(n+1)2^{n-2}.
$$
### 奇偶性

$$\binom{n}{k}\ \text{为奇数} \iff k\ \text{的二进制位是}\ n\ \text{的子集} \iff (k\ \&\ (n-k))=0.$$

---

### 常用技巧

1. 看到 $\sum \binom{n}{k}$，先想 $2^n$。
2. 看到 $k\binom{n}{k}$，用 $k\binom{n}{k}=n\binom{n-1}{k-1}$。
3. 看到 $\sum \binom{n}{k}^2$，用 $\binom{2n}{n}$。
4. 看到 $\sum_{i=r}^n \binom{i}{r}$，用 $\binom{n+1}{r+1}$。
5. 取模计算优先预处理阶乘逆元；$n$ 大 $p$ 小用 Lucas。
6. 判断奇偶性用二进制子集条件。
7. 二项式定理是大多数组合数求和的根源。

```cpp
const ll P = 1e9 + 7, N = 2e5;  
ll mul[N + 1], inv[N + 1];  

ll C(ll n, ll k) {  
    if (k > n) return 0;  
    return mul[n] * inv[k] % P * inv[n - k] % P;  
}

void init() {  
    mul[0] = 1, inv[0] = 1;  
    for (ll i = 1; i <= N; i++) mul[i] = mul[i - 1] * i % P;  
    inv[N] = ppow(mul[N], P - 2);  
    for (ll i = N - 1; i >= 0; i--) inv[i] = inv[i + 1] * (i + 1) % P;  
}  
```
## 模逆元

**定义**
- 在模运算中，对于整数 $a$ 和模数 $m$，若存在整数 $x$ 使得：
$$
a \times x \equiv 1 \pmod{m}
$$
则称 $x$ 是 $a$ 模 $m$ 的**逆元**，记作 $a^{-1} \bmod m$。

**定理**
- 当且仅当a与m互质时$a$ 模 $m$ 的逆元存在（由贝祖等式：存在 $x,y$ 使 $ax + my = 1$，两边模 $m$ 得 $ax \equiv 1 \pmod{m}$）
**求法**
- 扩展欧几里得
```cpp
ll mie1(ll a, ll m) {  
    ll x, y;  
    exgcd(a, m, x, y);  
    return (x % m + m) % m;  
}
```
- 费马小定理 **（若 m 是质数，且整数 a 不是 m 的倍数才能用）**
```cpp
ll mie2(ll a, ll m) {  
    return ppow(a, m - 2, m);  
}
```
 
## 同余
- **定义**
  - 若整数 $a$ 与 $b$ 满足 $m \mid (a-b)$（即 $m$ 整除 $a-b$），则称 $a$ 与 $b$ 模 $m$ 同余，记作  
$a \equiv b \pmod{m}$。

- **性质**
	- 自反性：$a \equiv a \pmod{m}$
	- 对称性：若 $a \equiv b \pmod{m}$，则 $b \equiv a \pmod{m}$
	- 传递性：若 $a \equiv b \pmod{m},\ b \equiv c \pmod{m}$，则 $a \equiv c \pmod{m}$
	
	- 线性运算（加减）：若 $a,b,c,d \in \mathbf{Z},\ m \in \mathbf{N}^*,\ a \equiv b \pmod{m},\ c \equiv d \pmod{m}$，则  
	  $a \pm c \equiv b \pm d \pmod{m}$
	- 线性运算（乘）：若 $a,b,c,d \in \mathbf{Z},\ m \in \mathbf{N}^*,\ a \equiv b \pmod{m},\ c \equiv d \pmod{m}$，则  
	  $a \times c \equiv b \times d \pmod{m}$
	- 同乘非零整数：若 $a,b \in \mathbf{Z},\ k,m \in \mathbf{N}^*,\ a \equiv b \pmod{m}$，则 $ak \equiv bk \pmod{mk}$
	- 同除（约去公因子）：若 $a,b \in \mathbf{Z},\ d,m \in \mathbf{N}^*,\ d \mid a,\ d \mid b,\ d \mid m$，且 $a \equiv b \pmod{m}$，则  
	  $\dfrac{a}{d} \equiv \dfrac{b}{d} \pmod{\dfrac{m}{d}}$
	- 模数缩小：若 $a,b \in \mathbf{Z},\ d,m \in \mathbf{N}^*,\ d \mid m$，且 $a \equiv b \pmod{m}$，则 $a \equiv b \pmod{d}$
	- 最大公约数相等：若 $a,b \in \mathbf{Z},\ m \in \mathbf{N}^*$，且 $a \equiv b \pmod{m}$，则 $(a,m) = (b,m)$。  
	  若 $d$ 能整除 $m$ 及 $a,b$ 中的一个，则 $d$ 必定能整除 $a,b$ 中的另一个。
- **消去律**
	- 若 $ac \equiv bc \pmod{m}$，则 $a \equiv b \pmod{m / \gcd(m,c)}$。
### 同余类和剩余系
- **同余类（剩余类）**  
	- 固定模数 m，把所有整数按除以 m 的余数分成 m 类，每一类叫一个同余类（剩余类）
	  例：模 3 有 3 个同余类：{...,0,3,6,...},{...,1,4,7,...},{...,2,5,8,...}
- **完全剩余系**  
- 从每个同余类里各取一个代表，得到 m 个数，叫模 m 的完全剩余系
  常见取法：{0,1,2,...,m−1}。
- **简化剩余系（既约剩余系）**  
	- 只取那些与 m 互质的同余类（共 φ(m) 个），每类取一个代表，组成简化剩余系。  
	  例：模 8 的简化剩余系可以是 {1,3,5,7}
### 线性同余方程
$$ax = b(\bmod m)$$
1. 计算 $d = \gcd(a, m)$。
2. 若 $d \nmid b$，无解，否则解的数量为$d$。
3. 令 $a' = a/d,\ b' = b/d,\ m' = m/d$。
4. 用扩展欧几里得求 $a'$ 模 $m'$ 的逆元 $inv$。
5. 计算 $x_0 = (inv \cdot b') \bmod m'$。
6. 全部解为 $x = x_0 + k \cdot m' \pmod{m},\ k = 0,1,\dots,d-1$。
## 数论函数
积性函数：$φ(ab)=φ(a)φ(b)$
加性函数：$φ(ab)=φ(a)+(b)$
## 欧拉函数
- 定义
	- 小于等于 $n$ 和 $n$ 互质的数的个数
- 性质
	- 欧拉函数是**积性函数**
	- $n = \sum_{d|n} \varphi(d)$ （莫比乌斯反演）
	- 由唯一分解定理，设 $n = \prod_{i=1}^s p_i^{k_i}$，其中 $p_i$ 是质数，有 $$\varphi(n) = n \times \prod_{i=1}^s \frac{p_i-1}{p_i}$$同时满足“不被 p1整除、不被 p2整除……”的比例就是所有比例的乘积；
	- 若 $n = p^k$，其中 $p$ 是质数，那么 $\varphi(n) = p^k - p^{k-1}$
- 
	- 
- 欧拉定理
	$若gcd(a,m)=1，则 a^{φ(m)}≡1(\bmod m)$
## 筛法
### **埃氏筛**
复杂度$𝑂(𝑛log⁡log⁡𝑛)$
```cpp
vector<int> prime;
bool is_prime[N];

void Eratosthenes(int n) {
    is_prime[0] = is_prime[1] = false;
    for (int i = 2; i <= n; ++i) is_prime[i] = true;
    for (int i = 2; i * i <= n; ++i) {
        if (is_prime[i])
            for (int j = i * i; j <= n; j += i) is_prime[j] = false;
    }
    for (int i = 2; i <= n; ++i)
        if (is_prime[i]) prime.push_back(i);
}
```
### 欧拉筛
$O(n)$
```cpp
vector<int> p;
bool notp[N];

void pre(int n) {
    for (int i = 2; i <= n; ++i) {
        if (!notp[i]) {
            p.push_back(i);
        }
        for (int pri_j: p) {
            if (i * pri_j > n) break;
            notp[i * pri_j] = true;
            if (i % pri_j == 0) break;
        }
    }
}
```
### 筛法求欧拉函数
$O(n)$
```cpp
vector<int> pri;
bool not_prime[N];
int phi[N];

void pre(int n) {
    phi[1] = 1;
    for (int i = 2; i <= n; i++) {
        if (!not_prime[i]) {
            pri.push_back(i);
            phi[i] = i - 1;
        }
        for (int pri_j: pri) {
            if (i * pri_j > n) break;
            not_prime[i * pri_j] = true;
            if (i % pri_j == 0) {
                phi[i * pri_j] = phi[i] * pri_j;
                break;
            }
            phi[i * pri_j] = phi[i] * phi[pri_j];
        }
    }
}
```
## 裴属定理
**定义**
- 设 $a,b$ 是不全为零的整数．那么，对于任意整数 $x,y$，都有 $\gcd(a,b) \mid ax+by$ 成立；而且，存在整数 $x,y$，使得 $ax+by=\gcd(a,b)$ 成立．
## 中国剩余定理
**问题形式**
求解如下同余方程组（$n$ 个方程）：
$$
\begin{cases}
x \equiv a_1 \pmod{m_1} \\
x \equiv a_2 \pmod{m_2} \\
\quad\ \ \vdots \\
x \equiv a_n \pmod{m_n}
\end{cases}
$$
要求输出最小非负解 $x$，或者判断无解。

**CRT**
  - 条件：模数 $m_1,\dots,m_k$ 两两互质  
  - 令 $M = \prod m_i$  
  - 对每个 $i$：  
    - $M_i = M / m_i$  
    - 求 $t_i \equiv M_i^{-1} \pmod{m_i}$  
  - 解：$x = \sum_{i=1}^k a_i M_i t_i \bmod M$  
```cpp
typedef long long ll;
ll exgcd(ll a, ll b, ll &x, ll &y) {
	if (!b) { x = 1; y = 0; return a; }
	ll d = exgcd(b, a % b, y, x);
	y -= a / b * x;
	return d;
}
ll crt(const vector<ll>& a, const vector<ll>& m) {
	ll M = 1, ans = 0;
	for (ll mi : m) M *= mi;
	for (size_t i = 0; i < a.size(); ++i) {
		ll Mi = M / m[i];
		ll ti, y;
		exgcd(Mi, m[i], ti, y);
		ti = (ti % m[i] + m[i]) % m[i];
		ans = (ans + (__int128)a[i] * Mi % M * ti) % M;
	}
	return (ans % M + M) % M;
}
```

**EXCRT**
若其中**模数 $m_1, m_2, \dots, m_n$ 不一定两两互质**，
![[3.png]]
```cpp
LL exgcd(LL a, LL b, LL &x, LL &y) {  
    if (b == 0) {  
        x = 1, y = 0;  
        return a;  
    }  
    LL d, x1, y1;  
    d = exgcd(b, a % b, x1, y1);  
    x = y1, y = x1 - a / b * y1;  
    return d;  
}  
  
LL EXCRT(LL m[], LL r[]) {  
    LL m1, m2, r1, r2, p, q;  
    m1 = m[1], r1 = r[1];  
    for (int i = 2; i <= n; i++) {  
        m2 = m[i], r2 = r[i];  
        LL d = exgcd(m1, m2, p, q);  
        if ((r2 - r1) % d) { return -1; }  
        p = p * (r2 - r1) / d; //特解  
        p = (p % (m2 / d) + m2 / d) % (m2 / d);  
        r1 = m1 * p + r1;  
        m1 = m1 * m2 / d;  
    }  
    return (r1 % m1 + m1) % m1;  
}
```

## 异或线性基
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;

struct LinearBasis {
    static const int MAXL = 62;        // 处理非负整数时使用 62 位（0..62），可根据需要调整
    ll base[MAXL + 1];                // 基向量：base[i] 的最高位为 i，且该列已对角化
    bool zero;                        // 标记 0 是否可由已有向量线性表示

    LinearBasis() {
        memset(base, 0, sizeof(base));
        zero = false;
    }

    // 插入一个向量 x，贪心 + 对角化
    void insert(ll x) {
        for (int i = MAXL; i >= 0; --i) {
            if (!(x >> i & 1)) continue;          // 若当前位为 0，跳过
            if (base[i]) {                        // 该位已有基向量，用其消去当前位的 1
                x ^= base[i];
            } else {
                for (int j = i - 1; j >= 0; --j)
                    if (x >> j & 1) x ^= base[j];
                for (int j = i + 1; j <= MAXL; ++j)
                    if (base[j] >> i & 1) base[j] ^= x;
                base[i] = x;
                return;
            }
        }
        // 若 x 被消为 0，说明它可由现有基线性表示
        zero = true;
    }
    ll queryMax() {
        ll res = 0;
        for (int i = MAXL; i >= 0; --i)
            if ((res ^ base[i]) > res) res ^= base[i];
        return res;
    }
    // 查询非零最小异或和
    ll queryMin() {
        if (zero) return 0;                // 若 0 可表示，最小即为 0
        for (int i = 0; i <= MAXL; ++i)
            if (base[i]) return base[i];   // 因已对角化，最低位的基就是最小非零值
        return 0;                          // 空基
    }
    // 查询第 k 小异或和（k 从 1 开始），若 k 超出范围返回 -1
    ll queryKth(unsigned long long k) {   // 使用 unsigned long long 避免溢出
        if (zero) {
            if (k == 1) return 0;         // 第 1 小就是 0
            --k;                          // 去除 0 后，在非零子集中查找
        }
        vector<ll> bases;                 // 收集所有非零基（已对角化，最高位互异）
        for (int i = 0; i <= MAXL; ++i)
            if (base[i]) bases.push_back(base[i]);

        int sz = bases.size();
        if (k > (1ULL << sz)) return -1;  // 超出可表示的不同异或和的数目

        ll res = 0;
        for (int i = 0; i < sz; ++i)
            if (k >> i & 1) res ^= bases[i];
        return res;
    }
};
```
## 容斥原理与欧拉函数
**定义**
- 设 $A_1,A_2,\dots,A_n$ 是有限集合，容斥原理用各集合的交来表示并集的大小：
$$
\left|\bigcup_{i=1}^{n}A_i\right|=\sum_{i=1}^{n}\left|A_i\right|-\sum_{i<j}\left|A_i\cap A_j\right|+\sum_{i<j<k}\left|A_i\cap A_j\cap A_k\right|-\cdots+(-1)^{n-1}\left|\bigcap_{i=1}^{n}A_i\right|
$$
- 直观上就是：单个集合先全部加上，重叠部分多算了一次就减掉，三重重叠又被多减了就加回来，依此类推．

**常用形式**
- 两集合：$\left|A\cup B\right|=\left|A\right|+\left|B\right|-\left|A\cap B\right|$
- 三集合：$\left|A\cup B\cup C\right|=\left|A\right|+\left|B\right|+\left|C\right|-\left|A\cap B\right|-\left|A\cap C\right|-\left|B\cap C\right|+\left|A\cap B\cap C\right|$
- 补集形式（一个都不满足）：$\left|\overline{A_1}\cap\cdots\cap\overline{A_n}\right|=\left|U\right|-\left|\bigcup_{i=1}^{n}A_i\right|$

**枚举实现**
- 用子集大小的奇偶决定加减：
$$
\left|\bigcup_{i=1}^{n}A_i\right|=\sum_{S\neq\varnothing}(-1)^{\left|S\right|+1}\left|\bigcap_{i\in S}A_i\right|
$$
- 直接枚举 $mask\in[1,2^n)$，按 $\text{popcount}(mask)$ 的奇偶取正负，复杂度 $O(2^n\cdot n)$，$n\le 20$ 可用

**常见套路**
- 求“至少满足一个”正着容斥；求“恰好满足”先算至少，再做差分（二项式反演）
- 数论里多按约数容斥：$[1,n]$ 中与 $m$ 互质的数的个数就是欧拉函数，用 $m$ 的质因子做容斥，见下面代码

**欧拉函数**
- $\varphi(n)$ 表示 $[1,n]$ 中与 $n$ 互质的数的个数，$\varphi(1)=1$．
- 设 $n=\prod_{i=1}^{s}p_i^{k_i}$，用容斥把“被某个质因子整除”的数去掉：
$$
\varphi(n)=n\prod_{i=1}^{s}\left(1-\frac{1}{p_i}\right)
$$
- 展开即 $\varphi(n)=n-\sum\frac{n}{p_i}+\sum\frac{n}{p_ip_j}-\cdots$，正好是“至少被一个质因子整除”的容斥．
- 其余性质（积性、$\sum_{d\mid n}\varphi(d)=n$、欧拉定理）见前面「欧拉函数」小节，下面两段代码分别用公式法和显式容斥法求 $\varphi$．

```cpp
#include <iostream>
#include <vector>
using namespace std;

// 公式法
int phi_formula(int n) {
    int res = n;
    for (int i = 2; i * i <= n; ++i) {
        if (n % i == 0) {
            res = res / i * (i - 1);
            while (n % i == 0) n /= i;
        }
    }
    if (n > 1) res = res / n * (n - 1);
    return res;
}

// 显式容斥法
vector<int> getPrimeFactors(int n) {
    vector<int> primes;
    for (int i = 2; i * i <= n; ++i) {
        if (n % i == 0) {
            primes.push_back(i);
            while (n % i == 0) n /= i;
        }
    }
    if (n > 1) primes.push_back(n);
    return primes;
}

int phi_ie(int n) {
    if (n == 1) return 1;
    vector<int> p = getPrimeFactors(n);
    int k = p.size(), res = n;
    for (int mask = 1; mask < (1 << k); ++mask) {
        int prod = 1, cnt = 0;
        for (int i = 0; i < k; ++i) {
            if (mask & (1 << i)) {
                prod *= p[i];
                ++cnt;
            }
        }
        if (cnt & 1) res -= n / prod;
        else         res += n / prod;
    }
    return res;
}

int main() {
    for (int n : {1, 2, 6, 12, 30, 100}) {
        cout << "φ(" << n << ") = "
             << phi_formula(n) << " (公式法), "
             << phi_ie(n) << " (容斥法)\n";
    }
    return 0;
}
```

## 矩阵快速幂
```cpp
#include<iostream>  
#include <vector>  
using namespace std;  
using ll = long long;  
//洛谷P1962  
//idealize持续保持备战ICPC Created in 2026/10/11 19:20  
const int MOD = 1e9 + 7;
  
struct matrix {  s
    vector<vector<ll> > c;  
    ll n,m;  
    matrix(ll p, ll q) {  
        c.assign(p + 1, vector<ll>(q + 1, 0));  
        n = p, m = q;  
    }  
    ll nn() const { return n; }  
    ll mm() const { return m; }  
};  
  
matrix operator*(const matrix &a, const matrix &b){  
    matrix c(a.nn(), b.mm());  
    for (ll i = 1; i <= a.nn(); i++) {  
        for (ll j = 1; j <= b.mm(); j++) {  
            for (ll p = 1; p <= b.nn(); p++) {  
                c.c[i][j] = (c.c[i][j] + a.c[i][p] * b.c[p][j]) % MOD;  
            }  
        }  
    }  
    return c;  
}  
  
matrix ppow(matrix a, ll n) {  
    matrix tmp(a.nn(), a.nn());  
    for (ll i = 1; i <= a.nn(); i++) tmp.c[i][i]=1;  
    while (n) {  
        if (n & 1) tmp = tmp * a;  
        a = a * a;  
        n >>= 1;  
    }  
    return tmp;  
}  
  
int main() {  
    ios::sync_with_stdio(false);  
    cin.tie(nullptr);  
    cout.tie(nullptr);  
    ll n;  
    cin >> n;  
    if (n == 1) {  
        cout << 1 << '\n';  
        return 0;  
    }else if (n==2) {  
        cout << 1 << '\n';  
        return 0;  
    }  
    matrix a(1, 2),b(2,2);  
    a.c[1][1] = 1,a.c[1][2] = 1;  
    b.c[1][1]=1,b.c[1][2]=1,b.c[2][1]=1;  
    matrix c = a*ppow(b,n-2);  
    cout << c.c[1][1] << '\n';  
    return 0;  
}
```
# 数据结构

## 并查集
 
```cpp
//并查集
ll find(ll x, vector<ll> &fa) {  
    if (fa[x] == x) return x;  
    return fa[x] = find(fa[x], fa);  
}  
  
void uni(ll x, ll y, vector<ll> &fa) {  
    fa[find(x, fa)] = find(y, fa);  
}
//扩展域并查集 P1892 [BalticOI 2003] 团伙 (Day 2)
#include <algorithm>  
#include <iostream>  
#include <vector>  
using namespace std;  
typedef long long ll;  
//idealize持续保持备战ICPC 2026/07/28 20:39:01  
ll find(ll x, vector<ll> &fa) {  
    if (fa[x] == x) return x;  
    return fa[x] = find(fa[x], fa);  
}  
  
void uni(ll x, ll y, vector<ll> &fa) {  
    fa[find(x, fa)] = find(y, fa);  
}  
  
int main() {  
    ll n, m;  
    scanf("%lld %lld", &n, &m);  
    vector<ll> fa(2 * n + 1);  
    for (ll i = 1; i <= 2 * n; i++) {  
        fa[i] = i;  
    }  
    while (m--) {  
        ll x, y;  
        char op;  
        scanf(" %c %lld %lld", &op, &x, &y);  
        if (op == 'F') {  
            uni(x, y, fa);  
        } else {  
            uni(x, y + n, fa);  
            uni(y, x + n, fa);  
        }  
    }  
    vector<ll> ans;  
    for (ll i = 1; i <= n; i++) {  
        ans.push_back(find(i, fa));  
    }  
    sort(ans.begin(), ans.end());  
    ans.erase(unique(ans.begin(),ans.end()),ans.end());  
    printf("%lld\n", ans.size());  
    return 0;  
}
```

## 树状数组
```cpp
void edit(ll u, ll x, vector<ll> &a) {
    while (u < a.size()) {
        a[u] += x;
        u += u & -u;
    }
}

ll query(ll u, vector<ll> &a) {
    ll res = 0;
    while (u) {
        res += a[u];
        u -= u & -u;
    }
    return res;
}
```
## 线段树

```cpp
#include <cstdio>
#include <vector>

using ll = long long;

struct Node {
    int l, r;
    ll sum, tag;
};

std::vector<Node> tr;
std::vector<ll> a;

// 左右儿子编号
inline int ls(int p) { return p << 1; }
inline int rs(int p) { return p << 1 | 1; }

// 用左右儿子的信息更新当前节点
void pushup(int p) {
    tr[p].sum = tr[ls(p)].sum + tr[rs(p)].sum;
}

// 下传懒标记
void pushdown(int p) {
    if (tr[p].tag) {
        ll t = tr[p].tag;
        int lc = ls(p), rc = rs(p);
        tr[lc].tag += t;
        tr[rc].tag += t;
        tr[lc].sum += (tr[lc].r - tr[lc].l + 1LL) * t;
        tr[rc].sum += (tr[rc].r - tr[rc].l + 1LL) * t;
        tr[p].tag = 0;
    }
}

// 建树
void build(int p, int l, int r) {
    tr[p] = {l, r, a[l], 0};
    if (l == r) return;
    int mid = (l + r) >> 1;
    build(ls(p), l, mid);
    build(rs(p), mid + 1, r);
    pushup(p);
}

// 区间加法
void update(int p, int l, int r, ll val) {
    if (l <= tr[p].l && tr[p].r <= r) {
        tr[p].sum += (tr[p].r - tr[p].l + 1LL) * val;
        tr[p].tag += val;
        return;
    }
    pushdown(p);
    int mid = (tr[p].l + tr[p].r) >> 1;
    if (l <= mid) update(ls(p), l, r, val);
    if (r > mid)  update(rs(p), l, r, val);
    pushup(p);
}

// 区间求和
ll query(int p, int l, int r) {
    if (l <= tr[p].l && tr[p].r <= r) {
        return tr[p].sum;
    }
    pushdown(p);
    int mid = (tr[p].l + tr[p].r) >> 1;
    ll res = 0;
    if (l <= mid) res += query(ls(p), l, r);
    if (r > mid)  res += query(rs(p), l, r);
    return res;
}

int main() {
    int n, m;
    scanf("%d%d", &n, &m);
    tr.resize(n * 4);
    a.resize(n + 1);
    for (int i = 1; i <= n; ++i) {
        scanf("%lld", &a[i]);
    }
    build(1, 1, n);

    while (m--) {
        int op, x, y;
        scanf("%d%d%d", &op, &x, &y);
        if (op == 1) {
            ll k;
            scanf("%lld", &k);
            update(1, x, y, k);
        } else {
            printf("%lld\n", query(1, x, y));
        }
    }
    return 0;
}
```

## 非递归线段树
$有效减小线段树的常数，查询时左闭右开[l, r)，query(L, R+1)$
```cpp
struct SegTree {
    int n;
    vector<long long> seg;

    SegTree(const vector<long long>& a) {
        int m = a.size();
        n = 1;
        while (n < m) n <<= 1;

        seg.assign(2 * n, 0);

        for (int i = 0; i < m; i++) {
            seg[n + i] = a[i];
        }

        for (int i = n - 1; i >= 1; i--) {
            seg[i] = seg[2 * i] + seg[2 * i + 1];
        }
    }

    void update(int p, long long val) {
        p += n;
        seg[p] = val;

        for (p >>= 1; p; p >>= 1) {
            seg[p] = seg[2 * p] + seg[2 * p + 1];
        }
    }

    long long query(int l, int r) { // [l, r)
        l += n;
        r += n;

        long long resL = 0, resR = 0;

        while (l < r) {
            if (l & 1) {
                resL += seg[l++];
            }
            if (r & 1) {
                resR = seg[--r] + resR;
            }
            l >>= 1;
            r >>= 1;
        }

        return resL + resR;
    }
};
```
## 可持久化线段树
```cpp
#include <algorithm>
#include <chrono>
#include<iostream>
#include <vector>
using namespace std;
using ll = long long;
//idealize持续保持备战ICPC Created in 2026-08-18 17:15:49
ll idx=0;
struct node {
    ll s[2],cnt;
};

void build(ll &x,vector<node>& tr,ll l,ll r) {
    x = ++idx;
    if (l>=r) return;
    ll m = (l + r) >> 1;
    build(tr[x].s[0],tr,l,m);
    build(tr[x].s[1],tr,m+1,r);
}
void insert(ll y,ll &x,vector<node>& tr,ll l,ll r,ll v) {
    x = ++idx;
    tr[x] = tr[y];
    tr[x].cnt++;
    if (l>=r) return;
    ll m = (l + r) >> 1;
    if (v<=m) insert(tr[y].s[0],tr[x].s[0],tr,l,m,v);
    else insert(tr[y].s[1],tr[x].s[1],tr,m+1,r,v);
}

ll query(ll x,ll y,ll l,ll r,ll k,vector<node>& tr) {
    if (l>=r) return l;
    ll m = (l + r) >> 1;
    ll s = tr[tr[y].s[0]].cnt - tr[tr[x].s[0]].cnt;
    if (k<=s) return query(tr[x].s[0],tr[y].s[0],l,m,k,tr);
    else return query(tr[x].s[1],tr[y].s[1],m+1,r,k-s,tr);
}

ll gid(vector<ll> &a,ll v) {
    return lower_bound(a.begin(),a.end(),v) - a.begin()+1;
}
int main() {
    ll n,m;
    scanf("%lld%lld",&n,&m);
    vector<ll> a(n),b(n);
    for(ll i=0;i<n;i++) {
        scanf("%lld",&a[i]);
        b[i]=a[i];
    }
    sort(b.begin(),b.end());
    b.erase(unique(b.begin(),b.end()),b.end());
    vector<ll> root(n+1);
    vector<node> tr(n*25);
    build(root[0],tr,1,n);

    for(ll i=1;i<=n;i++) {
        ll v = gid(b,a[i-1]);
        insert(root[i-1],root[i],tr,1,n,gid(b,a[i-1]));
    }
    while(m--) {
        ll l,r,k;
        scanf("%lld%lld%lld",&l,&r,&k);
        printf("%lld\n",b[query(root[l-1],root[r],1,n,k,tr)-1]);
    }
}
```
## 字典树
```cpp
char s[N]; int ch[N][26], cnt[N], idx;
void insert(char *s){
	int p = 0;
	for(int i = 0; s[i]; i++){
		int j = s[i]-'a'; //字母映射
		if(!ch[p][j]) ch[p][j]=++idx;
		p = ch[p][j];
	}
	cnt[p]++; //插入次数
}
```

## 伸展树
```cpp
#include <bits/stdc++.h>
using namespace std;

const int MAXN = 100005;

struct Node {
    int ch[2];   // 左右儿子下标，0 表示空
    int fa;      // 父节点下标
    int val;     // 节点存储的值
    int cnt;     // 该值出现的次数
    int sz;      // 子树中元素总个数（含重复计数）
} tr[MAXN];

int root, tot;

// 更新节点 x 的子树大小
void pushup(int x) {
    tr[x].sz = tr[tr[x].ch[0]].sz + tr[tr[x].ch[1]].sz + tr[x].cnt;
}

// 旋转 x，x 是其父节点的某个儿子
void rotate(ll x) {  
    ll y = tr[x].fa, z = tr[y].fa;  
    ll k = tr[y].s[1] == x;  
    tr[y].s[k] = tr[x].s[k ^ 1];  
    if (tr[x].s[k ^ 1])tr[tr[x].s[k ^ 1]].fa = y;  
    tr[x].s[k ^ 1] = y;  
    tr[y].fa = x;  
    if (z)tr[z].s[tr[z].s[1] == y] = x;  
    tr[x].fa = z;  
    pushup(y), pushup(x);  
}

// 将 x 伸展到 goal 的儿子位置，goal == 0 表示伸展到根
void splay(int x, int goal) {
    while (tr[x].fa != goal) {
        int y = tr[x].fa, z = tr[y].fa;
        if (z != goal) {
            // 判断是否为同一方向，决定是单旋还是双旋
            if ((tr[y].ch[1] == x) ^ (tr[z].ch[1] == y)) rotate(x);
            else rotate(y);
        }
        rotate(x);
    }
    if (goal == 0) root = x;
}

// 查找值为 v 的节点并伸展到根，若不存在则伸展最后访问的节点
void find(int v) {
    int u = root;
    while (tr[u].ch[v > tr[u].val] && tr[u].val != v)
        u = tr[u].ch[v > tr[u].val];
    splay(u, 0);
}

// 插入值 v，如果已存在则增加计数，否则新建节点并伸展到根
void insert(int v) {
    int u = root, fa = 0;
    while (u && tr[u].val != v) {
        fa = u;
        u = tr[u].ch[v > tr[u].val];
    }
    if (u) {
        tr[u].cnt++;
        pushup(u);
    } else {
        u = ++tot;
        if (fa) tr[fa].ch[v > tr[fa].val] = u;
        tr[u].fa = fa;
        tr[u].val = v;
        tr[u].cnt = tr[u].sz = 1;
    }
    splay(u, 0);
}

// 查找值 v 的严格前驱节点编号，并伸展到根
int pre(int v) {
    find(v);
    if (tr[root].val < v) return root;   // 根值已经小于 v，根即前驱
    int u = tr[root].ch[0];
    while (tr[u].ch[1]) u = tr[u].ch[1];
    splay(u, 0);
    return u;
}

// 查找值 v 的严格后继节点编号，并伸展到根
int nxt(int v) {
    find(v);
    if (tr[root].val > v) return root;   // 根值已经大于 v，根即后继
    int u = tr[root].ch[1];
    while (tr[u].ch[0]) u = tr[u].ch[0];
    splay(u, 0);
    return u;
}

// 删除值 v（若有多个只删除一个），需要树中已有两个哨兵节点 -INF 和 INF
void del(int v) {
    int p = pre(v);
    int q = nxt(v);
    splay(p, 0);
    splay(q, p);
    int u = tr[q].ch[0];           // 此时待删除节点一定是 q 的左儿子
    if (tr[u].cnt > 1) {
        tr[u].cnt--;
        splay(u, 0);               // 更新后伸展维护
    } else {
        tr[q].ch[0] = 0;           // 直接移除
        pushup(q); pushup(p);
    }
}

// 查询值 v 的排名（比 v 小的数的个数 + 1），假设 v 存在
int rk(int v) {
    find(v);
    return tr[tr[root].ch[0]].sz + 1;
}

// 查询第 k 小的值（k 从 1 开始），保证 k 合法，并伸展对应节点到根
int kth(int k) {
    int u = root;
    while (true) {
        int lsz = tr[tr[u].ch[0]].sz;
        if (k <= lsz)
            u = tr[u].ch[0];
        else if (k <= lsz + tr[u].cnt)
            break;
        else {
            k -= lsz + tr[u].cnt;
            u = tr[u].ch[1];
        }
    }
    splay(u, 0);
    return tr[u].val;
}

// 使用示例：插入两个哨兵后即可正常调用所有操作
int main() {
    insert(INT_MIN);  // 左哨兵
    insert(INT_MAX);  // 右哨兵
    // 接下来可以自由调用 insert / del / rk / kth / pre / nxt 等
    return 0;
}
```

## 伸展树-文艺平衡树
```cpp
struct node{
    int s[2], p, v;
    int size, tag;//懒标记
    void init(int p1,int v1){
        p=p1; v=v1; size=1;
    }
}tr[N];
int root,idx;

void pushup(int x){
    tr[x].size=tr[tr[x].s[0]].size+tr[tr[x].s[1]].size+1;
}

void rotate(int x){
    int y=tr[x].p, z=tr[y].p;
    int k = tr[y].s[1]==x;
    tr[y].s[k] = tr[x].s[k^1];
    tr[tr[x].s[k^1]].p = y;
    tr[x].s[k^1] = y;
    tr[y].p = x;
    tr[z].s[tr[z].s[1]==y] = x;
    tr[x].p = z;
    pushup(y), pushup(x);
}

void splay(int x, int k){
    while(tr[x].p!=k){
        int y=tr[x].p, z=tr[y].p;
        if(z!=k)  // 折转底，直转中
            (tr[y].s[0]==x)^(tr[z].s[0]==y)
            ? rotate(x) : rotate(y);
        rotate(x);
    }
    if(k==0) root = x;
}

void insert(int v){
    int x=root,p=0;
    while(x)p=x,x=tr[x].s[v>tr[x].v];
    x = ++idx;
    tr[p].s[v>tr[p].v]=x;
    tr[x].init(p,v);
    splay(x, 0);
}

void pushdown(int x){ //下传
    if(tr[x].tag){
        swap(tr[x].s[0],tr[x].s[1]);
        tr[tr[x].s[0]].tag ^= 1;
        tr[tr[x].s[1]].tag ^= 1;
        tr[x].tag = 0;
    }
}

void output(int x){ //中序遍历输出
    pushdown(x);
    if(tr[x].s[0]) output(tr[x].s[0]);
    if(tr[x].v >= 1 && tr[x].v <= n)
        printf("%d ", tr[x].v);
    if(tr[x].s[1]) output(tr[x].s[1]);
}

int get_k(int k){//返回第k个节点编号
    int x=root;
    while(1){
        pushdown(x);
        int y=tr[x].s[0];
        if(tr[y].size+1<k)
        {
            k -= tr[y].size+1;
            x = tr[x].s[1];
        }
        else if(tr[y].size>=k) x=y;
        else return x;
    }
}

int main(){
    insert(-1e6);insert(1e6);//哨兵
    scanf("%d%d", &n, &m);
    for(int i=1;i<=n;i++)insert(i);
    while(m--){
        // 把[l,r]夹挤到l‑1和r+1之间
        int l, r;
        scanf("%d%d", &l, &r);
        l=get_k(l), r=get_k(r+2);
        splay(l,0); splay(r,l);
        tr[tr[r].s[0]].tag ^= 1;
    }
    output(root);
    return 0;
}

```
## 扫描线算法
```cpp
#include <algorithm>  
#include <iostream>  
#include <vector>  
using namespace std;  
using ll = long long;  
//idealize持续保持备战ICPC Created in 2026-08-22 17:26:35  
const int N = 2e5;  
  
struct line {  
    ll x1, x2, y, tag;  
  
    bool operator <(const line &l) const {  
        return y < l.y;  
    }  
};  
  
struct node {  
    ll l, r, cnt, len;;  
};  
  
node tr[N * 8 + 1];  
vector<ll> X;  
vector<line> li;  
  
void build(ll u, ll l, ll r) {  
    tr[u] = {.l = l, .r = r};  
    if (l == r)return;  
    ll mid = (l + r) / 2;  
    build(u * 2, l, mid);  
    build(u * 2 + 1, mid + 1, r);  
}  
  
void pushup(ll u) {  
    ll l = tr[u].l, r = tr[u].r;  
    if (tr[u].cnt) {  
        tr[u].len = X[r + 1] - X[l];  
    } else {  
        tr[u].len = tr[u * 2].len + tr[u * 2 + 1].len;  
    }  
}  
  
void mod(ll u, ll l, ll r, ll tag) {  
    if (tr[u].r < l || r < tr[u].l) return;  
    if (l <= tr[u].l && tr[u].r <= r) {  
        tr[u].cnt += tag;  
        pushup(u);  
        return;  
    }  
    mod(u * 2, l, r, tag);  
    mod(u * 2 + 1, l, r, tag);  
    pushup(u);  
}  
  
void init(ll n) {  
    for (ll i = 1; i <= n; i++) {  
        ll x1, y1, x2, y2;  
        cin >> x1 >> y1 >> x2 >> y2;  
        X.push_back(x1);  
        X.push_back(x2);  
        li.push_back({x1, x2, y1, 1});  
        li.push_back({x1, x2, y2, -1});  
    }  
    X.push_back(-1);  
    sort(X.begin(), X.end());  
    sort(li.begin(), li.end());  
    X.erase(unique(X.begin(), X.end()), X.end());  
    build(1, 1, X.size() - 1);  
}  
  
int main() {  
    ll n;  
    cin >> n;  
    init(n);  
    ll ans = 0;  
    for (ll i = 0; i < li.size()-1; i++) {  
        ll l = lower_bound(X.begin(), X.end(), li[i].x1) - X.begin();  
        ll r = lower_bound(X.begin(), X.end(), li[i].x2) - X.begin();  
        mod(1, l, r - 1, li[i].tag);  
        ans += (li[i+1].y-li[i].y)*tr[1].len;  
    }  
    printf("%lld\n", ans);  
}
```
## 点分治
1. 找出树的重心做根，getroot ()
2. 求出子树中的各点到根的距离，getdis ()
3. 对当前树统计答案，calc ()
4. 分治各个子树，重复以上操作，divide ()
```cpp
#include <iostream>  
#include <vector>  
using namespace std;  
using ll = long long;  
//idealize持续保持备战ICPC Created in 2026-08-24 16:01:51  
const ll N = 2e7;  
const ll M = 2e4;  
ll sz[M], root, mxs, sum, q[M], k[M];  
bool ans[M], judge[N], del[M];  
vector<pair<ll, ll> > g[M];  
ll n, m;  
  
void sroot(ll u, ll fa) {  
    sz[u] = 1;  
    ll s= 0;  
    for (auto [v,w]: g[u]) {  
        if (v == fa || del[v]) continue;  
        sroot(v, u);  
        sz[u] += sz[v];  
        s = max(s, sz[v]);  
    }  
    s = max(s, sum - sz[u]);  
    if (s < mxs) {  
        mxs = s;  
        root = u;  
    }  
}  
  
void diss(ll u, ll d, ll fa, vector<ll> &dis) {  
    if (d >= N) return;;  
    dis.push_back(d);  
    for (auto [v,w]: g[u]) {  
        if (v == fa || del[v]) continue;  
        diss(v, d + w, u, dis);  
    }  
}  
void clac(ll u) {  
    ll idx = 0;  
    for (auto [v,w]: g[u]) {  
        if (del[v]) continue;  
        vector<ll> dis;  
        diss(v, w, u, dis);  
        for (ll i = 0; i < dis.size(); i++) {  
            for (ll j = 0; j < m; j++) {  
                ll nd = k[j] - dis[i];  
                if (nd >= 0 && nd < N && judge[nd]) ans[j] = true;  
            }  
        }  
        for (ll i = 0; i < dis.size(); i++) {  
            judge[dis[i]] = true;  
            q[idx++] = dis[i];  
        }  
    }  
    for (ll i = 0; i < idx; i++) {  
        judge[q[i]] = false;  
        q[i] = false;  
    }  
}  
void devide(ll u) {  
    del[u] = true;  
    judge[0] = true;  
    clac(u);  
    for (auto [v,w]: g[u]) {  
        if (del[v]) continue;  
        sum = mxs = sz[v];  
        sroot(v, 0);  
        devide(root);  
    }  
}  
  
int main() {  
    ios::sync_with_stdio(false);  
    cin.tie(nullptr);  
    cin >> n >> m;  
    for (ll i = 1; i < n; i++) {  
        ll u, v, w;  
        cin >> u >> v >> w;  
        g[u].push_back({v, w});  
        g[v].push_back({u, w});  
    }  
    for (ll i = 0; i < m; i++) {  
        cin >> k[i];  
    }  
    sum = mxs = n;  
    sroot(1, 0);  
    devide(root);  
    for (ll i = 0; i < m; i++) {  
        if (ans[i]) {  
            cout << "AYE\n";  
        } else {  
            cout << "NAY\n";  
        }  
    }  
}
```
## 左偏树-可并堆

性质1：堆的性质，对于任意节点 $v[x] \le v[lc[x]],v[rc[x]]$（小根堆）。
性质2：左偏性质，左儿子的距离 $\ge$ 右儿子的距离，$dis[lc] \ge dis[rc]$。
性质3：任意节点的距离 = 其右儿子的距离 + 1，$dis[x] = dis[rc] + 1$。
性质4：一棵有 $n$ 个节点的二叉树，根的 $dis \le \log(n + 1) - 1$。
因为根的距离为 $x$ 的二叉树至少有 $x + 1$ 层是满二叉树，那么至少有 $2^{x+1} - 1$ 个节点。
即 $n \ge 2^{x+1} - 1$，所以 $x \le \log(n + 1) - 1$。

```cpp
#include<iostream>  
#include <vector>  
using namespace std;  
using ll = long long;  
ll n = 1e5;  
  
//idealize持续保持备战ICPC Created in 2026/8/24 21:16  
struct node {  
    ll v, l, r, dis;  
};  
  
vector<bool> del(n);  
vector<ll> a(n + 1), dsu(n + 1);  
vector<node> tr(n + 1);  
  
ll merge(ll x, ll y) {  
    if (!x || !y) return x + y;  
    if (tr[x].v == tr[y].v ? x > y : tr[x].v > tr[y].v) swap(x, y);  
    tr[x].r = merge(tr[x].r, y);  
  
    if (tr[tr[x].l].dis < tr[tr[x].r].dis) swap(tr[x].l, tr[x].r);  
    tr[x].dis = tr[tr[x].r].dis + 1;  
    return x;  
}  
  
ll find(ll x) {  
    if (dsu[x] == x)return x;  
    return dsu[x] = find(dsu[x]);  
}  
  
void comb(ll x, ll y) {  
    if (find(x) == find(y) || del[x] || del[y])return;  
    dsu[dsu[x]] = dsu[dsu[y]] = merge(dsu[x], dsu[y]);  
}  
  
int main() {  
    ios::sync_with_stdio(false);  
    cin.tie(nullptr);  
    ll m;  
    cin >> n >> m;  
  
    for (ll i = 1; i <= n; i++) {  
        cin >> a[i];  
        dsu[i] = i;  
        tr[i].v = a[i];  
    }  
  
    while (m--) {  
        ll op;  
        cin >> op;  
        if (op == 1) {  
            ll x, y;  
            cin >> x >> y;  
            comb(x, y);  
        } else {  
            ll x;  
            cin >> x;  
            if (!del[x]) {  
                ll f = find(x);  
                cout << tr[f].v << '\n';  
                dsu[tr[f].l] = dsu[tr[f].r] = dsu[f] = merge(tr[f].l, tr[f].r);  
                del[f] = true;  
            } else cout << -1 << '\n';  
        }  
    }  
}
```
## 虚树
$O(k)$
```cpp
void build(vector<ll> &a, ll k) {  
    if (k < 1) return;  
    ll top = 1;  
    sort(a.begin() + 1, a.end(), cmp);//dfs序排序
    s[top] = 1;
    if (s[top] != a[1]) s[++top] = a[1];
    for (ll i = 2; i <= k; i++) {
        ll l = lca(s[top], a[i]);
        if (l != s[top]) {
            while (top > 1 && dep[s[top - 1]] >= dep[l]) {
                add(s[top - 1], s[top]);
                top--;
            }
            if (s[top] != l) {
                add(s[top], l);
                s[top] = l;
            }
        }
        s[++top] = a[i];
    }
    while (top > 1) {
        add(s[top], s[top - 1]);
        top--;
    }
}
```
# 图论
## 拓扑排序
```cpp
bool kahn(vector<vector<ll> > &tr, vector<ll> &tp, vector<ll> &d) {  
    queue<ll> q;  
    for (ll i = 1; i < d.size(); i++) if (d[i]==0)q.push(i);  
    while (!q.empty()) {  
        ll u = q.front();q.pop();  
        tp.push_back(u);  
        for (ll i = 0;i < tr[u].size();i++) {  
            if (--d[tr[u][i]]==0)q.push(tr[u][i]);  
        }  
    }  
    return tp.size()==tr.size();  
}
```
## 最短路
### Dijkstra算法+堆优化
$O(n+m)$
```cpp
const int N = 1e5;  
vector<pair<ll, ll> > e[N + 1];  
vector<ll> d(N + 1, 1e15);  
bool vis[N + 1];  
ll n, m, s;  
  
void dijkstra(ll u) {  
    priority_queue<pair<ll, ll> > pq;  
    pq.push({0, u});  
    d[u] = 0;  
    while (!pq.empty()) {  
        u = pq.top().second;  
        pq.pop();  
        if (vis[u]) continue;  
        vis[u] = true;  
        for (auto [v,w]: e[u]) {  
            if (w + d[u] < d[v]) {  
                d[v] = w + d[u];  
                pq.push({-d[v], v});  
            }  
        }  
    }  
}
```
### Bellman-Ford算法+SPFA优化
$O(m \log m)$
```cpp
bool spfa(ll s, vector<vector<pair<ll, ll> > >& e, vector<ll> &d) {  
    vector<ll> cnt(n + 1);  
    vector<bool> vis(n + 1);  
    queue<ll> q;  
    q.push(s);  
    d[s] = 0;  
    while (!q.empty()) {  
        ll u = q.front();  
        q.pop();  
        vis[u] = false;  
        for (auto [v,w]: e[u]) {  
            if (d[v] > d[u] + w) {  
                d[v] = d[u] + w;  
                if (!vis[v]) {  
                    q.push(v);  
                    vis[v] = true;  
                }  
                cnt[v] = cnt[u] + 1;  
                if (cnt[v] >= n) return true;  
            }  
        }  
    }  
    return false;  
}
```
### Floyd算法
$O(n^3)$（$n=10^2$）
```cpp
void floyd() {  
    for (ll k = 1; k <= n; k++)  
        for (ll i = 1; i <= n; i++)  
            for (ll j = 1; j <= n; j++)  
                if (d[i][k] != 1e15 && d[k][j] != 1e15)   
                    d[i][j] = min(d[i][j], d[i][k] + d[k][j]);  
}
```

### Johnson算法
$O(nm\log m$)（$n=10^3$）
```cpp
void dijkstra(ll s);
bool spfa(ll s);
bool johnson() {  
    for (ll i = 1; i <= n; i++) e[0].push_back({i,0});  
    if (spfa(0)) return true;  
    for (ll i = 1; i <= n; i++) {  
        for (ll j = 0; j < e[i].size(); j++) {  
            e[i][j].second = e[i][j].second + h[i]-h[e[i][j].first];  
        }  
    }  
    return false;  
}
```
## 最小生成树 MST
### Prim算法
$O(n^2)$
```cpp
bool prim(ll s) {  
    vector d(n + 1, INF);  
    vector<bool> vis(n + 1);  
    d[s] = 0;  
    ll cnt = 0;  
    for (int i = 1; i <= n; i++) {  
        ll u = 0;  
        for (int j = 1; j <= n; j++) if (!vis[j] && d[j] < d[u])u = j;  
        vis[u] = true;  
        ans += d[u];  
        if (d[u] != INF) cnt++;  
        for (auto [v,w]: e[u]) {  
            if (d[v] > w) d[v] = w;  
        }  
    }  
    return cnt == n;  
}
```
### Heap-Prim算法
$O(m\log m)$
```cpp
bool heaprim(ll s) {  
    vector d(n + 1, INF);  
    vector<bool> vis(n + 1);  
    d[s] = 0;  
    priority_queue<pair<ll, ll> > pq;  
    pq.push({0, s});  
    ll cnt = 0;  
    while (!pq.empty()) {  
        ll u = pq.top().second;  
        pq.pop();  
        if (vis[u]) continue;  
        vis[u] = true;  
        if (d[u] != INF) cnt++;  
        ans += d[u];  
        for (auto [v,w]: e[u]) {  
            if (d[v] > w) {  
                d[v] = w;  
                pq.push({-d[v], v});  
            }  
        }  
    }  
    return cnt == n;  
}
```

### Kruskal算法
```cpp
struct node {  
    ll u, v, w;  
};  
  
ll n, m, ans = 0;  
vector<node> a;  
vector<ll> fa;  
  
bool cmp(const node &a, const node &b) {  
    return a.w < b.w;  
}  
  
ll find(ll x) {  
    if (fa[x] == x) return x;  
    return fa[x] = find(fa[x]);  
}  
  
bool kruskal() {  
    sort(a.begin(), a.end(), cmp);  
    fa.resize(n + 1);  
    ll cnt = 0;  
    for (ll i = 1; i <= n; i++) fa[i] = i;  
    for (ll i = 0; i < m; i++) {  
        if (find(a[i].u) == find(a[i].v)) continue;  
        fa[fa[a[i].u]] = fa[a[i].v];
        ans += a[i].w;  
        cnt++;  
    }  
    return cnt == n - 1;  
}
```

## 最近公共祖先
### 倍增算法
```cpp
ll n, dep[N+1], fa[N+1][logN+1];
vector<ll> edges[N+1];

void dfs(ll u, ll f) {  
    dep[u] = dep[f] + 1;  
    fa[u][0] = f;  
    for (ll i = 1; i <= logN; i++) fa[u][i] = fa[fa[u][i - 1]][i - 1];  
    for (auto v: edges[u]) if (v != f)dfs(v, u);  
}  
  
ll lca(ll x, ll y) {  
    if (dep[x] < dep[y]) swap(x, y);  
    for (ll i = logN; i >= 0; i--) if (dep[fa[x][i]] >= dep[y]) x = fa[x][i];  
    if (x==y) return x;  
    for (ll i = logN; i >= 0; i--) if (fa[x][i]!=fa[y][i]) x = fa[x][i], y = fa[y][i];  
    return fa[x][0];  
}
```
## 强连通分量-Tarjan算法 

**Tarjan 中 SCC 编号越小，在缩点 DAG 的拓扑序中越靠后（越靠近汇）**
```cpp
void tarjan(ll u) {  
    dfn[u]=low[u]=++idx;  
    st.push(u),instk[u]=true;  
    for (ll v : e[u]) {  
        if (!dfn[v]) {  
            tarjan(v);  
            low[u]=min(low[u],low[v]);  
        }else if (instk[v]) {  
            low[u]=min(low[u],dfn[v]);  
        }  
    }  
    if (dfn[u]==low[u]) {  
        ll tt;cnt++;  
        do {  
            tt=st.top();st.pop();  
            instk[tt]=false;  
            scc[tt]=cnt;  
            ++siz[cnt];  
        }while(tt!=u);  
    }  
}
```
## 2-SAT思想
$O(n+m)$
应用：2-SAT 算法用于判定并构造一组布尔赋值，使所有“至多涉及两个变量的逻辑约束”（如“若 A 则 B”“A、B 至少一真”“A、B 不能同真”）同时成立。

拆点：变量 $x_i$ 对应两个节点  
$$
i \text{ 表示 } x_i=\text{true},\qquad i+n \text{ 表示 } x_i=\text{false}
$$
取反：
$$
\neg u = (u+n) \bmod 2n
$$

子句 $a \lor b$ 转化为两条蕴含边：
$$
\neg a \rightarrow b,\qquad \neg b \rightarrow a
$$

建图后跑 Tarjan 求强连通分量（SCC）。

无解判定：
$$
\exists i,\ \text{scc}[i] = \text{scc}[i+n] \Rightarrow \text{无解}
$$

有解赋值（Tarjan 的 SCC 编号为逆拓扑序，选编号较小的文字为真）：
$$
x_i = 
\begin{cases}
\text{true}, & \text{scc}[i] < \text{scc}[i+n] \\
\text{false}, & \text{scc}[i] > \text{scc}[i+n]
\end{cases}
$$


# 字符串
## 前缀函数

**定义**
- 对字符串 $s$，前缀函数 $\pi[i]$ 表示子串 $s[0..i]$ 的最长真前缀中、同时又是该子串后缀的那一个的长度，即
$$
\pi[i]=\max\{k\mid k\le i,\ s[0..k-1]=s[i-k+1..i]\}
$$
- $\pi[0]=0$；$\pi[i]$ 只依赖 $s[0..i]$，与后面无关．

**性质**
- $\pi[i]$ 同时也是 $s[0..i]$ 所有 border（既是真前缀又是真后缀的子串）中最长的那个的长度
- 若 $s[0..i]$ 有长度为 $L$ 的 border，则 $L,\pi[L-1],\pi[\pi[L-1]-1],\dots$ 给出全部 border 长度
- $\pi[i]\le\pi[i-1]+1$，所以求值时从 $\pi[i-1]$ 往回跳即可，均摊 $O(n)$

**求法**
- 令 $j=\pi[i-1]$，若 $s[i]\ne s[j]$ 就令 $j=\pi[j-1]$ 继续回退，直到相等或 $j=0$；相等则 $j$ 加一，否则 $\pi[i]=0$．

```cpp
vector<ll> pref(const string& s) {  
    ll n = s.length();  
    vector<ll> pi(n);  
    for (ll i = 1; i < n; i++) {  
        ll j = pi[i - 1];  
        while (j > 0 && s[i] != s[j]) j = pi[j - 1];  
        if (s[i] == s[j]) j++;  
        pi[i] = j;  
    }  
    return pi;  
}
```

## KMP算法
**思路**
- 把模式串 $t$ 和主串 $s$ 用分隔符 `#` 拼成 $t+\#+s$（`#` 不出现在两者中），对这个串求前缀函数
- 在属于 $s$ 的位置 $i$，$\pi[i]$ 就是“以 $i$ 结尾、且与 $t$ 的前缀相同的最长长度”；一旦 $\pi[i]=|t|$，就说明 $t$ 在 $i-|t|+1$ 处完整出现
- 分隔符保证匹配长度不会越过 $t$ 的边界，省掉了“匹配长度超过模式串”的额外判断

**复杂度**
- 拼接串长度为 $|s|+|t|+1$，前缀函数均摊 $O(n)$，所以匹配 $O(|s|+|t|)$，空间 $O(|s|+|t|)$

**不拼接的写法**
- 直接拿 $t$ 的 $\pi$ 在 $s$ 上滑：失配时 $j=\pi[j-1]$；匹配时 $j$ 加一；$j=|t|$ 表示命中，之后令 $j=\pi[j-1]$ 继续
- 这样只用 $O(|t|)$ 空间，是实际写题常用的形式

**延伸**
- 最小循环节：若 $|s|$ 能被 $|s|-\pi[|s|-1]$ 整除，则该值就是最小循环节长度

# 动态规划

## SOS DP

### 算法概括

给定长度为 $2^m$ 的数组 $f[mask]$，其中 $mask$ 是 $m$ 位二进制数。  
求：

$$
g[mask] = \sum_{sub \subseteq mask} f[sub]
$$

即所有是 $mask$ 子集的 $sub$ 对应的 $f[sub]$ 之和。

**核心思想**：按位从低到高处理，每次允许某一位从 $1$ 变成 $0$。  
初始 $g = f$，对于每一位 $i$，若 $mask$ 的第 $i$ 位为 $1$，则：

$$
g[mask] += g[mask \oplus (1 \ll i)]
$$

处理完所有位后，$g[mask]$ 即为所有子集之和。

**复杂度**：$O(m \cdot 2^m)$，空间 $O(2^m)$。
### 模板：子集和

```cpp
// f[0..(1<<m)-1] 初始数组
// 求 g[mask] = sum_{sub ⊆ mask} f[sub]
vector<long long> dp = f; // 复制一份
for (int bit = 0; bit < B; ++bit)
    for (int mask = 0; mask <= FULL; ++mask)
        if ((mask >> bit) & 1)
            dp[mask] += dp[mask ^ (1 << bit)];
```
### 模板：超集和

求：

$$
g[mask] = \sum_{sup \supseteq mask} f[sup]
$$

```cpp
vector<long long> g = f;
for (int i = 0; i < m; ++i) {
    int bit = 1 << i;
    for (int mask = 0; mask < (1 << m); ++mask) {
        if (!(mask & bit)) {
            g[mask] += g[mask | bit];
        }
    }
}
```

---

## 状态压缩 DP

### 算法概括

用一个 $k$ 位二进制整数 $mask$ 表示“选了哪些元素”。  
状态空间大小为 $2^k$，通常 $k \le 20$。

**最常用模式**：  
状态：$dp[mask]$ 表示选了集合 $mask$ 时的最优值。  
转移：枚举一个未选元素 $i$，加入集合。

$$
dp[mask \mid (1 \ll i)] = \min(dp[mask \mid (1 \ll i)],\ dp[mask] + cost(mask, i))
$$

**复杂度**：$O(k \cdot 2^k)$。

### 模板

```cpp
int full = (1 << k) - 1;
const long long INF = (1LL << 62);
vector<long long> dp(1 << k, INF);
dp[0] = 0;

for (int mask = 0; mask < full; ++mask) {
    for (int i = 0; i < k; ++i) {
        if (!(mask & (1 << i))) {
            int nxt = mask | (1 << i);
            dp[nxt] = min(dp[nxt], dp[mask] + cost(mask, i));
        }
    }
}
// 答案：dp[full]
```

### 常用位运算

| 操作          | 代码                                                     |
| ----------- | ------------------------------------------------------ |
| 取最低位的 $1$   | `mask & -mask`                                         |
| 最低位 $1$ 的位置 | `__builtin_ctz(mask)`                                  |
| 统计 $1$ 的个数  | `__builtin_popcount(mask)``__builtin_popcountll(mask)` |
| 枚举所有子集      | `for (sub = mask; sub; sub = (sub - 1) & mask)`        |
| 去掉最低位的 $1$  | `mask &= mask - 1`                                     |


## 状压DP的矩阵加速
**$O(S^3 \log e)$**

> [!summary] 应用面
> 当 DP 转移可写成 $dp_{t+1}[v] = \max_u (dp_t[u] + w[u][v])$，且步数 $e$ 很大、状态数 $S$ 较小时，用 max-plus 矩阵快速幂把 $O(eS^2)$ 优化到 $O(S^3 \log e)$
> - 走恰好 $e$ 步，求最大收益 / 最长路。
> - 每轮决策只依赖上一轮状态。
> - 转移是“取最大值 + 相加”。
> - 状态数小，轮数巨大。

### 算法概括

1. 定状态：$0 \sim S-1$。
2. 写一步收益：$w[u][v]$。
3. 构造矩阵：

$$
M[u][v] = w[u][v]
$$

不可达为 $-\infty$。

4. 初始向量：

$$
sta[0][v]
$$

5. 算答案：

$$
ans = \max \big(sta \otimes M^{e}\big)
$$

若第一轮已由 $sta$ 提供，则用 $M^{e-1}$。

```cpp
#include<iostream>  
#include <vector>  
using namespace std;  
using ll = long long;  
const ll INF = 1e18;  
//2025西安B题  
//idealize持续保持备战ICPC丨2026/10/12 13:50  
struct matrix {  
    vector<vector<ll> > c;  
  
    matrix(ll p, ll q, bool dw = false) {  
        c.assign(p + 1, vector<ll>(q + 1, -INF));  
        if (dw) {  
            for (ll i = 0; i <= p; i++) c[i][i] = 0;  
        }  
    }  
  
    ll n() const { return c.size() - 1; }  
    ll m() const { return c[0].size() - 1; }  
};  
  
matrix operator*(const matrix &a, const matrix &b) {  
    matrix c(a.n(), b.m());  
    for (int i = 0; i <= a.n(); i++) {  
        for (int k = 0; k <= a.m(); k++) {  
            if (a.c[i][k] <= -INF / 2) continue;  
            for (int j = 0; j <= b.m(); j++) {  
                if (b.c[k][j] <= -INF / 2) continue;  
                c.c[i][j] = max(c.c[i][j], a.c[i][k] + b.c[k][j]);  
            }  
        }  
    }  
    return c;  
}  
  
matrix ppow(matrix a, ll n) {  
    matrix res(a.n(), a.n(), true);  
    while (n) {  
        if (n & 1) res = res * a;  
        a = a * a;  
        n >>= 1;  
    }  
    return res;  
}  
  
int main() {  
    ios::sync_with_stdio(false);  
    cin.tie(nullptr);  
    cout.tie(nullptr);  
    ll t;  
    cin >> t;  
    while (t--) {  
        ll n, m, k, r;  
        cin >> n >> m >> k >> r;  
        vector<pair<ll, ll> > dmg(1 << n);  
        vector<pair<ll, ll> > ac(n + 1);  
        for (ll i = 1; i <= n; i++) {  
            cin >> ac[i].first >> ac[i].second;  
        }  
        ll ful = (1 << n) - 1;  
        for (ll msk = 0; msk <= ful; msk++) {  
            ll cost = 0, sum = 0;  
            for (ll i = 0; i < n; i++) {  
                if (msk & (1 << i)) {  
                    sum += ac[i+1].first;  
                    cost += ac[i+1].second;  
                }  
            }  
            if (cost > m) {  
                dmg[msk].first = -INF;  
                dmg[msk].second = cost;  
            } else {  
                dmg[msk].first = sum;  
                dmg[msk].second = cost;  
            }  
        }  
        matrix sta(ful, ful);  
        for (ll u = 0; u <= ful; u++) {  
            sta.c[0][u] = dmg[u].first;  
        }  
        matrix M(ful, ful);  
        for (ll u = 0; u <= ful; u++) {  
            for (ll v = 0; v <= ful; v++) {  
                ll cost = 0;  
                if (dmg[v].second + k*__builtin_popcountll(u & v) <= m)M.c[u][v] = dmg[v].first;  
                else M.c[u][v] = -INF;  
            }  
        }  
        matrix ans(ful, ful);  
        ans = sta*ppow(M, r-1);  
        ll res = 0;  
        for (ll u = 0; u <= ful; u++) {  
            for (ll v = 0; v <= ful; v++) {  
                res = max(res, ans.c[u][v]);  
            }  
        }  
        cout << res << '\n';  
    }  
}
```