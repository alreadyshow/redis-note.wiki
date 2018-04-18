> Sets are a very handy data type, but as they are unsorted they don't work well for a number of problems. This is why Redis 1.2 introduced Sorted Sets.  

> A sorted set is similar to a regular set, but now each value has an associated score. This score is used to sort the elements in the set.  
与无序集合相对应的有序集合  
***
1. zadd  添加有序集合  
`zadd key score member [score member]`  
[[images/zadd.png]]  
返回值：  
> 1 if the new element was added  
> 0 if the element was already a member of the sorted set and the score was updated  
> error if key does not hold a set value  
***
2. zrange  列出对应范围的集合成员  用法类似 lrange  
`zrange key start end `  
返回值：  
> Multi bulk reply  
> error if key does not hold a set value  
