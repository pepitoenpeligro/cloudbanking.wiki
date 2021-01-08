# Microservice Cards




### POST /cards

*Postman Request-Response*

![0](https://user-images.githubusercontent.com/14912971/104049232-e9b0bf00-51e4-11eb-87d7-02c9afb27f47.png)

##### Server Side
*Console log*


```bash
cloudbanking-card       | INFO [POST] /cards
cloudbanking-card       | INFO Card added successfully
cloudbanking-card       | DEBUG   200 OK {"content-type": @["application/json"]}
```

***


### GET /cards/<id>

*Postman Request-Response*


![1](https://user-images.githubusercontent.com/14912971/104049357-254b8900-51e5-11eb-8b7f-1e5b403c89d0.png)

##### Server Side
*Console log*

```bash
cloudbanking-card       | DEBUG GET /cards/507f1f77bcf86cd799439011507f1f77bcf86cd799439011
cloudbanking-card       | INFO [GET] /cards/{id}
cloudbanking-card       | INFO Card founded
```


***


### DELETE /cards/<id>

*Postman Request-Response*
![2](https://user-images.githubusercontent.com/14912971/104049516-5deb6280-51e5-11eb-85f4-ba642617424a.png)

##### Server Side
*Console log*

```bash
cloudbanking-card       | DEBUG DELETE /cards/507f1f77bcf86cd799439011507f1f77bcf86cd799439011
cloudbanking-card       | INFO [GET] /cards/{id}
cloudbanking-card       | INFO Card was deleted successfully
```