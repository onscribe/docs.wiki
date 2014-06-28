More info on how to authenticate before you make API requests, [at the authentication page](./Auth).

## Version

Current version of the API is ```1.0```

Prefix for all endpoints:
```
https://onscri.be/api/v1
```

In all 


## Endpoints

These are the main endpoints available: 

### Products

All endpoints are under the ```product``` namespace. 

#### Model

```
/product/:id
```
#### Collections

```
/product/:id/subs
```

### Users

#### Model

All endpoints are under the ```user``` namespace. 
```
/user/:id
```
where ```id``` is the id of the user

#### Collections

As an extension of the user namespace you can request user related collections. 

To request a user's products:

```
/user/:id/products
```
To request a user's subscriptions:
```
/user/:id/subs
```

### Subscriptions

All endpoints are under the ```sub``` namespace. 

Only the owner of the product or the user that has subscribed has access to this information.

To get the details of a subscription:
```
/sub/:id
```
