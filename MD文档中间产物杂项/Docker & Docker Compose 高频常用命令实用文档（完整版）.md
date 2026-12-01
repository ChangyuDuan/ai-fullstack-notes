# Docker & Docker Compose 高频常用命令实用文档（完整版）

### 文档说明

1.  命令按「实际使用频次从高到低」排序，优先覆盖日常运维、容器管理、镜像管理、多容器编排核心场景，新增镜像仓库、健康检查、跨平台适配等拓展场景，覆盖全运维链路；

2.  分「Docker基础命令」「Docker Compose命令」「日常运维命令组合」「离线环境专属操作」「常见问题排查」「拓展场景命令」六大模块，适配单容器、多容器、离线/公网、开发/生产等全场景；

3.  每个命令包含「作用」「执行效果」「常用参数/示例」「注意事项」，重点贴合「无公网+离线部署」核心需求，同时兼顾公网、开发调试、生产监控等场景，细节更完善；

4.  基于 Docker 20.10.24 + Docker Compose V2 版本，兼容 `docker compose`（V2原生无横杠）和 `docker-compose`（别名有横杠）双命令，文档中统一以 `docker compose` 为例，替换为 `docker-compose` 完全生效；

5.  关键命令标注「必用」「高频」「拓展」标识，方便按需抓取核心操作，日常运维优先掌握前30条命令可覆盖95%基础场景，拓展命令适配复杂运维需求。

## 一、Docker 基础命令（单容器/镜像管理，最高频）

核心场景：单容器启动/停止/重启、镜像导入/导出/删除、容器状态查看、数据持久化、网络配置，是日常运维最基础且使用频次最高的命令集合，新增容器健康检查、镜像构建等细节补充。

### （一）容器核心操作（日常90%操作围绕此部分，必用）

#### 1. docker ps - 查看容器状态（高频TOP1）

- 作用：快速查看容器运行状态，是日常排查、操作容器的前置命令；

- 执行效果：默认输出「运行中」的容器信息，包括容器ID、镜像名、启动命令、创建时间、状态、端口映射、容器名；

- 常用参数/示例（按使用频次排序）：

- `docker ps`：查看当前运行中的容器（默认，最常用）；

- `docker ps -a`：查看所有容器（运行中+已停止+已创建，必用，排查停止的容器）；

- `docker ps -q`：仅输出「运行中容器」的ID（配合批量操作，如 `docker stop $(docker ps -q)` 批量停止运行中容器）；

- `docker ps -aq`：仅输出「所有容器」的ID（批量删除容器，如 `docker rm $(docker ps -aq)`）；

- `docker ps -l`：查看最后一次创建的容器（无论是否运行）；

- `docker ps --format "table {{.ID}}\t{{.Names}}\t{{.Status}}\t{{.Ports}}"`：自定义输出格式（只显示容器ID、名称、状态、端口，简洁直观）；

- `docker ps --filter "status=running" --filter "name=nginx"`：按条件过滤容器（精准查找指定状态/名称的容器，高频拓展）；

- 注意事项：无参数时仅显示运行中容器，排查问题优先用 `docker ps -a` 查看所有容器状态；过滤参数可组合使用，提升查找效率。

#### 2. docker run [参数] 镜像名:标签 - 创建并启动容器（高频TOP2，离线环境必用）

- 作用：基于指定镜像创建容器实例，并配置端口、数据挂载、环境变量等，是单容器部署的核心命令；

- 执行效果：创建容器并启动运行，若镜像已导入（离线环境），直接启动；若未导入，会提示镜像不存在（需先执行 `docker load` 导入）；

- 必用核心参数（按使用频次排序，离线环境重点关注，新增健康检查、资源限制参数）：

- -d：后台运行容器（守护进程模式，必加，否则终端退出容器即停止）；

- --name 容器名：指定容器自定义名称（如 `--name nginx-web`，避免系统随机命名，后续操作更便捷）；

- -p 主机端口:容器端口：端口映射（将主机端口指向容器内部端口，如 `-p 80:80`，外部可通过主机IP:80访问容器服务）；

- -v 主机目录:容器目录：目录挂载（持久化容器数据，避免容器删除后数据丢失，如 `-v /root/nginx/html:/usr/share/nginx/html`，离线环境数据持久化必用）；

- -e 环境变量名=值：设置容器环境变量（如 `-e MYSQL_ROOT_PASSWORD=123456`，配置MySQL root密码，数据库容器必用）；

- --restart=always：设置容器开机自启（随Docker服务启动，如 `--restart=always`，生产环境必配）；

- --net=host：使用主机网络（容器直接占用主机端口，无需端口映射，适合需要占用多个端口的服务）；

- -it：交互式运行容器（进入容器终端，如 `docker run -it --name centos-test centos:7 /bin/bash`，调试容器时常用）；

- --health-cmd "命令"：容器健康检查（如 `--health-cmd "curl -f http://localhost/ || exit 1"`，定期检查服务是否正常，生产环境必配）；

- --health-interval 30s：健康检查间隔（每30秒检查一次，默认30秒）；

- --cpus 1 --memory 2g：限制容器资源（CPU限制1核，内存限制2G，避免资源占用过高，生产环境推荐）；

- --privileged=true：赋予容器特权（容器内可操作主机设备，如挂载USB设备、操作网络配置，特殊场景必用）；

- 示例（离线环境部署带健康检查的Nginx容器）：`docker run -d --name nginx-web -p 80:80 -v /root/nginx/html:/usr/share/nginx/html --restart=always --health-cmd "nginx -t" --health-interval 30s --cpus 1 --memory 1g nginx:1.24`；

- 注意事项：离线环境使用前，必须先通过 `docker load` 导入对应的镜像（如 nginx:1.24）；端口映射时确保主机端口未被占用，否则启动失败；健康检查命令需适配容器内已安装的工具（如无curl可改用wget或服务自带检查命令）。

#### 3. docker stop 容器名/容器ID - 停止运行中的容器（高频TOP3）

- 作用：优雅停止运行中的容器（发送停止信号，让容器正常关闭服务，避免数据损坏）；

- 执行效果：运行中的容器状态变为「Exited (0)」，服务停止，容器文件及数据保留；

- 常用参数/示例：

- `docker stop nginx-web`：通过容器名停止容器（便捷，推荐）；

- `docker stop 123456`：通过容器ID前6位停止容器（容器ID可通过 `docker ps` 查看）；

- `docker stop $(docker ps -q)`：批量停止所有运行中的容器（批量操作常用）；

- `docker stop -t 10 nginx-web`：停止容器前等待10秒（让容器有时间保存数据，生产环境推荐）；

- 注意事项：停止容器后，可通过 `docker start` 重新启动，数据不会丢失；若需强制停止，用 `docker kill` 命令（不推荐，可能导致数据损坏）；对于数据库等核心服务，建议添加 `-t` 参数延长停止等待时间。

#### 4. docker start 容器名/容器ID - 启动已停止的容器（高频TOP4）

- 作用：启动之前停止的容器（无需重新创建，保留原有配置和数据）；

- 执行效果：已停止的容器状态变为「Up」，服务恢复运行，原有端口映射、数据挂载等配置不变；

- 常用参数/示例：

- `docker start nginx-web`：通过容器名启动容器（推荐）；

- `docker start 123456`：通过容器ID启动容器；

- `docker start $(docker ps -aq -f status=exited)`：批量启动所有已停止的容器；

- 注意事项：启动容器前，可通过 `docker ps -a` 确认容器状态为「Exited」；若容器启动失败，用 `docker logs` 查看日志排查问题；启动后可通过 `docker inspect --format '{{.State.Health.Status}}' 容器名` 验证健康状态。

#### 5. docker restart 容器名/容器ID - 重启容器（高频TOP5）

- 作用：重启运行中或已停止的容器（等价于 `docker stop + docker start`，配置变更后生效常用）；

- 执行效果：容器先停止，再自动启动，原有配置和数据保留，适合修改容器配置（如数据卷、环境变量）后生效；

- 常用参数/示例：

- `docker restart nginx-web`：重启单个容器（配置变更后必用，如修改Nginx配置文件后）；

- `docker restart $(docker ps -q)`：批量重启所有运行中的容器；

- `docker restart -t 10 nginx-web`：重启容器前等待10秒（让容器有时间保存数据，生产环境推荐）；

- 注意事项：重启容器会短暂中断服务，生产环境建议在低峰期操作；若重启后容器无法启动，优先查看日志；对于核心服务，重启后需验证服务可用性（如通过健康检查状态或接口调用）。

#### 6. docker rm 容器名/容器ID - 删除容器（高频TOP6）

- 作用：删除无用的容器（释放系统资源，清理环境）；

- 执行效果：容器被彻底删除，容器实例消失（但镜像和挂载的数据卷/目录数据保留，数据安全）；

- 常用参数/示例：

- `docker rm nginx-web`：删除已停止的容器（必须停止后才能删除）；

- `docker rm -f nginx-web`：强制删除运行中的容器（-f=force，不推荐，可能导致数据损坏，紧急情况使用）；

- `docker rm $(docker ps -aq -f status=exited)`：批量删除所有已停止的容器（日常清理必用）；

- `docker rm -v nginx-web`：删除容器的同时，删除容器关联的匿名数据卷（避免数据卷残留）；

- `docker rm -l`：删除最后一次创建的容器（无论是否运行，调试场景常用）；

- 注意事项：删除容器前，务必确认容器内数据已备份（挂载目录的数据不会被删除，仅容器实例删除）；避免误删运行中的核心服务容器；删除关联数据卷时（-v参数），需确认数据卷内无核心数据，或已提前备份。

#### 7. docker logs [参数] 容器名/容器ID - 查看容器日志（高频TOP7，排查问题必用）

- 作用：查看容器运行日志，排查容器启动失败、服务异常等问题，是运维排障核心命令；

- 执行效果：输出容器的运行日志（包括服务启动日志、错误日志、业务日志等），支持实时监控和日志过滤；

- 常用参数/示例（按使用频次排序，新增日志导出、过滤参数）：

- `docker logs nginx-web`：查看容器所有日志（默认输出最后几行，适合快速排查）；

- `docker logs -f nginx-web`：实时监控容器日志（-f=follow，类似 tail -f，服务运行中排障必用）；

- `docker logs -n 100 nginx-web`：查看最后100行日志（避免日志过多刷屏，常用）；

- `docker logs -t nginx-web`：输出日志时带时间戳（便于定位问题发生时间）；

- `docker logs --since 30m nginx-web`：查看过去30分钟的日志（精准定位近期问题）；

- `docker logs -f --tail 50 nginx-web`：实时监控最后50行日志（兼顾实时性和简洁性）；

- `docker logs nginx-web > /root/nginx-logs.txt`：将容器日志导出到本地文件（日志分析、备份常用）；

- `docker logs nginx-web | grep "error"`：过滤包含「error」的日志（快速定位错误信息，排障高频）；

- 示例（排查Nginx启动失败问题并导出日志）：`docker logs -t nginx-web > /root/nginx-error.log`；

- 注意事项：若容器未启动成功，也能通过该命令查看启动失败的原因（如端口占用、配置错误）；日志会占用磁盘空间，定期清理无用日志（可通过日志轮转工具或手动删除导出的日志文件）；过滤日志时可结合正则表达式（如 `grep -E "error|warn"` 过滤错误和警告日志）。

#### 8. docker exec [参数] 容器名/容器ID 命令 - 进入容器执行命令（高频TOP8，调试容器必用）

- 作用：进入运行中的容器内部，执行命令（如修改配置文件、查看服务状态、调试业务程序）；

- 执行效果：在容器内部执行指定命令，输出执行结果，支持交互式进入容器终端；

- 常用参数/示例（按使用频次排序，新增端口占用检查、环境变量查看参数）：

- `docker exec -it nginx-web /bin/bash`：交互式进入容器终端（-i=交互模式，-t=分配伪终端，必用，进入后可执行任意命令）；

- `docker exec nginx-web ls /usr/share/nginx/html`：在容器内执行单条命令（无需进入终端，快速查看文件/目录）；

- `docker exec -d nginx-web touch /usr/share/nginx/html/test.html`：后台在容器内执行命令（-d=后台模式，不阻塞终端）；

- `docker exec -u root nginx-web /bin/bash`：以root用户身份进入容器（默认可能是普通用户，修改配置文件时必用）；

- `docker exec nginx-web netstat -an | grep 80`：查看容器内端口占用情况（排查端口冲突常用）；

- `docker exec nginx-web env`：查看容器内所有环境变量（验证环境变量配置是否正确，高频拓展）；

- 示例（进入Nginx容器修改配置文件并验证）：`docker exec -it -u root nginx-web /bin/bash` → 进入后执行 `vi /etc/nginx/nginx.conf` 修改配置 → 执行 `nginx -t` 验证配置正确性；

- 注意事项：仅能进入「运行中」的容器（状态为Up）；若容器未安装bash（如部分轻量镜像），用 `sh` 替代 `bash`（如 `docker exec -it centos-test /bin/sh`）；执行命令时需确保容器内已安装对应的工具（如netstat、vi等，未安装可通过容器内包管理器安装，如apt-get、yum）。

#### 9. docker inspect 容器名/容器ID/镜像名/数据卷名 - 查看详情（高频TOP9，排查配置必用）

- 作用：查看容器、镜像、数据卷、网络等Docker资源的完整详情，排查配置异常、挂载异常、网络异常等问题；

- 执行效果：输出JSON格式的详细信息，包含资源的所有配置参数（如容器的网络、挂载、环境变量、健康状态；镜像的分层、摘要；数据卷的存储路径等）；

- 常用参数/示例（按使用频次排序）：

- `docker inspect nginx-web`：查看容器完整详情（排查容器配置、挂载、网络问题必用）；

- `docker inspect --format '{{.State.Health.Status}}' nginx-web`：提取容器健康状态（快速验证服务是否正常，生产监控常用）；

- `docker inspect --format '{{.Mounts}}' nginx-web`：提取容器挂载信息（排查数据挂载异常常用）；

- `docker inspect --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' nginx-web`：提取容器IP地址（多容器通信排查常用）；

- `docker inspect nginx:1.24`：查看镜像完整详情（验证镜像分层、摘要信息，离线镜像校验常用）；

- `docker inspect mysql-data`：查看数据卷完整详情（确认数据卷存储路径、关联容器，排查数据卷问题常用）；

- 示例（排查容器挂载异常）：`docker inspect --format '{{.Mounts}}' nginx-web` → 确认挂载的主机目录和容器目录是否正确，是否有权限问题；

- 注意事项：输出信息为JSON格式，可结合 `jq` 工具格式化输出（如 `docker inspect nginx-web | jq '.'`），更便于阅读；提取指定字段时，需熟悉JSON结构，避免字段路径错误。

### （二）镜像管理命令（离线环境核心，高频）

核心场景：离线镜像导入/导出、镜像查看/删除、镜像标签管理、镜像构建、镜像仓库交互，适配无公网环境下的镜像部署和公网环境下的镜像推送/拉取需求，新增镜像分层、镜像打包压缩等细节。

#### 10. docker images - 查看本地镜像（高频TOP10）

- 作用：查看服务器本地已导入/安装的所有镜像，确认镜像是否存在、版本是否正确；

- 执行效果：输出镜像ID、镜像名、标签（版本）、创建时间、镜像大小；

- 常用参数/示例（新增过滤、格式化参数）：

- `docker images`：查看所有本地镜像（默认，最常用）；

- `docker images | grep nginx`：过滤查看指定镜像（如仅查看Nginx相关镜像）；

- `docker images -q`：仅输出所有镜像的ID（批量操作常用，如 `docker rmi $(docker images -q)`）；

- `docker images --digests`：显示镜像的摘要信息（验证镜像完整性，离线镜像导入后校验常用）；

- `docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.ID}}\t{{.Size}}"`：自定义输出格式（简洁直观，仅显示核心信息）；

- `docker images -f dangling=true`：查看所有虚悬镜像（无标签的镜像，日常清理常用）；

- 注意事项：镜像标签（TAG）为「latest」表示默认最新版本，离线环境建议指定具体版本（如 nginx:1.24），避免版本混乱；虚悬镜像（dangling=true）是未被使用的冗余镜像，建议定期清理释放磁盘空间。

#### 11. docker load -i 镜像tar包路径 - 离线导入镜像（高频TOP11，无公网环境必用）

- 作用：将本地电脑下载的镜像tar包，导入到服务器Docker环境中（无公网环境部署镜像的唯一方式）；

- 执行效果：镜像tar包被解析并导入，导入完成后可通过 `docker images` 查看，后续可用于创建容器；

- 常用参数/示例（新增压缩包导入、批量导入参数）：

- `docker load -i /root/nginx-1.24.tar`：导入/root目录下的nginx-1.24.tar镜像包（离线部署必用）；

- `docker load < /root/mysql-5.7.tar`：通过管道符导入镜像包（等价于 `-i` 参数，用法更简洁）；

- `gunzip -c /root/nginx-1.24.tar.gz | docker load`：导入压缩后的镜像包（直接解压并导入，无需提前解压，高效便捷）；

- 示例（离线导入压缩的MySQL镜像）：`gunzip -c /root/mysql-5.7.tar.gz | docker load` → 导入完成后执行 `docker images | grep mysql` 确认；

- 注意事项：导入前确保tar包是完整的（本地电脑下载后未损坏）；导入时无需指定镜像名和标签，tar包会保留原始镜像信息；压缩包导入时，需确保服务器已安装gunzip工具（默认已安装）。

#### 12. docker save -o 输出tar包路径 镜像名:标签 - 导出镜像为tar包（高频TOP12，镜像备份/迁移必用）

- 作用：将服务器本地的镜像，导出为tar包（用于备份镜像、迁移到其他无公网服务器）；

- 执行效果：生成镜像tar包，可通过XFTP/SCP等工具下载到本地电脑，后续导入到其他服务器；

- 常用参数/示例（新增批量导出、压缩导出参数）：

- `docker save -o /root/nginx-1.24.tar nginx:1.24`：将本地nginx:1.24镜像导出为/root/nginx-1.24.tar（备份必用）；

- `docker save nginx:1.24 mysql:5.7 > /root/multi-images.tar`：同时导出多个镜像到一个tar包（批量迁移常用）；

- `docker save nginx:1.24 | gzip > /root/nginx-1.24.tar.gz`：导出镜像并压缩（减少tar包体积，便于传输，高频推荐）；

- 注意事项：导出镜像时需指定完整的「镜像名:标签」，否则会导出所有标签的镜像；tar包体积较大，建议压缩后传输（压缩比可达30%-50%）；批量导出多个镜像时，建议标注镜像名称和版本，便于后续导入识别。

#### 13. docker rmi 镜像名:标签/镜像ID - 删除本地镜像（高频TOP13，清理无用镜像）

- 作用：删除本地无用的镜像（释放磁盘空间，清理镜像环境）；

- 执行效果：镜像被彻底删除，`docker images` 中不再显示该镜像；

- 常用参数/示例（新增批量删除、强制删除参数）：

- `docker rmi nginx:1.24`：通过「镜像名:标签」删除镜像（精准，推荐）；

- `docker rmi 123456`：通过镜像ID前6位删除镜像（镜像ID可通过 `docker images` 查看）；

- `docker rmi -f nginx:1.24`：强制删除镜像（-f=force，若镜像已被容器使用，需先删除容器再删除镜像，紧急情况使用）；

- `docker rmi $(docker images -q -f dangling=true)`：删除所有虚悬镜像（日常清理必用）；

- `docker rmi $(docker images | grep "old" | awk '{print $3}')`：按条件批量删除镜像（如删除包含「old」关键字的镜像，精准清理常用）；

- 注意事项：删除镜像前，需确认该镜像未被任何容器使用（包括已停止的容器）；若删除失败，先通过 `docker ps -a | grep 镜像ID` 找到关联容器，删除容器后再删除镜像；强制删除（-f参数）可能导致关联容器异常，非紧急情况不推荐使用。

#### 14. docker tag 原镜像名:原标签 新镜像名:新标签 - 给镜像打标签（高频TOP14，镜像版本管理必用）

- 作用：给已有镜像添加新标签（版本管理、镜像重命名、适配私有仓库镜像名格式）；

- 执行效果：镜像保留原始信息，新增一条标签记录，`docker images` 中会显示两个标签对应同一个镜像ID；

- 常用参数/示例（新增私有仓库标签、版本迭代标签参数）：

- `docker tag nginx:1.24 nginx:latest`：给nginx:1.24镜像添加latest标签（默认版本指向）；

- `docker tag nginx:1.24 192.168.1.100:5000/nginx:1.24`：给镜像打私有仓库标签（适配内网私有仓库推送格式，高频拓展）；

- `docker tag nginx:1.24 nginx:1.24-beta`：给镜像添加测试版本标签（版本迭代管理常用）；

- `docker tag 123456 nginx:1.24`：通过镜像ID打标签（镜像名或标签丢失时修复常用）；

- 注意事项：打标签不会创建新镜像，仅新增标签关联；删除标签不会影响镜像本身（如 `docker rmi nginx:latest` 仅删除标签，不删除镜像）；推送镜像到私有仓库前，必须给镜像打对应仓库的标签（格式：仓库地址/镜像名:标签）。

#### 15. docker build -t 镜像名:标签 构建上下文路径 - 构建自定义镜像（高频TOP15，开发/生产必用）

- 作用：基于Dockerfile和构建上下文，构建自定义镜像（如后端服务镜像、前端打包镜像、自定义配置镜像），适配开发调试和生产部署场景；

- 执行效果：按Dockerfile中的指令（如基础镜像、复制文件、安装依赖、启动命令等）构建镜像，构建完成后可通过 `docker images` 查看，用于创建容器；

- 常用参数/示例（新增无缓存构建、指定Dockerfile路径参数）：

- `docker build -t backend:v1.0 .`：在当前目录（构建上下文）构建镜像，标签为backend:v1.0（默认使用当前目录的Dockerfile，最常用）；

- `docker build -t frontend:v2.0 --no-cache .`：无缓存构建镜像（修改Dockerfile或依赖后必用，避免缓存导致构建失败）；

- `docker build -t mysql:custom -f /root/docker/Dockerfile /root/docker/`：指定Dockerfile路径和构建上下文（Dockerfile不在当前目录时使用，灵活适配）；

- `docker build --build-arg VERSION=1.0 -t backend:v1.0 .`：通过构建参数传递变量（动态配置镜像参数，如版本号、依赖地址，开发常用）；

- 示例（离线环境构建自定义后端镜像）：`docker build -t backend:v1.0 --no-cache .` → 确保Dockerfile中使用的基础镜像已离线导入（如openjdk:8-jdk-alpine），构建上下文包含后端jar包和配置文件；

- 注意事项：构建前需确保Dockerfile语法正确（可通过 `docker build --dry-run -t test .` 验证语法）；离线环境构建时，所有依赖（如基础镜像、jar包、rpm包）必须提前放在构建上下文或服务器本地，避免依赖拉取失败；无缓存构建（--no-cache）会增加构建时间，仅在修改依赖或配置时使用。

#### 16. docker push 镜像名:标签 - 推送镜像到仓库（中频，公网/私有仓库常用）

- 作用：将本地构建或导入的镜像，推送到Docker官方仓库、私有仓库或内网仓库（用于镜像共享、多服务器部署）；

- 执行效果：镜像被上传到指定仓库，上传完成后可在其他服务器通过 `docker pull` 拉取使用；

- 常用参数/示例：

- `docker push 192.168.1.100:5000/nginx:1.24`：推送到内网私有仓库（企业内部多服务器部署常用，需提前给镜像打仓库标签）；

- `docker push username/nginx:1.24`：推送到Docker Hub官方仓库（需提前登录Docker Hub，`docker login`）；

- `docker push --disable-content-trust 192.168.1.100:5000/nginx:1.24`：禁用镜像签名验证推送（内网私有仓库无签名时使用）；

- 示例（推送镜像到内网私有仓库）：`docker login 192.168.1.100:5000` → 输入用户名密码登录 → `docker push 192.168.1.100:5000/nginx:1.24`；

- 注意事项：推送前需确保已登录目标仓库（`docker login`），退出登录用 `docker logout`；推送内网私有仓库时，需确保仓库地址可访问，且镜像标签格式正确（仓库地址/镜像名:标签）；离线环境无法推送镜像到公网仓库，仅适配内网私有仓库。

#### 17. docker pull 镜像名:标签 - 拉取镜像从仓库（中频，公网环境常用）

- 作用：从Docker官方仓库、私有仓库或内网仓库拉取镜像（公网环境部署镜像的常用方式，离线环境无需使用）；

- 执行效果：镜像被下载到本地服务器，下载完成后可通过 `docker images` 查看，用于创建容器；

- 常用参数/示例：

- `docker pull nginx:1.24`：从Docker官方仓库拉取nginx:1.24镜像（公网环境常用）；

- `docker pull 192.168.1.100:5000/mysql:5.7`：从内网私有仓库拉取MySQL镜像（企业内部多服务器部署常用）；

- `docker pull --platform linux/amd64 nginx:1.24`：指定平台拉取镜像（跨平台部署常用，如在ARM架构服务器拉取AMD64架构镜像）；

- 注意事项：拉取镜像需要公网或内网仓库访问权限；离线环境无法使用该命令，需提前通过 `docker load` 导入镜像；跨平台拉取镜像时，需确保服务器架构支持该镜像（如ARM架构服务器拉取AMD64镜像可能无法运行）。

#### 18. docker history 镜像名:标签 - 查看镜像分层（中频，调试/优化镜像常用）

- 作用：查看镜像的构建历史和分层信息，了解镜像各层的创建指令、大小和时间，用于优化镜像体积（减少层数、删除冗余文件）；

- 执行效果：输出镜像的每一层ID、创建时间、创建指令、层大小；

- 常用参数/示例：

- `docker history nginx:1.24`：查看nginx:1.24镜像的分层信息（默认输出，常用）；

- `docker history --no-trunc nginx:1.24`：显示完整的创建指令（不截断，便于查看完整命令，调试镜像常用）；

- `docker history --format "table {{.ID}}\t{{.CreatedBy}}\t{{.Size}}" nginx:1.24`：自定义输出格式（简洁直观，仅显示核心信息）；

- 示例（优化自定义镜像体积）：`docker history --no-trunc backend:v1.0` → 查看各层创建指令，删除冗余的安装依赖（如yum install后的缓存文件），减少镜像体积；

- 注意事项：镜像分层遵循「写时复制」原则，优化镜像时应尽量合并指令（如将多个RUN指令合并为一个），减少分层数量，降低镜像体积。

### （三）数据卷/目录挂载命令（数据持久化核心，高频）

核心场景：容器数据持久化、主机与容器文件交互、数据卷管理、挂载权限配置，避免容器删除后数据丢失，离线环境配置文件修改必用，新增挂载权限、数据卷备份/恢复等细节。

#### 19. docker volume ls - 查看所有数据卷（高频TOP19）

- 作用：查看Docker管理的数据卷（数据卷是Docker官方推荐的持久化方式，比目录挂载更便捷）；

- 执行效果：输出数据卷名称、驱动类型，数据卷默认存储路径为 `/var/lib/docker/volumes/`；

- 常用参数/示例（新增过滤参数）：

- `docker volume ls`：列出所有数据卷（默认，常用）；

- `docker volume ls --filter "name=mysql"`：过滤查看指定名称的数据卷（精准查找常用）；

- `docker volume ls --quiet`：仅输出数据卷名称（批量操作常用，如 `docker volume rm $(docker volume ls --quiet -f dangling=true)`）；

- 注意事项：数据卷由Docker统一管理，无需手动创建目录，适合长期持久化核心数据（如数据库数据）；数据卷默认存储在主机的 `/var/lib/docker/volumes/` 目录下，若主机磁盘空间不足，可修改Docker配置文件，指定数据卷存储路径。

#### 20. docker volume create 数据卷名 - 创建数据卷（高频TOP20）

- 作用：手动创建数据卷（用于容器挂载，持久化数据）；

- 执行效果：创建指定名称的数据卷，可通过 `docker volume ls` 查看，后续创建容器时通过 `-v 数据卷名:容器目录` 挂载；

- 常用参数/示例（新增数据卷驱动、标签参数）：

- `docker volume create mysql-data`：创建名为mysql-data的数据卷（默认驱动，常用）；

- `docker volume create --driver local --label env=prod mysql-data`：创建带标签的生产环境数据卷（数据卷分类管理常用）；

- `docker volume create --opt type=nfs --opt o=addr=192.168.1.200,rw --opt device=:/nfs/mysql mysql-data`：创建NFS类型数据卷（跨服务器数据共享常用，拓展场景）；

- 示例（创建生产环境MySQL数据卷）：`docker volume create --label env=prod mysql-data` → 后续部署MySQL容器时挂载：`docker run -d --name mysql -v mysql-data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=123456 mysql:5.7`；

- 注意事项：创建数据卷后，Docker会自动在 `/var/lib/docker/volumes/` 下创建对应目录，无需手动操作；创建NFS等非本地驱动数据卷时，需确保服务器已安装对应的驱动和依赖（如nfs-utils）。

#### 21. docker volume inspect 数据卷名 - 查看数据卷详情（高频TOP21，排查挂载问题必用）

- 作用：查看数据卷的存储路径、驱动类型、关联容器等详情，排查数据卷挂载异常问题；

- 执行效果：输出JSON格式的详细信息，核心关注「Mountpoint」字段（数据卷实际存储路径）；

- 常用参数/示例：

- `docker volume inspect mysql-data`：查看mysql-data数据卷详情（默认，常用）；

- `docker volume inspect --format '{{.Mountpoint}}' mysql-data`：提取数据卷实际存储路径（快速定位数据文件，备份常用）；

- `docker volume inspect --format '{{.Labels}}' mysql-data`：提取数据卷标签（数据卷分类管理常用）；

- 示例（排查mysql-data数据卷挂载异常）：`docker volume inspect mysql-data` → 确认「Mountpoint」路径是否正确，是否有权限问题，关联容器是否正常；

- 注意事项：若数据卷挂载异常，可通过该命令确认存储路径是否正确，是否有权限问题（如主机目录权限不足，需执行 `chmod 777 路径` 临时授权，生产环境建议配置精细化权限）。

#### 22. docker volume rm 数据卷名 - 删除数据卷（高频TOP22，清理无用数据卷）

- 作用：删除无用的数据卷（释放磁盘空间，清理环境）；

- 执行效果：数据卷被彻底删除，对应的存储目录及数据也会被删除（谨慎操作）；

- 常用参数/示例：

- `docker volume rm mysql-data`：删除指定数据卷（必须确认数据已备份，谨慎操作）；

- `docker volume prune`：批量删除所有未被容器使用的数据卷（日常清理必用，会提示确认）；

- `docker volume prune -f --filter "label=env=test"`：强制删除带test标签的未使用数据卷（精准清理测试环境数据卷，常用）；

- 注意事项：删除数据卷前，需确认该数据卷未被任何容器关联（包括已停止的容器）；数据卷删除后数据无法恢复，务必提前备份核心数据；批量清理（prune）时，建议结合过滤参数（如标签、名称），避免误删核心数据卷。

#### 23. docker cp 容器名:容器内路径 主机路径/容器名:容器内路径 - 主机与容器文件互传（高频TOP23，离线配置更新必用）

- 作用：实现主机与容器之间的文件/目录复制，用于备份容器内配置、更新容器内文件、导出容器内数据，离线环境配置更新核心命令；

- 执行效果：文件/目录从主机复制到容器，或从容器复制到主机，复制完成后可在目标路径查看；

- 常用参数/示例（新增递归复制、权限保留参数）：

- `docker cp nginx-web:/etc/nginx/nginx.conf /root/backup/`：将容器内的nginx.conf复制到主机/root/backup目录（备份配置常用）；

- `docker cp /root/new-nginx.conf nginx-web:/etc/nginx/`：将主机的新配置文件复制到容器内（离线更新配置常用）；

- `docker cp -r nginx-web:/usr/share/nginx/html /root/backup/`：递归复制容器内的目录（备份前端静态文件常用，-r=递归）；

- `docker cp --preserve-permissions /root/test.sh nginx-web:/root/`：复制文件时保留权限（避免容器内文件权限异常，生产环境推荐）；

- `docker cp container1:/file.txt container2:/file.txt`：容器之间复制文件（无需经过主机，多容器文件共享常用，拓展场景）；

- 示例（离线更新后端服务配置文件）：`docker cp --preserve-permissions /root/application.yml backend:/config/` → `docker restart backend`；

- 注意事项：复制目录时必须添加 `-r` 参数（递归复制），否则仅复制目录下的文件；复制文件时保留权限（--preserve-permissions）可避免容器内服务因权限不足无法读取文件；复制完成后建议验证文件是否正确（如通过 `docker exec` 命令查看容器内文件内容）。

### （四）Docker服务/网络命令（基础运维+拓展场景，高频+中频）

核心场景：Docker服务启停/自启/配置、网络创建/管理/连通性排查、跨网络通信、端口映射优化，新增Docker服务配置修改、网络安全、跨平台适配等拓展内容，适配生产环境基础运维和复杂网络场景需求。

#### 24. systemctl status docker - 查看Docker服务状态（高频TOP24，基础运维必用）

- 作用：查看Docker守护进程的运行状态、主进程ID、日志片段，确认Docker服务是否正常运行，是排查Docker服务异常的前置命令；

- 执行效果：输出Docker服务的加载状态（loaded）、运行状态（active/inactive）、主进程PID、最近日志信息，核心关注「Active: active (running)」；

- 常用参数/示例：

- `systemctl status docker`：查看Docker服务完整状态（默认，最常用）；

- `systemctl status docker --no-pager`：无分页查看状态（避免日志分页刷屏，快速浏览常用）；

- `systemctl status docker | grep "Active"`：仅过滤运行状态（快速判断服务是否正常）；

- 示例（排查Docker服务未启动问题）：`systemctl status docker --no-pager` → 查看日志片段，定位服务启动失败原因（如配置错误、端口占用）；

- 注意事项：若输出「Active: inactive (dead)」表示服务未运行，需执行 `systemctl start docker` 启动；若输出「failed」表示服务启动失败，需结合日志排查（`journalctl -u docker`）。

#### 25. systemctl start docker - 启动Docker服务（高频TOP25）

- 作用：启动Docker守护进程，服务器重启后、Docker服务停止后，需执行该命令恢复Docker环境；

- 执行效果：Docker服务启动，状态变为「active (running)」，所有配置了「--restart=always」的自启容器会自动启动；

- 常用参数/示例：

- `systemctl start docker`：启动Docker服务（默认，常用）；

- `systemctl start docker && echo "Docker服务启动成功"`：启动服务并输出成功提示（脚本自动化常用）；

- 注意事项：启动Docker服务前，确保SELinux已关闭（`setenforce 0`，临时关闭）或配置适配规则（`vi /etc/selinux/config`，永久关闭，SELINUX=disabled），避免兼容问题；启动后建议用 `systemctl status docker` 验证状态。

#### 26. systemctl restart docker - 重启Docker服务（高频TOP26）

- 作用：重启Docker守护进程，Docker配置文件修改（如daemon.json）、镜像加速器配置、网络配置变更后，需执行该命令生效；

- 执行效果：Docker服务先停止（所有运行中容器随之停止），再自动启动，自启容器恢复运行，新配置生效；

- 常用参数/示例：

- `systemctl restart docker`：重启Docker服务（默认，常用）；

- `systemctl restart docker && docker ps`：重启服务后查看运行中容器（验证服务恢复正常）；

- 注意事项：重启Docker服务会中断所有容器服务，生产环境建议在低峰期操作，提前备份核心数据（如数据库数据、配置文件）；若重启后容器无法启动，用 `docker logs` 排查容器启动失败原因。

#### 27. systemctl enable docker - 设置Docker服务开机自启（高频TOP27，生产环境必用）

- 作用：配置Docker服务随服务器开机自动启动，避免服务器重启后Docker服务未启动，导致容器无法运行；

- 执行效果：创建Docker服务的开机自启软链接（/etc/systemd/system/multi-user.target.wants/docker.service），服务器重启后，Docker服务自动启动；

- 常用参数/示例：

- `systemctl enable docker`：开启Docker服务开机自启（默认，常用）；

- `systemctl enable --now docker`：开启自启并立即启动Docker服务（首次部署Docker后常用，一步到位）；

- `systemctl is-enabled docker`：验证自启配置（输出「enabled」表示已开启，「disabled」表示未开启）；

- 示例（首次部署Docker后配置自启）：`systemctl enable --now docker` → `systemctl is-enabled docker` 验证；

- 注意事项：该命令仅配置Docker服务自启，容器自启需单独配置（创建容器时添加 `--restart=always` 参数）；若需关闭自启，执行 `systemctl disable docker`。

#### 28. systemctl stop docker - 停止Docker服务（中频TOP28）

- 作用：停止Docker守护进程，用于Docker服务升级、服务器维护等场景，需谨慎操作；

- 执行效果：Docker服务停止，状态变为「inactive (dead)」，所有运行中容器强制停止（可能导致数据损坏）；

- 常用参数/示例：

- `systemctl stop docker`：停止Docker服务（默认，常用）；

- `systemctl stop docker -t 30`：停止服务前等待30秒（让容器有时间保存数据，生产环境推荐）；

- 注意事项：停止Docker服务前，建议先手动停止所有容器（`docker stop $(docker ps -aq)`），避免强制停止导致数据损坏；仅在必要时（如升级、维护）执行，生产环境非紧急情况不推荐使用。

#### 29. journalctl -u docker [参数] - 查看Docker服务日志（中频TOP29，服务排障必用）

- 作用：查看Docker服务的完整运行日志，排查Docker服务启动失败、运行异常（如镜像导入失败、网络创建失败）等问题；

- 执行效果：输出Docker服务的所有日志（包括启动日志、错误日志、操作日志），支持实时监控、日志过滤和导出；

- 常用参数/示例：

- `journalctl -u docker`：查看Docker服务所有日志（默认，常用）；

- `journalctl -u docker -f`：实时监控Docker服务日志（类似 tail -f，排查服务运行中异常常用）；

- `journalctl -u docker --since "1h ago"`：查看过去1小时的服务日志（精准定位近期问题）；

- `journalctl -u docker --no-pager > /root/docker-service.log`：无分页导出日志到文件（日志分析、备份常用）；

- `journalctl -u docker | grep "error"`：过滤包含「error」的日志（快速定位错误原因）；

- 示例（排查Docker服务启动失败）：`journalctl -u docker --no-pager | grep "failed"` → 过滤启动失败相关日志，定位问题根源；

- 注意事项：日志会占用磁盘空间，建议定期清理（`journalctl --vacuum-size=100M`，保留100M日志）；若日志过多，可结合时间过滤（--since/--until）和关键词过滤，提升排查效率。

#### 30. docker network ls - 查看Docker网络（高频TOP30，网络排查必用）

- 作用：查看Docker创建的所有网络（默认网络+自定义网络），确认网络是否存在、驱动类型是否正确、关联容器数量，是网络配置和排查的基础命令；

- 执行效果：输出网络ID、网络名称、驱动类型（bridge/host/none/overlay/macvlan）、关联容器数量；

- 常用参数/示例（新增过滤、格式化参数）：

- `docker network ls`：查看所有网络（默认，最常用）；

- `docker network ls --filter "driver=bridge"`：过滤查看桥接网络（默认网络类型，常用）；

- `docker network ls --filter "name=app-network"`：过滤查看指定名称的网络（精准查找常用）；

- `docker network ls --format "table {{.ID}}\t{{.Name}}\t{{.Driver}}\t{{.Containers}}"`：自定义输出格式（简洁直观，仅显示核心信息）；

- `docker network ls -q`：仅输出网络ID（批量操作常用，如 `docker network rm $(docker network ls -q -f dangling=true)`）；

- 示例（排查自定义网络是否创建）：`docker network ls --filter "name=app-network"` → 确认网络是否存在，驱动类型是否为bridge；

- 注意事项：Docker默认网络包括3种：bridge（桥接网络，默认容器使用）、host（主机网络，容器共享主机网络）、none（无网络，容器无法联网）；多容器协同建议使用自定义网络，避免端口冲突和网络隔离问题。

#### 31. docker network create [参数] 网络名 - 创建自定义网络（高频TOP31，多容器协同必用）

- 作用：创建自定义网络（桥接网络、overlay网络、macvlan网络等），实现多容器之间的通信、网络隔离、固定IP配置，适配前端+后端+数据库等多容器协同场景；

- 执行效果：创建指定名称和类型的自定义网络，可通过 `docker network ls` 查看，后续容器可通过 `--network` 参数加入该网络；

- 常用参数/示例（新增网络类型、子网、网关、固定IP参数）：

- `docker network create app-network`：创建默认桥接类型的自定义网络（最常用，多容器协同基础）；

- `docker network create --driver bridge --subnet=192.168.1.0/24 --gateway=192.168.1.1 app-network`：创建指定子网和网关的桥接网络（可给容器分配固定IP，生产环境推荐）；

- `docker network create --driver macvlan --subnet=192.168.0.0/24 --gateway=192.168.0.1 --opt parent=eth0 macvlan-network`：创建macvlan网络（容器直接占用物理网络IP，类似物理机，拓展场景）；

- `docker network create --driver overlay overlay-network`：创建overlay网络（跨主机容器通信， swarm集群常用，拓展场景）；

- `docker network create --label env=prod app-network`：创建带生产环境标签的网络（网络分类管理常用）；

- 示例（创建带固定子网的自定义网络并部署容器）：`docker network create --subnet=192.168.1.0/24 app-network` → `docker run -d --name mysql --network app-network --ip=192.168.1.10 -e MYSQL_ROOT_PASSWORD=123456 mysql:5.7`（给MySQL容器分配固定IP）；

- 注意事项：创建自定义网络时，子网和网关需避免与主机网络、其他网络冲突；macvlan和overlay网络适用于复杂场景（跨主机通信、物理网络适配），需提前规划网络配置；容器加入自定义网络后，可通过容器名直接通信（无需IP）。

#### 32. docker network connect 网络名 容器名/容器ID - 连接容器到网络（中频TOP32）

- 作用：将已创建的容器加入到指定网络（支持一个容器加入多个网络，实现多网络通信），适配容器网络变更、多网络协同场景；

- 执行效果：容器成功加入指定网络，可通过该网络与其他容器通信，原网络连接保留（一个容器可拥有多个网络IP）；

- 常用参数/示例：

- `docker network connect app-network backend`：将backend容器加入app-network网络（常用）；

- `docker network connect --ip=192.168.1.20 app-network backend`：给容器分配固定IP并加入网络（生产环境精准配置常用）；

- `docker network connect --alias backend-alias app-network backend`：给容器设置网络别名（其他容器可通过别名通信，灵活适配）；

- 示例（将后端容器加入两个网络）：`docker network connect app-network backend` → `docker network connect db-network backend`（后端容器可同时与app-network和db-network中的容器通信）；

- 注意事项：容器加入网络后，需重启容器（`docker restart 容器名`）使配置生效；分配固定IP时，需确保IP未被其他容器占用，且在网络子网范围内；一个容器最多可加入多个网络，实现多网络隔离通信。

#### 33. docker network disconnect 网络名 容器名/容器ID - 断开容器与网络的连接（中频TOP33）

- 作用：将容器从指定网络中移除（断开网络连接，保留容器其他配置），适配网络隔离、容器迁移等场景；

- 执行效果：容器与指定网络断开连接，无法再通过该网络与其他容器通信，原其他网络连接保留；

- 常用参数/示例：

- `docker network disconnect app-network backend`：将backend容器从app-network网络中移除（常用）；

- `docker network disconnect -f app-network backend`：强制断开容器与网络的连接（容器运行中也可断开，紧急情况使用）；

- 示例（断开测试容器与生产网络的连接）：`docker network disconnect -f prod-network test-container`；

- 注意事项：断开容器与核心网络（如数据库网络）的连接前，需确认容器已停止服务，避免业务中断；若容器仅加入一个网络，断开后容器将无法联网（需重新连接网络或加入其他网络）。

#### 34. docker network inspect 网络名/网络ID - 查看网络详情（中频TOP34，网络排障必用）

- 作用：查看网络的完整配置信息（子网、网关、驱动、关联容器、IP分配等），排查网络通信异常、IP冲突、网络配置错误等问题；

- 执行效果：输出JSON格式的网络详情，核心关注「Subnet」（子网）、「Gateway」（网关）、「Containers」（关联容器及IP）；

- 常用参数/示例：

- `docker network inspect app-network`：查看app-network网络完整详情（默认，常用）；

- `docker network inspect --format '{{.Subnet}} {{.Gateway}}' app-network`：提取网络子网和网关（快速确认网络配置）；

- `docker network inspect --format '{{range .Containers}}{{.Name}}: {{.IPv4Address}}{{end}}' app-network`：提取网络内关联容器及IP（排查IP冲突常用）；

- 示例（排查网络内IP冲突）：`docker network inspect --format '{{range .Containers}}{{.Name}}: {{.IPv4Address}}{{end}}' app-network` → 查看所有容器IP，确认是否有重复IP；

- 注意事项：输出信息为JSON格式，可结合 `jq` 工具格式化（`docker network inspect app-network | jq '.'`），更便于阅读；提取指定字段时，需熟悉网络JSON结构，避免字段路径错误。

#### 35. docker network rm 网络名/网络ID - 删除无用网络（中频TOP35，网络清理必用）

- 作用：删除无用的自定义网络（释放网络资源，清理网络环境），适配网络配置变更、环境清理等场景；

- 执行效果：网络被彻底删除，`docker network ls` 中不再显示该网络，关联的容器将与该网络断开连接；

- 常用参数/示例：

- `docker network rm app-network`：删除指定自定义网络（常用）；

- `docker network rm $(docker network ls -q -f dangling=true)`：批量删除所有未被容器使用的网络（日常清理必用）；

- `docker network rm -f app-network`：强制删除网络（即使有容器关联，会同时断开容器与网络的连接，紧急情况使用）；

- 示例（清理测试环境无用网络）：`docker network rm $(docker network ls -q -f label=env=test)`；

- 注意事项：删除网络前，需确认网络未被核心容器关联（通过 `docker network inspect 网络名` 查看关联容器）；默认网络（bridge/host/none）无法删除；强制删除（-f参数）会断开容器与网络的连接，可能导致业务中断，非紧急情况不推荐使用。

#### 36. docker port 容器名/容器ID - 查看容器端口映射（高频TOP36，端口排查必用）

- 作用：查看容器的端口映射配置（主机端口与容器端口的对应关系），排查端口访问异常、端口映射错误等问题；

- 执行效果：输出容器的端口映射信息，格式为「容器端口/协议 → 主机IP:主机端口」；

- 常用参数/示例：

- `docker port nginx-web`：查看nginx-web容器的所有端口映射（默认，常用）；

- `docker port nginx-web 80/tcp`：查看容器80端口（TCP协议）的映射情况（精准排查指定端口常用）；

- 示例（排查Nginx容器端口映射）：`docker port nginx-web` → 输出「80/tcp → 0.0.0.0:80」表示容器80端口映射到主机所有IP的80端口，外部可正常访问；

- 注意事项：若输出为空，说明容器未配置端口映射（可能使用了host网络或none网络）；若端口映射错误，需停止容器并重新创建（修改 `-p` 参数）。

## 二、Docker Compose 命令（多容器编排，高频+中频，全场景覆盖）

核心场景：多容器协同部署（前端+后端+数据库+缓存等）、批量启停/重启服务、配置文件管理、镜像构建/推送、跨环境适配（开发/测试/生产），新增Compose配置覆盖、健康检查集成、环境变量管理、swarm集群适配等拓展内容，适配复杂应用全生命周期运维。

前置条件：已编写 `docker-compose.yml` 配置文件（核心配置文件，定义服务、网络、数据卷、环境变量、健康检查等），放在自定义目录（如 `/root/app/`）；支持多环境配置（`docker-compose.dev.yml` 开发环境、`docker-compose.prod.yml` 生产环境）。

### （一）核心编排命令（高频，日常运维必用）

#### 37. docker compose up -d [服务名] - 后台启动服务（高频TOP37，多容器部署必用）

- 作用：基于 `docker-compose.yml`（或指定配置文件），创建并后台启动所有（或指定）服务容器，自动创建所需的网络、数据卷，是多容器部署的核心命令；

- 执行效果：所有指定服务容器后台运行，终端可正常操作；若容器不存在则创建，若镜像不存在（离线环境）则提示导入，若配置变更则更新容器配置；

- 常用参数/示例（新增多环境配置、依赖构建、强制重建参数）：

- `docker compose up -d`：进入配置文件目录，后台启动所有服务（默认，最常用）；

- `docker compose -f /root/app/docker-compose.yml up -d`：指定配置文件路径启动服务（无需进入目录，灵活适配）；

- `docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d`：合并生产环境配置文件启动服务（多环境适配，生产环境常用）；

- `docker compose up -d backend mysql`：仅启动backend和mysql服务（精准启动，不影响其他服务）；

- `docker compose up --build -d`：构建自定义镜像（若服务配置了build字段）并启动服务（修改Dockerfile或依赖后必用）；

- `docker compose up --force-recreate -d`：强制重建所有容器（配置重大变更后生效，如网络、数据卷变更，谨慎使用）；

- `docker compose up --no-start`：仅创建容器，不启动服务（调试容器配置常用）；

- 示例（离线部署生产环境多容器应用）：`cd /root/app` → `docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d`（确保所有服务镜像已离线导入）；

- 注意事项：启动前需验证配置文件正确性（`docker compose config`）；离线环境需提前导入所有服务对应的镜像（包括基础镜像、自定义镜像）；多环境配置文件中，后续文件会覆盖前序文件的相同配置，需注意配置优先级。

#### 38. docker compose ps [服务名] - 查看Compose服务状态（高频TOP38）

- 作用：查看 `docker-compose.yml` 配置文件中定义的所有（或指定）服务容器状态，快速掌握多容器运行情况（运行中/已停止/异常）；

- 执行效果：输出容器名称、容器ID、启动命令、状态、端口映射、所属服务，仅显示当前Compose项目管理的容器（区别于 `docker ps`）；

- 常用参数/示例（新增过滤、格式化参数）：

- `docker compose ps`：查看所有服务状态（默认，常用）；

- `docker compose ps backend`：仅查看backend服务状态（精准查看常用）；

- `docker compose ps -q`：仅输出运行中容器的ID（批量操作常用，如 `docker compose exec -it $(docker compose ps -q backend) /bin/bash`）；

- `docker compose ps --services`：仅输出所有服务名称（快速确认服务列表，脚本自动化常用）；

- `docker compose ps --format "table {{.Name}}\t{{.State}}\t{{.Ports}}"`：自定义输出格式（简洁直观，仅显示核心信息）；

- `docker compose ps --filter "status=running"`：过滤查看运行中的服务（快速排查正常运行的服务）；

- 示例（排查生产环境服务状态）：`cd /root/app` → `docker compose ps --filter "status=exited"` → 查看已停止的服务，定位异常服务；

- 注意事项：该命令仅显示当前Compose项目的容器，不会显示其他独立创建的容器；若服务状态为「Exited」，需用 `docker compose logs` 排查停止原因。

#### 39. docker compose logs [参数] [服务名] - 查看Compose服务日志（高频TOP39，多容器排障必用）

- 作用：查看Compose管理的单个/所有服务的运行日志，排查多容器协同问题（如后端无法连接数据库、前端无法访问后端接口），是多容器排障的核心命令；

- 执行效果：输出指定服务或所有服务的日志（包括启动日志、错误日志、业务日志），支持实时监控、日志过滤、日志导出，比 `docker logs` 更适配多容器场景；

- 常用参数/示例（新增日志导出、过滤、时间范围参数）：

- `docker compose logs`：查看所有服务的日志（快速排查整体问题，常用）；

- `docker compose logs -f backend`：实时监控backend服务（后端）的日志（多容器排障必用）；

- `docker compose logs -n 50 mysql`：查看mysql服务最后50行日志（精准定位近期问题）；

- `docker compose logs -t`：输出日志时带时间戳（便于定位问题发生时间，生产环境推荐）；

- `docker compose logs --since 1h backend`：查看backend服务过去1小时的日志（精准排查近期异常）；

- `docker compose logs --no-color backend > /root/backend-logs.txt`：无颜色导出后端日志到文件（日志分析、备份常用）；

- `docker compose logs backend | grep "connection refused"`：过滤后端服务中包含「连接拒绝」的日志（快速定位通信异常问题）；

- 示例（排查后端无法连接数据库问题）：`cd /root/app` → `docker compose logs -f backend | grep "mysql"` → 过滤后端与数据库相关的日志，定位错误原因（如密码错误、地址错误）；

- 注意事项：若未指定服务名，会输出所有服务的日志，建议按服务名过滤查看，避免日志刷屏；日志导出后可结合文本工具（如grep、sed）分析；生产环境建议配置日志轮转（如通过docker-compose.yml的logging字段），避免日志占用过多磁盘空间。

#### 40. docker compose down [参数] - 停止并删除Compose服务（高频TOP40，清理多容器环境必用）

- 作用：停止并删除Compose管理的所有（或指定）服务容器、网络（默认不删除数据卷和镜像），清理多容器环境，适配应用升级、环境重建等场景；

- 执行效果：指定服务的容器停止并删除，关联的网络被删除；数据卷（配置了external或named volume）和镜像默认保留，数据安全；

- 常用参数/示例（新增删除数据卷、镜像、孤立容器参数）：

- `docker compose down`：停止并删除所有容器、网络（默认，最常用）；

- `docker compose down -v`：停止并删除容器、网络、数据卷（-v=volume，谨慎操作，数据卷数据会丢失）；

- `docker compose down --rmi all`：停止并删除容器、网络，同时删除所有服务使用的镜像（不推荐，避免误删核心镜像）；

- `docker compose down --rmi local`：仅删除本地构建的镜像（保留基础镜像，相对安全，开发环境常用）；

- `docker compose down --remove-orphans`：删除未在配置文件中定义的孤立容器（清理冗余容器，日常维护常用）；

- `docker compose down backend`：仅停止并删除backend服务的容器和关联网络（精准清理，不影响其他服务）；

- 示例（清理测试环境多容器应用）：`cd /root/test-app` → `docker compose down -v --remove-orphans`（彻底清理测试环境，包括数据卷）；

- 注意事项：`-v` 参数会删除数据卷，务必确认数据已备份（核心数据建议使用外部数据卷或主机目录挂载，避免误删）；`--rmi` 参数删除镜像前，需确认镜像未被其他项目使用；仅在需要彻底清理环境时使用，日常维护用 `docker compose stop` 即可。

#### 41. docker compose stop [服务名] - 停止Compose服务（高频TOP41）

- 作用：停止Compose管理的单个/所有服务容器（服务配置和数据保留），适配服务维护、配置更新等场景，后续可通过 `docker compose start` 重启；

- 执行效果：指定服务的容器停止，状态变为「Exited」，网络、数据卷、镜像保留，服务配置不变；

- 常用参数/示例：

- `docker compose stop`：停止所有服务（常用）；

- `docker compose stop backend mysql`：仅停止backend和mysql服务（精准停止，不影响前端等其他服务）；

- `docker compose stop -t 30 backend`：停止backend服务前等待30秒（让服务有时间保存数据，生产环境推荐）；

- 示例（停止后端服务进行配置更新）：`cd /root/app` → `docker compose stop -t 30 backend` → 修改配置文件后重启；

- 注意事项：停止服务后，可通过 `docker compose start` 重启，数据不会丢失；适合临时维护服务时使用，无需彻底删除容器。

#### 42. docker compose start [服务名] - 启动Compose服务（高频TOP42）

- 作用：启动Compose管理的单个/所有已停止的服务容器（保留原有配置和数据），适配服务维护完成后恢复运行场景；

- 执行效果：已停止的服务容器启动，状态变为「Up」，服务恢复运行，网络、数据卷、配置不变；

- 常用参数/示例：

- `docker compose start`：启动所有已停止的服务（常用）；

- `docker compose start backend`：仅启动backend服务（维护完成后精准重启，不影响其他服务）；

- 示例（恢复维护后的后端服务）：`cd /root/app` → `docker compose start backend` → `docker compose ps backend` 验证状态；

- 注意事项：启动前需确认服务容器已停止（通过 `docker compose ps` 查看状态）；若启动失败，用 `docker compose logs` 查看日志排查（如配置错误、端口占用）；启动后建议验证服务可用性（如接口调用、健康检查）。

#### 43. docker compose restart [服务名] - 重启Compose服务（高频TOP43）

- 作用：重启Compose管理的单个/所有服务容器（等价于 `docker compose stop + docker compose start`），适配服务配置变更、依赖更新后生效场景；

- 执行效果：指定服务的容器先停止，再自动启动，原有配置、数据、网络保留，新配置生效；

- 常用参数/示例：

- `docker compose restart`：重启所有服务（配置批量更新后必用，如修改多服务环境变量后）；

- `docker compose restart backend`：仅重启backend服务（精准重启，不影响前端、数据库等其他服务）；

- `docker compose restart -t 20 backend`：重启backend服务前等待20秒（让服务保存数据，生产环境推荐）；

- 示例（修改后端配置后重启服务）：`cd /root/app` → `docker compose restart -t 20 backend`；

- 注意事项：重启服务会短暂中断服务，生产环境建议在低峰期操作；若重启后服务异常，优先查看日志（`docker compose logs`）；核心服务重启后，需验证服务可用性（如健康检查状态、业务接口正常调用）。

### （二）拓展编排命令（中频，复杂场景适配）

#### 44. docker compose exec [参数] 服务名 命令 - 进入Compose服务容器执行命令（中频TOP44，调试必用）

- 作用：进入Compose管理的运行中服务容器，执行命令（修改配置文件、调试服务、查看日志、验证依赖），适配多容器场景下的容器交互；

- 执行效果：进入指定服务的容器终端，或执行单条命令，输出执行结果，支持用户切换、后台执行；

- 常用参数/示例（新增用户切换、权限保留、端口检查参数）：

- `docker compose exec -it backend /bin/bash`：交互式进入backend服务容器终端（调试必用，-i=交互，-t=伪终端）；

- `docker compose exec -u root backend /bin/bash`：以root用户身份进入容器（修改配置文件、安装工具必用）；

- `docker compose exec backend ls /config`：在backend容器内执行单条命令（无需进入终端，快速查看文件）；

- `docker compose exec -d backend touch /tmp/test.txt`：后台在容器内执行命令（不阻塞终端，脚本自动化常用）；

- `docker compose exec --preserve-permissions backend cp /config/application.yml /tmp/`：复制文件时保留权限（避免权限异常，生产环境推荐）；

- `docker compose exec backend netstat -an | grep 8080`：查看容器内端口占用情况（排查端口冲突常用）；

- 示例（进入后端容器修改配置并验证）：`cd /root/app` → `docker compose exec -it -u root backend /bin/bash` → `vi /config/application.yml` → `java -jar /app/backend.jar --test` 验证配置；

- 注意事项：仅能进入「运行中」的服务容器（状态为Up）；若容器未安装bash（如轻量镜像），用 `sh` 替代 `bash`（`docker compose exec -it backend /bin/sh`）；执行命令时需确保容器内已安装对应工具（如netstat、vi，未安装可通过容器内包管理器安装）。

#### 45. docker compose config [参数] - 验证Compose配置文件（中频TOP45，启动前必用）

- 作用：验证 `docker-compose.yml`（及多环境配置文件）的语法正确性、配置完整性，排查配置错误（如语法错误、参数错误、依赖错误），避免因配置错误导致服务启动失败；

- 执行效果：输出格式化后的配置文件内容（合并多环境配置），若配置有误，会提示具体错误信息（如“invalid field 'xxx'”“dependency not found”）；

- 常用参数/示例：

- `docker compose config`：验证当前目录的docker-compose.yml配置（默认，常用）；

- `docker compose -f docker-compose.yml -f docker-compose.prod.yml config`：验证合并生产环境配置后的完整性（生产环境启动前必用）；

- `docker compose config --quiet`：仅验证配置正确性，不输出格式化内容（脚本自动化常用，无错误则无输出）；

- `docker compose config --services`：仅输出所有服务名称（快速确认服务列表，验证配置中的服务定义）；

- `docker compose config --volumes`：仅输出所有数据卷定义（验证数据卷配置，避免挂载错误）；

- 示例（生产环境启动前验证配置）：`cd /root/app` → `docker compose -f docker-compose.yml -f docker-compose.prod.yml config` → 确认配置无错误后启动服务；

- 注意事项：启动服务前建议先执行该命令，验证配置正确性；若配置文件中引用了环境变量（如 `.env` 文件中的变量），会自动替换为实际值，需确保环境变量已定义；多环境配置合并时，后续文件会覆盖前序文件的相同配置，需注意配置优先级。

#### 46. docker compose build [参数] [服务名] - 构建自定义镜像（中频TOP46，自定义镜像部署必用）

- 作用：基于 `docker-compose.yml` 配置文件中的build字段（指定Dockerfile路径和构建上下文），构建单个/所有服务的自定义镜像（如后端服务镜像、前端打包镜像），适配开发调试和生产部署场景；

- 执行效果：按Dockerfile中的指令（基础镜像、复制文件、安装依赖、启动命令等）构建镜像，构建完成后可用于启动服务，镜像标签由配置文件指定；

- 常用参数/示例（新增无缓存构建、指定构建参数、镜像推送参数）：

- `docker compose build`：构建配置文件中所有定义的自定义镜像（默认，常用）；

- `docker compose build backend`：仅构建backend服务的自定义镜像（精准构建，不影响其他服务）；

- `docker compose build --no-cache backend`：无缓存构建backend服务镜像（修改Dockerfile或依赖后必用，避免缓存导致构建失败）；

- `docker compose build --build-arg VERSION=1.0.0 backend`：通过构建参数传递变量（动态配置镜像版本、依赖地址，开发常用）；

- `docker compose build --push backend`：构建镜像后自动推送到指定仓库（需配置镜像标签为仓库地址，公网/私有仓库常用）；

- `docker compose build --progress plain backend`：显示详细的构建过程（调试构建失败常用，输出每一步的执行日志）；

- 示例（离线环境构建生产环境后端镜像）：`cd /root/app` → `docker compose build --no-cache --build-arg ENV=prod backend` → 确保Dockerfile中使用的基础镜像已离线导入，构建上下文包含后端jar包和配置文件；

- 注意事项：构建前需确保Dockerfile语法正确（可通过 `docker build --dry-run` 验证）；离线环境构建时，所有依赖（基础镜像、jar包、rpm包）必须提前放在构建上下文或服务器本地，避免依赖拉取失败；无缓存构建（--no-cache）会增加构建时间，仅在修改依赖或配置时使用。

#### 47. docker compose push [服务名] - 推送Compose服务镜像（中频，公网/私有仓库常用）

- 作用：将Compose管理的单个/所有服务镜像（自定义镜像），推送到Docker官方仓库、私有仓库或内网仓库，用于多服务器部署、镜像共享；

- 执行效果：镜像被上传到指定仓库（需配置镜像标签为仓库地址），上传完成后可在其他服务器通过 `docker compose pull` 拉取使用；

- 常用参数/示例：

- `docker compose push`：推送所有服务镜像（常用，多服务器部署前必用）；

- `docker compose push backend`：仅推送backend服务镜像（精准推送，不影响其他服务）；

- `docker compose push --ignore-push-failures`：忽略推送失败的镜像，继续推送其他镜像（批量推送时常用，避免单个镜像失败导致整体中断）；

- 示例（推送生产环境服务镜像到内网私有仓库）：`cd /root/app` → `docker login 192.168.1.100:5000`（登录私有仓库） → `docker compose push`；

- 注意事项：推送前需确保镜像标签格式正确（仓库地址/镜像名:标签，如 192.168.1.100:5000/backend:v1.0）；需提前登录目标仓库（`docker login`），退出登录用 `docker logout`；离线环境无法推送镜像到公网仓库，仅适配内网私有仓库；推送失败时，检查仓库地址是否可访问、镜像是否存在、登录权限是否有效。

#### 48. docker compose pull [服务名] - 拉取Compose服务镜像（中频，公网/内网仓库常用）

- 作用：从Docker官方仓库、私有仓库或内网仓库，拉取Compose管理的单个/所有服务镜像（公网环境部署常用，离线环境无需使用）；

- 执行效果：镜像被下载到本地服务器，下载完成后可通过 `docker compose up -d` 启动服务；

- 常用参数/示例：

- `docker compose pull`：拉取所有服务镜像（默认，公网环境部署常用）；

- `docker compose pull backend`：仅拉取backend服务镜像（精准拉取，不影响其他服务）；

- `docker compose pull --platform linux/amd64`：指定平台拉取镜像（跨平台部署常用，如在ARM架构服务器拉取AMD64架构镜像）；

- `docker compose pull --ignore-pull-failures`：忽略拉取失败的镜像，继续拉取其他镜像（批量拉取时常用）；

- 示例（公网环境部署多容器应用）：`cd /root/app` → `docker compose pull` → `docker compose up -d`；

- 注意事项：拉取镜像需要公网或内网仓库访问权限；离线环境无法使用该命令，需提前通过 `docker load` 导入所有服务镜像；跨平台拉取镜像时，需确保服务器架构支持该镜像（如ARM架构服务器拉取AMD64镜像可能无法运行）；拉取前建议验证镜像标签正确性，避免拉取错误版本。

#### 49. docker compose top [服务名] - 查看Compose服务进程（中频TOP49，资源排查必用）

- 作用：查看Compose管理的单个/所有服务容器内运行的进程，排查容器内进程异常、资源占用过高（CPU/内存）等问题；

- 执行效果：输出每个服务容器的PID、用户、进程命令、CPU占用、内存占用，快速掌握容器内进程运行情况；

- 常用参数/示例：

- `docker compose top`：查看所有服务容器内的进程（默认，常用）；

- `docker compose top backend`：仅查看backend服务容器内的进程（精准排查，定位后端进程异常）；

- 示例（排查后端服务CPU占用过高问题）：`cd /root/app` → `docker compose top backend` → 查看容器内占用CPU过高


> （注：文档部分内容可能由 AI 生成）