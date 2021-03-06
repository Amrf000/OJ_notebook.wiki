/* 最小公倍数
描述
为什么1小时有60分钟，而不是100分钟呢？这是历史上的习惯导致。
但也并非纯粹的偶然：60是个优秀的数字，它的因子比较多。
事实上，它是1至6的每个数字的倍数。即1,2,3,4,5,6都是可以除尽60。

我们希望寻找到能除尽1至n的的每个数字的最小整数m.
输入
多组测试数据（少于500组）。
每行只有一个数n(1<=n<=100).
输出
输出相应的m。
样例输入
```
2
3
4
10
```
样例输出
```
2
6
12
2520 = 2^3 * 3^2 * 5^1 * 7^1
```
 */    
参考:
[https://hanks.pub/2013/10/23/NYOJ_517_%E6%9C%80%E5%B0%8F%E5%85%AC%E5%80%8D%E6%95%B0_%EF%BC%881-n_%E4%B8%AA%E6%95%B0%E7%9A%84%E6%9C%80%E5%B0%8F%E5%85%AC%E5%80%8D%E6%95%B0%EF%BC%8C%E5%A4%A7%E6%95%B0%EF%BC%89/](https://hanks.pub/2013/10/23/NYOJ_517_%E6%9C%80%E5%B0%8F%E5%85%AC%E5%80%8D%E6%95%B0_%EF%BC%881-n_%E4%B8%AA%E6%95%B0%E7%9A%84%E6%9C%80%E5%B0%8F%E5%85%AC%E5%80%8D%E6%95%B0%EF%BC%8C%E5%A4%A7%E6%95%B0%EF%BC%89/)   
### 大数相乘:    
（1）转换并反转，字符串转换为数字并将字序反转；  
（2）逐位相乘，结果存放在result_num[i+j]中；  
（3）处理进位，消除多余的0；   
（4）转换并反转，将计算结果转换为字符串并反转。      
[https://www.cnblogs.com/heyonggang/p/3599857.html](https://www.cnblogs.com/heyonggang/p/3599857.html)  

```
#include <iostream>
#include <string>
#include <vector>
#include <algorithm>

using namespace std;

string multiply(string num1, string num2) {
    if (num1 == "0" || num2 == "0") {
        return "0";
    }
    string ans = "0";
    int m = num1.size(), n = num2.size();
    vector<char> ret(m+n+1,'0');
    std::reverse(num1.begin(),num1.end());
    std::reverse(num2.begin(),num2.end());
    int tmp = 0;
    for(int i=0;i<m;++i){
        for(int j=0;j<n;++j){
            tmp = (num1[i]-'0')*(num2[j]-'0')+(ret[i+j]-'0');
            ret[i+1+j] = (char)((tmp/10)+(ret[i+1+j]-'0')+(int)'0');
            ret[i+j] = (char)((tmp%10)+(int)'0');
        }
    }
    bool fistzero = true;
    string ret1 = "";
    for(int i=(m+n);i>=0;--i){
        if(fistzero && ret[i]=='0'){
            continue;
        }else{
            fistzero = false;
        }
        ret1.append(1,ret[i]);
    }
    return ret1;
}

bool isPrime(int m) {
    if(m==1){
        return false;
    }
    if(m==2){
        return true;
    }
    for(int i=2;i*i<=m;++i){
        if(m%i==0){
            return false;
        }
    }
    return true;
}

bool bigGt(const string& a,const string& b){// 正整数
    int lena = a.size(),lenb = b.size();
    if(lena>lenb){
        return  true;
    }else if(lena<lenb){
        return false;
    }else{
        return a > b;//字典顺序
    }
}

string maxPower(int n,int target){
    string ret = "1",tmp = "0";
    string nStr = to_string(n);
    string targetStr = to_string(target);
    for(int i=0;;++i){
        tmp = multiply(ret,nStr);
        if(bigGt(tmp,targetStr)){
            break;
        }
        ret = tmp;
    }
    // cout << ret << endl;
    return ret;
}

string mgcd(int n){
    if(n<=2){
        return to_string(n);
    }
    string sum = "1";
    for(int i=2;i<=n;++i){
        if(isPrime(i)) {
            sum = multiply(sum , maxPower(i,n));
        }
    }
    return sum;
}

int main() {
    int n = 0;
    while(cin >> n){
        cout << mgcd(n) << endl;
    }
    return 0;
}
```