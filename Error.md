## python cobra.py start

* 提示: Digest::MD5 not installed; will skip file uniqueness checks.
* 解决:
```
perl -MCPAN -e "shell"
> install Digest::MD5
```

## MySQL

|Code|Reason|
|---|---|
|1146|数据表不存在，请走完[安装流程](https://github.com/wufeifei/cobra/wiki/Installation)|
|1048|字段不能为NULL|
|1045|账号密码错误|
|1044|账号密码正确，但没有权限访问该DB|
|1129|该IP请求连接过多，使用```mysqladmin flush-hosts -p```刷新|
