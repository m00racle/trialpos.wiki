# Create Sales
This module main tasks are:
1. Record the transaction.
2. Manage the product data.
3. Manage the customer transaction.

## UML Class Diagram
This is the class that related to the Create Sales module. 


## View for Create Sales Module
The view for the create sales module is divided into two modes: for the large screen and the mid to small size devices. The main difference between the two views is the way the product table is displayed. In the large or high resolution screens the product table can be displayed on screen. 

### Data Table for Sales in Large Screen
Thus the user can just select the product from the table directly. In order to display the table we use the data table script:
```javascript
$('#tableProductsForSale').DataTable( {
        "ajax": "ajax/datatablesalesajax.php",
        "deferRender": true,
        "retrieve": true,
        "processing": true
    } );
```

In the ajax parameter the file used the ajax handler is datatablesalesajax.php. The JSON response set to be viewed in the create sales module are:
1. id
2. picture
3. code
4. description
5. stock
6. action button (add)

All the table will have action button to add the product to the sell list. Thus this button will also be included the add button which will be interactively adapt to the sales table condition.

```php
$dataJson= '{
          "data": [';
          for ($i=0; $i < count($productData); $i++) {
            $image = "<img src='".$productData[$i]["image"]."' ".
            "width='40px'>";
            
            // set action buttons;
            $actionButtons = "<div class='btn-group'><button class='btn btn-primary addProduct recoverButton' idProduct='".$productData[$i]["id"]."'>Add</button></div>";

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

            $dataJson .= '[
              "'.$productData[$i]["id"].'",
              "'.$image.'",
              "'.$productData[$i]["code"].'",
              "'.$productData[$i]["description"].'",
              "'.$stock.'",
              "'.$actionButtons.'"
            ],';

            // --for ($i=0; $i < count($productData); $i++)
          }
          $dataJson = substr($dataJson,0,-1); // NOTE: substract the ',' from the last table row json;

          $dataJson .= ']
        }';

        echo $dataJson;
```

this is the JSON data which also includes the button which has the Add functionality which has two distinct classes: addProduct and recoverButton. those two classes are needed to dynamically changes the state of the Add button when the product associated with it added or removed from the sales list.

The controller handling the data processing is handled using the existing Controller Product class. This is a very practical way to make data table content. The ajax class is needed since the data on the product needed to be displayed is different from the product data table.

The data table used in large screen has action button to add the product to the sell list:
![sales data table mock up](https://github.com/mooracle/trialpos/blob/master/docs/LargeScreenTable%20Data.jpg)

The large screen allows the data table and the sales inputs table to be viewed side by side. As the product is added to the sales list the button turns grey and becoming inactive. When the user then cancel a product from sales then the button will turns back to active with blue colored button.

In order to allow this kind of dynamic behavior then the view needs to incorporate J Query functions that handles the click event. Here is the activity diagrams of this dynamic behavior:
![activity diagram for dynamic data table](https://github.com/mooracle/trialpos/blob/master/docs/UML-activity_large_create_sales_table.jpg)

The left side diagram is handling the event when the product is canceled products from the sales table. Note the activity branches depending whether the product removed from the sales table present on the data table view or not. Here is the code:
```javascript
// IDEA: if the product is already viewed just change the add button back to active but don't update the local storage;
  if ($("button.recoverButton[idProduct='"+idProduct+"']").length) {
    $("button.recoverButton[idProduct='"+idProduct+"']").removeClass("btn-default");
    $("button.recoverButton[idProduct='"+idProduct+"']").addClass("btn-primary addProduct");
  } else {
    // IDEA: if the product canceled is not inview yet just add it into the localStorage to be updated later when viewd;
    idRemovedProduct.push({"idProduct":idProduct}); // NOTE: this append the latest removed product to the array just in case the tracker does not find it in the first table view;
    localStorage.setItem("removedProduct", JSON.stringify(idRemovedProduct));
  }
```

If the product is in the data table view is denoted with if the object button with the class of recoverButton and has id of the id product that was being removed has length. As weird as it sounds this method actually works. In this if statement basically we ask the web app to test if there is the object by measuring the size of the object. If the size is 0 then it will be false (or maybe if the result is null then it will return false not 0) and then means the object is not present in the data table view.

If the product is not present in the current data table view then we make the tuple in the form of JSON format then store it to update the localStorae. Note the localStorage here is the internal browser memory hence the name local. This list will be the reference to change the condition of the add button when the view on the data table changed or refreshed that show the product in question.

## Create Sales in Smaller Devices
Due to the limited space in the smaller devices such as tablet and smartphone then the product table will not be able to be viewed.

The notion when the user selected the product then the product mos not be selected to avoid double counting. 

## Total Price with Product Quantity Updates
Whenever the user updates the product quantity in the sales form the price (total price per product) should change also. 
```javascript
$(".salesForm").on("change", "input.newProductQuantity", function(){
....
 // IDEA: get the product price from the product price object element that already has attribute productPrice;
  var productPriceObject = $(this).parent().parent().children(".inputPrice").children().children(".newProductPrice");
  var productPrice = $(productPriceObject).attr("productPrice");
  // console.log("product price", productPrice);// DEBUG:

  // // IDEA: the current total price is product quantity (convert first to Number) * product price;
  $(productPriceObject).val(productPrice * Number($(this).val()));
....
  // --$(".salesForm").on("change", "input.newProductQuantity", function()
})
```
From this snippet of code the main function is there to handle the changes in product quantity input as an event. Things to note here is the usage of function Number() which in Javascript converts the string into number. This is important since many selector attributes are in String type while the mathematics operations are using numbers. The Number function converts the String to number and making sure no bugs in the math operations.