# Grafana Tempo for TOS 7

Grafana Tempo 接收 OpenTelemetry 链路数据，并支持按 Trace ID 或 TraceQL 查询。此包使用 Grafana Tempo 3.1.1 官方镜像，支持 x86_64 和 aarch64 TNAS。[Tempo 文档](https://grafana.com/docs/tempo/latest/)

## 首次连接

1. 在 TOS 安装 Docker Engine 后启动 Tempo，打开 `http://<NAS-IP>:3200/ready` 检查状态。此单机配置未启用身份校验，请用 NAS 防火墙限制查询和采集端口的访问范围。
2. 将 OpenTelemetry Collector 或应用的 OTLP 导出地址设为 NAS 的 4317 端口（gRPC）或 `http://<NAS-IP>:4318/v1/traces`（HTTP 的链路请求路径）。如果 SDK 会自动追加 `/v1/traces`，只配置地址和端口。[Tempo 接收器配置](https://grafana.com/docs/tempo/latest/configuration/#distributor)
3. 在已有的 Grafana 实例中添加 **Tempo** 数据源，URL 填 `http://<NAS-IP>:3200`，然后在 Explore 输入 Trace ID 查询已导出的链路。[Grafana 数据源](https://grafana.com/docs/grafana/latest/datasources/tempo/)

## 数据与备份

Tempo 以单实例模式运行并使用本地存储。链路块和写入日志位于容器内 `/data/tempo`。停止应用后，备份 Docker 管理器中与 `/data` 对应的宿主挂载源，并保留权限。

[安装包与 SHA-256 校验文件](https://github.com/LuYifei-TOS-Apps/tos-grafana-tempo/releases) · [上游项目](https://github.com/grafana/tempo) · [隐私政策](PRIVACY.md)
