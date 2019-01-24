# 领课教育-领课网络在线教育系统
## 一、项目源码导入eclipse详细教程
### [https://github.com/roncoo/roncoo-education/wiki/%E9%A1%B9%E7%9B%AE%E6%BA%90%E7%A0%81%E5%AF%BC%E5%85%A5](https://github.com/roncoo/roncoo-education/wiki/%E9%A1%B9%E7%9B%AE%E6%BA%90%E7%A0%81%E5%AF%BC%E5%85%A5)

## 二、导入配置项目
### 项目地址
[https://github.com/roncoo/roncoo-education-config](https://github.com/roncoo/roncoo-education-config)

### 导入方式
同上面工程一样

## 三、创建数据库
#### 数据库脚本请加群：826617734

## 四、此项目需要Redis，若没有请自行安装

## 五、项目配置
### 数据库配置

### redis配置

## 六、项目运行步骤(请注意启动类的先后顺序)
### 1、先启动注册中心(eureka)，启动类在下图红框内
![](https://i.imgur.com/ttQ8pPO.png)

### 2、接着启动配置中心(config)，启动类在下图红框内
![](https://i.imgur.com/yMRxquQ.png)

### 3、再启动用户工程(user)、系统工程(system)、课程工程(course)和网关工程(api)，启动类都在各自工程底下类似于下图红框内的地方
![](https://i.imgur.com/YJxsXUo.png)

### 4、最后启动管理后台工程(boss)和定时任务工程(plan),启动类都在各自工程底下类似于上图红框内的地方,这样项目就完整的跑起来了！