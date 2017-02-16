


####Decimal to Binary

125 -> 1 1 1 1 1 0 1
<table><thead><th>n</th><th>remainder(n%2)</th><th>product (n/2)</th>
<tbody>
<tr><td>125</td><td>1</td><td>62</td></tr>
<tr><td>62</td><td>0</td><td>31</td></tr>
<tr><td>31</td><td>1</td><td>15</td></tr>
<tr><td>15</td><td>1</td><td>7</td></tr>
<tr><td>7</td><td>1</td><td>3</td></tr> 
<tr><td>3</td><td>1</td><td>1</td></tr>
<tr><td>1</td><td>1</td><td>0</td></tr>
</tbody>
</table>


```C#
public static List<int> decimalToBin(int n)
{
    List<int> list = new List<int>();
    while(n>0)
    {
       int rem = n%2;
       list.Add(rem);
       n = n/2;
    }
    list.Reverse();
    return list;
}
```