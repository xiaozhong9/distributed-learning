# Spring Cloud 微服务示例项目

> **学习项目**：Spring Cloud 微服务架构实战

---

## 📚 项目说明

这是一个完整的 Spring Cloud 微服务示例项目，用于学习分布式架构。

### 服务列表

| 服务 | 端口 | 说明 |
|------|------|------|
| service-gateway | 8080 | API 网关 |
| service-auth | 8081 | 认证服务 |
| service-user | 8082 | 用户服务 |
| service-order | 8083 | 订单服务 |
| service-product | 8084 | 商品服务 |

---

## 🚀 快速开始

### 1. 启动基础设施

```bash
cd infrastructure/docker
docker-compose up -d
```

### 2. 访问基础设施工具

- **Nacos 控制台**：http://localhost:8848/nacos (nacos/nacos)
- **Sentinel 控制台**：http://localhost:8858 (sentinel/sentinel)
- **RabbitMQ 管理界面**：http://localhost:15672 (admin/admin123)
- **Zipkin 链路追踪**：http://localhost:9411
- **Prometheus 监控**：http://localhost:9090
- **Grafana 可视化**：http://localhost:3000 (admin/admin123)

### 3. 启动服务

```bash
# 启动网关服务
cd service-gateway
mvn spring-boot:run

# 启动用户服务
cd service-user
mvn spring-boot:run
```

---

## 📖 技术栈

### 核心框架
- Spring Boot 3.2.2
- Spring Cloud 2023.0.0
- Spring Cloud Alibaba 2023.0.0.0-RC1

### 服务治理
- Nacos 2.2.3（服务注册与发现、配置中心）
- Spring Cloud Gateway（API 网关）
- OpenFeign（服务调用）
- Spring Cloud LoadBalancer（负载均衡）
- Sentinel 1.8.6（熔断降级）

### 数据存储
- MySQL 8.0（关系型数据库）
- Redis 7（缓存）
- MyBatis Plus 3.5.5（ORM 框架）

### 消息队列
- RabbitMQ 3（消息中间件）

### 可观测性
- Zipkin 2.24（链路追踪）
- Prometheus + Grafana（监控告警）

---

## 🔧 开发环境

### 前置要求

- JDK 17+
- Maven 3.8+
- Docker & Docker Compose
- IDE（推荐 IntelliJ IDEA）

### 配置说明

服务配置文件位于 `src/main/resources/` 目录下：

- `application.yml`：通用配置
- `application-dev.yml`：开发环境配置
- `application-prod.yml`：生产环境配置

---

## 📊 服务架构

```
                    ┌──────────────────┐
                    │  API Gateway     │
                    │   (8080)         │
                    └────────┬─────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
      ┌───────▼──────┐ ┌─────▼─────┐ ┌────▼─────┐
      │  User Service│ │Order Service│Product Service│
      │    (8082)    │ │   (8083)    │ │  (8084)   │
      └───────┬──────┘ └─────┬─────┘ └────┬─────┘
              │              │              │
              └──────────────┼──────────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
         ┌────▼───┐    ┌────▼────┐   ┌────▼────┐
         │ Nacos  │    │  MySQL  │   │  Redis  │
         │ (8848) │    │  (3306) │   │  (6379) │
         └────────┘    └─────────┘   └─────────┘
```

---

## 📝 学习进度

### 阶段一：基础准备
- [x] 微服务架构核心概念
- [x] Spring Boot 3.x 新特性
- [x] Docker 容器化基础

### 阶段二：Spring Cloud 核心组件
- [ ] Nacos 服务注册与发现
- [ ] Nacos 配置中心
- [ ] Spring Cloud Gateway 网关
- [ ] OpenFeign 服务调用
- [ ] Sentinel 熔断降级
- [ ] 分布式链路追踪

### 阶段三：分布式技术栈
- [ ] Dubbo 3.x RPC 框架
- [ ] RabbitMQ 消息队列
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

---

## 🔗 相关文档

- [学习文档](../../../docs/README.md)
- [基础设施](../../../infrastructure/README.md)
- [学习笔记](../../../notes/)

---

## 📄 许可证

MIT License
