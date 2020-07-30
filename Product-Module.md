# Product Module

This module for managing product and stocks. It has these functionalities:
1. List all products in a dynamic table which can index and search all items.
2. Add new product and track first time the product is being added to the table.
3. Edit stocks and prices of each product.
4. Delete the product if the product no longer exist as commodity sold in the store.

Basically the database functionalities are the same as other similar module but some distinct features are added:
1. Ability to calculate and set margin to determine selling prices.
2. Ability to connect with supplier data through foreign key supplier id.
3. Ability to track item code relative to supplier data and item counting. 

Note for the supplier data it can be added later but the code of the item must follow the rules. The formula is supplier code + item code starts from 001. Assuming that each supplier will not register more than 999 items. It seems safe to assume that way.

## UML Class Diagram.

The large part of this diagram is already located in the UML Class Diagram wiki page. Here I focus more on the specific classes that related directly to the product module.

![product UML class diagram](https://github.com/mooracle/trialpos/blob/master/docs/product-UML-class.png)

The module is related heavily with the supplier module as it uses also supplier data as foreign key. Thus in order to fetch the supplier data it needs to include or should I say require the ControllerSupplier and ModelSupplier classes. 

The biggest difference in the Product module is the JQuery environment. It relies heavily on the dynamic Javascript to handle the percentage of the margin should the user make an input on the buying prices or changes on the selling price.

## Notes of Future Improvements

The product module is a very important part of the POS system. Unfortunately there are some adjustments that need to be done. First of all this initial project is intended more for hardware retail stores. Thus all of the selling commodities are consignment items. For the case of Cafe this is not applicable. The stock of the products need to cover raw materials and selling commodities in one place. 

Therefore to adapt to the needs of cafe and restaurant business some modifications are need to be done:
1. The ability to manage consignment and production materials.
2. The ability to manage suppliers.
3. The ability to track raw materials in relation of product sold.
4. For consignment products we need the ability to check the deferred payments.
This additional modification will be addressed further after the sales module is developed.