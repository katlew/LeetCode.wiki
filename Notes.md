#### Get Digit from Int
```
617
617 % 10 = 7
617 / 10 = 61

61 % 10 = 1
60 / 10 = 6

6 % 10 = 6
6 / 10 = 0
```
#### Length of Digit
```java
int length = (int)(Math.log10(n)+1);
```
##### isPrime
```py
for( 2 - sqrt(n) )
 see if any are divisible, return false
```

#####  % num = divide is itself and not 0
```py
((num-1) % divide) + 1
```

|  | Combination | Permutation | 
|---|---|---
| Order Matters | No | Yes |

### Big O
* Recursion - O(branches ^ depth)

> 2 branches per call, go as deep as N - O(2^N)