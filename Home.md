## Docker 涉及知识点

Kubernetes容器集群管理， 日志格式化与收集，

## 常用docker应用与技巧

## 日志收集

### fluentd

使用docker运行一个日志收集服务：

```
docker pull fluent/fluentd
```
项目更新
如何更新正在运行的项目容器,在更新了docker-compose.yaml里面的image的版本后，需要重启某个服务，可以通过命令
docker-compose up -d --no-deps --build <service_name>