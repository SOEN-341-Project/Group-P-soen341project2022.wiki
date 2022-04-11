- Complete Login/register and cart, and frontend and backend linking.
- Implement tests for completed for all completed pages and set up GitHub Actions instead of Travis CI.

# Tasks & Assignees:
* Login popup (Alexandra)
* Finish cart page (Alexandra)
* Cart cookies (Oumar) 
* Navbar updating → some minor fixes with display of buttons once login and register have been added (Emma)
* Backend linking for all previously completed FE pages (Koosha/Oumar)
* Unit tests for existing pages (Jung/Emma (support))
* Product spotlight on products page (Jung)

# Guidelines + Grading Scheme
new features implemented and added -> cart and login

risks, story points, meeting minutes  -> can be found in issues, PRs, and the wiki respectively

GitHub organization -> comments added to code, reviews on PRs done

acceptance tests (3) -> for the backend

# Acceptance Test Suites
## **[cart-cookies](https://github.com/SOEN-341-Project/Group-P-soen341project2022/issues/100)**
- Shopping cart page should list all items added by user.

## **Admin Page**
- On Admin page, a table of products and a table of managing accounts appear.
- Products on table of products should be deletable.
- Products on table of products should be modifiable.
- Seller accounts on table of accounts must be editable.
- Seller accounts on table of accounts must be deletable.
- Customer accounts on table of accounts must be editable.
- Customer accounts on table of accounts must be deletable.

## **Backend Authentication**
- User cannot access the backend.
- User cannot access to env files.

## **Default mui theme**
- In all pages of the website, website must keep a consistent theme.

## **Navbar**
- Clicking on menu routes user to main page.
- Clicking on cart routes user to shopping cart page.
- Clicking on sign in routes user to sign in page.
- Clicking on register routes user to register page.

## **seller-browse-post-manage**
- Seller can input product information in form.
- Seller can post form.
- Seller can edit quantity of item.

## **user-register**
- A seller account is created when user selects seller.
- A customer account is created when user selects customer.
- User must fill in password field to create an account.
- User must enter a valid robust password with symbols, special characters, uppercase letters and lowercase letters to create an account.
- User must fill in email field to create an account.

## **user-login**
- Email and password are mandatory fields to be filled in.
- User should not log in if email is not registered
- User does not log in if password associated to email is incorrect.
- User logs in if email and password associated to email are correct.

## **my-cart-page**
- Subtotal should equal the total price of all item prices multiplied by their quantities in the cart
- Total should equal subtotal plus both taxes
- All item names and their quantities in the cart item display should match the side bar item breakdown
- Alert should display when place order is clicked
- Customer should be notified when cart has been emptied
- Customer should be rerouted to home when they remove all cart items

## **product-view-more-page**
- Customer can select quantity of item by clicking on "+" or "-" buttons
- Product picture should be displayed.
- Product description should be displayed.
- Product price should be displayed.
- Add to cart button should add item and its quantity to shopping cart

## **add-website-branding**
- Logo appears on all website pages.
- Website title is correct on all website pages.

## **search-products**
- User should be able to type in text field search bar.
- No product should appear in grid if user inputs nonexistent product name in text field.
- Products associed to text in text field by their product name appears on grid.

## **replace-product-buttons-with-clickable-product-preview**
- Product items should be previewed to users.
- Product item previews should be clickable.
- Clicking on product item routes user to product "view more" page.

## **picture-uploads-for-products**
- Button should be avaiable to seller to upload pictures of product.

## **routing-links**
- Clicking on "new user" should route user to register page.
- Once registered, user should be routed to home page.
- Once logged in, user should be routed to home page.
- Once profile has been modified, user should be routed to home page.
- Clicking on home profile link should route user to "modify profile" page.
- Clicking on the preview of a product on the home page should route user to the product's "view more" page.

## **sidenav-filter-appearance**
- Slider to filter items should be displayed.
- User should be able to slide slider to filter ieams by price.
- Dropdown menus for brands should be displayed.
- Dropdown menus for sellers should be displayed.
- Selecting brands from dropdown menu should filter the products to show brands' products only.
- Selecting sellers from dropdown menu should filter the products to show sellers' products only.


# Meeting Minutes

## Meeting 7: March 5th, 2022
**Attendees:**
* Emma Amar
* Oumar Barry
* Koosha Gholipor
* Jungsoo Lee
* Adamo Orsini
* Alexandra Spyridakos
* Ricky Guan

### Discussion
- See sprint 3 wiki (discussed sprint 3 breakdown and missing tasks left to do)

## Meeting 8: March 11th, 2022
**Attendees:**
* Emma Amar
* Oumar Barry
* Koosha Gholipour
* Jungsoo Lee
* Adamo Orsini
* Alexandra Spyridakos

### Discussion
- What's necessary for sprint 3
- Pair programming for cart page, and cart cookies
- Pair programming for backend frontend linking

## Meeting 9: March 20th, 2022
**Attendees:**
* Emma Amar
* Oumar Barry
* Koosha Gholipour
* Jungsoo Lee
* Adamo Orsini
* Alexandra Spyridakos

### Discussion
- Finalizing acceptance tests
- Confirming what features have been completed by sprint 3
   - Products feature fully completed (connected to backend, refreshes as products are modified / added / deleted)
   - Seller page fully completed (connected to backend, refreshes as products are modified / added / deleted, can add and modify products correctly)
   - Cart page partially completed (cart created, reflects items, but cookies are not created yet)
   - Login / signup partially completed (login page created, sign up page created, account cookies not created yet)
- Noted down what parts of the sprint 3 rubric have / have not been completed
   - Jungsoo will add risks to closed issues
   - Jungsoo and Emma writing acceptance tests
   - Jungsoo writing frontend acceptance test suites
   - Koosha writing backend acceptance test suites
   - Everyone will ensure their code is clean, readable, with sufficient comments
- Looked into issues to be done in sprint 4
   - Manage profile page with adjusted seller data grid to show orders instead of products
   - Admin page with current seller data grid
   - Seller page: Remove seller buttons from current data grid, use cookies to decide which seller is logged in
   - Decide architecture, create architecture diagram