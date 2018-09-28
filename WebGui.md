# webgui

## 安装前准备工作
1. 安装node版本管理工具n 或者nvm,切换到node4.4.0
2. 安装mongodb 3.2.0
3. 安装bower 
   npm install bower -g
4. 安装git
   bower 使用中需要git命令
## 安装
直接下载或者通过git 下载源代码
cd shadowsocks-manager
npm install
bower install
# 使用
cd shadowsocks-manager
mv config.js.sample config.js
配置config.js，设置管理员账号密码，mongodb的端口，邮箱的账号密码等
启动mongodb服务
node server
## 注意事项
刚开始只能通过管理员账号登陆，默认是不允许其他用户注册。
管理员登陆进去后在里面可以开启用户注册模式。  