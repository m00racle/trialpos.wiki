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

## Create Sales in Smaller Devices
Due to the limited space in the smaller devices such as tablet and smartphone then the product table will not be able to be viewed.

The notion when the user selected the product then the product mos not be selected to avoid double counting. 