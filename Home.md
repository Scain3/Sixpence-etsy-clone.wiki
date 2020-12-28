**Welcome to the Sixpence wiki!**

**Features List:**
- Product Listings
   1. A logged-in user should be able to create a product listing
   2. Both logged-in and logged-out users should be able to view product listings
   3. The owner of the product listing should have the ability to update the quantity of product available.
   4. The owner of the product listing should have the ability to delete the product listing.
- Shopping Cart
   1. A logged in user should be able to add an item to their shopping cart.
   2. A logged out user should be asked to sign in or register if attempting to add an item to the shopping cart.
   3. While in the shopping cart, a logged in user should have the ability to update the quantity of the item they would like to purchase.
   4. A logged in user should be able to delete any item in their shopping cart.
- Comments / Reviews
   1. After successfully purchasing an item, a logged in user will be prompted to add a review to the page of the product listing.
   2. Both logged in users and logged out users should be able to read the reviews on the product listing page.
   3. The author of the comment is the only person allowed to edit or delete the review.
   4. The author of the product listing is the only person allowed to comment on an existing review but they are not allowed to delete that 
      review. 
-Search
   1. All users whether logged in or logged out are allowed to create a search.
   2. The search feature queries all product listings for the search requested.
   3. The user can update their search by typing in a new listing into the search bar and querying a new set of product lists.
   4. Clicking on a link to another feature or doing a new search will change the queried view.


**Bonus Features:**
- Categories
   1. The categories that I would like to implement are: Something old, Something new, Something borrowed, Something blue, Jumping the Broom. 
    These categories are based on fun traditional wedding must haves.
   2. The categories are associated with tags that the author of the product listing can use in order to assist with the search query.
- Favorites
   1. A logged in user should have the capability to click a heart on the product listing page and this should link them to the favorites landing page that lists all of the product listing on their wish list.
   2. A logged in user should be able to delete a favorite product item from their product list.

**Database Schema**
1. Users
    - username
    - email
    - hashed password
2. Product Listings
    - userId(a user can create a product listing)
    - title
    - description
    - image
    - price
4. Reviews
    - userId
    - productId
    - star-rating
    - description
5. Categories
    - category name
    - description
7. Product-Categories
    - productId
    -categoryId
6. Favorites
    - userId
    - productId

**Design References**

![Landing page for Etsy](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRI-unx1hzefzPmp6MOpX62-zsAZG9mqYuHZA&usqp=CAU)

This is the landing page for the Etsy app. I want to implement the Navbar, the search feature at the top using query functions, the shopping cart in the right hand corner using a drop down, and the product list feed.

![Reviews](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTOZcqqiScyzkRPPS7kGRI4PlobjNQ29fAlfQ&usqp=CAU)

This is a photo of the reviews section on Etsy. I would like to implement a Reviews feed similar to this that showcases the users comment and star rating.

