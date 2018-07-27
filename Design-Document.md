# Naturally Mee
The Naturally Mee app allows users to create an account (profile), add reviews to natural products, see natural products based on what button the user presses. 
​
## Audience
Natural product enthusiast!! Naturally Mee caters to individuals who care about what they're putting in and on their bodies. 
Our app is for people who appreciate what they look like naturally and desire to find products that support them. 

## Experience
When a user opens the app, they can either login or sign up. Once they have done that the user can be directed to products based on keywords such as hair loss prevention, vegan, etc. The user can star the products they like. Under account, the user can view the products they starred, drag and drop them into a interactive calendar to plan out when they would possible like to use the product.

# Technical
## Models
- posterImage: UIImage 
- title: String
- description: String
- thumbnailImage:UIImage
- productTitle: String
- button?
- price: float
- productImage:UIImage
- productDescription: String
- button?

For Week 3, 4 and 5:
- firstName: String
- lastName: String
- emailAddress: String 
- starredProduct : boolean

## Views
visualCalenderProducts View - allows user to drag the product they starred in a calendar for when they hope to use the product.

![Paper Prototype](https://user-images.githubusercontent.com/40531646/43226531-02f1a54e-9011-11e8-9911-81e810649e5e.jpg)
![Paper Prototype Part 2](https://user-images.githubusercontent.com/40531646/43226793-acc7f1a4-9011-11e8-87ce-1ee859a10893.jpg)

## Controllers
- MainViewController: displays logo, "Login" and "Sign up" buttons, and provides a short description of Naturally Mee

 - KeywordProductDisplayViewController-- displays 4 products with labels, and buttons that lead users to "ProductDetailViewController"

 - TargettedProductsDisplay -- displays 4 buttons with 1 keyword in each that leads to "ProductDetailViewController" with a list of products (with an image and brief description) associated with the keyword.

 - ProductDetailViewController-- includes an image of a specific product with the name of the product, a brief description, the price, and a button that links you to a site where you can purchase that product. 
​
## Other
- Firebase - Login, Sign up, Auth System
​
# Weekly Milestone
## Week 4 - Usable Build 
[List of tasks needed to be complete before you can start user testing]
- Set up storyboard
  - keywordProductsViewController
  - AccountViewController(table view)
  - Find and Implement APIs to do Network Calls (backend)
​
## Week 5 - Finish Features
[List of tasks to complete the implementation of features]
  - logInViewController
  - signUpViewController


  
## Week 6 - Polish
[List of tasks needed to polish and ship to the app store]
- StarredProductInteractiveCalenderView
  -Edit final view after user has drag and dropped products.
- Finalize layout and design for StarredProductInteractiveCalenderView
- Push to App Store
- App Description
- Screenshots
- Name