# 龙果教育-领课网络在线教育系统-导入部署
## 一、项目源码导入eclipse详细教程
### 1、点击Clone or download复制红色框内地址：
![](https://i.imgur.com/BG37Z1h.png)

### 2、从Eclipse中选择Window -> Show View -> Other，打开界面搜索git并选择红色框内的选项：
![](https://i.imgur.com/tqztK7B.png)

### 3、粘贴地址和填写GitHub账号密码：
![](https://i.imgur.com/QsvyxUT.png)

### 4、填写完点击next，进入到分支选择，这里选择的是master
![](https://i.imgur.com/MVy0qRD.png)

### 5、点击next，在红色框内配置本地项目存放路径
![](https://i.imgur.com/zdso7nL.png)

### 6、填完选择Finish,你就能在Git Repositories里看到了
![](https://i.imgur.com/kN5pmcK.png)

### 7、选中,鼠标右键选择Import Projects from File System or Archive，出现界面如下
![](https://i.imgur.com/WGFXx7p.png)

### 8、单击Finish，等待项目部署完即可在Eclipse中看到导入的项目了！

## 二、创建数据库
### 1、创建数据库
### 2、连接数据库的配置文件在另一个项目，项目的地址:[https://github.com/roncoo/roncoo-education-config](https://github.com/roncoo/roncoo-education-config)，按照上面源码导入方法导入到本地

## 三、此项目需要Redis，若没有请自行安装

## 四、项目运行步骤(请注意启动类的先后顺序)
### 1、先启动注册中心(eureka)，启动类在下图红框内
![](https://i.imgur.com/ttQ8pPO.png)

### 2、接着启动配置中心(config)，启动类在下图红框内
![](https://i.imgur.com/yMRxquQ.png)

### 3、再启动用户工程(user)、系统工程(system)、课程工程(course)和网关工程(api)，启动类都在各自工程底下类似于下图红框内的地方
![](https://i.imgur.com/YJxsXUo.png)

### 4、最后启动管理后台工程(boss)和定时任务工程(plan),启动类都在各自工程底下类似于上图红框内的地方,这样项目就完整的跑起来了！