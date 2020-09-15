# Optimization 
This optimization is branched from the sales module branch but from the previous commit SHA 8b973c5. Thus it still convey the previous commits in the sales module branch. The main difference is the optimization does not include the latest select input form used for smaller screen devices.

##UML Diagram
This is the UML diagram for the Create-Sales module. 
![UML Class Diagram for Create Sales Module](https://github.com/mooracle/trialpos/blob/master/docs/2020-06-21_UML-class-createSales.png)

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
```html
<!-- the button to add products; this is for the mobile device only since in the desktop user can pick the product from the list in the right side of the form-->
<button type="button" class="btn btn-default hidden-lg" data-toggle="modal" data-target="#modalAddProduct" data-dismiss="modal">Add Product</button>
```

Note the data-toggle for this Add Product button now is a modal with the id of modalAddProduct. Inside this modal we will add the interactive data table. 
```html
<!-- Modal add product -->
<div id="modalAddProduct" class="modal fade" role="dialog">
  <div class="modal-dialog">

    <!-- Modal content-->
    <div class="modal-content">
      <!-- modal header -->
      <div class="modal-header" style="background:#3c8dbc; color:white">
        <button type="button" class="close" data-dismiss="modal">&times;</button>
        <h4 class="modal-title">Add Customer</h4>
      </div>
      <div class="box box-warning">
        <!-- this is the initial default box colored as green meaning success but when things went bad it will turns yellow as warning -->
        <div class="box-header with-border">
          <!-- just left it blank because just whitespace -->
        </div>
        <div class="box-body">
          <table class="table table-bordered table-striped dt-responsive tableProducts" id="modalTable">
            <thead>
              <tr>
                <th style="width:10px">#</th>
                <th>Picture</th>
                <th>Code</th>
                <th>Description</th>
                <th>Stock</th>
                <th>Action</th>
              </tr>
            </thead>

          </table>
        </div>
      </div>
      <!-- modal footer -->
      <div class="modal-footer">
        <button type="button" class="btn btn-default pull-left" data-dismiss="modal">Done</button>
        <!-- <button type="submit" class="btn btn-primary">Save Customer</button> -->
      </div>
    </div>

  </div>
</div>
```
This is the modal Add Product which called by the Add Product button. The main point here is the content is the same structure as the main table. The table classes are also the same but the id is different since id supposed to be unique. The class tableProducts is needed to refer the loading of the data table and the dynamic behavior of buttons in the table for adding and handle event such as removing products from sales form back to the product list. In the footer section of the modal there is Button with the text Done to close the AddProduct modal. 

![view comparison between main and modal table](https://github.com/mooracle/trialpos/blob/master/docs/largescreen_view.jpg)
![small screen comparison](https://github.com/mooracle/trialpos/blob/master/docs/smallscreen_view.jpg)

One thing need to be noted is when the modal is showing the sales form is still in active view. Thus we can treat the modal the same as the main conventional table located on the right side of the sales form. However, one must also remember the main table and the modal table are two different object which has their own elements in it. The classes involved inside both tablets are good to instantiate any dynamic behaviors into each table at the same time. 

### Modify the Dynamic Behavior Handler
This is where the Jquery comes into play. There are four main task here:
1. Handles dynamic data
2. Add Product
3. Remove Product
4. Add new customer
5. handle sales form data

The first and second functions are the main focus on this first optimization. First we need to load the data table on the product. Not all data will be loaded we just need:
1. id
2. code
3. Picture
4. Description
5. Stock
6. Selling Price

The loading of the dynamic data table uses the reliable data table function script from JQuery:
```javascript
$(".tableProducts").DataTable( {
        "ajax": "ajax/datatablesalesajax.php",
        "deferRender": true,
        "retrieve": true,
        "processing": true
    } );
```
NOTE: for the optimization we uses tableProducts class rather specific id in the previous commits. This is because we want all tables in the main view and the modal being loaded almost simultaneously. 

The ajax function will redirect the request to datatableajax.php to handle the data request to the ControllerProduct class.
```php
// set action buttons;
$actionButtons = "<div class='btn-group'><button class='btn btn-primary addProduct recoverButton' idProduct='".$productData[$i]["id"]."'>Add</button></div>";
```
This is the handling of action button that will be presented on each table data row from the table. Things to be noted here is the classes related to the $actionButtons variable prepared for the JSON data: btn and btn-primary are standard Bootstrap button classes. The btn-primary will have blue color unless determined otherwise. The addProduct and recoverButton are custom classes that will be used to add products and turns the button appearance depending on whether the product is added to the sales form or not. 

Another button is the stock button which will change color according to the number of stock remaining in the product database. This also will create warning if the stock is empty and prevents the add product process to the sales form. The handler is also located in the datatablesalesajax.php file. 
```php
// checking stocks;
            if ($productData[$i]["stock"] <= 10) {
              $stock = "<button class='btn btn-danger'>".$productData[$i]["stock"]."</button>";

              // --if ($productData[$i]["stock"] <= 10)
            } elseif ($productData[$i]["stock"] > 10 && $productData[$i]["stock"] <=15) {
              $stock = "<button class='btn btn-warning'>".$productData[$i]["stock"]."</button>";

              // --elseif ($productData[$i]["stock"] > 10 && $productData[$i]["stock"] <=15)
            } else {
              $stock = "<button class='btn btn-success'>".$productData[$i]["stock"]."</button>";

              // -- else of if ($productData[$i]["stock"] <= 10)
            }
```


The limit is if the stock below 15 it will change to warning button, and after it drops below 10 then it turns into danger. When the stock is zero it will trigger the sweet alert warning and cancel the add Product process which controlled in the JQuery file view/js/sales.js:
```javascript
if (stock == 0) {
        // IDEA: put sweetalert2 then the response is none but in the end of the test just put return to escape the success function;
        Swal.fire({
          icon: 'error',
          title: 'Stock ' +description+ ' Habis!',
          text: 'sementara produk tidak tersedia!',
          confirmButtonText: 'OK!'
        });
        // IDEA: change the button to be deactivated to prevent future addition before restocking!
        $("button.recoverButton[idProduct='"+idProduct+"']").addClass("btn-primary addProduct");
        if (!$(targetButton).length) {
          console.log("reverse target button");
          // IDEA: put the changes into the localStorage;
          idUpdateProduct.push({"tableId":otherTable,"update":"remove","idProduct":idProduct});
          localStorage.setItem("updateProduct", JSON.stringify(idUpdateProduct));
        }

        return;
``` 
The return statement in the end of the code will prevent add product process to the sales form. Meanwhile before that the add button will be returned to the add status. If the other table is not stand by with the view of the specific product the updateProduct in the local storage will be updated with add and remove updates (since before this the add update was already added to the local storage).

Here is the activity diagram for the Add Product to the Sales form:
![Add Product to Sales Form](https://github.com/mooracle/trialpos/blob/master/docs/UML-activity_new_add_product.jpg)

This activity diagram shows how the process of updating both modal and main data table. This process is done since both data tables are using the same class. Thus when loading both data tables are ready to use. However, when we add product from main table it will not always update the modal data table. If the product added is present in the view of both main and modal data tables, then the add button status on both tables will directly changed. However, if the product is not present in the view of the other table (the opposite of the table which the product was added from) then the add button status on the other table will not be updated. This is the first challenge on make the whole app function as it supposed to be. 

On the previous version the small screen device add product mechanism cannot update the main table add button status. Therefore if the device change orientation and shift to large screen mode then the main table will be bugged since it failed to be updated. It is likely that the previous version was developed with the assumption that the user device will not cover the transition range from small device to large screen. 

## JQUERY NUMBER PLUGIN
By default Javascript and in this case JQuery does not have in house functions or libraries to format number. Thus in order to provide abilities to format numbers we need to install script [JQuery Number Format](https://github.com/customd/jquery-number). There some notes here:
1. In order to make this work there are two files needs to be downloaded and put in the same page.
2. The main file is the [jquery.number.min.js](https://github.com/customd/jquery-number/blob/master/jquery.number.min.js).
3. The next support file that must exist is the [jquery.number.min.js.map](https://github.com/customd/jquery-number/blob/master/jquery.number.min.js.map).

CAUTION:
For the [jquery.number.min.js.map](https://github.com/customd/jquery-number/blob/master/jquery.number.min.js.map), some direct modification needs to be done:
```javascript
// 20200820003540
// https://raw.githubusercontent.com/customd/jquery-number/master/jquery.number.min.js.map

{
  "version": 3,
  "file": "jquery.number.min.js",
  "sources": [
    "?"
  ],
  "names": [
    "$",
    "setSelectionRange",
.....
```
The part on the top of the JSON code:
```javascript
// 20200820003540
// https://raw.githubusercontent.com/customd/jquery-number/master/jquery.number.min.js.map

```
This part needs to be deleted, since this is supposed to be JSON query thus this comments will create bugs.

### How to Use the JQuery Number Format
In order to make this work the script reference needs to be added in the template.php file. For example:
```html
 <!-- JQuery Number Plugin; -->
  <script src="view/plugins/jqueryNumber/jquery.number.min.js"></script>
```
Then the documentation on the implementation can be seen in the [README.markdown](https://github.com/customd/jquery-number/blob/master/README.markdown).

There are some additional notes regarding this documentation. We can also use custom number format in the as typed mode using this syntax:
```javascript
$('input.number').number( true, 2 );//this will result for example: 1,000.00

// in order to use custom format:
$('input.number').number( true, 2, ',', '.' ); // this will result for example: 1.000,00

//thus the syntax:
$('input.number').number( true, [number of decimal digits], '[decimal separator]', '[thousand separator]');
```
Since my local format use '.' as thousand separator and ',' as decimal separator I need to use custom formatting for the numbers.

CAUTION: In order to the formatting to work the HTML attribute type must not be a number but must be text!

Then when we need to use the attribute for mathematical operations we need to add Number() Javascript in house function to convert it to number to avoid bugs.