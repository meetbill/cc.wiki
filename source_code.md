## 源码阅读

## 1 启动

启动参数

> * flag.StringVar(&appName, "appname", "", "app name")
>   * 根据 appname 在 zk 获取此 app 信息
> * flag.StringVar(&localRegion, "local-region", "", "local region")
>   * 地域
> * flag.StringVar(&seeds, "seeds", "", "redis cluster seeds, seperate by comma")
> * flag.StringVar(&zkHosts, "zkhosts", "", "zk hosts, seperate by comma")
> * flag.StringVar(&zkService, "zkservice", "", "naming service locate zookeeper")
> * flag.IntVar(&httpPort, "http-port", 0, "http port")
> * flag.IntVar(&wsPort, "ws-port", 0, "ws port")

## zk 路径

> * controller: "/r3/app/" + appName + "/controller”
> * 配置："/r3/app/" + appName
> * 迁移任务："/r3/app/" + appname + "/migrate"
