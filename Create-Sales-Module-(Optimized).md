# Optimization 
This optimization is branched from the sales module branch but from the previous commit SHA 8b973c5. Thus it still convey the previous commits in the sales module branch. The main difference is the optimization does not include the latest select input form used for smaller screen devices.

## Reason to Change
This page will documenting the optimization of the Create Sales Module. There are few things that makes this optimization is required:
1. The data table update (redraw) initially has some bugs. 
2. Initially the create sales module for the smaller devices use select and option input which only view the product description.
3. The smaller devices view also still does not includes the modification features to deactivate the product description thus user can add the same product twice.
4. The select input only provides description and does not includes search features thus limit the user to optimize their work when dealing with large number of items.
5. The select input also does not able to modify the add button on the main table which if the device can be switched to large screen it will still be able to add the same product more than once.

Thus the best way to fix these problems is to make a modal which substitute the function of select input form. The modal will contain data table the same as the main table located besides the sales form.

## Changes Done
The changes will be focused on the add product functionalities in the first phase. The steps will includes:
1. Add modal for Add Product.
2. Create add and remove functionalities to the modal 
3. Connect with the main table to provides real time dynamic state updates between the main and modal tables. 

### Add Modal for Adding Products
The first thing to do is changing the class and Id for the main table. Initially we use Id but this will be waste of time since the data table for the main and the modal is the same.
```html
<table class="table table-bordered table-striped dt-responsive tableProducts" id="mainTable">
```

The class tableProduct will allow the data table to be added into the view for the modal and the main just by using one event handler function. 

Meanwhile adding the tableProducts as a class and change the id into mainTable as the reference for updating buttons. Next add trigger to call the add product modal. The best trigger is the Add Product button that hidden for large screen but visible when used on smaller screen devices. This will ensure the large screen devices will only use the main table while the smaller devices will only use the table from the modal.