Welcome to the CloudBanking wiki!


You can start all service with:

```
docker-compose up
```

![start](https://user-images.githubusercontent.com/14912971/104047494-04356900-51e2-11eb-9943-5eabfbc45814.png)





You should see the same as below:

```bash
docker-compose up
cloudbanking-funds is up-to-date
cloudbanking-account is up-to-date
Creating cloudbanking-card ... done
Creating cloudbanking-core ... done
Attaching to cloudbanking-funds, cloudbanking-account, cloudbanking-card, cloudbanking-core
cloudbanking-card       | Could not found ETCD server
cloudbanking-card       | We are reading values from .env
cloudbanking-card       | INFO Jester is making jokes at http://0.0.0.0:3032
cloudbanking-card       | Starting 1 threads
cloudbanking-core       | INFO 2021-01-08 15:25:41.182: No client etc, we will use .env
cloudbanking-core       | INFO 2021-01-08 15:25:41.183: Welcome to cloudbanking API 0.5.0
cloudbanking-core       | INFO 2021-01-08 15:25:41.184: Server is listening in 0.0.0.0:3030
cloudbanking-core       | INFO 2021-01-08 15:25:41.184: Starting 2 workers
cloudbanking-core       | INFO 2021-01-08 15:25:41.187: Starting "actix-web-service-0.0.0.0:3030" service on 0.0.0.0:3030
cloudbanking-account    | Reading environment from: "/app/account/.env"
cloudbanking-account    | Welcome to bank/accounts API 0.1.0
cloudbanking-account    | [Warp] Server is listening in 0.0.0.0:3031
cloudbanking-account    | INFO 2021-01-08 15:24:22.791: Server::run; addr=0.0.0.0:3031
cloudbanking-account    | INFO 2021-01-08 15:24:22.796: listening on http://0.0.0.0:3031
cloudbanking-funds      | exec java -Dquarkus.http.host=0.0.0.0 -Djava.util.logging.manager=org.jboss.logmanager.LogManager -XX:+ExitOnOutOfMemoryError -cp . -jar /deployments/app.jar
cloudbanking-funds      |
cloudbanking-funds      | {
cloudbanking-funds      |     "timestamp": "2021-01-08 15:24:27",
cloudbanking-funds      |     "sequence": 170,
cloudbanking-funds      |     "loggerClassName": "org.jboss.logging.Logger",
cloudbanking-funds      |     "loggerName": "io.quarkus",
cloudbanking-funds      |     "level": "INFO",
cloudbanking-funds      |     "message": "funds 1.0.0-SNAPSHOT on JVM (powered by Quarkus 1.10.5.Final) started in 3.958s. Listening on: http://0.0.0.0:3033",
cloudbanking-funds      |     "threadName": "main",
cloudbanking-funds      |     "threadId": 1,
cloudbanking-funds      |     "mdc": {
cloudbanking-funds      |     },
cloudbanking-funds      |     "ndc": "",
cloudbanking-funds      |     "hostName": "f6c2ee3c1f55",
cloudbanking-funds      |     "processName": "app.jar",
cloudbanking-funds      |     "processId": 1
cloudbanking-funds      | }
cloudbanking-funds      |
cloudbanking-funds      | {
cloudbanking-funds      |     "timestamp": "2021-01-08 15:24:27",
cloudbanking-funds      |     "sequence": 171,
cloudbanking-funds      |     "loggerClassName": "org.jboss.logging.Logger",
cloudbanking-funds      |     "loggerName": "io.quarkus",
cloudbanking-funds      |     "level": "INFO",
cloudbanking-funds      |     "message": "Profile prod activated. ",
cloudbanking-funds      |     "threadName": "main",
cloudbanking-funds      |     "threadId": 1,
cloudbanking-funds      |     "mdc": {
cloudbanking-funds      |     },
cloudbanking-funds      |     "ndc": "",
cloudbanking-funds      |     "hostName": "f6c2ee3c1f55",
cloudbanking-funds      |     "processName": "app.jar",
cloudbanking-funds      |     "processId": 1
cloudbanking-funds      | }
cloudbanking-funds      |
cloudbanking-funds      | {
cloudbanking-funds      |     "timestamp": "2021-01-08 15:24:27",
cloudbanking-funds      |     "sequence": 172,
cloudbanking-funds      |     "loggerClassName": "org.jboss.logging.Logger",
cloudbanking-funds      |     "loggerName": "io.quarkus",
cloudbanking-funds      |     "level": "INFO",
cloudbanking-funds      |     "message": "Installed features: [cdi, kotlin, resteasy, resteasy-jackson]",
cloudbanking-funds      |     "threadName": "main",
cloudbanking-funds      |     "threadId": 1,
cloudbanking-funds      |     "mdc": {
cloudbanking-funds      |     },
cloudbanking-funds      |     "ndc": "",
cloudbanking-funds      |     "hostName": "f6c2ee3c1f55",
cloudbanking-funds      |     "processName": "app.jar",
cloudbanking-funds      |     "processId": 1
cloudbanking-funds      | }
```