
说明：本案例使用的ActiveMQ简单String类型。
使用方法：
1.本地安装ActiveMQ，并启动。
2.运行springboot程序，生产者，消费者模型已建立，使用queue模式.
浏览器输入：http://localhost:8080/test/producer/add/queue 生产消息。
浏览器：http://localhost:8161/admin/queues.jsp 监听消息消费情况。
![](https://img-blog.csdnimg.cn/20191222224830735.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3dlaXhpbl8zOTczNDMwNA==,size_16,color_FFFFFF,t_70)