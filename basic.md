service network：10.96.0.0/12

pod network:10.244.0.0/16

主机节点网络： 10.0.0.0/24

# Master节点
APIServer: 结群的控制中去，提供集群中各个模块之前的数据交换
Controller-Manager：集群状态管理器，保证Podcast或其他资源达到期望值
Scheduler： 调度中心，通过调度算法将Podcast分配到最佳节点
Etcd：数据库


# Node
kubelet:管理节点上的Podcast，负责上报节点和节点上面Pod的状态
Kube-Proxy：负责个Pod之间的通信和负载均衡，将流量分到后端正确的机器上


# 核心资源

* NameSpace: 命名空间
* Pod K8s最小单元，可以为一个会多个一组容器的集合
* Deployment:无状态控制器
* StatefulSet 有状态控制器
* DaemonSet 守护进程控制器
* Service 逻辑上的一组Pod，用于集群服务通信
* Ingress 集群服务入口，通过域名发布服务
* ConfigMap: K8s配置管理
* Secret K8s加密数据管理


Pod 创建流程：
1. CLI 发送请求给API server
2. API server把数据存到ETCd
3. scheduler 监听API server 经过计算确定将pod 部署在某个node， 将决定反馈给API server
4. API server 将请求发送给节点的kubelet 
5. Kubelet 通过CRI-XX 服务调用容器引擎（containerd）去创建容器