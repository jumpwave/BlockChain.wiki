一. 切换yum源 把默认的源切到163源
二. yum install net-tools 
    yum install gcc-c++
    yum install wget
    yum install vim
    yum install git
三. 安装nodejs
    wget https://nodejs.org/dist/latest-v8.x/node-v8.12.0-linux-x64.tar.gz
    mv node-v8.12.0-linux-x64.tar.gz /usr/local/
    tar -zxvf node-v8.12.0-linux-x64.tar.gz
    mv node-v8.12.0-linux-x64 node
   27  vim /etc/profile
   28  source /etc/profile
   29  node -v
   30  npm -v
四. 安装remix-ide
    npm install node-gyp -g
    npm install scrypt -g --unsafe-perm
    npm install remix-ide -g --unsafe-perm

五. 启动remix-ide
    修改/usr/local/node/lib/node_modules/remix-ide/bin/remix-ide
    把server.listen(8080, '127.0.0.1', function () {})改成server.listen(8080, '0.0.0.0', function () {})
    执行 remix-ide
    service firewalld stop
    外网访问



    
    
