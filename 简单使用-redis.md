redis 是一种非关系型数据储存形式  
主要通过 key-value 形式进行储存  
设置 key 和 value  
`set key "value"` `=> OK`  
获取 key 对应的 value  
`get key` `=> value`  
删除 key value  
`del key` `=> (integer) 1` 
此时 get 会得到 `=> (nil)`  
***
1. 那么我们试试再次删除会返回什么？ 
`del key` `=> (integer) 0`  
经过测试，再次删除还是这个结果返回。并没有报错。不知道什么原理，留待以后解决 ***  
***
2. 我们再次测试下相同 keyname 设置不同 value 会出现什么结果？
`set key "num1"`  `=> ok`  
`set key "num2"`  `=> ok`  
两次设置都返回成功，那么我们看看调用的时候的返回结果  
`get key `  `=> "num2"`  
由此可以看出，当我们想要储存数据时，如果 keyname 相同则会覆盖前一个操作的 value  
那么如果我们操作的数据较多，不确定 keyname 是否已经存在该如何操作？  
redis 提供了 setnx (means SET-if-not-exists) 我们来测试一下  
`setnx aa "num3"`  `=> (integer) 0 `  
这次还是返回 0 (猜测 0 == false) 说明这次操作不成功。此时的 get 值为 `=> "num2"`  
已经解决判断 keyname 是否存在的问题   
***
3. incr 自增 to atomically increment a number stored at a given key  
老规矩测试  
`set num "1"` `=> ok`  
`incr num` `=> (integer) 2`  
`get num ` `=> "2"`  
`incr num` `=> (integer) 3`  
`get num ` `=> "3"`  
数字没有问题，那么我们来试试 string  
`set str "a"`  `=> ok`  
`incr str`  `=> (error) ERR value is not an integer or out of range `  
(证明 0 != false 接着上文) 提示 value 不是一个整型
[[images/incr.png]]
***
4. expire 自动删除  a key should only exist for a certain length of time.  
   ttl             returns the number of seconds until it will be deleted.

`set exist "yes"`  
`expire exist 120`  `=> (integer) 1`  
此时我们给一个不存在的 keyname 设置一下
`expire dd 120 `  `=> (integer) 0 `  
  
expire 返回值  
1 if the timeout was set.  
0 if key does not exist or the timeout could not be set.  
  
`ttl exist`  `=> (integer) 34`  已存在的 keyname 且关联 expire  
`ttl dd `  `=> (integer) -2`  不存在的 keyname  
`ttl num`  `=> (integer) -1`  已存在 keyname 未关联 expire  
  
官方解释  
returns the remaining time to live in seconds of a key that has an EXPIRE set.If the key does not have an associated  expire, -1 is returned. If the key does not exist, -2 is returned.  
