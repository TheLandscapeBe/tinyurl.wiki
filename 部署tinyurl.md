如何使用tinyurl?
使用tinyurl有两种方式：
1. docker 部署
docker部署推荐使用docker-compose部署，docker-compose文件
`
# MAINTAINER: errorfatal89@gmail.com
version: '3'
networks:
  fulltime:
    driver: bridge

services:
  tinyurl:
    image: fofcn/tinyurl:v1.2.0
    restart: always
    ports:
      - "53000:53000"
    networks:
      fulltime:

    environment:
      - SERVER_PORT=53000
      - SPRING_PROFILES_ACTIVE=dev
      - SPRING__SHARDINGSPHERE_DATASOURCE_MASTER_URL=jdbc:mysql://tinyurl-master.mysql.com:3306/tiny_urldb?useUnicode=true&characterEncoding=utf8&characterSetResults=utf8
      - SPRING_SHARDINGSPHERE_DATASOURCE_MASTER_USERNAME=tiny_url_user
      - SPRING_SHARDINGSPHERE_DATASOURCE_MASTER_PASSWORD=Yy123456.
      - SPRING__SHARDINGSPHERE_DATASOURCE_SLAVE0_URL=jdbc:mysql://tinyurl-slave0.mysql.com:3306/tiny_urldb?useUnicode=true&characterEncoding=utf8&characterSetResults=utf8
      - SPRING_SHARDINGSPHERE_DATASOURCE_SLAVE0_USERNAME=tiny_url_user
      - SPRING_SHARDINGSPHERE_DATASOURCE_SLAVE0_PASSWORD=Yy123456.
`
使用docker-compose启动
`
docker-compose pull tinyurl
docker-compose up -d 
`

2. 使用jar包部署
2.1 下载代码
`
git clone https://github.com/fofcn/tinyurl.git
cd tinyurl
mvn clean package -Ddockerfile.skip=true
`