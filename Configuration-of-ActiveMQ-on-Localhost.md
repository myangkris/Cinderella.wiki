0. Pull the code from `activemq_demo` branch.
1. Download from http://activemq.apache.org/activemq-5158-release.html
2. `tar -zxvf ~/Downloads/apache-activemq-5.15.8-bin.tar`  (MAC)
3. Download or copy the `activemq.xml` file from https://github.com/myangkris/Cinderella/tree/activemq_demo/tools
4. Replace the `~/Downloads/apache-activemq-5.15.8/conf/activemq.xml` file with the one you just downloaded.
5. Start MAMP and make sure your MySQL is started at 3306
6. Create a database named "cinderella_mq"
7. ```cd ~/Downloads/apache-activemq-5.15.8/bin``` and ```./activemq start``` to start ActiveMQ
8. Open browser: http://localhost:8161/admin/queues.jsp and you can use "admin" as the username and password to login the monitor web page.
9. Start Tomcat: You can just start the Tomcat web server in the "Servers" view in eclipse, if there's no "Servers" view shown in your eclipse, click: `Window -> Show View -> Servers`. go to the "bin" directory under the root of tomcat for example: `cd /Users/shuzheng/Downloads/apache-tomcat-9.0.13/bin` and execute `./catalina.sh run` and you will see the console output as you can see in eclipse console (DO NOT execute `./startup.sh` or you will not see any console info/error messages). There may be some issues if you start tomcat in the eclipse server tab.
10. In the root directory of the project, run ```curl -d "userId=user1&machineId=12345678&washingDuration=10000" http://127.0.0.1:8080/Cinderella/washing``` OR open browser: http://localhost:8080/Cinderella/washing?userId=user1&machineId=12345678&washingDuration=10000 and you will see 3 messages are sent to the message queue and consumed in 10 seconds.
11. Go back to the browser: http://localhost:8161/admin/queues.jsp  and check the number of produce/consumed messages.