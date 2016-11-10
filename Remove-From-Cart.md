### Description
A customer can remove a product from the cart, this will unlock the product from the inventory.
IMPORTANT - the api does not handle session timeout and by extension doesn't release the locked resource automatically, it needs to be done manually.

### URL
`/cart/remove-from-cart?productId=1`

### Successful response
`{"resultCode":"9","message":"Product Unlocked Successfully","cart":{"1":"1"}}`

* cart : a map of [productId] -> [quantity in the cart]

### Failed response
`{"resultCode":"8","message":"Unlocked Product Failed"}`