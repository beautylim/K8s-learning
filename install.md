# VMware Workstation

download workstation pro

# Ubuntu 24.04 ISO prepare
Download to local

# Create VM with 2C 4G 50G

## 第一步：基础系统配置


```shell
# dns
223.5.5.5,8.8.8.8

sudo vi /etc/ssh/sshd_config
PermitRootLogin yes

sudo systemctl restart ssh

# 1. 关闭swap (Kubernetes要求必须关闭)
sudo swapoff -a
# 永久关闭: 编辑 /etc/fstab, 注释掉包含 'swap' 的行

# 2. 加载内核模块
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# 3. 配置网络参数
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system

```
## 第二步：安装容器运行时 (Containerd)

```shell
# 安装 containerd
sudo apt-get update && sudo apt-get install -y containerd  # Ubuntu
# sudo yum install -y containerd.io                       # CentOS

# 生成默认配置文件并修改cgroup驱动为systemd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

# 确保这些配置存在 /etc/containerd/config.toml
# 原来的是：
# sandbox = "registry.k8s.io/pause:3.9"

# 改为（注意版本号要匹配 kubelet 需要的版本）：
sandbox = "registry.aliyuncs.com/google_containers/pause:3.10.1"
[plugins."io.containerd.grpc.v1.cri".registry.mirrors]
  [plugins."io.containerd.grpc.v1.cri".registry.mirrors."registry.k8s.io"]
    endpoint = ["https://registry.cn-hangzhou.aliyuncs.com/google_containers"]
  [plugins."io.containerd.grpc.v1.cri".registry.mirrors."docker.io"]
    endpoint = ["https://docker.m.daocloud.io"]
# 重启 containerd
sudo systemctl restart containerd
sudo systemctl enable containerd
```
## 第三步：安装Kubernetes组件 (kubeadm, kubelet, kubectl)


```shell
# 添加Kubernetes官方源 (以Ubuntu为例)
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gpg
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.35/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.35/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

# 安装kubeadm, kubelet, kubectl (锁定版本)
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```
## 第四步：初始化集群 (仅在控制平面节点执行)


```shell
# 清理之前的失败尝试
sudo kubeadm reset -f

# 初始化集群，指定Pod网络CIDR，只需要master node
sudo kubeadm init --pod-network-cidr=10.244.0.0/16 --image-repository=registry.cn-hangzhou.aliyuncs.com/google_containers

# 配置kubectl
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```



## 第五步：加入工作节点


1. 在控制平面节点初始化成功后，终端会输出一个 kubeadm join ... 的命令，请完整复制它。

2. 登录到每一台工作节点的虚拟机，粘贴并运行这个命令，将其加入集群。

```shell
kubeadm join 192.168.162.130:6443 --token yy1ddf.8p21s08wey816h9q \
        --discovery-token-ca-cert-hash sha256:f8f5bcbd178684aaa60c45ded20ec1bcbc4cd12da550909e7de543ba1f02b412
```
```

## 第六步：master 安装CNI网络插件

``` shell
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml

```

## 第六步：单独部署VM ，安装Harbor镜像仓库

### 下载Docker 和 harbor
```bash
curl -fsSL https://mirrors.aliyun.com/docker-ce/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://mirrors.aliyun.com/docker-ce/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# 1. 下载最新版离线安装包 (从 GitHub Releases 获取最新版本号)
wget https://github.com/goharbor/harbor/releases/download/v2.10.0/harbor-offline-installer-v2.10.0.tgz
tar xvf harbor-offline-installer-v2.10.0.tgz
cd harbor

# 2. 复制并编辑配置文件
cp harbor.yml.tmpl harbor.yml
vi harbor.yml
```

### 生成证书
```
# 在 Harbor VM 上创建证书目录
mkdir -p ~/certs
cd ~/certs

# 生成 CA 私钥和证书, 要带上所有k8s节点的ip
openssl genrsa -out ca.key 4096
openssl req -x509 -new -nodes -sha512 -days 3650   -subj "/C=CN/ST=Beijing/L=Beijing/O=example/OU=Personal/CN=192.168.162.133"   -addext "subjectAltName = IP:192.168.162.130,IP:192.168.162.131,IP:192.168.162.132,IP:192.168.162.133"   -key ca.key   -out ca.crt

# 生成服务器私钥和证书签名请求
openssl genrsa -out harbor.key 4096
openssl req -sha512 -new \
  -subj "/C=CN/ST=Beijing/L=Beijing/O=example/OU=Personal/CN=192.168.162.133" \
  -key harbor.key -out harbor.csr

# 生成证书
openssl x509 -req -sha512 -days 3650 \
  -extfile <(printf "subjectAltName=IP:192.168.162.133") \
  -CA ca.crt -CAkey ca.key -CAcreateserial \
  -in harbor.csr -out harbor.crt
```

### 修改harbor.yml
在 harbor.yml 中，有几个必须修改的关键配置项：

hostname: 填写你虚拟机的 IP地址 或 域名（例如：192.168.1.100 或 registry.mycompany.com）。如果将来K8s节点通过IP访问，这里就填IP。

```
# 注释或删除 HTTP 端口配置（或保留作为重定向）
# http:
#   port: 80

# 启用 HTTPS 配置
https:
  port: 443
  certificate: /root/certs/harbor.crt
  private_key: /root/certs/harbor.key
```

### 配置docker 证书
```
# 创建证书目录并复制 CA 证书
sudo mkdir -p /etc/docker/certs.d/192.168.162.133:443
sudo cp ~/certs/ca.crt /etc/docker/certs.d/192.168.162.133:443/
sudo cp ~/certs/harbor.crt /etc/docker/certs.d/192.168.162.133:443/harbor.cert
sudo cp ~/certs/harbor.key /etc/docker/certs.d/192.168.162.133:443/
```


### 重启 Docker
```
sudo systemctl restart docker
```

### 启动Harbor
在harbor.yml所在目录下，运行安装脚本：

```bash
sudo ./install.sh
```
安装脚本会自动拉取Docker镜像并启动所有Harbor服务。看到类似 "Harbor has been installed and started successfully" 的提示，就说明安装成功了

### 验证成功
```
// 返回401 表示成功
curl https://192.168.162.133:443

// 全部都healthy表示成功
sudo docker compose ps -a
```

## 第七步 创建HelloWorld 镜像在harbor仓库

### 登录（现在使用 HTTPS）
```
docker login 192.168.162.133:443
```

### 使用Dockerfile 生成镜像

单独创建helloworld 目录，并创建Dockerfile
```
FROM alpine:latest
CMD ["echo", "Hello from my Harbor!"]
```

```
sudo docker build -t 192.168.162.133:443/cka-test/helloworld:latest -f Dockerfile .
```

### 创建项目

用curl创建项目
```
curl -k -u "admin:Harbor12345" -X POST \
  "https://192.168.162.133:443/api/v2.0/projects" \
  -H "Content-Type: application/json" \
  -d '{"project_name": "cka-test", "public": true}'
```
或者登录到https://192.168.162.133:443，界面操作

### push到仓库

```
sudo docker push 192.168.162.133:443/cka-test/helloworld:latest
```

也可以先拉去官方镜像，在push到本地仓库
```
docker pull nginx:latest

docker tag nginx:latest 192.168.162.133:443/cka-test/nginx:latest

```

## 第八步 配置其他节点，连接harbor仓库

### 获取harbor ca.cert

```
sudo mkdir -p /etc/containerd/certs.d/192.168.162.133:443

cd /etc/containerd/certs.d/192.168.162.133:443

sudo scp min@192.168.162.133:/home/min/certs/ca.crt ./

sudo cp /etc/containerd/certs.d/192.168.162.133:443/ca.crt /usr/local/share/ca-certificates/harbor-ca.crt

sudo update-ca-certificates --verbose

sudo systemctl restart containerd

```
### 测试拉取 Harbor 中的镜像
```
sudo ctr image pull --user admin:Harbor12345 192.168.162.133:443/cka-test/helloworld:latest

```
# 查看拉取到的镜像
```
sudo ctr image ls
```

## 第九步 安装Metrics-Server 在master node

metrics-server 是 Kubernetes 的监控组件，为 kubectl top 和 HPA（Horizontal Pod Autoscaler）提供资源指标数据。在 CKA 考试中，kubectl top 命令是常考内容，因此安装 metrics-server 也是必须掌握的技能。

### 下载部署文件

```
wget https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

```

### 修改部署文件

```yaml
containers:
- name: metrics-server
  args:
  - --cert-dir=/tmp
  - --secure-port=10250
  - --kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname
  - --kubelet-use-node-status-port
  - --metric-resolution=15s
  - --kubelet-insecure-tls   # 添加这一行
```

```bash
# 原地址：
# image: k8s.gcr.io/metrics-server/metrics-server:v0.6.4

# 替换为：
image: registry.aliyuncs.com/google_containers/metrics-server:v0.6.4 #这个version保持原有的
```

### 部署到集群
```
kubectl apply -f components.yaml

```

### 验证安装

```bash
kubectl get pod -n kube-system | grep metrics-server

# 期望输出metrics-server-xxxxxxxxxx-xxxxx   1/1     Running   0          1m

```

### 检查 Metrics API 是否可用
```bash
kubectl get --raw /apis/metrics.k8s.io/v1beta1 | jq
如果返回 API 资源列表，说明注册成功。
```
### 测试 kubectl top 命令
```bash
# 查看节点资源使用
kubectl top nodes
```

### 查看所有命名空间的 Pod 资源使用
```
kubectl top pods -A
正常输出示例：

text
NAME     CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%   
master   94m          4%     1314Mi          34%       
node1    44m          2%     701Mi           18%       
node2    38m          1%     784Mi           20%
```

-- 考试相关：CKA 真题中可能会要求你找出 CPU 使用最高的 Pod，这需要 kubectl top 配合 --sort-by 等参数使用。

## 第十步 安装Dashboard

### 创建pod
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml

# 等pod运行
kubectl get pods -n kubernetes-dashboard

```

### 创建访问用户
Dashboard 默认权限很低，需要创建一个管理员 ServiceAccount 并绑定 cluster-admin 角色。

创建 dashboard-admin.yaml：
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: admin-user
  namespace: kubernetes-dashboard
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: admin-user
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: ServiceAccount
  name: admin-user
  namespace: kubernetes-dashboard
```

应用配置
```bash
kubectl apply -f dashboard-admin.yaml
```

### 更改

```bash
kubectl edit svc -n kubernetes-dashboard kubernetes-dashboard

将ClusterIP 改成NodePort
```

### 获取Token

```bash
kubectl -n kubernetes-dashboard create token admin-user
```

### 登录
获取port
```
kubectl get svc -n kubernetes-dashboard
```
打开
```
https://{任何node-ip}:{port}
```
选择token登录，粘贴token，点击登录

## 安装Ingress Controller

```
# 添加官方仓库
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx

# 更新仓库
helm repo update

helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx --create-namespace \
  --set controller.service.type=NodePort

# 查看 Pod 状态（应该显示 Running）
kubectl get pods -n ingress-nginx

# 查看 Service 类型（Type 应为 LoadBalancer 或 NodePort）
kubectl get svc -n ingress-nginx

```