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
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## 1. Products

### Create Product
* As a logged in user, I want to be able to create a new product
  * When I'm on the `products/new` page:
    * I can create a new product with name, price, image, and description

### Viewing Products
* As a logged in _or_ logged out user, I want to be able to view all products _or_ a specific product
  * When I'm on the `/products` page:
    * I can read and view all products

### Updating Products
* As a logged in user, I want to be able to edit my product by clicking an Edit button with the product on my products page
  * When I'm on the `/products/myProducts` page:
    * I can click 'Edit' to make permanent changes to products I created

### Deleting Products
* As a logged in user, I want to be able to delete my product by clicking a Delete button with the product on my products page
  * When I'm on the `/products/myProducts` page:
    * I can click 'Delete' to permanently delete a product I have created.

## 2. Cart

### Add product to the Cart
* As a logged in _or_ logged out user, I want to be able to view all products in the Cart
  * When I'm on the `products/:productId` page:
    * I can add a product to the Cart modal
    * I can see the total price of all the products in the Cart modal
    * I can see the quantity of each product in the Cart modal

### Updating Cart products
* As a logged in user, I want to be able to modify products in the Cart
  * When I'm on the `/cart` page _or_ `products/:productId` modal:
    * I can modify the quantity of the products

### Deleting Cart products  
* As a logged in _or_ logged out user, I can delete a product in the Cart 
  * When I'm on the `/cart` page _or_ `products/:productId` modal:
    * I can remove the product from the Cart modal

# Future Implementations

## 3. Reviews

### Create Reviews
* As a logged in user, I want to be able to post new reviews
  * When I'm on the `/products/:productId` page:
    * I should be able to click on the 'new review' button
    * I can create and submit a new review on the product detail page
  
### Viewing reviews
* As a logged in _or_ logged out user, I want to be able to view all reviews under the product on product detail page
  * When I'm on the `/products/:productId` page:
    * I should be able to view the reviews from newest to oldest

### Updating Reviews
* As a logged in user, I want to be able to edit my review by clicking an Edit button associated with the review
  * When I'm on the `/products/:productId` page:
    * I can click 'Edit' button to make permanent changes to reviews that I have posted
    
### Deleting Reviews
* As a logged in user, I want to be able to delete my reviews by clicking a Delete button associated with the review
  * When I'm on the `/products/:productId` page:
    * I can click 'Delete' button to permanently delete a Review I have posted

## 4. Wishlist

* Logged in user can add and remove a product from wishlist/buy it later list

# Bonus Features

## 5. AWS Implementation
* When submitting create product form, logged in users can upload image files of approved file extensions

## 6. Search
* Logged in _or_ logged out users can search products 

