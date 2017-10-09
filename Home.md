springApplication.setAddCommandLineProperties(false)可以禁止以命令行形式进行配置追加
选用其他properties文件的配置命令追加形式
执行java -jar xxx.jar --spring.profiles.active=test，可以观察到服务端口被设置为application-test.properties中的server.port的信息了
进行端口设置
执行java -jar xxx.jar --server.port=8888，可以看到端口被设置为8888了