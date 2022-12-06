## API Documentation

## USERS
### Get detail of the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/users/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "profile_picture": "profilepic.png",
      "Products": [
      {
      "id": 1,
      "userId": 1,
      "name": "Product Name",
      "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
      "price": 19.99,
      "image": "imageurl.png",
      "category": "coffee beans",
      "quantity": 10,
      "createdAt": "2022-11-11 11:11:11"
       }
      ]
     }
```

### Get detail of User by id
Returns info of user by userId

* Require Authentication: False
* Request
  * Method: GET
  * URL: /api/user/:userId
  * Headers:
    * Content-Type: application/json
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

 ```json
    {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "profile_picture": "profilepic.png",
        "Products": [
        {
        "id": 1,
        "userId": 1,
        "name": "Product Name",
        "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
        "price": 19.99,
        "image": "imageurl.png",
        "category": "coffee beans",
        "quantity": 10,
        "createdAt": "2022-11-11 11:11:11"
       }
     ]
    }
 ```

## PRODUCTS

### Get all Products

Returns all the products.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/products
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
    {
     "Products": [
      {
      "id": 1,
      "userId": 1,
      "name": "Product Name",
      "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
      "price": 19.99,
      "image": "imageurl.png",
      "category": "coffee beans",
      "quantity": 10,
      "createdAt": "2022-11-11 11:11:11",
      "updatedAt": "2022-11-11 11:11:11",
      }
     ]
    }
```

### Get all Products by a UserId
Returns all Products created by a specific User id

* Require Authentication: True
* Request
  * Method: GET
  * URL: /api/user/:userId/products
  * Headers:
    * Content-Type: application/json
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
    {
      "Products": [
      {
      "id": 1,
      "userId": 1,
      "name": "Product Name",
      "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
      "price": 19.99,
      "image": "imageurl.png",
      "category": "coffee beans",
      "quantity": 10,
      "createdAt": "2022-11-11 11:11:11",
      "updatedAt": "2022-11-11 11:11:11",
      }
     ]
    }
 ```

### Get details of a Product from an id

Returns the details of a product specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/products/:productId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

 ```json
    {
      "id": 1,
      "userId": 1,
      "name": "Product Name",
      "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
      "price": 19.99,
      "image": "imageurl.png",
      "category": "coffee beans",
      "quantity": 10,
      "createdAt": "2022-11-11 11:11:11",
      "updatedAt": "2022-11-11 11:11:11",
      "numReviews": 5,
      "avgStarRating": 4.5,
      "User": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith"
      }
    }
 ```

* Error response: Couldn't find a Product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

 ```json
    {
      "message": "Product couldn't be found",
      "statusCode": 404
    }
 ```

### Create a Product

Creates and returns a new product.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/products
  * Headers:
    * Content-Type: application/json
  * Body:

 ```json
      {
      "name": "Product Name",
      "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
      "price": 19.99,
      "image": "imageurl.png",
      "category": "coffee beans",
      "quantity": 10,
     }
 ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

 ```json
    {
      "id": 1,
      "userId": 1,
      "name": "Product Name",
      "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
      "price": 19.99,
      "image": "imageurl.png",
      "category": "coffee beans",
      "quantity": 10,
      "createdAt": "2022-11-11 11:11:11",
    }
 ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

 ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "name": "Name is required",
        "description": "Description is required",
        "price": "Price is required",
        "image": "Image is required",
        "category": "Category is required",
        "quantity": "Quantity is required",
      }
    }
 ```

### Edit a Product

Updates and returns an existing product.

* Require Authentication: true
* Require proper authorization: The product must belong to the current user
* Request
  * Method: PUT
  * URL: /api/products/:productId
  * Headers:
    * Content-Type: application/json
  * Body:

 ```json
    {
      "name": "Product Name",
      "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
      "price": 19.99,
      "image": "imageurl.png",
      "category": "coffee beans",
      "quantity": 10,
    }
 ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

 ```json
    {
      "id": 1,
      "userId": 1,
      "name": "Product Name",
      "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
      "price": 19.99,
      "image": "imageurl.png",
      "category": "coffee beans",
      "quantity": 10,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-20 10:06:40"
    }
 ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

 ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "name": "Name is required",
        "description": "Description is required",
        "price": "Price is required",
        "image": "Image is required",
        "category": "Category is required",
        "quantity": "Quantity is required",
      }
    }
 ```

* Error response: Couldn't find a Product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

 ```json
    {
      "message": "Product couldn't be found",
      "statusCode": 404
    }
 ```

### Delete a Product

Deletes an existing product.

* Require Authentication: true
* Require proper authorization: The product must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/products/:productId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

 ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
 ```

* Error response: Couldn't find a Product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product couldn't be found",
      "statusCode": 404
    }
    ```

## REVIEWS

### Get all Reviews of the Current User

Returns all the reviews written by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/reviews/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

 ```json
    {
      "Reviews": [
        {
          "id": 1,
          "userId": 1,
          "productId": 1,
          "review": "This was awesome!",
          "stars": 5,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "User": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith"
          },
          "Product": {
            "id": 2,
            "userId": 2,
            "name": "Product Name",
            "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
            "price": 19.99,
            "image": "imageurl.png",
            "category": "coffee beans",
            "quantity": 10,
          },
        }
      ]
  }
 ```

### Get all Reviews by a Product's id

Returns all the reviews that belong to a product specified by id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/products/:productId/reviews
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

 ```json
    {
      "Reviews": [
        {
          "id": 1,
          "userId": 1,
          "productId": 1,
          "review": "This was awesome!",
          "stars": 5,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "User": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith"
          },
        }
      ]
    }
 ```

* Error response: Couldn't find a Product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

 ```json
    {
      "message": "Product couldn't be found",
      "statusCode": 404
    }
 ```

### Create a Review for a Product based on the Product's id

Create and return a new review for a product specified by id.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/products/:productId/reviews
  * Headers:
    * Content-Type: application/json
  * Body:

 ```json
    {
      "review": "This was awesome!",
      "stars": 5,
    }
 ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

 ```json
    {
      "id": 1,
      "userId": 1,
      "productId": 1,
      "review": "This was awesome!",
      "stars": 5,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
 ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

 ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "review": "Review text is required",
        "stars": "Stars must be an integer from 1 to 5",
      }
    }
 ```

* Error response: Couldn't find a product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

 ```json
    {
      "message": "Product couldn't be found",
      "statusCode": 404
    }
 ```

* Error response: Review from the current user already exists for the Spot
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already has a review for this product",
      "statusCode": 403
    }
    ```

### Edit a Review

Update and return an existing review.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: PUT
  * URL: /api/reviews/:reviewId
  * Headers:
    * Content-Type: application/json
  * Body:

 ```json
    {
      "review": "This was awesome!",
      "stars": 5,
    }
 ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

 ```json
    {
      "id": 1,
      "userId": 1,
      "productId": 1,
      "review": "This was awesome!",
      "stars": 5,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-20 10:06:40"
    }
 ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

 ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "review": "Review text is required",
        "stars": "Stars must be an integer from 1 to 5",
      }
    }
 ```

* Error response: Couldn't find a Review with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

 ```json
    {
      "message": "Review couldn't be found",
      "statusCode": 404
    }
 ```

### Delete a Review

Delete an existing review.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/reviews/:reviewId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

 ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
 ```

* Error response: Couldn't find a Review with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

 ```json
    {
      "message": "Review couldn't be found",
      "statusCode": 404
    }
 ```

## CART