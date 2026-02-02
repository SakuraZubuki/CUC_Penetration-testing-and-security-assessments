# 第三章：基于容器技术的渗透测试靶场环境构建

## 实验一：在 Harbor 上分享镜像
### 步骤一：在本地构建 Harbor 镜像仓库
#### 1.部署docker compose
**docker compose于 https://github.com/docker/compose/releases 获取**
```
# 复制文件到bin目录
sudo cp docker-compose-linux-x86_64 /usr/local/bin/docker-compose
# 添加可执行权限
sudo chmod +x /usr/local/bin/docker-compose
```
![](部署docker_compose.png)

#### 2.获取harbor并解压
**harbor于 https://github.com/goharbor/harbor/releases 获取**
![](获取harbor并解压.png)

#### 3.修改配置文件
![](修改配置文件.png)
**此处将hostname改为主机ip，端口号改为9999**

#### 4.安装harbor
```
sudo ./install.sh
```
![](安装harbor.png)

#### 5.进入harbor的网页端
![](进入harbor.png)
**从配置文件中可知默认用户名为admin，默认密码为Harbor12345**

### 步骤二：向构建好的Harbor仓库推送镜像
#### 1. 使⽤命令 docker login -u YOUR-USER-NAME 登录到 Harbor。
```
docker login -u YOUR-USER-NAME
```
**在之前的配置文件中可知默认用户名为admin，默认密码为Harbor12345**
![](登录harbor.png)

#### 2. 使⽤ docker tag 命令为 getting-started 映像指定⼀个新名称。替换 YOUR-USER-NAME 为你的 Docker ID。
```
docker tag getting-started YOUR-USER-NAME/getting-started
```
**此处将getting-started指定新名称为127.168.53.129:9999/library/getting-started**
![](为镜像打标签.png)

#### 3. 再次运⾏ docker push 命令。如果没有向镜像名称添加 tag，则Docker 使⽤ latest 作为标记。
```
docker push YOUR-USER-NAME/getting-started
```
![](推送镜像.png)

#### 4. 运⾏你账户下的镜像
```
docker run -dp 0.0.0.0:3000:3000 YOUR-USER-NAME/getting start
```
![](运行镜像.png)

#### 5.在网页端查看推送的镜像
![](查看已推送镜像.png)

## 实验二：查看并理解容器的文件系统

### 步骤一：理解容器之间文件系统的相互隔离
#### 1. 启动⼀个 Alpine 容器并访问其 shell。
```
docker run -it --name=mytest alpine
```
![](启动容器访问shell.png)

#### 2. 在容器中，创建⼀个 greeting.txt 包含 hello inside.
```
/ # echo "hello" > greeting.txt
```
![](创建greeting文件.png)

#### 3. 退出容器。
```
/ # exit
```
![](退出容器.png)

#### 4. 运⾏新的 Alpine 容器，并使⽤该 cat 命令验证该⽂件是否不存在。
```
docker run alpine cat greeting.txt
```
```
应会看到类似于以下内容的输出，该输出指示新容器中不存在该⽂件。
# cat: can't open 'greeting.txt': No such file or directory
```
![](验证文件是否存在.png)

#### 5. 继续删除刚刚的容器。
##### 查看所有容器的id
```
docker ps --all
```
![](查看所有容器.png)
##### 删除刚刚创建的容器
```
docker rm -f <container-id>
```
![](删除容器.png)

### 步骤二：持久化存储容器中的数据库文件
#### 1. 使⽤命令 docker volume create 创建卷。
```
docker volume create todo-db
```
![](创建卷.png)
#### 2. 再次停⽌并删除 TODO 应⽤容器，因为它仍在运⾏⽽不使⽤持久卷。
```
docker rm -f <id> todo
```
**此步在步骤一的5已完成**

#### 3. 启动 TODO 应⽤容器，但添加⽤于指定卷装载 --mount 的选项。为卷命名，并将其装载到 /etc/todos 容器中，该容器将捕获在路径上创建的所有⽂件。
```
docker run -dp 127.0.0.1:3000:3000 --mount type=volume,src=todo-db,target=/etc/todos getting-started
```
![](启动todo容器.png)

### 步骤三：验证数据是否持久化存储
#### 1. 容器启动后，打开应⽤程序并将⼀些项⽬添加到待办事项列表中。
![](创建待办事项.png)

#### 2. 停⽌并删除待办事项应⽤的容器。 使⽤ docker ps 获取 ID，然后
```
docker rm -f <id> 将其删除。
```
![](删除添加事项容器.png)

#### 3. 使⽤前⾯的步骤启动新容器。
```
docker run -dp 127.0.0.1:3000:3000 --mount type=volume,src=todo-db,target=/etc/todos getting-started
```
![](启动新容器.png)

#### 4. 打开应⽤程序。检查新添加的数据是否仍然在列表中。
![](检查数据是否存在.png)

#### 5. 确认完之后，请删除容器
![](再次删除容器.png)

## 实验三：使用绑定挂载
### 步骤一：体验绑定挂载的效果
#### 1. 验证 getting-started-app ⽬录是否位于 Docker Desktop 的⽂件共享设置中定义的⽬录中。
#### 2. 打开终端并将⽬录切换为 getting-started-app ⽬录。
![](进入getting目录.png)
#### 3. 运⾏以下命令，在具有绑定挂载的 ubuntu 容器中启动 bash 。
```
docker run -it --mount type=bind,src="$(pwd)",target=/src ubuntu bash
```
![](启动bash.png)
```
# 该 --mount type=bind 选项告诉 Docker 创建⼀个绑定挂载，其中 src是主机上的当前⼯作⽬录 （ getting-started-app ）， target 并且是该⽬录应出现在容器 （ /src ） 中的位置。
```
#### 4. 运⾏命令后，Docker 会在容器⽂件系统的根⽬录中启动交互 bash 式会话。
```
root@ac1237fad8db:/# pwd
# /
root@ac1237fad8db:/# ls
# bin dev home media opt root sbin srv tmp var
# boot etc lib mnt proc run src sys usr
```
![](启动交互会话.png)
#### 5. 将⽬录更改为 src ⽬录。
```
# 这是在启动容器时挂载的⽬录。列出此⽬录的内容将显示与主机上⽬录
getting-started-app 中的⽂件相同的⽂件。
root@ac1237fad8db:/# cd src
root@ac1237fad8db:/src# ls
# Dockerfile node_modules package.json spec src yarn.lock
```
![](列出文件.png)
#### 6. 创建⼀个名为 myfile.txt 的新⽂件。
![](创建txt文件.png)
#### 7. 打开主机上的 getting-started-app ⽬录，并观察 myfile.txt ⽂件是否在⽬录中。
```
# ├── getting-started-app/
# │ ├── Dockerfile
# │ ├── myfile.txt
# │ ├── node_modules/
# │ ├── package.json
# │ ├── spec/
# │ ├── src/
# │ └── yarn.lock
```
![](查看txt文件是否存在.png)
#### 8. 从主机中删除⽂件 myfile.txt。
![](删除txt文件.png)
#### 9. 在容器中，再次列出 app ⽬录的内容。观察⽂件现在不⻅了。
```
root@ac1237fad8db:/src# ls
```
![](进入容器查看txt文件是否存在.png)
```
# Dockerfile node_modules package.json spec src yarn.lock
```
#### 10. 使⽤ Ctrl + D 停⽌交互式容器会话
![](离开交互会话.png)

### 步骤二：构建一个使用绑定挂载的开发容器
#### 1. 确保当前没有任何 getting-started 正在运⾏的容器。
![](查看所有容器.png)
#### 2. 从 getting-started-app ⽬录中运⾏以下命令。
```
docker run -dp 127.0.0.1:3000:3000 \
-w /app --mount type=bind,src="$(pwd)",target=/app \
node:18-alpine \
sh -c "yarn install && yarn run dev"
```
```
# -dp 127.0.0.1:3000:3000 - 和以前⼀样。在后台模式下运⾏并创建端⼝映
射
# -w /app - 设置“⼯作⽬录”或运⾏命令的当前⽬录
# --mount type=bind,src="$(pwd)",target=/app - 绑定将主机中的当前
⽬录挂载到容器中的 /app ⽬录中
# node:18-alpine - 要使⽤的镜像。请注意，这是 Dockerfile 中应⽤的基
础镜像
# sh -c "yarn install && yarn run dev" - 命令。使⽤ sh （alpine
没有 bash ） 启动⼀个 shell，然后运⾏ yarn install 以安装包，然后运⾏ yarn
run dev 以启动开发服务器。如果查看 package.json ，将看到 dev 脚本启动
nodemon。
```
![](在当前目录创建映像.png)
#### 3. 使⽤ docker logs <container-id> 查看容器⽇志信息
```
docker logs -f <container-id>
```
```
# nodemon -L src/index.js
# [nodemon] 2.0.20
# [nodemon] to restart at any time, enter `rs`
# [nodemon] watching path(s): *.*
# [nodemon] watching extensions: js,mjs,json
# [nodemon] starting `node src/index.js`
# Using sqlite database at /etc/todos/todo.db
# Listening on port 3000
```
![](查看容器日志.png)
#### 4. 看完⽇志后，按 Ctrl + C 退出
![](退出日志.png)

### 步骤三：使用开发容器开发应用
#### 1. 在 src/static/js/app.js ⽂件的第 109 ⾏，将“Add Item”按钮更改为简单地“Add”：
```
- {submitting ? 'Adding...' : 'Add Item'}
+ {submitting ? 'Adding...' : 'Add'}
```
![](更改Add%20Item.png)
#### 2. 在 Web 浏览器中刷新⻚⾯，由于绑定挂载，应该⼏乎⽴即看到更改。
```
Nodemon 检测到更改并重新启动服务器。节点服务器可能需要⼏秒钟才能重新启动。如果出现错误，请尝试在⼏秒钟后刷新。
```
![](查看更改的反应.png)
#### 3. 请随意进⾏想要的任何其他更改。每次进⾏更改并保存⽂件时，由于绑定装载，更改都会反映在容器中。当 Nodemon 检测到更改时，它会⾃动重新启动容器内的应⽤程序。
此处在You have no todo 前添加了This todo APP belongs to ATRI!!!
![](进行任意更改.png)