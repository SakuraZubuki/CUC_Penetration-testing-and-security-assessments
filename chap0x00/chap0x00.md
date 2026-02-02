# 实验任务 
安装并配置 Kali 免密登录

# 实验环境

#### 虚拟机
 VMware® Workstation 17 Pro 17.5.0

#### Kali
kali-linux-2023.3-vmware-amd64

# 实验步骤

## 步骤一：安装并配置 kali 虚拟机

#### 1.配置虚拟机及两块网卡（分别为NAT模式和仅主机模式）
![](屏幕截图%202024-02-29%20101850.png)

#### 2.打开虚拟机
![](屏幕截图%202024-02-29%20102520.png)

## 步骤二：使用 vscode 连接并控制 kali 虚拟机

#### 1.查看ip地址
![](屏幕截图%202024-02-29%20111215.png)

#### 2.修改ssh配置
![](屏幕截图%202024-02-29%20102833.png)

#### 3.打开ssh服务
![](屏幕截图%202024-02-29%20104638.png)

## 步骤三：打开 power shell, 生成公私钥对，并配置免密

#### 1.⽣成公私钥对
之前生成过一次，这里选择将文件覆盖
![](屏幕截图%202024-02-29%20104809.png)

#### 2.配置免密
第一次拒绝是因为没有在kali中开启服务
![](屏幕截图%202024-02-29%20111742.png)

## 步骤四：使用 vscode 连接 Kali
输入密码后完成连接
![](屏幕截图%202024-02-29%20112028.png)

# 实验问题及解决方法

### 1.VMWare异常关闭导致虚拟机无法启动

原因：非正常关闭虚拟机

尝试了删除 .lck文件、 重启vmware及电脑都没用
在控制面板的电池选项中将启用快速启动选项取消勾选，然后重启电脑即可解决

### 2.无法检测出eth1网卡及其ip

##### a.通过vim 
编辑文件 /etc/network/interfaces

在最后添加
```
auto eth1
iface eth1 inet dhcp
```
##### b.重启eth1
```
/etc/init.d/networking restart 
ifconfig eth1 down
ifconfig eth1 up
```

# 参考链接

VMWare虚拟机启动错误：https://blog.csdn.net/weixin_42119153/article/details/101060183

eth1网卡及ip无法显示：https://blog.csdn.net/qq_43331608/article/details/101866870