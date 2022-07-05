# Backend

## Back End

* ```POST``` ```/api/users``` ```POST``` for sign up users.
* ```POST``` ```/api/session``` for sign in users.
* ```GET``` ```/api/session``` for restore users.
* ```DELETE``` ```/api/session``` for sign out users.


* ```/api/businesses``` is for all listed businesses.
* ```/api/businesses/:businessId``` is for specific business.
* ```/api/businesses/create-business``` is to list new business.
* ```/api/businesses/:businessId/edit``` is to edit business info.
* ```/api/businesses/:businessId/delete``` is to delete listed business.


* ```/api/reviews/:businessId/all``` is to get all the reviews for specific business.
* ```/api/reviews``` is to post review for specific business.
* ```/api/reviews/:reviewId/delete``` is to delete a review.