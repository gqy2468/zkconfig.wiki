# 1、安装：

推荐安装环境：jdk1.7（若已存在java环境请忽略，安装代码包见共享目录下的jdk-7u80-linux-x64.tar.gz）

安装代码包：zkconfig-jar-with-dependencies.jar（见php共享目录：\\10.100.1.6\临时\0 PHP）

直接将zkconfig-jar-with-dependencies.jar放入/usr/local/zkconfig/目录（不存在则创建）下即可

# 2、配置：

在/usr/local/zkconfig/properties目录（不存在则创建）下新建文件zkconfig.properties，具体内容参考如下：

 #A comma separated.eg:127.0.0.1:2181,127.0.0.1:2182,127.0.0.1:2183
hosts=172.20.4.75:2181

sessionTimeout=5000

#Your app name.
app_name=zkconfig

#The conf file paths of your application.A comma separated.eg:/data/config/v-cs,/data/config/v-crm
#default value ${app.instance.config}
app_config_paths=/opt/template

#Directory monitoring frequency
dir_watch_period=3000 

如果要同步的模板目录/opt/template不存在，请创建 

sudo mkdir /opt/template

sudo chmod 0777 /opt/template -R

 配置好后，运行如下命令 即可启动zkconfig 

cd /usr/local/zkconfig
sudo nohup java -Dapp.instance.config=/usr/local/zkconfig/properties/ -jar zkconfig-jar-with-dependencies.jar &

若java环境未生效则运行命令

sudo export JAVA_HOME=/usr/local/java/jdk1.7.0_80

查看日志使用命令

sudo tail -f /usr/local/zkconfig/nohup.out
