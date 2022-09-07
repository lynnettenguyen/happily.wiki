# User Stories

## Users
### Sign Up 
- As a new user, I want to be able to create a new account via a create-your-account form.
  - When I am on the homepage:
    - I would like to click on `register` in the login modal to complete the create-your-account form.
    - I would like to be able to enter my first name, last name, email, and password so that I can create an account.
    - I would like to be logged in upon successful completion of the create-your-account form. 
      - So that I can access the website's functionalities. 
  - When I enter invalid data on the create-your-account form.
   - I would like to be informed of any validation errors so that I can correct them.

### Log In
- As a registered user, I want to be able to log into my account via a login form.
  - When I am on the homepage:
    - I would like to click on `login` and enter my email, and password.
    - I would like to be logged in upon successful completion of the login form.
      - So that I can access the website's functionalities. 
  - When I enter invalid credentials on the login form
   - I would like to be informed of any validation errors so that I can correct them.

## Products
### View Products
- As a registered or unregistered user, I want to be able to browse the website's products.
  - When I am on the homepage:
    - I would like to be able to see all the products listed on the website.
      - So that I can browse through products I am interested in.

### Create New Product
- As a logged in user, I want to be able to list new products.
  - When I am on the homepage:
    - I would like to be able to click on `sell on Happily` and be redirected to `/shop`.
    - I would like to be able to enter my product's name, description, price, and category via an add-product form.
      - So that I can list new products to sell.

### Edit Product
- As a logged in and authorized user, I want to be able to edit my products.
  - When I click on `edit` in `shop manager`:
    - I would like to be able to edit the selected product's name, description, price, and category via an edit-product form.
      - So that I can update my products' data.

### Delete Product
- As a logged in and authorized user, I want to be able to delete my products.
  - When I click on `delete` in shop manager:
    - I would like to be able to delete the selected product.
      - So that I can remove products from my shop.
    - I would like to confirm deletion of a product before it is delete.
      - So I can avoid accidental deletions of products.

## Cart
### View Cart
- As a user, I want to be able to view the products in my cart.
  - When I am on the homepage:
    - I would like to be able to click on the cart icon and be directed to `/cart`
      - So I can view all the products in my cart.

### Add Products to Cart
- As a registered or unregistered user, I want to be able to add items to my cart.
  - When I am browsing through products.
    - I would like to be able to add products to my cart.
      - So that I can choose products to purchase.

### Edit Products in Cart
- As a registered or unregistered user, I want to be able to edit my cart to change the products about to be purchased.
  - When I click on my cart:
    - I would like to be able to edit the quantity of a product in my cart.
      - So that I can update my cart if I want to purchase more or less of a product.

### Delete Products from Cart
- As a registered or unregistered user, I want to be able to delete products in my cart.
  - When I click on my cart:
    - I would like to be able to delete a product in my cart.
      - So that I can remove products from my cart if I no longer wish to purchase them.

## Purchases
### Purchase Products in Cart
- As a logged in and authorized user, I want to be able to checkout products in my cart.
  - When I click `checkout` in my cart:
    - I would like to be able to purchases all the products in my cart.
      - So that I can purchase products in my cart.

### View Purchase History
- As a logged in and authorized user, I want to be able to view my purchase history
  - When I click on `purchases`:
    - I would like to be able to view all the purchases I have made.
      - So that I can review my purchases.

### Delete Purchase
- As a logged in and authorized user, I want to be able to delete items from my purchase
  - When I click on `cancel order`:
    - I would like to be able to cancel an order for an item.
      - So that I can cancel purchases of products I no longer need.

## Review
### View Product Reviews
- As a registered or unregistered user, I want to be able to view all the reviews for a product.
  - When I click on a product:
    - I would like to be able to view all the reviews created for a product.
      - So that I can make informed decisions before purchasing a product.

### Add Product Review
- As a logged in and authorized user, I want to be able to add a review to a product I have purchased
  - When I am on the `purchases` page.
    - I would like to be able to complete an add-review form.
      - So that I can provide proper feedback regarding a product I have purchased.

### Edit Product Review
- As a logged in and authorized user, I want to be able to edit my review on a product.
  - When I click on `edit review` under `purchases`.
    - I would like to be able to edit the description or stars of my review.
      - So that I can update my feedback regarding a product.

### Delete Product Review
- As a logged in and authorized user, I want to be able to delete a review I have written.
  - When I click on on `delete review` under `purchases`.
    - I would like to be able to delete my review.
      - So that I can remove a product review if necessary.

## Search
## Search via Category
- As a registered or unregistered user, I want to be able to browse products by category.
  - When I click on a category listed on the homepage.
    - I would like to be redirected to `/featured/:category/`.
      - So that I can narrow my search for a product via categories.

## Search via Keywords
- As a registered or unregistered user, I want to be able to search product by keywords.
  - When I type in a keyword into the search bar on the homepage.
    - I would like to be redirected to a page displaying relevant products.
      - So that I can narrow my search for a product using keywords.