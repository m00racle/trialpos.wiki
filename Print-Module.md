# PRINT MODULE
This is the wiki for the record for Print module. 

## The Array JSON data result;

This is the sales data query:

array(10) {
  ["id"]=>
  string(1) "8"
  ["code"]=>
  string(4) "1008"
  ["id_customer"]=>
  string(1) "1"
  ["id_seller"]=>
  string(2) "14"
  ["product"]=>
  string(692) "[{"id":"13","description":"caramel coffee","quantity":"1","stockLeft":17,"unitPrice":"10000","totalPrice":"10000"},{"id":"17","description":"Mint milk coffee","quantity":"2","stockLeft":18,"unitPrice":"12500","totalPrice":"25000"},{"id":"11","description":"temulawak coffee","quantity":"1","stockLeft":16,"unitPrice":"10000","totalPrice":"10000"},{"id":"29","description":"Bland mocca tea","quantity":"2","stockLeft":14,"unitPrice":"15000","totalPrice":"30000"},{"id":"7","description":"Blended Coffee","quantity":"2","stockLeft":17,"unitPrice":"15000","totalPrice":"30000"},{"id":"15","description":"Moccachino Coffee","quantity":"1","stockLeft":17,"unitPrice":"15000","totalPrice":"15000"}]"
  ["tax"]=>
  string(1) "0"
  ["net_price"]=>
  string(6) "120000"
  ["total"]=>
  string(6) "120000"
  ["method"]=>
  string(16) "App-ovo-25448977"
  ["date"]=>
  string(19) "2020-09-15 09:01:44"
}

This is if the json_decode function without second parameter; pay attention that the Array from the decode is not an array but Object(stdClass). This kind of Object cannot be iterrated:

$productList = json_decode($salesData["product"]);
array(6) {
  [0]=>
  object(stdClass)#2 (6) {
    ["id"]=>
    string(2) "13"
    ["description"]=>
    string(14) "caramel coffee"
    ["quantity"]=>
    string(1) "1"
    ["stockLeft"]=>
    int(17)
    ["unitPrice"]=>
    string(5) "10000"
    ["totalPrice"]=>
    string(5) "10000"
  }
  [1]=>
  object(stdClass)#1 (6) {
    ["id"]=>
    string(2) "17"
    ["description"]=>
    string(16) "Mint milk coffee"
    ["quantity"]=>
    string(1) "2"
    ["stockLeft"]=>
    int(18)
    ["unitPrice"]=>
    string(5) "12500"
    ["totalPrice"]=>
    string(5) "25000"
  }
  [2]=>
  object(stdClass)#3 (6) {
    ["id"]=>
    string(2) "11"
    ["description"]=>
    string(16) "temulawak coffee"
    ["quantity"]=>
    string(1) "1"
    ["stockLeft"]=>
    int(16)
    ["unitPrice"]=>
    string(5) "10000"
    ["totalPrice"]=>
    string(5) "10000"
  }
  [3]=>
  object(stdClass)#4 (6) {
    ["id"]=>
    string(2) "29"
    ["description"]=>
    string(15) "Bland mocca tea"
    ["quantity"]=>
    string(1) "2"
    ["stockLeft"]=>
    int(14)
    ["unitPrice"]=>
    string(5) "15000"
    ["totalPrice"]=>
    string(5) "30000"
  }
  [4]=>
  object(stdClass)#5 (6) {
    ["id"]=>
    string(1) "7"
    ["description"]=>
    string(14) "Blended Coffee"
    ["quantity"]=>
    string(1) "2"
    ["stockLeft"]=>
    int(17)
    ["unitPrice"]=>
    string(5) "15000"
    ["totalPrice"]=>
    string(5) "30000"
  }
  [5]=>
  object(stdClass)#6 (6) {
    ["id"]=>
    string(2) "15"
    ["description"]=>
    string(17) "Moccachino Coffee"
    ["quantity"]=>
    string(1) "1"
    ["stockLeft"]=>
    int(17)
    ["unitPrice"]=>
    string(5) "15000"
    ["totalPrice"]=>
    string(5) "15000"
  }
}


$productList = json_decode($salesData["product"],true);
Pay attention that the second parameter is set to true. Then the json_decode result is an array! This can be iterrated!

array(6) {
  [0]=>
  array(6) {
    ["id"]=>
    string(2) "13"
    ["description"]=>
    string(14) "caramel coffee"
    ["quantity"]=>
    string(1) "1"
    ["stockLeft"]=>
    int(17)
    ["unitPrice"]=>
    string(5) "10000"
    ["totalPrice"]=>
    string(5) "10000"
  }
  [1]=>
  array(6) {
    ["id"]=>
    string(2) "17"
    ["description"]=>
    string(16) "Mint milk coffee"
    ["quantity"]=>
    string(1) "2"
    ["stockLeft"]=>
    int(18)
    ["unitPrice"]=>
    string(5) "12500"
    ["totalPrice"]=>
    string(5) "25000"
  }
  [2]=>
  array(6) {
    ["id"]=>
    string(2) "11"
    ["description"]=>
    string(16) "temulawak coffee"
    ["quantity"]=>
    string(1) "1"
    ["stockLeft"]=>
    int(16)
    ["unitPrice"]=>
    string(5) "10000"
    ["totalPrice"]=>
    string(5) "10000"
  }
  [3]=>
  array(6) {
    ["id"]=>
    string(2) "29"
    ["description"]=>
    string(15) "Bland mocca tea"
    ["quantity"]=>
    string(1) "2"
    ["stockLeft"]=>
    int(14)
    ["unitPrice"]=>
    string(5) "15000"
    ["totalPrice"]=>
    string(5) "30000"
  }
  [4]=>
  array(6) {
    ["id"]=>
    string(1) "7"
    ["description"]=>
    string(14) "Blended Coffee"
    ["quantity"]=>
    string(1) "2"
    ["stockLeft"]=>
    int(17)
    ["unitPrice"]=>
    string(5) "15000"
    ["totalPrice"]=>
    string(5) "30000"
  }
  [5]=>
  array(6) {
    ["id"]=>
    string(2) "15"
    ["description"]=>
    string(17) "Moccachino Coffee"
    ["quantity"]=>
    string(1) "1"
    ["stockLeft"]=>
    int(17)
    ["unitPrice"]=>
    string(5) "15000"
    ["totalPrice"]=>
    string(5) "15000"
  }
}