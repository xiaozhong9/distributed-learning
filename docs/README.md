# Spring Cloud 分布式架构学习文档

> **学习方式**：理论 + 实践结合
> **学习周期**：1-2 个月（系统学习）

---

## 📚 学习路径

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

## 📖 文档导航

### 阶段一：基础准备
> 学习目标：掌握微服务基础理论和 Spring Boot 3.x

| 文档 | 内容 | 状态 |
|------|------|------|
| [microservices-concepts.md](01-foundation/microservices-concepts.md) | 微服务架构核心概念 | ⏳ 待学习 |
| [spring-boot-3.md](01-foundation/spring-boot-3.md) | Spring Boot 3.x 新特性 | ⏳ 待学习 |
| [container-basics.md](01-foundation/container-basics.md) | Docker 容器化基础 | ⏳ 待学习 |

**验收标准**：
- [ ] 理解微服务优缺点
- [ ] 熟练使用 Spring Boot 3.x
- [ ] 掌握 Docker 基本命令

---

### 阶段二：Spring Cloud 核心组件
> 学习目标：掌握微服务核心组件的使用

| 文档 | 内容 | 状态 |
|------|------|------|
| [nacos-discovery.md](02-spring-cloud/nacos-discovery.md) | 服务注册与发现 | ⏳ 待学习 |
| [nacos-config.md](02-spring-cloud/nacos-config.md) | 配置中心 | ⏳ 待学习 |
| [gateway.md](02-spring-cloud/gateway.md) | API 网关 | ⏳ 待学习 |
| [openfeign.md](02-spring-cloud/openfeign.md) | 声明式服务调用 | ⏳ 待学习 |
| [sentinel.md](02-spring-cloud/sentinel.md) | 熔断降级 | ⏳ 待学习 |
| [distributed-tracing.md](02-spring-cloud/distributed-tracing.md) | 链路追踪 | ⏳ 待学习 |

**验收标准**：
- [ ] 服务能够正常注册到 Nacos
- [ ] 服务间能够通过 OpenFeign 调用
- [ ] Gateway 能够正确路由请求
- [ ] 熔断降级能够正常工作

---

### 阶段三：分布式技术栈
> 学习目标：掌握分布式中间件的使用

| 分类 | 文档 | 内容 | 状态 |
|------|------|------|------|
| **RPC 框架** | [rpc-frameworks.md](03-distributed-middleware/rpc-frameworks.md) | RPC 框架对比 | ⏳ 待学习 |
| | [dubbo-3.md](03-distributed-middleware/dubbo-3.md) | Dubbo 3.x 实战 | ⏳ 待学习 |
| **消息队列** | [message-queue-overview.md](03-distributed-middleware/message-queue-overview.md) | 消息队列选型 | ⏳ 待学习 |
| | [rabbitmq.md](03-distributed-middleware/rabbitmq.md) | RabbitMQ 实战 | ⏳ 待学习 |
| | [rocketmq.md](03-distributed-middleware/rocketmq.md) | RocketMQ 实战 | ⏳ 待学习 |
| | [kafka.md](03-distributed-middleware/kafka.md) | Kafka 实战 | ⏳ 待学习 |
| **分布式缓存** | [redis-cluster.md](03-distributed-middleware/redis-cluster.md) | Redis 集群 | ⏳ 待学习 |
| | [distributed-lock.md](03-distributed-middleware/distributed-lock.md) | 分布式锁 | ⏳ 待学习 |
| **分布式数据库** | [sharding-sphere.md](03-distributed-middleware/sharding-sphere.md) | 分库分表 | ⏳ 待学习 |

**验收标准**：
- [ ] Dubbo 服务能够正常调用
- [ ] 消息队列能够正常收发消息
- [ ] Redis 集群能够正常工作
- [ ] 分布式锁能够正确使用
- [ ] 分库分表能够正确路由

---

### 阶段四：微服务设计模式
> 学习目标：掌握领域驱动设计和微服务拆分

| 文档 | 内容 | 状态 |
|------|------|------|
| [ddd-introduction.md](04-design-patterns/ddd-introduction.md) | DDD 基础 | ⏳ 待学习 |
| [bounded-context.md](04-design-patterns/bounded-context.md) | 限界上下文 | ⏳ 待学习 |
| [event-driven-arch.md](04-design-patterns/event-driven-arch.md) | 事件驱动架构 | ⏳ 待学习 |
| [microservice-split.md](04-design-patterns/microservice-split.md) | 微服务拆分 | ⏳ 待学习 |

**验收标准**：
- [ ] 理解 DDD 核心概念
- [ ] 能够合理划分服务边界
- [ ] 实现事件驱动架构

---

### 阶段五：服务网格
> 学习目标：掌握服务网格架构

| 文档 | 内容 | 状态 |
|------|------|------|
| [kubernetes-basics.md](05-service-mesh/kubernetes-basics.md) | K8s 基础 | ⏳ 待学习 |
| [istio-concepts.md](05-service-mesh/istio-concepts.md) | Istio 核心概念 | ⏳ 待学习 |
| [istio-traffic-management.md](05-service-mesh/istio-traffic-management.md) | 流量管理 | ⏳ 待学习 |
| [spring-cloud-istio.md](05-service-mesh/spring-cloud-istio.md) | Spring Cloud 集成 | ⏳ 待学习 |
| [observability.md](05-service-mesh/observability.md) | 可观测性 | ⏳ 待学习 |

**验收标准**：
- [ ] Kubernetes 集群正常运行
- [ ] Istio 服务网格正常工作
- [ ] 能够实现灰度发布

---

### 阶段六：实战项目
> 学习目标：完成完整的微服务项目

| 文档 | 内容 | 状态 |
|------|------|------|
| [project-structure.md](06-projects/project-structure.md) | 项目结构规范 | ⏳ 待学习 |
| [ci-cd.md](06-projects/ci-cd.md) | 持续集成部署 | ⏳ 待学习 |
| [best-practices.md](06-projects/best-practices.md) | 最佳实践 | ⏳ 待学习 |

**验收标准**：
- [ ] 项目能够正常部署运行
- [ ] 核心功能完整实现
- [ ] 通过压力测试

---

## 🎯 学习建议

1. **循序渐进**：按阶段逐步学习，每个阶段都有实践产出
2. **项目驱动**：以项目为载体学习技术，避免纯理论学习
3. **文档同步**：学习过程中记录笔记，形成自己的知识库
4. **社区参与**：关注官方文档、GitHub 讨论、技术博客
5. **版本管理**：使用 Git 管理学习代码

---

## 📊 学习进度

| 阶段 | 进度 | 完成度 |
|------|------|--------|
| 阶段一：基础准备 | 0/3 | 0% |
| 阶段二：Spring Cloud | 0/6 | 0% |
| 阶段三：分布式技术栈 | 0/9 | 0% |
| 阶段四：设计模式 | 0/4 | 0% |
| 阶段五：服务网格 | 0/5 | 0% |
| 阶段六：实战项目 | 0/3 | 0% |

**总体进度**: 0/30 (0%)

---

## 🔗 快速链接

- [项目主页](../README.md)
- [实战项目](../projects/microservice-demo/README.md)
- [学习笔记](../notes/)
- [参考资料](../resources/links.md)
