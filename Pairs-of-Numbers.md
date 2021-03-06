/* Pairs of Numbers
题目描述
Let's assume that we have a pair of numbers (a,b). We can get a new pair (a+b,b) or (a,a+b) from the given pair in a single step.

Let the initial pair of numbers be (1,1). Your task is to find number k, that is,
 the least number of steps needed to transform (1,1) into the pair where at least one number equals n.

解答要求时间限制：1000ms, 内存限制：64MB
输入
The input contains the only integer n (1 ≤ n ≤ 106).Process to the end of file.

输出
Print the only integer k.

 输入样例1:
```
 5
 1
```

输出样例1:
```
 3
 0
```
 */

```
#include <iostream>
#include <cmath>
using namespace std;

int ans = 0;
void dfs(std::pair<int,int> a,int level){
    if(a.first<=0 || a.second<=0){
        return;
    }
    if(a.first==1 && a.second==1){
        ans = level;
        return;
    }
    if(a.first>a.second){
        swap(a.first,a.second);
    }
    dfs({a.first,a.second-a.first},level+1);
}

int main() {
    int n = 0;
    while(cin >> n){
        int ans1 = INT_MAX;
        for(int i=1;i<=n;++i){
            dfs({i,n},0);
            ans1 = min(ans1,ans);
        }
        cout << ans1 << endl;
    }
    return 0;
}
```