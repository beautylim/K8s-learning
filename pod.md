# 查看 pod log
```
k logs -f nginx-8d645fdb6-lhpzv -c pod中的指定容器
```
# Top 根据标签 查看所有namespace的 pod
```
 k top po -l <label key value> -A(所有ns)

```

# 扩容

```
k edit deployment nginx

k scale --replicas=3 deployment ngnix
```

# 查看pod 
```
k get pod -owide
```