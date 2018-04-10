# **Food Help Routes**

## **Frontend Routes**
* ```/``` - search, homepage
* ```/login```
* ```/signup```
* ```/biz/:businessId``` business show
* ```/biz/:businessId/writeareview```
* ```/writeareview/:id/edit```
* ```/biz/add```
* ```/search```

***

## **API Endpoints**

### **users**
* ```POST /api/users``` - sign up

### **session**
* ```POST /api/session``` - login
* ```DELETE /api/session``` - logout

### **businesses**
* ```GET /api/businesses``` - returns relevant businesses (filtered by data/params) (deprecated)
* ```POST /api/businesses``` - create a new business
* ```GET /api/businesses/:id``` - returns a business

### **search**
* ```GET /api/search``` - returns relevant businesses (based on query param string)

### **reviews**
* ```GET /api/reviews``` - returns relevant reviews (filtered by data/params)
* ```GET /api/reviews/:id``` - returns a review
* ```POST /api/reviews``` - creates a review
* ```PATCH /api/reviews/:id``` - edit a review
* ```DELETE /api/reviews/:id``` - remove a review
