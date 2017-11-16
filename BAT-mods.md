# Minuit
I've made the following modifications to [`src/BCIntegrate.cxx`](https://github.com/bat/bat/blob/master/src/BCIntegrate.cxx) in order to tweak Minuit:
```c++
[+] fMinuit->Command("SET STR 2");

[-] GetParameter(i).GetRangeWidth() / 100.,
[+] GetParameter(i).GetRangeWidth() / 1000.,

[-] fMinuitArglist[1] = 0.01;
[+] fMinuitArglist[1] = 0.1;
```