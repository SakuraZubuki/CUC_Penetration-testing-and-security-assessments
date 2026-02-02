# 第三章：基于容器技术的渗透测试靶场环境构建

## 实验一：安装并配置 Docker

#### 1. 添加 Docker 官⽅源
```
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.gpg]
https://download.docker.com/linux/debian bookworm stable" | \
sudo tee /etc/apt/sources.list.d/docker.list
```
![](添加docker官方源.png)

#### 2. 导⼊ gpg 密钥
```
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg |
sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```
![](导入gpg密钥.png)

#### 3. 安装最新版本的 docker-ce
```
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io
```
![](安装docker-ce.png)

#### 4. 添加 Docker 服务开机⾃启动
```
sudo systemctl enable docker --now
```
![](添加自启动.png)

#### 5. 将⾃⼰添加到 docker 组以使⽤ docker ⽽不使⽤ sudo
```
sudo usermod -aG docker $USER
```
![](将自己添加到docker组.png)

#### 6. 重新登录或切换⽤户组：为了⽴即⽣效，可以执⾏以下命令：
```
newgrp docker
```
![](切换用户组.png)

#### 7. 重启 docker 服务
```
sudo systemctl restart docker
```
![](重启Docker.png)

#### 8. 验证 Docker 已经安装成功
```
sudo docker run hello-world
```
![](验证安装.png)


## 实验二：Docker 常用操作练习

#### 1. 使⽤ docker pull 命令从镜像仓库拉取镜像
```
docker pull ubuntu
```
![](拉取镜像.png)

#### 2. 列出本地镜像
```
docker images
```
![](列出本地镜像.png)

#### 3. 查看镜像信息
```
docker inspect ubuntu
```
![](查看镜像信息.png)

#### 4. 创建⼀个放在后台运⾏的容器
```
docker run -i -t -d ubuntu /bin/bash
```
![](创建后台容器.png)

#### 5. 列出正在运⾏的容器
```
docker ps
```
![](列出正在运行容器.png)

#### 6. 停⽌刚刚创建的容器
```
docker stop my_container
```
![](停止新建容器.png)

#### 7. 启动已停⽌的容器
```
docker start my_container
```
![](启动停止容器.png)

#### 8. 查看容器⽇志
```
docker logs my_container
```
![](查看容器日志.png)

#### 9. 进⼊容器的 shell
```
docker exec -it my_container /bin/bash
```
![](进入容器shell.png)

#### 10 查看容器信息
```
docker inspect my_container
```
![](查看容器信息.png)

#### 11. 删除容器
```
docker rm my_container
```
![](删除容器.png)

## 实验三：将应用程序容器化

### 步骤一：下载应用程序源代码

#### 1. clone 应⽤程序源代码
```
git clone https://github.com/docker/getting-started-app.git
```
![](clone源代码.png)

#### 2. 查看⽬录结构
```
cd getting-started-app
```
![](查看目录结构.png)

### 步骤二：构建应用程序镜像

#### 1. 在 getting-started-app 目录中与 package.json 文件相同的位置，创建一个名为 Dockerfile 的文件。
```
touch Dockerfile
```
![](创建Dockerfile.png)

#### 2. 使用文本编辑器或代码编辑器，将以下内容添加到 Dockerfile 中：
```
# syntax=docker/dockerfile:1
FROM node:18-alpine
WORKDIR /app
COPY . .
RUN npm install -g node-gyp
RUN yarn install --production
CMD ["node", "src/index.js"]
EXPOSE 3000
```
![](编辑Dockerfile.png)

#### 3. 在终端中，确保位于 getting-started-app 目录中。

#### 4. 构建镜像
```
docker build -t getting-started .
```
![](构建镜像.png)

### 步骤三：启动应用程序容器

#### 1. 使用 docker run 命令运行容器并指定刚刚创建的映像的名称：
```
docker run -dp 127.0.0.1:3000:3000 getting-started
```
![](运行容器.png)

#### 2. 几秒钟后，打开 Web 浏览器访问 http://localhost:3000。应该会看到你的应用程序
![](浏览器访问.png)

#### 3. 添加一两个项目，看看它是否按你的预期工作。你可以将项目标记为完成并将其删除。你的前端已成功将项目存储在后端。
![](创建项目.png)
#### 4. 在终端中运行以下 docker ps 命令以列出你的容器。
```
docker ps
```
![](列出容器.png)