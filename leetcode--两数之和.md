给定一个整数数组 nums 和一个整数目标值 target，请你在该数组中找出 和为目标值 的那 两个 整数，并返回它们的数组下标。

你可以假设每种输入只会对应一个答案。但是，数组中同一个元素不能使用两遍。

你可以按任意顺序返回答案。

 

示例 1：
```
输入：nums = [2,7,11,15], target = 9
输出：[0,1]
解释：因为 nums[0] + nums[1] == 9 ，返回 [0, 1] 。
```
示例 2：
```
输入：nums = [3,2,4], target = 6
输出：[1,2]
```
示例 3：
```
输入：nums = [3,3], target = 6
输出：[0,1]
```

提示：
```
2 <= nums.length <= 103
-109 <= nums[i] <= 109
-109 <= target <= 109
```
只会存在一个有效答案

```
class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        vector<pair<int,int>> nums1;
        for(int i=0;i<nums.size();++i){
            nums1.push_back({nums[i],i});
        }
        std::sort(nums1.begin(),nums1.end(),[](auto& a,auto& b){
            return a.first < b.first;
        });
        int i = 0,j = nums1.size()-1,cur = 0;
        while(i!=j){
            cur = nums1[i].first+nums1[j].first;
            if(cur==target){
                return vector<int>{nums1[i].second,nums1[j].second};
            }
            if(cur < target){
                i++;
            }else{
                j--;
            }
        }
        return vector<int>{0,0};
    }
};
```
