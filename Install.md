当前按Linux为例
1. 下载： wget https://github.com/jc3wish/Bifrost/releases/download/v1.0-beta1/Bifrost_v1.0-beta3_bin_linux.zip
2. unzip Bifrost_v1.0-beta3_bin_linux.zip
3. cd Bifrost_v1.0-beta3_bin_linux
4. 修改配置文件： vim Bifrost.ini
[user]

#登入用户名和密码

Bifrost=Bifrost123

[Bifrostd]

#log写到入的文件夹，不配置则默认打印到终端

#log_dir=/data/log/

#监听端口,默认 0.0.0.0:1036

listen=0.0.0.0:9090

#通过界面配置的信息保存文件夹,必须设置

data_dir=/data/bifrost/data

5. 运行(如果要后台运行请请用 nohup)
./Bifrost -config ./Bifrost.ini

6. 登入管理界面进行管理

打开浏览器，输入 http://127.0.0.1:9090

输入 Bifrost.ini 配置文件中 [user] 模块下的用户名和密码 Bifrost=Bifrost123 进行登入