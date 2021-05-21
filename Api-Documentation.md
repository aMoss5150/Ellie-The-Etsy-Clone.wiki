# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Products

* A logged in user may view all listings of products available

  * `GET /api/products`
## ProductType

* A logged in user may view the listings of products of a specified type
  
  * `GET /api/products/:productType`
  

## ProductListing

* A logged in user may view a single products details, reviews, add and delete from cart
  
  * `GET /api/products/:productType/:productId`
