> Hashes are maps between string fields and string values, so they are the perfect data type to represent objects (eg: A User with a number of fields like name, surname, age, and so forth)  
哈希 是字符串值与字符串字段之间的映射  
***
1. hset  逐个创建  
`hset key filed value`  
返回值：
> 1 if a new field is created  
> 0 if a exists field is update  

***
2. hmset 连续创建  
`hmset key filed value [filed1 value filed2 value]`    
返回值：  
> Status code reply  
* 提示：  
This command **overwrites any existing fields in the hash**. If key does not exist, a new key holding a hash is created.  
***
3. hget 单个读取  
`hget key field`  
返回值：  
> Bulk reply  
* 解释：  
If the field is not found or the key does not exist, a special 'nil' value is returned.  
***
4. hgetall 获取该键的全部哈希映射  
`hgetall key `  
返回值：  
> Multi Bulk Reply  

[[images/hash.png]]  
