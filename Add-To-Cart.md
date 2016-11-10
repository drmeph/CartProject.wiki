### Description
A customer can add or remove a product to the cart, this will lock the product from the inventory.
IMPORTANT - the api does not handle session timeout and by extension doesn't release the locked resource automatically, it needs to be done manually.

### URL
`/cart/add-to-cart?productId=1`

### Successful response
`{"resultCode":"7","message":"Product Locked Successfully","cart":{"1":"1"}}`

* cart : a map of [productId] -> [quantity in the cart]

### Failed response
`{"resultCode":"6","message":"Lock Product Failed"}`