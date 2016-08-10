1.创建kafka容器，并运行kafka。
由于权限原因，更改了image源的地址，deploy脚本请依照下面的来执行。第一次部署直接执行deploy参数即可。（如：./kafka.sh deploy） 注：此脚本需要在root权限下执行
#!/bin/bash
#

name=kafka24
SERVER_ID=1
ZK_HOST="127.0.0.1:2181"
#本地监听端口
L_HOST="127.0.0.1"
#如果有多个zk，用逗号隔开
#ZK_HOST=127.0.0.1:2181,
KAFKA_CFG_ZK="127.0.0.1:2888:3888"
image=docker.56qq.cn:5000/zk-kafka:v201607

run(){
        docker run -d \
                --name $name \
                -e "BROKER_ID=broker.id=$SERVER_ID" \
           --net=host \
                -e "ZK_CFG=zookeeper.connect=${ZK_HOST}" \
                -e "ZKSERVER=server.${SERVER_ID}=${KAFKA_CFG_ZK}" \
                -p 9092:9092 \
        docker.56qq.cn:5000/zk-kafka:v201607
}

pullimage(){
        docker pull $image
        if [ $? -ne 0 ];then
                echo "Docker pull $image fail."
                exit 1
        fi
}
case $1 in
        deploy)
           pullimage
                run
                ;;
        stop)
                docker stop $name
                ;;
        rm)
                docker stop $name
                docker rm $name
                ;;
        start)
                docker start $name
                ;;
        redeploy)
           pullimage
                docker stop $name
                docker rm $name
                runl
                ;;
        *)
                echo "Usage $0 [run|start|stop|rm]"
                ;;
esac
 
2.修改kafka配置文件/opt/kafka/config/server.properties
a.       listeners = PLAINTEXT://your.host.name:9092修改为listeners = PLAINTEXT://10.2.1.1:9092
注：10.2.1.1为机器ip
b.       修改zookeeper连接地址：zookeeper.connect=localhost:2181为zookeeper.connect=10.2.1.2:2181
c.  重新启动kafka：docker restart  kafka24注：需要root权限执行
3.创建并配置应用
   1)分别对生产者和消费者修改容器dockerfile配置文件
a.       修改jdbc.properties，如下：
db_name_common=db_message_server
db_host_common=10.2.1.9:3306
db_user_common=hcb_qa
db_pass_common=idDJJ81dj61kcz1
db_initial_size_common=10
db_max_active_common=20
db_min_idle_common=5
 
b.       修改redies.properties,如下：
redis_maxActive=1024
redis_maxIdle=200
redis_maxWait=1000
redis_testOnBorrow=true
redis_host_common=10.2.1.2
redis_port_common=6379
redis_pass_common=
redis_timeout_common=10000
redis_db_common=1
c.       修改system.properties
dubbo_zookeeper_url=10.2.1.2:2181
kafka_host_url=10.2.1.2:9092
2)  通过dockfile和源码生成镜像
./build.sh http://nexus.56qq.cn:81/content/repositories/wlqq-snapshots/com/wlqq/http-server/permission-server/1.0.3-SNAPSHOT/permission-server-1.0.3-20160704.014239-7.war V20160706-test
3)启动对应容器并为其创建指定端口
Sudodocker run -it -d -p 31555:8080 docker.56qq.cn:5000/qa.sso.xn.56qq.cn:V20160105.551