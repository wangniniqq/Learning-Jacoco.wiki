
1、下载jacoco
2、打包springboot项目，生成jar包：mvn package 
3、以命令行方式带agent启动springboot
 java -javaagent:D:\02QaTools\jacoco-0.8.8\lib\jacocoagent.jar -jar .\target\spring3-0.0.1-SNAPSHOT.jar
4、执行测试
5、生成报告
java -jar D:\02QaTools\jacoco-0.8.8\lib\jacococli.jar report .\jacoco.exec --classfiles .\target\classes\  --sourcefiles .\src\main\java\ --html ./rep
ort