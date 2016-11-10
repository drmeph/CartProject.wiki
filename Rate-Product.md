### Description
A customer can rate a product on a scale of 1 - 10
### URL
/catalog/rate-product
### Request Body
`{"productId":"1", "rating":"5"}`

* productId : product identifier (mandatory)
* rating : integer from 1 to 10 (mandatory)

### Successful response
`{"resultCode":"15","message":"Rate Product Succeeded"}`

### Failed response
`{"resultCode":"14","message":"Rate Product Failed"}`