https://blog.csdn.net/HJS1453100406/article/details/106677188


```
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

string sum(string a,string b) {
    std::reverse(a.begin(),a.end());
    std::reverse(b.begin(),b.end());
    int lena = a.size(),lenb = b.size();
    int ta = 0,tb = 0,tc = 0;
    string ret = "";
    for(int i=0;;++i){
        ta = 0;
        if(i<lena){
            ta = a[i]-'0';
        }
        tb = 0;
        if(i<lenb){
            tb = b[i]-'0';
        }
        if(i>=lena && i>=lenb && tc==0){
            break;
        }
        tc = tc + ta + tb;
        ret.push_back(tc%10+'0');
        tc = tc/10;
    }
    if(ret.size()<=0){
        return "0";
    }
    std::reverse(ret.begin(),ret.end());
    return ret;
}

int main() {
    int n = 0;
    cin >> n;
    string a = "",b = "";
    string tmp = "";
    for(int i=0;i<n;++i){
        cin >> a >> b;
        tmp = sum(a,b);
        cout << "Case "<<(i+1)<<":"<<endl;
        cout << a << " + " << b << " = " << tmp;
        if(i!=(n-1)){
            cout << endl;
        }
    }
    return 0;
}

```