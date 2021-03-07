https://leetcode-cn.com/problems/minimum-number-of-refueling-stops/
```
#include <algorithm>
using namespace std;

class Solution {
public:
    struct cmp{
        bool operator()(int a,int b){
            return a < b;
        }
    };
    int minRefuelStops(int target, int startFuel, vector<vector<int>>& stations) {
        stations.push_back(vector<int>{target,0});
        priority_queue<int,vector<int>,cmp> que;
        std::sort(stations.begin(),stations.end(),[](auto& a,auto&b){
            return a[0] < b[0];
        });
        //cout << stations[0][0] << " " << stations[0][1] << endl;
        int distance = 0,ans = 0,len = stations.size();
        for(int i=0;i<len;++i){
            distance = stations[i][0] - (i>0?stations[i-1][0]:0);
            //cout << startFuel << "-" << distance <<"-"<< stations[i][0] << endl; 
            if(startFuel>=distance){
                startFuel -= distance;
                //cout << "push"<< stations[i][1] << endl;
                if(stations[i][1]>0){
                    que.push(stations[i][1]);
                }
            }else{
                if(que.size()<=0){
                    return -1;
                }
                //cout << "push"<< stations[i][1] << endl;
                bool find = false;
                while(que.size()>0){
                    int oils = que.top();
                    //cout << oils << " ";
                    que.pop();
                    ans++;
                    startFuel += oils;
                    if(startFuel>=distance){
                        startFuel -= distance;
                        find = true;
                        break;
                    }
                }
                if(stations[i][1]>0){
                    que.push(stations[i][1]); // 注意这个push的位置
                }
                if(!find){
                    return -1;
                }
            }
        }
        return ans;
    }
};
```