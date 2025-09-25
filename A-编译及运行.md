
编译及运行的步骤如下：

# 1. 获取源码

获取源码指令如下：

```shell
wget https://github.com/zhyea/argo/archive/refs/tags/v0.0.1-alpha.zip
unzip argo-0.0.1-alpha.zip
mv argo-0.0.1-alpha argo
cd argo
```

# 2. 后端部署

argo项目依赖 MySQL 数据数据库。

在创建argo使用的数据库后，只需要将数据库连接信息配置到 application.yml 中，在项目启动后会自动相关表的创建和初始数据的填充。

配置文件位置如下：

```plain
argo-sever / argo-admin / resources / application-xxx.yml
```

配置数据库完成后，在 argo-server 目录下执行如下命令进行编译：

```shell
mvn clean package
```
编译完成后，在 argo-server/target 下找到 argo-server.jar 文件，执行如下命令启动argo后端：

```shell
java -jar argo-server.jar
```

# 3. 前端部署

在 argo-front 目录下执行如下指令启动argo前端：

```shell
npm run dev
```

# 4. 登录系统

启动完成argo前端后，A在浏览器中输入地址：http://127.0.0.1:8092

之后就可以看到登录页面：

![ARGO登录页面](https://github.com/zhyea/argo/blob/main/doc/images/01.png?raw=true "ARGO登录页面")

初始管理员用户名和密码是：** admin / admin **

输入用户名和密码完成登录。


