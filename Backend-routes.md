# Routes:

###  Cakes 

* GET `/cakes` Get all available cakes.
* GET `/cakes/:category` Get cakes filtered by category.
* GET `/cakes/:cakeId` Get details of a specific cake.

###  Shopping Cart

* GET `/cart` Get the cart details for the logged-in user.
* POST `/cart/new` Add a customized cake to the cart.
* PUT `/cart/update/:cartItemId` Update the quantity of or customization details of a cake in the cart.
* DELETE `/cart/delete/:cartItemId` Delete a cake from the cart.

### Reviews

* GET `/reviews` Get all reviews.
* POST `/reviews/new` Create a new review.
* PUT `/reviews/update/:reviewId` Update an existing review.
* DELETE `/reviews/delete/:reviewId` Delete a review.


### Favorites:

* GET `/favorites`  Get all favorite cakes for the logged-in user
* POST `/favorites`  Add a cake to favorites
* DELETE `/favorites/:favoriteId` Remove a cake from favorites


### Checkout

* GET `/checkout` Display the checkout page for the user to review their cart and proceed with the order.
* POST `/checkout/place-order` Place the order and process the payment.