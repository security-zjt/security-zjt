# Docker Compose 笔记

## 基本概念

- service 定义一个容器服务。
- image 指定镜像，build 指定构建上下文。
- ports 做端口映射，volumes 做数据持久化。
- environment 传环境变量，env_file 读变量文件。
- depends_on 表达启动依赖顺序。

## 常用命令

- `docker compose up -d`：后台启动。
- `docker compose ps`：查看状态。
- `docker compose logs -f`：跟随日志。
- `docker compose exec 服务名 sh`：进容器排查。
- `docker compose down`：停止并删除容器与网络。
- `docker compose config`：校验并展开配置。

## 注意事项

1. 挂载路径写错会静默挂空目录，先在容器里确认文件。
2. 密钥不要写进仓库，用环境变量或密钥管理。
3. 数据卷删除前确认是否需要保留数据。
4. 健康检查能帮助判断服务真正可用。
5. 镜像标签尽量固定版本，避免漂移。

## 排查清单

- 容器是否反复重启，看日志首行错误。
- 端口是否被占用。
- 配置文件路径与权限是否正确。
- 网络内服务名是否能解析。
- 时区与文件权限是否符合预期。

Compose 适合单机多服务编排与本地开发环境。
