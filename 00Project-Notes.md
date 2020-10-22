# PROJECT NOTES:
This wiki is to put the notes explaining in more detail about Project's notes, Issues of the project will not be included here as that part already have their own explanation in Issues module.

## 2020-10-22 Clearing The Stock Data from Product Table
Since this app will be redesigned to handle more complex transactions then some changes are needed. One of the most important changes is the part of how goods are transacted. Before the app is designed to operate between straightforward goods flow. Such transactions are known for consignment or distributors (mostly) day to day operations. However, to serve much complicated business and thus transactions such model will not satisfy their more complex needs.

In the previous commits the stock is related to each product table. Also the sales requires stock checking to allow the sales transaction to continue. Unfortunately, since the product is not really directly related to the ready to sell inventory thus the stock might not represent the data needed. As this is also used as qualifier for a transaction could be done then when the transaction is considered null it will invoke a bug or even error.

## 2020-10-22 Modify the Mockups and Make the view for Inventory and Category
In order to handle transactions of goods in the business the app needs to make two more tabs. The first one is Category and the second one is Inventory. Category will be very straightforward since this will only consist the group of goods or services sold by the business. 

The inventory will consist more and less like the product tab. 