# Docker 容器化基础

> **阶段一：基础准备** | **预计学习时间**：2-3 天

---

## 📚 学习目标

- 理解 Docker 的核心概念
- 掌握 Docker 的基本命令
- 能够使用 Docker 部署 Spring Boot 应用
- 了解 Docker Compose 多容器编排

---

## 1. Docker 核心概念

### 1.1 什么是 Docker

Docker 是一个开源的容器化平台，可以将应用及其依赖打包到一个轻量级、可移植的容器中。

### 1.2 核心概念

| 概念 | 说明 |
|------|------|
| **镜像（Image）** | 应用的只读模板，包含运行应用所需的所有内容 |
| **容器（Container）** | 镜像的运行实例，相互隔离 |
| **仓库（Repository）** | 存储和分发镜像的地方 |
| **Dockerfile** | 用于构建镜像的文本文件 |

---

## 2. Docker 安装

### 2.1 Windows 安装

1. 下载 Docker Desktop：https://www.docker.com/products/docker-desktop
2. 运行安装程序
3. 启动 Docker Desktop

### 2.2 验证安装

```bash
docker --version
docker-compose --version
```

---

## 3. Docker 基本命令

### 3.1 镜像操作

```bash
# 搜索镜像
docker search openjdk

# 拉取镜像
docker pull openjdk:17-alpine

# 查看本地镜像
docker images

# 删除镜像
docker rmi openjdk:17-alpine
```

### 3.2 容器操作

```bash
# 运行容器
docker run -d -p 8080:8080 --name myapp openjdk:17-alpine

# 查看运行中的容器
docker ps

# 查看所有容器
docker ps -a

# 停止容器
docker stop myapp

# 启动容器
docker start myapp

# 删除容器
docker rm myapp

# 查看容器日志
docker logs myapp

# 进入容器
docker exec -it myapp sh
```

---

## 4. Dockerfile 实践

### 4.1 Spring Boot 应用的 Dockerfile

```dockerfile
# 使用多阶段构建
# 第一阶段：构建应用
FROM maven:3.8-openjdk-17 AS builder
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests

# 第二阶段：运行应用
FROM openjdk:17-jdk-alpine
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### 4.2 构建和运行

```bash
# 构建镜像
docker build -t myapp:1.0 .

# 运行容器
docker run -d -p 8080:8080 --name myapp myapp:1.0

# 测试应用
curl http://localhost:8080/actuator/health
```

---

## 5. Docker Compose

### 5.1 简介

Docker Compose 用于定义和运行多容器 Docker 应用。

### 5.2 docker-compose.yml

```yaml
version: '3.8'

services:
  # Spring Boot 应用
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=dev
    depends_on:
      - mysql
      - redis
    networks:
      - app-network

  # MySQL 数据库
  mysql:
    image: mysql:8.0
    container_name: mysql
    ports:
      - "3306:3306"
    environment:
      MYSQL_ROOT_PASSWORD: root123
      MYSQL_DATABASE: demo
    volumes:
      - mysql-data:/var/lib/mysql
    networks:
      - app-network

  # Redis 缓存
  redis:
    image: redis:7-alpine
    container_name: redis
    ports:
      - "6379:6379"
    networks:
      - app-network

  # Nacos 注册中心
  nacos:
    image: nacos/nacos-server:v2.2.3
    container_name: nacos
    ports:
      - "8848:8848"
      - "9848:9848"
    environment:
      MODE: standalone
    networks:
      - app-network

networks:
  app-network:
    driver: bridge

volumes:
  mysql-data:
```

### 5.3 启动服务

```bash
# 启动所有服务
docker-compose up -d

# 查看服务状态
docker-compose ps

# 查看日志
docker-compose logs -f app

# 停止所有服务
docker-compose down

# 停止并删除数据卷
docker-compose down -v
```

---

## 6. 常用中间件容器化

### 6.1 MySQL

```bash
docker run -d \
  --name mysql \
  -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=root123 \
  -e MYSQL_DATABASE=demo \
  -v mysql-data:/var/lib/mysql \
  mysql:8.0
```

### 6.2 Redis

```bash
docker run -d \
  --name redis \
  -p 6379:6379 \
  -v redis-data:/data \
  redis:7-alpine \
  redis-server --appendonly yes
```

### 6.3 RabbitMQ

```bash
docker run -d \
  --name rabbitmq \
  -p 5672:5672 \
  -p 15672:15672 \
  -e RABBITMQ_DEFAULT_USER=admin \
  -e RABBITMQ_DEFAULT_PASS=admin123 \
  rabbitmq:3-management
```

### 6.4 Nacos

```bash
docker run -d \
  --name nacos \
  -p 8848:8848 \
  -p 9848:9848 \
  -e MODE=standalone \
  nacos/nacos-server:v2.2.3
```

---

## 7. Docker 网络

### 7.1 网络模式

| 模式 | 说明 |
|------|------|
| bridge | 默认模式，容器间通过 bridge 通信 |
| host | 使用宿主机网络 |
| none | 无网络 |
| container | 共享其他容器的网络 |

### 7.2 创建网络

```bash
# 创建网络
docker network create app-network

# 查看网络
docker network ls

# 连接容器到网络
docker network connect app-network myapp

# 断开网络连接
docker network disconnect app-network myapp
```

---

## 8. Docker 数据管理

### 8.1 数据卷

```bash
# 创建数据卷
docker volume create mysql-data

# 查看数据卷
docker volume ls

# 删除数据卷
docker volume rm mysql-data
```

### 8.2 挂载目录

```bash
docker run -d \
  --name mysql \
  -p 3306:3306 \
  -v /path/on/host:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=root123 \
  mysql:8.0
```

---

## 9. 实战练习

### 9.1 练习1：容器化 Spring Boot 应用

1. 创建 Spring Boot 应用
2. 编写 Dockerfile
3. 构建镜像
4. 运行容器

### 9.2 练习2：使用 Docker Compose

1. 创建 docker-compose.yml
2. 包含 Spring Boot 应用、MySQL、Redis
3. 实现服务间通信

---

## 10. 最佳实践

### 10.1 镜像优化

- 使用多阶段构建减小镜像体积
- 使用 alpine 基础镜像
- 合并 RUN 命令减少层数
- 清理不必要的文件

### 10.2 安全建议

- 使用非 root 用户运行容器
- 最小化镜像中安装的软件
- 定期更新基础镜像
- 扫描镜像漏洞

---

## 11. 参考资源

- [Docker 官方文档](https://docs.docker.com/)
- [Dockerfile 最佳实践](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
- [Docker Compose 文档](https://docs.docker.com/compose/)

---

## 12. 下一步

完成本节学习后，继续学习：
- [Nacos 服务注册与发现](../02-spring-cloud/nacos-discovery.md)
- [Spring Cloud Gateway](../02-spring-cloud/gateway.md)
