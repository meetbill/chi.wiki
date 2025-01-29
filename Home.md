Welcome to the chi wiki!
> go 环境(1.17)
```
(1) 下载
下载地址：https://golang.google.cn/dl/
        https://go.dev/dl/
包：go1.17.5.linux-amd64.tar.gz
> tar -zxvf go1.17.5.linux-amd64.tar.gz
> mkdir -p ~/sdk/
> mv go ~/sdk/go1.17

(2) 设置环境变量
建议把 go 本身安装在 ~/sdk/ 目录下，如 ~/sdk/go1.17。
先设置环境变量（建议写入到 ~/.bash_profile 文件 )

> export PATH=$PATH:$HOME/sdk/go1.17/bin
```
> go 环境(1.18)
```
(1) 下载
下载地址：https://golang.google.cn/dl/
包：go1.18.3.linux-amd64.tar.gz
> tar -zxvf go1.18.3.linux-amd64.tar.gz
> mkdir -p ~/sdk/
> mv go ~/sdk/go1.18

(2) 设置环境变量
建议把 go 本身安装在 ~/sdk/ 目录下，如 ~/sdk/go1.18。
先设置环境变量（建议写入到 ~/.bash_profile 文件 )

> export PATH=$PATH:$HOME/sdk/go1.18/bin
```




> 项目初始化
```
$ project_name="chi_demo"
$ mkdir ${project_name}
$ cd ${project_name}

$ mkdir -p github.com/meetbill/${project_name}
$ cd github.com/meetbill/${project_name}
$ go mod init  github.com/meetbill/${project_name}
```

> Redis
```
https://github.com/go-redis/redis
```

# 他山之石
https://github.com/gin-gonic/gin