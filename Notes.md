#### Get Digit from Int
```
617
617 % 10 = 7
617 / 10 = 61

61 % 10 = 1
60 / 10 = 6

6 % 10 = 6
6 / 10 = 0

6 * 10 = 60
total = 60 + 1
61 * 10 = 610
total = 610 + 7
```

```Java
// String to num
while(i < s.length() && s.charAt(i) >= '0' && s.charAt(i) <= '9'){
	num = 10 * num + (s.charAt(i)-'0');
	++i;
}
```
#### Length of Digit
```py
digits = int(math.log10(n))+1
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

# OS
* registers, special purpose registers (cache)
* processor -> cache -> main memory

######Direct Memory Access

> Hardware mechanism
 * I / O device transfers large block of data to / from memory without using the processor

######Components of third generation computer
* Processor, Main memory
* I / O Devices
 * Accessed over bus
 * Operate concurrently with processor
 * Can be memory-mapped or port-mapped
 * Can use DMA
 * Employ interrupts

* Interrupt mechanism
 * Informs processor when I / O completes
 * Permits asynchronous device operation

* C uses four memory areas: text, data, bss, and stack segments
 * Multiple concurrent computations
 * Can share text, data, and bss
 * Cannot share stack
######Endianness

> refers to the order of the bytes
 * Little Endian stores least-significant byte at lowest address (microprocessors)
 * Big Endian stores most-significant byte at lowest address (network byte-order)