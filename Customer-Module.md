# Customer Module
This is the part that handle the view of customer management. The main objective of this module:
1. Provides the list of customers
2. Provides customer data to be integrated with the sales management modules
3. Provides validation on add and update customers.
4. Provides CRUD abilities on customer data to the database.

## Customer UML Class Diagram
The classes basically similar to other modules. 
![Customer UML class diagram](https://github.com/mooracle/trialpos/blob/master/docs/UML_class_customer_module.jpg)

There is one correction on that UML class diagram. The customer view module supposedly have direct line dependency to the CustomerController class. 

The JQuery handles the dynamic aspect of the module and with Ajax also have asynchronous POST and GET request 