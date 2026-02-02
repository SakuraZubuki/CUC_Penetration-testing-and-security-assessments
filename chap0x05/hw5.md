## 实验一：以 MySQL 为例使用容器网络
### 步骤一：启动MySQL
#### 1. 创建⽹络
```bash
docker network create todo-app
```
![](创建网络.png)
#### 2. 启动 MySQL 容器并将其附加到⽹络。同时定义⼀些环境变量，数据库将使⽤这些变量来初始化数据库。
```bash
docker run -d \
--network todo-app --network-alias mysql \
-v todo-mysql-data:/var/lib/mysql \
-e MYSQL_ROOT_PASSWORD=secret \
-e MYSQL_DATABASE=todos \
mysql:8.0
```
![](启动mysql容器.png)
#### 3. 若要确认数据库已启动并正在运⾏，请连接到数据库并验证它是否已连接。
```bash
docker exec -it <mysql-container-id> mysql -u root -p
mysql> SHOW DATABASES;
```
![](连接数据库.png)
#### 4. 退出 MySQL shell 以返回到计算机上的 shell。
```sql
mysql> exit
```
![](连接数据库.png)
我们拥有了⼀个 todos 数据库，可供使⽤

### 步骤二：连接 MySQL
#### 1. 使⽤ nicolaka/netshoot 镜像启动⼀个新容器。确保将其连接到同⼀⽹络。
```bash
docker run -it --network todo-app nicolaka/netshoot
```
![](启动新容器.png)
#### 2. 在容器中，使⽤ dig 命令，这是⼀个有⽤的 DNS ⼯具。将查找主机名为mysql 的 IP 地址。
```bash
dig mysql
```
![](查找ip.png)

### 步骤三：使 TODO 应用程序使用 MYSQL
#### 1. 指定前⾯的每个环境变量，并将容器连接到应⽤⽹络。请确保在运⾏此命令时位于⽬录中 getting-started-app。
```bash
docker run -dp 127.0.0.1:3000:3000 \
-w /app -v "$(pwd):/app" \
--network todo-app \
-e MYSQL_HOST=mysql \
-e MYSQL_USER=root \
-e MYSQL_PASSWORD=secret \
-e MYSQL_DB=todos \
node:18-alpine \
sh -c "yarn install && yarn run dev"
```
![](切换目录连接网络.png)
#### 2. 查看容器⽇志，应该会看到类似于以下内容的消息，这表明它正在使⽤mysql 数据库。
```bash
docker logs -f <container-id>
```
![](查看容器日志.png)

#### 3. 在浏览器中打开应⽤程序，然后将⼀些项⽬添加到待办事项列表中。
![](添加新项目.png)
#### 4. 连接到 mysql 数据库并证明项⽬正在写⼊数据库。密码是 secret.
```bash
docker exec -it <mysql-container-id> mysql -p todos
```
![](连接mysql数据库.png)
#### 5. 在 mysql shell 中，运⾏以下命令：
```sql
mysql> select * from todo_items;
```
![](查看新项目.png)

## 实验二

### 步骤一：创建 Compose 文件
在目录中 getting-started-app ，创建名为 compose.yaml 的文件。
```bash
touch getting-started-app
```
![](创建compose文件.png)
### 步骤二：使用 Docker Compose 定义应用服务
![](定义应用服务.png)
### 步骤三：使用 Docker Compose 定义 MySQL 服务
![](编辑yaml文件.png)
### 步骤四：运行应用程序堆栈
#### 1. 确保没有容器的其他副本⾸先运⾏。⽤于 docker ps 列出容器并删除
```bash
docker rm -f <ids> 
```
![](删除容器.png)
#### 2. 使⽤命令 docker compose up 启动应⽤程序堆栈。添加 -d 标志以在后台运⾏所有内容。
```bash
docker compose up -d
```
![](运行应用程序堆栈.png)
#### 3. 使⽤命令 docker compose logs -f 查看⽇志。你将看到每个服务的⽇志交错到⼀个流中。当你想观察与时间相关的问题时，这⾮常有⽤。该 -f 标志跟随⽇志，因此将在⽣成时为您提供实时输出
```bash
docker compose logs -f
```
![](查看日志.png)
#### 4. 服务名称显示在⾏⾸（通常为彩⾊），以帮助区分消息。如果要查看特定服务的⽇志，可以在 logs 命令的末尾添加服务名称（例如， docker compose logs -f app）。
```bash
docker compose logs -f app
```
![](添加服务名称.png)
#### 5. 在浏览器中打开 http://localhost:3000 并看到它正在运⾏。
![](进入浏览器程序.png)
### 步骤五：关掉 Docker Compose
```bash
docker compose down
```
![](关掉dockercompose.png)


