Welcome to the suxg003.github.io wiki!

1、npm install hexo-cli -g #安装hexo模块
hexo init blog #通过hexo创建一个blog项目
cd blog
npm install
2、hexo server #开发服务
3、在github上新建一个项目，项目的名称必须是（你的用户名.github.io)才行
4、设置ssh

5、在blog项目根目录下里找到_config.yml文件，找到Deployment，然后按照如下修改：

deploy:
type: git
repo: git@github.com:yourname/yourname.github.io.git
branch: master
6、安装 hexo-deployer-git自动部署发布工具

npm install hexo-deployer-git --save
7、生成静态文件部署到github

通过命令hexo clean && hexo g && hexo d，发布到github

hexo clean && hexo g && hexo d
