# Category or Supplier?

As in our business the sold goods are mostly consist of consignment goods thus the categorizing of those goods most likely follows the supplier of the goods. Therefore I think it will be a good practice to make the category as a supplier list as well. Then in the future all suppliers data and invoices can be found here.

## UML Class Diagram

The classes here are still contained in model, view, and controller. 

![class diagram supplier](https://i.ibb.co/VpFQBpt/class-diagram-supplier.jpg)

As always the view is consist of the php file handling the static view with javascript file to handle dynamic changes during the view stages. To send request (POST and GET) from non form element such as the dynamic view of a action buttons (edit and delete) we use javascript and ajax. 

The database table for the supplier is different from the course which only made category rather than supplier table.

![table design suppliers](https://i.ibb.co/Q9zFvPY/database-table-for-supplier.jpg)

From the diagrams it seems this module is simpler compared to the user module.

## Supplier

In the database for the app there will be separated by suppliers. Even as there are two similar products but each must have different suppliers will have different product codes and handled differently.

In the future suppliers will also be grouped into different types according the collaboration with the in house. Most of the in house products are beverages thus it will mostly consist of indirect overhead cost of inventories. 

The consignment will mostly the easiest to record in terms of inventory management. The goods inputs are in the number of products basis. Thus in the stock control it can be measured as direct cost of good sold.

The rent type of suppliers will be another challenge since it will focus on the profit share after direct sales and we are not have the direct control over the stock of their goods.

##Final Verdict
The Category and Supplier modules will be made separately. In the practical level in the long term both will be needed. The current condition is using the Category module but the content of the module handles supplier management. However, since the controller, model, and even ajax files were set from the beginning of the project thus the naming is not consistent with the content of those files. 

### Solution
Since the content of category related were set to handle suppliers then it will be more practical to rename each file to supplier related names.
