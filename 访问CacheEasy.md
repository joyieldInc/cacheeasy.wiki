在CacheEasy成功启动后，就可以通过浏览器来访问CacheEasy服务了，具体如何启动服务请参阅
[安装CacheEasy](https://github.com/joyieldInc/cacheeasy/wiki/%E5%AE%89%E8%A3%85CacheEasy)

# 登陆/修改密码
首次访问CacheEasy会自动跳转到登陆页面，如下图所示：

![登陆](https://github.com/joyieldInc/cacheeasy/blob/master/help/zh/login.png)

系统默认会创建一个超级管理员用户**admin**，初始密码在配置文件中指定，如果没有修改的话也是admin。
以admin用户初始密码登陆以后会自动跳转到修改密码页面强制修改密码，如下图所示：

![修改密码](https://github.com/joyieldInc/cacheeasy/blob/master/help/zh/chpwd.png)

请务必记住修改后的admin密码，修改初始密码以后就会自动跳转到系统主页。

# 页面结构
修改初始密码后自动跳转到如下主页面：
![主页](https://github.com/joyieldInc/cacheeasy/blob/master/help/zh/home_empty.png)
CacheEasy里绝大多数页面都具有和主页面相同的结构，主要分为以下几个部分：

+ 导航栏
+ 路径栏
+ 内容区

## 导航栏
![导航栏](https://github.com/joyieldInc/cacheeasy/blob/master/help/zh/nav.png)

+ CacheEasy
主页

+ 集群
集群页面

+ 机器
机器页面

+ 任务
任务页面

+ 报警
报警页面

+ 用户
当前用户管理，点击弹出下拉可以选择退出登录，修改密码

+ 语言
语言切换功能，当前支持中文和英文

+ 关于
可以查看帮助以及跳转到厂商主页

## 路径栏
![路径栏](https://github.com/joyieldInc/cacheeasy/blob/master/help/zh/path.png)
用于显示从主页到当前页面的路径，以便快速返回。

## 内容区
![内容区](https://github.com/joyieldInc/cacheeasy/blob/master/help/zh/content.png)
用于展示当前页面的内容区域

# 主页内容
主页内容分为以下几大块：

+ 集群
+ 机器
+ 任务
+ 报警

它们分别展示几大模块的当前的统计信息。
在最初登陆系统时，系统还没有管理任何内容，因此都会是0，这时主页的机器板块有直接添加机器的入口，可以通过该入口进入添加机器。具体请参考页面[添加机器](https://github.com/joyieldInc/cacheeasy/wiki/%E6%B7%BB%E5%8A%A0%E6%9C%BA%E5%99%A8)