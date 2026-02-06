# Spring Cloud 分布式架构学习项目

> **学习目标**：掌握 Spring Cloud 微服务架构及分布式技术栈
> **学习周期**：1-2 个月（系统学习）
> **学习方式**：理论 + 实践结合

---

## 📚 学习路线

```
阶段一：基础准备（1-2周）
    ↓
阶段二：Spring Cloud 核心组件（2-3周）
    ↓
阶段三：分布式技术栈（2-3周）
    ↓
阶段四：微服务设计模式（1-2周）
    ↓
阶段五：服务网格与云原生（1-2周）
    ↓
阶段六：实战项目（持续）
```

---

## 🎯 学习目标

### 技术栈
- **核心框架**：Spring Boot 3.x、Spring Cloud、Spring Cloud Alibaba
- **服务治理**：Nacos、Gateway、OpenFeign、Sentinel
- **RPC 框架**：Dubbo 3.x、gRPC
- **消息队列**：RabbitMQ、RocketMQ、Kafka
- **分布式缓存**：Redis Cluster、Redisson
- **分布式数据库**：ShardingSphere、Seata
- **服务网格**：Kubernetes、Istio

---

## 📁 项目结构

```
distributed-learning/
├── docs/                      # 学习文档
│   ├── 01-foundation/         # 基础知识
│   ├── 02-spring-cloud/       # Spring Cloud核心
│   ├── 03-distributed-middleware/  # 分布式中间件
│   ├── 04-design-patterns/    # 设计模式与DDD
│   ├── 05-service-mesh/       # 服务网格
│   └── 06-projects/           # 项目实践
├── projects/                  # 实战项目
│   └── microservice-demo/     # 微服务示例项目
├── infrastructure/            # 基础设施
│   ├── docker/                # Docker配置
│   ├── kubernetes/            # K8s配置
│   ├── istio/                 # 服务网格配置
│   └── scripts/               # 部署脚本
├── notes/                     # 学习笔记
└── resources/                 # 参考资料
```

---

## 🚀 快速开始

### 前置要求

- JDK 17+
- Maven 3.8+
- Docker & Docker Compose
- IDE（推荐 IntelliJ IDEA）

### 环境搭建

```bash
# 克隆项目
git clone <repository-url>
cd distributed-learning

# 启动基础设施（Nacos、Redis、MySQL等）
cd infrastructure/docker
docker-compose up -d
```

### 启动服务

```bash
# 启动注册中心
cd projects/microservice-demo/service-registry
mvn spring-boot:run

# 启动网关服务
cd projects/microservice-demo/service-gateway
mvn spring-boot:run

# 启动业务服务
cd projects/microservice-demo/service-user
mvn spring-boot:run
```

---

## 📖 学习文档

详细的学习文档请查看 `docs/` 目录：

- [学习路线总览](docs/README.md)
- [阶段一：基础准备](docs/01-foundation/)
- [阶段二：Spring Cloud 核心组件](docs/02-spring-cloud/)
- [阶段三：分布式技术栈](docs/03-distributed-middleware/)
- [阶段四：微服务设计模式](docs/04-design-patterns/)
- [阶段五：服务网格](docs/05-service-mesh/)
- [阶段六：实战项目](docs/06-projects/)

---

## 🔧 技术选型

| 组件 | 推荐方案 | 说明 |
|------|---------|------|
| 服务注册 | Nacos 2.x | 阿里生态更完善 |
| 配置中心 | Nacos Config | 动态配置支持好 |
| API 网关 | Spring Cloud Gateway | 响应式编程 |
| 服务调用 | OpenFeign | 声明式调用 |
| 负载均衡 | LoadBalancer | Spring Cloud 官方推荐 |
| 熔断降级 | Sentinel | 阿里开源 |
| 分布式事务 | Seata | AT 模式易用 |
| 消息队列 | RocketMQ | 电商场景首选 |
| 分布式缓存 | Redis Cluster | 数据结构丰富 |
| 服务网格 | Istio | 功能最全面 |

---

## 📝 学习进度

### 阶段一：基础准备
- [ ] 微服务架构理论基础
- [ ] Spring Boot 3.x 核心特性
- [ ] Docker 容器化基础

### 阶段二：Spring Cloud 核心组件
- [ ] Nacos 服务注册与发现
- [ ] Nacos 配置中心
- [ ] Spring Cloud Gateway 网关
- [ ] OpenFeign 服务调用
- [ ] Sentinel 熔断降级
- [ ] 分布式链路追踪

### 阶段三：分布式技术栈
- [ ] Dubbo 3.x RPC 框架
- [ ] 消息队列（RabbitMQ/RocketMQ/Kafka）
- [ ] Redis 集群与分布式锁
- [ ] ShardingSphere 分库分表
- [ ] Seata 分布式事务

### 阶段四：微服务设计模式
- [ ] DDD 领域驱动设计
- [ ] 微服务拆分原则
- [ ] 事件驱动架构

### 阶段五：服务网格
- [ ] Kubernetes 基础
- [ ] Istio 服务网格
- [ ] 监控告警系统

### 阶段六：实战项目
- [ ] 用户服务
- [ ] 商品服务
- [ ] 订单服务
- [ ] 支付服务

---

## 📚 参考资源

- [Spring Cloud 官方文档](https://spring.io/projects/spring-cloud)
- [Spring Cloud Alibaba](https://github.com/alibaba/spring-cloud-alibaba)
- [Nacos 官方文档](https://nacos.io/zh-cn/docs/what-is-nacos.html)
- [macrozheng/springcloud-learning](https://github.com/macrozheng/springcloud-learning)

---

## 📄 许可证

MIT License

---

**开始时间**：2025年2月
**预计完成**：2025年4月
