Welcome to the spring-cloud-demo wiki!

基于spring cloud的简单微服务

主要特性：

1、使用zookeeper当作配置中心，支持配置动态

2、使用zookeeper当作注册中心，支持路由均衡负载，路由规则动态修改

3、主从数据库配置，切换

4、参数校验，敏感信息过滤

5、通用mybatis，dao层、model层、xml代码自动生成


启动步骤：

1、准备工作： 

   * 安装配置zookeeper,安装配置方法自行谷歌或者百度，启动zookeeper之后推荐使用zookeeper UI操作：[https://github.com/echoma/zkui/wiki/Download](https://github.com/echoma/zkui/wiki/Download)

   * 安装lombok插件，eclipse、idea安装方法可参照：[http://codepub.cn/2015/07/30/Lombok-development-guidelines/](http://codepub.cn/2015/07/30/Lombok-development-guidelines/)

2、配置数据库：（默认使用主库）

  主库配置：
     zk路径：/component/db/crm/seviceA/master

     配置：url=jdbc:mysql://localhost:3306/test?useUnicode=true&characterEncoding=UTF-8 

          username=root

          password=

  从库配置：与主库配置相似，将上面路径的master改为salve即可

3、配置环境变量：每个项目启动的时候都需要配置该环境变量

  spring.cloud.zookeeper.connect-string=127.0.0.1:2181

4、启动项目service-hello即可
