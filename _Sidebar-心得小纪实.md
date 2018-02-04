1. 在for循环中的if...else if...else if... else, 一旦i满足else if中一种情况， i就跳出if...else大box了
2.字符和数字之间的转换: int num = '3'-'0'; char three = (char)('0' + 3)
https://stackoverflow.com/questions/15598698/why-does-subtracting-0-in-c-result-in-the-number-that-the-char-is-representing
3. 二进制**每位**数上的加法： sum = carry + a[i] + b[j] //0,1,2,3
* carry = sum/2
* 存入的结果res = sum%2