**C. Creating Keys for StORages Has Become My Main Skill**

题意：用构造个数，使他们的或为x的同时MEX最大化

根据操作的性质，观察x的二进制位，注意到：
1、当x对应的位为0时，构造的所有数的这一位也必须是0
2、当x对应的位为1时，构造的数中至少存在一个该位为1
又因为我们要尽量让MEX尽可能大，我们可以在前n-1个数里，在不违反条件1的前提下，构造一个尽可能大的，从0开始的每次递增1的序列。

之后你会遇到两种情况
1、前n-1个数可以在不违反条件1的情况下按1的步长从0开始构造
此时第n个数若可以与前n-1个数借上，使得整个数组或为x，那么我们就接上
如果不能，那我们就直接输出x
2、还没到n-1，就不能连续了
注意到MEX不可能更大了，我们直接break即可，之后每一个数都填x
```cpp
#include<iostream>  
using namespace std;  
using ll = long long;  
//idealize持续保持备战ICPC丨 2026/11/12 19:02  
int main() {  
    ios::sync_with_stdio(false);  
    cin.tie(nullptr);  
    cout.tie(nullptr);  
    ll t;  
    cin >> t;  
    while (t--) {  
        ll n, x;  
        cin >> n >> x;  
        ll now = 0, cnt = n;  
        for (ll i = 0; i < n - 1; i++) {  
            if ((i | x) != x) break;  
            cout << i << " ";  
            cnt--;  
            now |= i;  
        }  
        if ((now | n - 1) == x) {  
            cout << n - 1 << " ";  
            cnt--;  
        }  
        while (cnt--) {  
            cout << x << " ";  
        }  
        cout << '\n';  
    }  
}
```

**D. For Wizards, the Exam Is Easy, but I Couldn't Handle It**

题意：选择两个数 𝑙 和 𝑟并将从 𝑙 到 𝑟 的子数组循环左移一个位置，使数组逆序对最小

注意到  $1≤n≤2000$，发现$O(n^2)$的时间复杂度是允许的，我们可以尝试固定每一个$l$，去枚举每一个对应的$r$

我们注意到将$(l,r)$内的元素循环左移一次，等价于把$a_r$放到$a_l$左边，发现我们只需要计算$a_r$这一次移动的影响即可。可以直接枚举$[l,r-1]$内的元素，用$a_r$来比较大小，计算增加的和减少的逆序对，维护一下减少最多的$(l,r)$。

输出最大的$(l,r)$即可
```cpp
#include<iostream>  
#include <vector>  
using namespace std;  
using ll = long long;  
//idealize持续保持备战ICPC丨 2026/11/12 19:17  
int main() {  
    ios::sync_with_stdio(false);  
    cin.tie(nullptr);  
    cout.tie(nullptr);  
    ll t;  
    cin >> t;  
    while (t--) {  
        ll n;  
        cin >> n;  
        vector<ll> a(n + 1);  
        for (ll i = 1; i <= n; i++) {  
            cin >> a[i];  
        }  
        ll l = 1, r = 1,m = 0;  
        for (ll i = 1; i <= n; i++) {  
            ll cnt = 0;  
            for (ll j = i + 1; j <= n; j++) {  
                if (a[j] < a[i])cnt++;  
                else if (a[j] > a[i])cnt--;  
                if (cnt > m) {  
                    m = cnt;  
                    l = i;r=j;  
                }  
            }  
        }  
        cout << l << ' ' << r << '\n';  
    }  
}
```

**E. Do You Love Your Hero and His Two-Hit Multi-Target Attacks?**

题意：在不同整数坐标上放置 $0 \leqslant n \leqslant 500$ 根法杖，使得恰好有 $k$ 对 $(i, j)$ 满足 $1 \leqslant i < j \leqslant n$ 且 $\rho(i, j) = d(i, j)$。$\rho(a, b) = \sqrt{(x_a - x_b)^2 + (y_a - y_b)^2}$， $d(a, b) = |x_a - x_b| + |y_a - y_b|$

注意到这题的两个距离一个是【直线距离】，另一个是【横坐标距离+纵坐标距离】，他们相等就是指这两个点共线而已

草稿纸上模拟一下，如果在一条直线上不断加点：
1、第1个点贡献是0
2、第2个点贡献是1
3、第3个点贡献是2
4、第4个点贡献是3
......
联想到等差数列求和，一条直线上有n个点，这条直线的贡献就是等差数列求和，$S_n = na_1 + n(n-1)d/2$，化简得到 $贡献_{直线x} = (n^2+n)/2$
我们可以开很多条互不相干的直线，然后从大到小贪心每条直线的贡献即可

可以证明
$存在n1+n2+n3+...=n<=500 使得 (n_1^2+n_1)/2 + (n_2^2+n_2)/2 + (n_3^2+n_3)/2... = k <= 10^5$
这里不展开证明，可以自己证明一下

那么我们有了每条直线上的点的数量，然后按照题目要求的方法从任意位置开始输出即可，注意一定不要交叉了
```cpp
#include<iostream>  
#include <vector>  
using namespace std;  
using ll = long long;  
//idealize持续保持备战ICPC丨 2026/11/12 19:26  
ll dcqh(ll n) {  
    return (n * n + n) / 2;  
}  
  
int main() {  
    ios::sync_with_stdio(false);  
    cin.tie(nullptr);  
    cout.tie(nullptr);  
    ll t;  
    cin >> t;  
    while (t--) {  
        ll k;  
        cin >> k;  
        vector<ll> ans(1, 0);  
        ll top = 0, sum = k, maz = 0;  
        while (sum > 0) {  
            while (dcqh(ans[top] + 1) <= sum) {  
                ans[top]++;  
            }  
            sum -= dcqh(ans[top]);  
            ans.push_back(0);  
            top++;  
        }  
        ll mz = 0;  
        for (ll i = 0; i < ans.size(); i++) {  
            if (ans[i] == 0) break;  
            mz += ans[i] + 1;  
        }  
        cout << mz << '\n';  
        ll x = 0, y = 0;  
        for (ll i = 0; i < ans.size(); i++) {  
            if (ans[i] == 0) break;  
            for (ll j = 1; j <= ans[i] + 1; j++) {  
                cout << ++x << " " << y << " " << '\n';  
            }  
            x+=500;  
            y+=500;  
        }  
        cout << endl;  
    }  
}
```
