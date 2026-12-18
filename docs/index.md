# Kestra 计算巢部署文档

## 服务说明

Kestra 是一款开源的事件驱动编排平台，用声明式 YAML 把定时任务、数据管道、脚本与 API 编排成可观测、可重试的工作流，自带 Web 控制台与 REST API。

本计算巢服务采用单机 ECS 部署，ECS 镜像内已预置 Docker 运行环境，服务由两个容器组成：`kestra/kestra:v2.1.0`（应用）与 `postgres:18`（元数据存储），数据库仅容器间访问，不对外暴露端口。

访问入口为实例公网 IP 的 8080 端口。服务自带鉴权：使用部署时填写的**管理员邮箱**与**管理员密码**登录。

> 本服务由社区打包部署，并非 Kestra 官方发行版，Kestra 商标归其各自所有者所有。

## 计费说明

通过此服务模板构建服务不产生费用。用户部署服务实例时，资源费用主要涉及：

- ECS 实例规格（最低 4 vCPU、16 GiB 内存）
- 系统盘容量（模板固定 200 GiB ESSD）
- 公网带宽（模板固定 5 Mbps）

计费方式支持按量付费和包年包月，预估费用会在部署前实时展示。

## RAM账号所需权限

若使用 RAM 用户创建服务实例，需要在创建服务实例前为该 RAM 用户添加相应权限。

| 权限策略名称 | 备注 |
| --- | --- |
| AliyunECSFullAccess | 管理云服务器 ECS 的权限 |
| AliyunVPCFullAccess | 管理专有网络 VPC 的权限 |
| AliyunROSFullAccess | 管理资源编排 ROS 的权限 |
| AliyunComputeNestUserFullAccess | 管理计算巢服务用户侧资源的权限 |

## 服务实例部署流程

### 部署步骤

1. 打开计算巢服务实例创建页面，选择部署地域与可用区，填写实例类型、实例密码、管理员邮箱与管理员密码。网络可选择新建 VPC，也可以选择已有的 VPC 与交换机。

   [部署链接](https://computenest.console.aliyun.com/service/instance/create/cn-hangzhou?type=user&ServiceId=service-0bb7a0b021924f5996e4)

   ![创建服务实例](create-instance.png)

   可选实例类型：

   | 实例类型 | vCPU | 内存 |
   | --- | --- | --- |
   | ecs.u1-c1m4.xlarge | 4 | 16 GiB |
   | ecs.e-c1m4.xlarge | 4 | 16 GiB |
   | ecs.u1-c1m4.2xlarge | 8 | 32 GiB |
   | ecs.e-c1m4.2xlarge | 8 | 32 GiB |

   必填的应用参数：

   | 参数 | 说明 |
   | --- | --- |
   | 管理员邮箱 | Kestra 登录账号，默认 `admin@example.com`，建议改成自己的邮箱 |
   | 管理员密码 | Kestra 登录密码，部署后即为该值 |

2. 确认询价明细后点击 **下一步：确认订单**，同意服务协议并点击 **立即创建**。

3. 等待服务实例部署完成。部署完成后，在服务实例详情页的 **输出** 区域查看 `kestra_8080_url` 访问地址。

   ![服务实例详情](instance-detail.png)

4. 用浏览器打开访问地址（`http://<实例公网IP>:8080`），使用部署时填写的管理员邮箱与密码登录，即可创建工作流。

   ![Kestra 控制台](app.png)

## 首次使用说明

### 1. 创建第一个工作流

登录后在 Code 页新建 YAML 工作流，最少包含 `id`、`namespace` 与 `tasks` 三段：

```yaml
id: hello
namespace: demo
tasks:
  - id: say_hello
    type: io.kestra.plugin.core.log.Log
    message: "hello from kestra"
```

点 Execute 运行，在 Executions 页查看每一步的状态与日志。

### 2. 定时触发

在工作流里加 `schedule` 触发器即可按 cron 表达式定时执行，无需额外部署调度器。

### 3. 任务运行方式

出于安全考虑，本部署**未挂载宿主机 Docker 套接字**，因此默认不支持以 Docker 容器方式运行任务（`io.kestra.plugin.docker.*` 类任务会失败）。Shell、Python 脚本等进程内任务不受影响。确需 Docker 任务运行器时，请自行在实例的 `/opt/kestra/docker-compose.yml` 中挂载 `/var/run/docker.sock` 后重启，并自行承担相应权限风险。

### 4. 匿名使用统计

已通过环境变量默认关闭匿名使用统计上报，实例不会向外部服务发送运行数据。

### 5. 数据持久化

工作流定义与执行记录保存在实例本地的 `postgres-data`、`kestra-data` 两个 Docker 数据卷中，**随实例释放而删除**。请在释放前自行备份（例如 `docker exec kestra-postgres-1 pg_dump ...` 导出数据库）。

## 卸载与清理

不再使用时，在计算巢控制台删除服务实例即可释放 ECS、云盘、EIP 与网络资源。删除实例会同时删除工作流与执行数据，请提前备份。

## 技术支持

- 官方仓库：https://github.com/kestra-io/kestra
- 官方网站：https://kestra.io
- 问题反馈：GitHub Issues
