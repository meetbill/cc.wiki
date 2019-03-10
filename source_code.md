## 源码阅读
<!-- vim-markdown-toc GFM -->

* [1 启动](#1-启动)
* [2 zk 路径](#2-zk-路径)
* [3 日志](#3-日志)
    * [3.1 日常 Cluster leader 日志](#31-日常-cluster-leader-日志)
    * [3.2 进行切换主实例](#32-进行切换主实例)

<!-- vim-markdown-toc -->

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

## 2 zk 路径

> * controller: "/r3/app/" + appName + "/controller”
> * 配置："/r3/app/" + appName
> * 迁移任务："/r3/app/" + appname + "/migrate"

## 3 日志

### 3.1 日常 Cluster leader 日志

```
I0309 21:26:32.771100 23591 leader.go:30] Total controllers 9
I0309 21:26:32.771123 23591 meta.go:249] Check leaders, err: <nil>
I0309 21:26:32.835072 23591 log.go:39] [OP] Command: MergeSeedsCommand, Event:Start
I0309 21:26:32.835375 23591 log.go:39] [OP] Command: MergeSeedsCommand, Event:End
I0309 21:26:35.751155 23591 log.go:39] [OP] Command: MergeSeedsCommand, Event:Start
I0309 21:26:35.751937 23591 log.go:39] [OP] Command: MergeSeedsCommand, Event:End
I0309 21:26:36.737914 23591 log.go:39] [OP] Command: MergeSeedsCommand, Event:Start
I0309 21:26:36.738800 23591 log.go:39] [OP] Command: MergeSeedsCommand, Event:End
I0309 21:26:37.738747 23591 migrate_manager.go:92] Check new migrate task, task queue length: 0
I0309 21:26:42.738729 23591 report.go:91] ClusterLeader:cc_bj_0000000126, RegionLeader:cc_bj_0000000126
I0309 21:26:42.738729 23591 migrate_manager.go:92] Check new migrate task, task queue length: 0
I0309 21:26:47.738736 23591 migrate_manager.go:92] Check new migrate task, task queue length: 0
I0309 21:26:52.738735 23591 report.go:91] ClusterLeader:cc_bj_0000000126, RegionLeader:cc_bj_0000000126
I0309 21:26:52.738735 23591 migrate_manager.go:92] Check new migrate task, task queue length: 0
I0309 21:26:57.738734 23591 migrate_manager.go:92] Check new migrate task, task queue length: 0
I0309 21:27:02.738737 23591 report.go:91] ClusterLeader:cc_bj_0000000126, RegionLeader:cc_bj_0000000126
I0309 21:27:02.738737 23591 migrate_manager.go:92] Check new migrate task, task queue length: 0
I0309 21:27:07.738744 23591 migrate_manager.go:92] Check new migrate task, task queue length: 0
I0309 21:27:12.738743 23591 migrate_manager.go:92] Check new migrate task, task queue length: 0
I0309 21:27:12.738754 23591 report.go:91] ClusterLeader:cc_bj_0000000126, RegionLeader:cc_bj_0000000126
I0309 21:27:17.738750 23591 migrate_manager.go:92] Check new migrate task, task queue length: 0
I0309 21:27:22.738751 23591 report.go:91] ClusterLeader:cc_bj_0000000126, RegionLeader:cc_bj_0000000126
I0309 21:27:22.738750 23591 migrate_manager.go:92] Check new migrate task, task queue length: 0
I0309 21:27:27.738739 23591 migrate_manager.go:92] Check new migrate task, task queue length: 0
I0309 21:27:32.738729 23591 report.go:91] ClusterLeader:cc_bj_0000000126, RegionLeader:cc_bj_0000000126
I0309 21:27:32.738724 23591 migrate_manager.go:92] Check new migrate task, task queue length: 0
```
### 3.2 进行切换主实例

其中 IP1:PORT1 为旧 Master 实例，IP2:PORT2 为新 Master 实例
```
I0309 21:34:48.479503 23591 log.go:47] [E] [IP1:PORT1] Failover request done, new master 8703bdc7b7025c43a57e3971da9f6bb0084f5618(IP2:PORT2).
I0309 21:34:57.055393 23591 log.go:47] [E] [IP1:PORT1] New master 8703bdc7b7025c43a57e3971da9f6bb0084f5618(IP2:PORT2) role change success
I0309 21:34:57.055429 23591 log.go:47] [E] [IP1:PORT1] Leave WAIT_FAILOVER_END state
I0309 21:34:57.091579 23591 log.go:47] [E] [IP1:PORT1] Enter OFFLINE state
```
