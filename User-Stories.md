# Cart/Purchases

## View cart and add to cart
* As a logged in user, I want to be able to be able to add items to my cart and view the items in my cart. 
  * When I'm on the `/product/:productId` page, I can click "add to cart" so that I can add the item to my cart so that I can intend to purchase it.
  * When I'm on the `/cart` page, I can view the items in my cart to review what I want to purchase. 

## Updating Cart 
* As a logged in user, I want to be able to update my cart by changing the quantity of items purchased.
  * When I'm on the `/cart` page, I can click the '-' or '+' button so that I can buy more or less of a given item. 

## Deleting items from Cart
* As a logged in user, I want to be able to delete items from my cart. 
  * When I'm on the `/cart` page, I can click "delete" so that I no longer have to buy that item. 

## Create instance of purchase
* As a logged in user, I want to be able to purchase an item and add it to my purchase history.  
  * When I'm on the `/cart` page, I can click "check out" so that I can purchase the item. 

## View purchases
* As a logged in user, I want to be able to view my purchase history. 
  * When I'm on the `/order-history` page, I can browse all the purchases I've made. 

## Delete
* As a logged in user, I want to be able to delete my purchase instance.
  * When I'm on the `/order-history` page, I can click "refund" to effectively delete an item from my purchases list because I no longer want that item. 

# Reviews

## Create review
* As a logged in user, I want to be able to create a review for my purchased item
  * When I'm on the reviews section of the `/product/:productId` page, I can fill out the "review here" section and hit the "submit" button if I have bought that item to show how much I like or dislike it. 

## Read review
* As a logged in user, I want to be able to see the reviews that I made and other reviews as well. 
  * When I'm on the reviews section of the `/product/:productId` page, I can browse the review I made or other reviews to see if I want to buy that item. 


## Update review
* As a logged in user, I want to be able to update a review that I made. 
  * When I'm on the reviews section of the `/product/:productId` page, I can hit the "update" button of a review so that if I change my mind on a review, I can reflect that. 


## Delete review
* As a logged in user, I want to be able to delete a review that I made. 
   * When I'm on the reviews section of the `/product/:productId` page, I can hit the "delete" button of a review so that if I change my mind on a review, I can also delete it entirely.
  


