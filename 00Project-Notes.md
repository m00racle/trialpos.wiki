# PROJECT NOTES:
This wiki is to put the notes explaining in more detail about Project's notes, Issues of the project will not be included here as that part already have their own explanation in Issues module.

## 2020-10-22 Clearing The Stock Data from Product Table
Since this app will be redesigned to handle more complex transactions then some changes are needed. One of the most important changes is the part of how goods are transacted. Before the app is designed to operate between straightforward goods flow. Such transactions are known for consignment or distributors (mostly) day to day operations. However, to serve much complicated business and thus transactions such model will not satisfy their more complex needs.

In the previous commits the stock is related to each product table. Also the sales requires stock checking to allow the sales transaction to continue. Unfortunately, since the product is not really directly related to the ready to sell inventory thus the stock might not represent the data needed. As this is also used as qualifier for a transaction could be done then when the transaction is considered null it will invoke a bug or even error.

Please note that some of the functions in the web app page are asynchronous. Meaning those functions must be handled differently. This means when removing the stock data from the dynamic table I need to make sure all the stock variables in the dynamic data table ajax also being removed.

These asynchronous Ajax already have TODOs attached to it thus can be removed as soon as possible.


## 2020-10-22 Modify the Mockups and Make the view for Inventory and Category
In order to handle transactions of goods in the business the app needs to make two more tabs. The first one is Category and the second one is Inventory. Category will be very straightforward since this will only consist the group of goods or services sold by the business. 

The inventory will consist more and less like the product tab. 
The TODO list:
1. view/module/create-sales.php (2 TODOs)
2. view/module/product.php (3 TODOs) the basic dynamic data, the add stock, and the edit stock.
3. ajax/datatableproductsajax.php; this is mostly in the data JSON part of the Ajax handler. 
4. view/js/sales.js here is the most complicated part of the whole code. 
5. view/js/product.js; here we only have one thing to be modified in the Ajax part of the jQuery part.
6. ajax/datatablesalesajax.php; here is the ajax handler for the Jquery of the create sales handler.

Please in order to test this.

## 2020-11-11 Modifying The Stock Data 
After further consideration I think it is unwise if left the table of the product with no information on stocks. It will be better to modify the stock to be tracked or untracked. If the stock of the product is tracked then we will show it remaining stocks. If not we will just show untracked.

This will also link the stock of the raw material and product inventory since there will be three possible scenario on connection between them:
1. the raw material is ready to sell material such as in consignment arrangement
2. the raw material is component of the product with clear measurement of consumption per product ready to sell.
3. the raw material is component of the product but it will be hard to be measured exactly how much per product ready to sell.
All of those three scenarios must be addressed!

Therefore instead of focusing the group category on the product sold I think both raw material and product must be free of category but instead we make sure that the two have clear connection. 
There are some TODOs in the steps to accommodate the [2020-10-22 entry above](https://github.com/mooracle/trialpos/wiki/00Project-Notes#2020-10-22-modify-the-mockups-and-make-the-view-for-inventory-and-category) which must be cleared also. We can take this opportunity to modify each steps and trace back to recognize what can be done to improve the app performance and functionalities.

This will takes the modification of the database design also. In order to accommodate the product list table we need to add another table to the database design. Fortunately we haven't started the elimination of the TODOs yet. Thus we can still design better database design with focus on this note. After this please refer to the project card for more updates!