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
    * I can log out of my account and be redirected to a page displaying the home page.
      * So that I can easily log out to keep my information secure.

## Products

### Viewing Products and the Home page

* As a logged in or logged out user, I want to be able to view a selection of product listings.
  * When I'm on the `/` page:
    * I can view the twelve selected product listings as well as navigation links.
      * So that I can view checkout a few products that catch my eye or navigate to a specific section to find the products I am looking for.


### View a product listing by type

* As a user, I want to be able to view a selected product type and the associated products.
  * When I'm on the `/:productType` page:
    * I want to view the products that exist in that category


### View a single product listing

* As a user, I want to be able to view a selected products listing page.
  * When I'm on the `/:productType/:productId` page:
    * I can view the products information, reviews and cost.

* As a logged-in user, I want to be able to view a selected products listing page.
  *  When I am on the `/:productType/:productId` I want to be able to create reviews of products I own


### Updating Reviews and Ratings

* As a logged in user, I want to be able to edit and delete my reviews by clicking associated buttons where the review appears
  * When I'm on the `/:productType/:productId` page:
    * I can click "Edit" or "Delete" to make permanent changes to reviews I have posted.
      * So that I can update or delete any change of opinion, or new opinions I have formed over time.


### Cart 

* As a logged in user, I want to be able to view my cart and all associated information including, total cost of labor and products.
  * When I'm on the `/cart` page:
    * I can click the remove button or the link to remove items from my cart or view the product listing page.
      * So that I can update my cart or review the information for my selected product