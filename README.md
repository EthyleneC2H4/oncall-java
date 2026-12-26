<div align="center">

# OnCall · Java

**用 Spring Boot 和 Spring AI 把运维手册接入告警诊断。** SuperBizAgent 的 Java 实现提供检索问答、流式诊断和文档上传。

[启动服务](#启动服务) · [接口与配置](docs/guide.md) · [Python 版](https://github.com/EthyleneC2H4/oncall-python) · [Apache 2.0](LICENSE)

</div>

## 先选一个问题

| 你想做什么 | 从哪里开始 |
| --- | --- |
| 询问手册里的处理方法 | [对话服务](src/main/java/org/example/service/ChatService.java) · [检索服务](src/main/java/org/example/service/RagService.java) |
| 找出 CPU 持续高占用的原因 | [CPU 告警手册](aiops-docs/cpu_high_usage.md) · [诊断服务](src/main/java/org/example/service/AiOpsService.java) |
| 将新的运维文档加入检索库 | [上传控制器](src/main/java/org/example/controller/FileUploadController.java) · [向量索引](src/main/java/org/example/service/VectorIndexService.java) |

## 启动服务

准备 Java 17、Maven、Docker Compose 及可用的 DashScope 配置。请在本地环境设置 `DASHSCOPE_API_KEY`。模型与嵌入调用可能产生费用。

```bash
git clone https://github.com/EthyleneC2H4/oncall-java.git
cd oncall-java
docker compose -f vector-database.yml up -d
mvn spring-boot:run
```

等 Milvus 和应用就绪后，另开终端进入仓库根目录。

```bash
curl http://localhost:9900/milvus/health
make upload
```

打开[本地界面](http://localhost:9900/)提问。`make upload` 会将 [aiops-docs](aiops-docs/) 中的手册提交给文档接口。其余命令见 [Makefile](Makefile)。

## 跟踪一次流式诊断

[`POST /api/ai_ops`](src/main/java/org/example/controller/ChatController.java) 接收告警请求。以 CPU 持续高占用为例，先确认时间窗口，再结合[日志工具](src/main/java/org/example/agent/tool/QueryLogsTools.java)和[指标工具](src/main/java/org/example/agent/tool/QueryMetricsTools.java)检查证据。

[配置文件](src/main/resources/application.yml) · [前端源码](src/main/resources/static/) · [接口请求示例](docs/guide.md#核心接口)
