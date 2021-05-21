# User-facing routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`

## `/`

This page displays the twelve random products with their image and name  as well as a navigation bar with login/signup or logout buttons.

* `GET /api/`


* `GET /api/products`

## `/:productType`

This page displays all listings of products with a certain type as well as a navigation bar with login/signup or logout buttons.

* `GET /api/products/:productType`
  

## `/:productType/:productId`

This page displays a single listing of a product it will also allow you to read reviews and create your own as well as including a navigation bar with login/signup or logout buttons.

* `GET /api/products/:productType/:productId`
* `POST /api/products/:productType/:productId`

## `/cart`

This page displays an overview of the items added to the cart along with associated costs as well as a navigation bar with login/signup or logout buttons. This page will be implemented using the redux store
