# Users Microservice: cloudbanking-core

#### /api/users GET (no params) 

##### Client Side
*Postman Request-Response*

![0](https://user-images.githubusercontent.com/14912971/104033519-e8c16280-51cf-11eb-989d-40398d7f28da.png)


##### Server Side
*Console log*

```bash
cloudbanking-core       | INFO 2021-01-08 15:39:48.843: Received request from uri: /api/users
cloudbanking-core       | INFO 2021-01-08 15:39:48.845: 172.18.0.1:59864 "POST /api/users HTTP/1.1" 201 20 "-" "PostmanRuntime/7.26.8" 0.001477
```



***



#### /api/users POST

##### Client Side

*Postman Request-Response*

![1](https://user-images.githubusercontent.com/14912971/104033758-3f2ea100-51d0-11eb-830a-537e3d746c17.png)


##### Server Side

```bash
cloudbanking-core       | INFO 2021-01-08 15:34:16.267: Received request from uri: /api/users
cloudbanking-core       | INFO 2021-01-08 15:34:16.267: Returning users list {}
cloudbanking-core       | INFO 2021-01-08 15:34:16.267: 172.18.0.1:59860 "GET /api/users HTTP/1.1" 200 2 "-" "PostmanRuntime/7.26.8" 0.000664
```



***



#### /api/users GET (id param)

##### Client Side

*Postman Request-Response*

![2](https://user-images.githubusercontent.com/14912971/104034010-9b91c080-51d0-11eb-9135-6ab572d45632.png)

##### Server Side

```bash
cloudbanking-core       | INFO 2021-01-08 15:43:01.651: [Middleware CheckIdUserService] /api/users/507f1f77bcf86cd799439011
cloudbanking-core       | INFO 2021-01-08 15:43:01.652:  [2] valid id
cloudbanking-core       | INFO 2021-01-08 15:43:01.652: Received request from uri: /api/users/507f1f77bcf86cd799439011
cloudbanking-core       | INFO 2021-01-08 15:43:01.652: Id to search 507f1f77bcf86cd799439011
cloudbanking-core       | INFO 2021-01-08 15:43:01.652: 172.18.0.1:59868 "GET /api/users/507f1f77bcf86cd799439011 HTTP/1.1" 200 151 "-" "PostmanRuntime/7.26.8" 0.001251
```


***




#### /api/users DELETE