redis 不仅有前面的简单操作，同样支持一些更为复杂的数据结构  

list是一系列有序值的组合

**list 操作**

1. rpush/lpush  向 list 右/左 添加 value  
`rpush name "li"`  `=> (integer) 1`  
`rpush name "wang"`  `=> (integer) 2`  
`lpush name "zhang"`  `=> (integer) 3`  
返回无误  
如果我们对一个非 list 对象进行操作  
`set ll "li"`  
`rpush ll "wang"`  `=> (error) WRONGTYPE Operation against a key holding the wrong kind of value`  
redis 会告诉我们 操作类型 错误  
***
2. lrange  
用法 `lrange name 0 1  (larang leyname start end)  `
范围值从 0 开始为第一位  
接受负整型 -1 为到数第一位  
测试  
`lrange name -3 -1 => 1) "zhang" 2) "li" 3) "wang" `  
`lrange name -2 -1 => 1) "li" 2) "wang" `  
`lrange name 0 2 => 1) "zhang" 2) "li" 3) "wang" `  
`lrange name -1 -3 => (empty list or set) `  
官方注解  
> LRANGE key start end
> TIME COMPLEXITY: O(n) (with n being the length of the range)  

> DESCRIPTION: Return the specified elements of the list stored at the specified key. Start and end are zero-based indexes. 0 is the first element of the list (the list head), 1 the next element and so on.

> For example LRANGE foobar 0 2 will return the first three elements of the list.

> start and end can also be negative numbers indicating offsets from the end of the list. For example -1 is the last element of the list, -2 the penultimate element and so on.

> Indexes out of range will not produce an error: if start is over the end of the list, or start > end, an empty list is returned. If end is over the end of the list Redis will threat it just like the last element of the list.

> RETURN VALUE: A multi bulk reply of a list of elements in the specified range.
***
3. llen 返回 list 长度 (returns the current length of the list)
`llen name => (integer) 3`  
测试不存在的 list  
`llen jkl => (integer) 0`  
测试一个 非list  
`set jkl "a"` `llen jkl => (error) WRONGTYPE Operation against a key holding the wrong kind of value`  
***
4. lpop/rpop  移除最 左/右 的元素
当前 list 为 test ：a,b,c,d
`lpop test => "a" `  
`rpop test => "d"`  
`llen test => (integer) 2`  


