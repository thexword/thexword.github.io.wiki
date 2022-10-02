解决办法：通过修改hosts解决此问题。
查询真实IP

在[https://www.ipaddress.com/](https://www.blogger.com/blog/post/edit/6156948649504557105/6298629442357144501#)查询raw.githubusercontent.com的真实IP。

修改hosts
sudo vim /etc/hosts

添加如下内容：

140.82.112.4 github.com
185.199.110.133 raw.githubusercontent.com
199.232.69.194 github.global.ssl.fastly.net