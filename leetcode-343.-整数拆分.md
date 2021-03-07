https://leetcode-cn.com/problems/integer-break/  
343. 整数拆分
给定一个正整数 n，将其拆分为至少两个正整数的和，并使这些整数的乘积最大化。 返回你可以获得的最大乘积。

示例 1:
```
输入: 2
输出: 1
解释: 2 = 1 + 1, 1 × 1 = 1。
```
示例 2:
```
输入: 10
输出: 36
解释: 10 = 3 + 3 + 4, 3 × 3 × 4 = 36。
说明: 你可以假设 n 不小于 2 且不大于 58。
```

```
class Solution {
public:
    int integerBreak(int n) {
        int dp[60] = {1};
        int w[60] = {1};
        for(int i=1;i<=n-1;++i){
            w[i] = i;
        }
        for(int i=0;i<n;++i){
            for(int j=w[i];j<=n;++j){
                dp[j] = max(dp[j],dp[j-w[i]]*w[i]);
            }
        }
        return dp[n];
    }
};
```
