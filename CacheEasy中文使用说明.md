# 安装

## 1. 获取CacheEasy安装包
从github获取最新的发布版本

   [安装包](https://github.com/joyieldInc/cacheeasy/releases)

## 2. 解压
获取安装包以后，可以在任何目录解压安装包，CacheEasy不要求特定的目录安装及运行，也不请求root权限。

    tar jxvf cacheeasy-x.x.x.tar.bz2

# 简单配置
CacheEasy的主配置文件是conf/cacheeasy.conf，内容如下：

    [cacheeasy]
    # mysql://user:password@host:port/dbname
    db = sqlite:///data/cacheeasy.db
    admin_init_password = admin
    secret_key = 2cc14caf1dc2400f
    # default_lang choices: en zh
    default_lang = en
    default_install_path =
    default_log_path =
    default_data_path =
    default_agent_port = 7830
    default_exporter_port = 7840

    [nginx]
    server_name =
    listen = 7800
    worker_processes = 4
    logs = logs

    [uwsgi]
    processes = 16

    [prometheus]
    port = 7810

    [grafana]
    port = 7820
    db = sqlite3:///grafana.db

    [alertd]
    command = tools/alert.sh
    command_timeout = 5
    check_interval = 300
    newbie_block_time = 600

除了**server_name**是必须提供的外，其余所有配置都可以采用默认值，这里**server_name**一般是当前准备运行CacheEasy服务这台机器的IP，下面是一个例子：

    server_name = 192.168.2.157

# 启动服务
CacheEasy服务的启动非常简单，直接用里面的control.sh脚本来控制，启动服务命令如下：

    ./control.sh start

第一次启动的时候，需要做一些初始化的操作，启动过程可能需要好几分钟，如果启动完成没有报错就表示服务启动成功了，任何时候都可以用一下命令来查看服务当前的运行状态

    ./control.sh status

在服务正常运行的状态下，应该看到以下组件正在运行的状态

+ nginx
+ uwsgi
+ prometheus
+ grafana
+ alertd

# 访问服务
一旦CacheEasy正常启动以后，就可以通过浏览器来访问服务了，默认的服务地址应该是

    http://server_name:7800

首次访问会自动跳转到登陆页面，可以通过右上角语言选项来选择页面的语言。

## 1. 登陆
访问CacheEasy服务需要验证用户登陆，默认只有一个超级用户admin，它的初始密码在配置文件cacheeasy.conf中指定，默认也是admin，服务启动以后应该尽快登陆以修改admin的密码。注意：CacheEasy应该部署在内网环境中使用，它没有使用https，因此虽然有登陆验证系统，但是它的安全性依赖网络的安全性，所以避免在部署在公网环境中。

![login](https://github.com/joyieldInc/cacheeasy/blob/master/doc/usage/1.0.0/login_cn.png)

## 2. 修改密码
以admin的初始密码登陆CacheEasy后，平台会自动跳转到修改密码页面强制修改密码，必须修改密码后才可以正常使用系统。

![chcpwd](https://github.com/joyieldInc/cacheeasy/blob/master/doc/usage/1.0.0/chpwd_cn.png)

# 首页
admin用户修改密码成功以后自动跳转到首页，此时平台里还没有管理任何内容，显示如下：

![init_home](https://github.com/joyieldInc/cacheeasy/blob/master/doc/usage/1.0.0/init_home_cn.png)

整个平台主要分为以下功能模块

+ 集群
+ 机器
+ 任务
+ 报警

# 机器
CacheEasy服务刚启动时，平台里还没有管理任何资源，要想正常的实用系统，进入系统后最先要做的就是添加机器。

# 集群

# 任务

# 报警

