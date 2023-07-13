# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to Dulce Cakes home page.
      * So that I can easily log out to keep my information secure.

## Cakes 

* On the landing page (`/`), I can see a navigation bar with four links (Home, Order, About us, Reviews) 
  * Home button will take me to landing page.
  * Order button will have a drop down menu with 4 links that will take me to the selected category page (all, numbers, letters, shapes).
  * About us will take me to `/about-us`. This will display a brief summary of the history of the creator of Dulce Cakes (me).
  * Reviews will take me to `/reviews` page.
* In the center of the landing page, there is a button labeled "Shop Cakes" that will take me to the `/cakes` page.
* At the bottom of the landing page, I would like to see four images of cakes (possibly displayed in a carousel).
* When I visit the `/cakes` page, I can view a list of all available cakes.
* When I visit the `/cakes/:category` page, I can see a list of cakes that match the selected category.

## Cart

### View Cart
* When I'm logged in, I should see a cart icon on the navigation bar that will either take me to the `/cart` page (or open a modal displaying the cart contents).
* I should be able to view all the items in my cart.

### Add to Cart
* From the `cakes/:cakeId` page, I should be able to click a button to add a cake to the cart.
   * While on `/cakes/:cakeId` page, I can see the details of a specific cake and customize it (choosing color, flavor, size, number or letter, GF or classic, food allergens?) before adding it to the shopping cart.

### Update Cart
* If there are items in the cart, I should be able to edit the details or the quantity of the items on.

### Delete from Cart
* If there are items in the cart, I should be able to delete specific items from the cart.

## Reviews

### View Reviews
* In the navigation bar, there will be a "Reviews" button that takes me to the `/reviews` page, where I can see all the reviews for Dulce Cakes.

### Post Review
* When I'm logged in, on the `/review` page, I should be able to click a button to post a review along with an image.

### Edit Review
* When I'm logged in, I want the ability to update a review that I have previously written.

### Delete Review
* When I'm logged in, I want the ability to delete a review that I have previously written.
