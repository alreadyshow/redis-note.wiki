> A set is similar to a list, except it does not have a specific order and each element may only appear once. Some of the important commands in working with sets are SADD, SREM, SISMEMBER, SMEMBERS and SUNION.  

集合跟列表类似，区别就是集合中的数据没有特定的顺序，而且集合中的元素只能出现一次  
下面进入集合操作  
***
1. sadd 向集合中添加 元素  
`sadd key member`  
[[images/sadd.png]]  
返回值：  
> 1 if the new element was added  
> 0 if the element was already a member of the set
> If the key exists but does not hold a set value an error is returned.  
***
2. srem 移除集合中的成员  
`srem key member `  
[[images/srem.png]]  
返回值：  
> 1 if the new element was removed  
> 0 if the new element was not a member of the set  
> If key does not hold a set value an error is returned.  
***
3. sismember  检测集合中是否存在该成员  
`sismember key member`  
[[images/sismember.png]]  
返回值：  
> 1 if the element is a member of the set  
> 0 if the element is not a member of the set OR if the key does not exist  
> If key does not hold a set value an error is returned.   
***
4. smembers  返回集合中的所有成员  
`smembers key`  
[[images/smembers.png]]  
返回值：  
> Multi bulk reply  
> If key does not hold a set value an error is returned.   
> if key does not exist a (empty list or set) error is returned.  
***
5. sunion  连接不同集合，并返回所有成员  
`sunion key key1 ...`  
[[images/sunion.png]]  
[[images/sunion_test.png]]  
返回值：  
> Multi bulk reply, specifically the list of common elements.  
> (error) WRONGTYPE Operation against a key holding the wrong kind of value  if key does not a set.  
> if key does not exist, then this command produces the same result as SMEMBERS.  
