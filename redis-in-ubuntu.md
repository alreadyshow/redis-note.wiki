在linux中 出现 (error) NOAUTH Authentication required. 
是因为 redis 在配置中注释了 requirepass  password
只需要 输入命令 `auth password`就行了
