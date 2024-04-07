## BASIC FUNCTIONALITY

### Index Page

As a user on the index page, I should be able to:
* See a header across the top with:
  * Logo
  * Navigation menu:
    * Shop
    * Inspire
    * Sell
  * Icon group:
    * Search icon
    * Profile icon
    * Shopping cart icon
* See a photo carousel:
  * Shop
  * Inspire
  * Sell
* See the latest plant listings in a grid format with a link that says MORE..., which goes to the SHOP page

***

## LISTINGS

### Users should be able to view all plant listings

As a user on the SHOP page, I should be able to:
* See that I'm on the SHOP page, along with a one-liner of what to expect (e.g., Buy plants from fellow plant enthusiasts!)
* See a grid with a maximum of 4 listings across and 3 rows of listings, displaying:
  * Plant picture
  * Plant name
  * Price
  * Seller username
  * _Seller review average and total number of reviews_
* Click on each card to go to its individual plant listing
* Click on "SEE MORE" to see more listings, if there are more than the 12 shown 

### Users should be able to view each listing by ID

As a user on an individual listing page by ID, I should be able to:
* See a sub-navigation to show that I'm on Home > Shop > [Plant Name]
* See the listing image on the left
* See listing details on the right of the image, including:
  * Plant name
  * "from [seller username]" _with seller review average and total number of reviews_
  * Price
  * Description
  * Pot size, with a dropdown of the pot sizes available for the buyer to choose from
  * Quantity, with a - + to allow buyer to choose the quantity
  * Add to Cart button
* Horizontal line to end the section
* Linked Guides section, if the seller included at least one guide to the listing, which includes:
  * Sub-header: Linked Guides
  * Wide image of the guide
  * Guide title is placed over the image on the bottom
* Horizontal line to end the section
* Meet the seller section, which includes:
  * Sub-header: Meet [Seller Username], with username linked to user profile
  * User image on the left
  * User profile on the right:
    * Location
    * Member Since: [Month Year]
    * Shop description

### Users should be able to add a listing

To add a listing, I must be signed up as a seller account. With a seller account, I can find the MANAGE SHOP page linked in the profile dropdown and the SELL page. On this page, there is an option to ADD LISTING, allowing me to:
* Fill out an ADD LISTING form, which includes the following fields:
  * Plant name
  * Description
  * Pot size
  * Quantity available
  * Image
  * Linked guides (optional)
* Be redirected to the individual listing page upon successful creation
* See the listing on my profile and shop pages

### Users should be able to edit a listing

To edit a listing, I must own the listing. I can find the MANAGE SHOP page linked in the profile dropdown and the SELL page. On this page, there is an option next to each listing to EDIT LISTING, allowing me to:
* Update a form with the current listing data pre-populated:
  * Plant name
  * Description
  * Pot size
  * Quantity available
  * Image
  * Linked guides (optional)
* Be redirected to the individual listing page upon successful update, with the new details listed
* See the updated listing on my profile and shop pages

### Users should be able to delete a listing

To delete a listing, I must own the listing. I can find the MANAGE SHOP page linked in the profile dropdown and the SELL page. On this page, there is an option next to each listing to DELETE LISTING, allowing me to:
* Click to delete listing
* See a modal pop-up where I can click to confirm or cancel the deletion

***

## SHOPPING CART

### Users should be able to view all items added to the shopping cart by the current user

As a user, I should be able to click on the shopping cart icon in the header, where a modal pops up on the right, where I can see all the items I've added to the shopping cart:
* Sub-header: Shopping Cart
* Listing image
* Plant name
* Pot size I've selected
* Quantity of plants from this listing that I've added
* Price
* Checkout button

### Users should be able to edit and delete items from the shopping cart

As a user, I should be able to edit and delete items from the shopping cart modal by being able to:
* Increase or decrease quantity (increase only if there is additional stock available)
* Click the Delete button to remove the item from the cart

### Users should be able to checkout to "purchase" their items

As a user, when I click on the checkout button, I am redirected to the checkout page:
* On the left, I can:
  * Add my shipping address:
    * Address
    * City
    * State
    * ZIP
  * Select my payment method:
    * VIZZA
    * Plastercard
    * Americana Expresso
  * Enter my payment details (4 numbers)
  * Click on PLACE MY ORDER
* On the right, I can:
  * Review my order:
    * Listing image
    * Plant name
    * Pot size I've selected
    * Quantity of plants from this listing that I've added
    * Total price

Once I click on PLACE MY ORDER, I am redirected to a page that says THANK YOU!


