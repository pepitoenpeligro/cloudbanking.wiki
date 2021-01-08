# Microservice Funds


### POST /funds

*Postman Request-Response*

![0](https://user-images.githubusercontent.com/14912971/104051115-e5d26c00-51e7-11eb-9996-0bd8cedb794f.png)

*Curl Request*


```bash
curl --location --request POST 'http://localhost:3033/funds' \
--header 'Content-Type: application/json' \
--data-raw '{
    "id" : 10,
    "amount": 544.4,
    "dateStart": "toady",
    "dateEnd": "tomorrow",
    "status": true
}'
```


##### Server Side
*Console log*

```bash
cloudbanking-funds      |
cloudbanking-funds      | {
cloudbanking-funds      |     "timestamp": "2021-01-08 18:26:05",
cloudbanking-funds      |     "sequence": 173,
cloudbanking-funds      |     "loggerClassName": "org.jboss.logging.Logger",
cloudbanking-funds      |     "loggerName": "com.pepe.rest.resteasyjackson.FundResource",
cloudbanking-funds      |     "level": "INFO",
cloudbanking-funds      |     "message": "POST -> Fund was created",
cloudbanking-funds      |     "threadName": "executor-thread-1",
cloudbanking-funds      |     "threadId": 13,
cloudbanking-funds      |     "mdc": {
cloudbanking-funds      |     },
cloudbanking-funds      |     "ndc": "",
cloudbanking-funds      |     "hostName": "f6c2ee3c1f55",
cloudbanking-funds      |     "processName": "app.jar",
cloudbanking-funds      |     "processId": 1
cloudbanking-funds      | }
```



***




### GET /funds/{id}

*Postman Request-Response*

![1](https://user-images.githubusercontent.com/14912971/104051475-75781a80-51e8-11eb-88ff-f490687ef775.png)

*Curl Request*

```bash
curl --location --request GET 'http://localhost:3033/funds'
```


##### Server Side
*Console log*

```bash
cloudbanking-funds      |
cloudbanking-funds      | {
cloudbanking-funds      |     "timestamp": "2021-01-08 18:33:42",
cloudbanking-funds      |     "sequence": 174,
cloudbanking-funds      |     "loggerClassName": "org.jboss.logging.Logger",
cloudbanking-funds      |     "loggerName": "com.pepe.rest.resteasyjackson.FundResource",
cloudbanking-funds      |     "level": "INFO",
cloudbanking-funds      |     "message": "GET -> returning funds",
cloudbanking-funds      |     "threadName": "executor-thread-1",
cloudbanking-funds      |     "threadId": 13,
cloudbanking-funds      |     "mdc": {
cloudbanking-funds      |     },
cloudbanking-funds      |     "ndc": "",
cloudbanking-funds      |     "hostName": "f6c2ee3c1f55",
cloudbanking-funds      |     "processName": "app.jar",
cloudbanking-funds      |     "processId": 1
cloudbanking-funds      | }

```




### REMOVE /funds/{id}

*Postman Request-Response*

![2](https://user-images.githubusercontent.com/14912971/104051562-9e001480-51e8-11eb-9007-5b51c1ee8ad0.png)

*Curl Request*

```bash
curl --location --request DELETE 'http://localhost:3033/funds/10'
```



##### Server Side
*Console log*

```bash
cloudbanking-funds      |
cloudbanking-funds      | {
cloudbanking-funds      |     "timestamp": "2021-01-08 18:34:55",
cloudbanking-funds      |     "sequence": 175,
cloudbanking-funds      |     "loggerClassName": "org.jboss.logging.Logger",
cloudbanking-funds      |     "loggerName": "com.pepe.rest.resteasyjackson.FundResource",
cloudbanking-funds      |     "level": "INFO",
cloudbanking-funds      |     "message": "DELETE -> Fund was deleted",
cloudbanking-funds      |     "threadName": "executor-thread-1",
cloudbanking-funds      |     "threadId": 13,
cloudbanking-funds      |     "mdc": {
cloudbanking-funds      |     },
cloudbanking-funds      |     "ndc": "",
cloudbanking-funds      |     "hostName": "f6c2ee3c1f55",
cloudbanking-funds      |     "processName": "app.jar",
cloudbanking-funds      |     "processId": 1
cloudbanking-funds      | }
```

