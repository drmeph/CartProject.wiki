### Description:
A admin can add or remove product from the catalog, must login before using this request

### Request URL:
/admin/catalog/add-product

### Request Body:
`{
"name":"green shoes",
"price":"10",
"quantity":"10"
}`

### Successful Response
`{"message":"Product added Successfully","resultCode":"3"}`

### Failure Response
`{"Message":"Add Product Failed - cause","resultCode":"2", "errors":{ "name":"cannot be empty", "price":"cannot be null", "quantity": "cannot be empty"}}`