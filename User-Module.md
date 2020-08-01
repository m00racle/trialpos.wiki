# USER MODULE
The user module needs to:
1. List all of users
2. Add user
3. Activate or Deactivate user
4. Delete user

## NOTE AND WARNING
In the userajax.php we use non static method classes. This might pose a risk since some hosting server set their system to override non static php methods. However, the code here uses instantiation and the method callings are non static type. The PHP manual stated that I can still call the static methods using non static calling (non static calling uses -> to refer the method called) but in the latest iteration it was not true. I failed to call the static method using -> notation. It is confirmed:
```php
class AjaxUser {
public $validateUser;
static public function ajaxValidateUser()
    {
      $item = "username";
      $value = $this->validateUser;

      $response = UserController::ctrDataUser($item, $value);

      echo json_encode($response);
    }

//object calling
// OBJECT VALIDATE USERNAME IF THERE IS ALREADY ONE USING IT;
  if (isset($_POST["validateUser"])) {
    // code...use ajaxUser to validate;
    $validator = new AjaxUser();
    $validator -> validateUser = $_POST["validateUser"];
    $validator::ajaxValidateUser();
  }
```
This code does not work since although ajaxValidatorUser method was called using static calling method the object calling it is an instantiation of the class, thus it failed to work.

## UML DIAGRAMS
### Class Diagram

Here is the part of the class diagram which focus on the user and login module part.
![UML class diagram for user and login](https://github.com/mooracle/trialpos/blob/master/docs/user-uml-class.jpg)

### Ajax User with Static Method
This is the patch regarding the ajax user with static methods. This is to anticipate the scenario which in some hosting servers that do not allow non static methods to be used. To do this I duplicate the userajax3.php and make it userajax5.php (ajax/userajax5.php):
```php
class AjaxUser
  {

    // EDIT USER;

    static public function ajaxEditUser($idUser)
    {
      // code...execute the query and parse it in JSON;
      $item = "userid";
      $value = $idUser;

      $response = UserController::ctrDataUser($item, $value);

      echo json_encode($response);
    }
```
Let's start from the static public method, here is some rules regarding this:
1. The static method cannot take variable outside its body unless it was assigned as parameter in the method name.
2. Thus static method cannot accept $this->variable method of assigning method.

Now for the way to call the static method:
```php
// EDIT USER;
  if (isset($_POST["idUser"])) {
    $editor = new AjaxUser();
    $idUser = $_POST["idUser"]; // NOTE: this is a bad practice!
    $editor -> ajaxEditUser($idUser);
  }
```

As for the means to call the static method here are some caveats:
1. The class that contains the static methods can still be instantiated but the statics methods cannot!
2. This is why I can still instantiate the AjaxUser class as $editor and call the static methods as part of the #editor object
3. As explained above the static methods cannot accept variables from outside even with the $this->variable keyword thus the $editor->idUser variable assignment need to be changed just as local variable $idUser = .....
4. Then we can still call the static method using non static method calling using -> notation instead of :: notation.
5. But the limitation still exist we need to attach the external variables as parameter to the static method calls.

This is a precious insight for me to understand more about static nature of properties and methods in php. I still believe using too much static properties and methods in any programming is not a best practice but in order to override some hosting server limitation this has to be done.

Other note is about this:
```php
// ACTIVATE User
$(document).on("click", ".btnActivate", function(){
  var idUser = $(this).attr("idUser");
```

this code is used to patch the bug when using the app in small devices thus the buttons are hidden. The button render useless since it was not loaded when expanded. This make the button ready to listen even if they were not loaded yet.

The second code:
```php
if (window.matchMedia("(max-width:767px)").matches) {
        Swal.fire({
          icon: 'success',
          title: 'Status User Terupdate',
          text: 'Status User sudah berhasil diupdate',
          confirmButtonText: 'OK Lanjut!',
          allowOutsideClick: false
        }).then((result) => {
          if (result.value) {
            window.location = "user";
          }
        });
```

this code is to actuate the changes from activated to deactivated. While using sweetalert it will redirect the window to user thus update the button format even as the button has not been loaded onto html yet.

## Add User
To add user we use modal in the main window.
```html
<button class="btn btn-primary"
         data-toggle="modal" data-target="#modalAddUser">Add User</button>
```
this will be connected to the modal function below:
```html
<!-- Modal -->
<div id="modalAddUser" class="modal fade" role="dialog">
  <div class="modal-dialog">

    <!-- Modal content-->
    <div class="modal-content">
      <form role="form" class="" action="index.html" method="post" enctype="multipart/form-data">
        <!-- modal header -->
        <div class="modal-header" style="background:#3c8dbc; color:white">
          <button type="button" class="close" data-dismiss="modal">&times;</button>
          <h4 class="modal-title">Add User</h4>
        </div>
        <!-- modal body -->
        <div class="modal-body">
          <div class="box-body">

            <!-- form for add user name-->
            <div class="form-group">
              <div class="input-group">
                <!-- form and input groups are classes from bootstrap -->
                <span class="input-group-addon"><i class="fa fa-user"></i></span>
                <input type="text" name="newName" placeholder="insert name" required
                  class="form-control input-lg">
              </div>
            </div>
            <!-- form for username -->
```
This mostly the work of an input form with many user inputs. Much of the classes are from the Bootstrap classes. Also since the input also utilize file upload for the user picture I need to configure the form with enctype (encryption type):multipart/form-data.

From the bootstrap the [form-group input class](https://www.w3schools.com/bootstrap4/bootstrap_forms_input_group.asp) explanation. 
The icon mostly from the [font-awesome](https://fontawesome.com/) visit their website for more information.
for input group addon. can be learned more from this [w3 schools bootstrap](https://www.w3schools.com/bootstrap4/bootstrap_forms_input_group.asp)

## DataTable Plugin
In order to make more dynamic table a special plugin is needed. As in the AdminLTE template there is one plugin located in this project folder: [view/bower_components/datatables.net-bs](https://github.com/mooracle/trialpos/tree/master/view/bower_components/datatables.net-bs).
This plugin is made by [datatables.net](https://datatables.net/) and give more interactive dynamic functionalities such as search function.
Inside that plugin there are two folders which consist of CSS and Javascript folders that must be added as reference in the [view/template.php](https://github.com/mooracle/trialpos/blob/user_module/view/template.php) file:
```html
<!-- DataTables -->
  <link rel="stylesheet" href="view/bower_components/datatables.net-bs/css/dataTables.bootstrap.min.css">

 <!-- DataTables -->
  <script src="view/bower_components/datatables.net/js/jquery.dataTables.min.js"></script>
  <script src="view/bower_components/datatables.net-bs/js/dataTables.bootstrap.min.js"></script>
```
both script and link are the reference to the DataTable class used to create dynamic table here. NOTE: the script there also consist of two files the jQuery type and bootstrap type. This is because we use the bootstrap 3 as the layout programming language.
Then in order to activate this functionalities after adding the references, Javascript is need to be added in the [view/js/template.js](https://github.com/mooracle/trialpos/blob/user_module/view/js/template.js) file:
```javascript
// DATA TABLES:
$(".tables").DataTable();
```
### The Limitation of DataTable.net
Although the [datatables.net](https://datatables.net/) give a dynamic look on the user data table but when the table was tested for smartphone portrait screen the table was not displayed correctly. The screen is too small to display the whole table. In order to display the whole table in the most proper way the app needs to add another functionality called responsive table. Bootstrap by default has this kind of functionality in the form of class="table-responsive" as explained in this [w3schools.com](https://www.w3schools.com/bootstrap/bootstrap_tables.asp) page. 
Unfortunately, this Bootstrap class function is somehow blocked since we already use plugins from the [datatables.net](https://datatables.net/). Thus, the responsive table functionalities must also come from [datatables.net](https://datatables.net/). 
Fortunately they have this responsive table functionality as an extension. The code can be obtained by CDN (Content Delivery Network) or downloaded directly from [datatables.net download release](https://datatables.net/download/release) page. WARNING: just remember to take the proper parameters:
1. In the styling option choose the Bootstrap 3
2. Then browse in the extension section find responsive.

There should be three files, one is for CSS and two are for the js folder. Just like the initial datatables.net since we use Bootstrap 3 as styling code we have to reference one link for CSS and two script for js. Remember to put it in the same plugin folder as the datatables.net plugin in the [view/bower_components/datatables.net-bs/css](https://github.com/mooracle/trialpos/tree/user_module/view/bower_components/datatables.net-bs/css) and [view/bower_components/datatables.net-bs/js](https://github.com/mooracle/trialpos/tree/user_module/view/bower_components/datatables.net-bs/js) folders respectively.
Then connect them both by add this code in the [view/template.php](https://github.com/mooracle/trialpos/blob/user_module/view/template.php) file:
```html
<link rel="stylesheet" href="view/bower_components/datatables.net-bs/css/responsive.bootstrap.min.css">
<script src="view/bower_components/datatables.net-bs/js/dataTables.responsive.min.js"></script>
<script src="view/bower_components/datatables.net-bs/js/responsive.bootstrap.min.js"></script>
```
NOTE: you may need to clear cache to the browser in order the changes to happen. 
After this the user table should be able to response to the narrow width of a smartphone screen and adapt its presentation.

## Uploading User Image
User can upload their image as part of new user data. The specification for the image that can be uploaded are:
1. The image file type is jpeg or png.
2. The image size maximum 1MB.
Those two requirements are being enforced in the Javascript file view/js/user.js.
To connect this Javascript file to the view module the reference must be added to the view/template.php:
```html
<script src="view/js/user.js"></script>
```
Therefore the objective of the Javascript file view/js/user.js are:
1. Validate the image input as specified.
2. handle the file upload and serialization.
3. handle the preview of the image on the modal page.
The validation first must take the data of the image uploaded. This can be done using:
```javascript
var pict = this.files[0];
```
But how does this command knows which file to bind? Easy this Javascript file view/js/user.js intended to handle the behavior of the class newPict:
```javascript
$(".newPict").change(function()());
```
that code above means if the element that declared has this class is changed then the function is called and run.
Then the function will take the file and observe the data related to the file as denoted in index 0.

If all requirements are fulfilled by the uploaded file then the file will be serialized using this javscript command:
```javascript
 var dataPict = new FileReader;
    dataPict.readAsDataURL(pict);
```
this file reader will convert the pict variable (which is the file uploaded) and then serialized it, and turning it into URL form.
NOTE:the comment in the committed source code at the [hash file](https://github.com/mooracle/trialpos/commit/e4a2d726cb7f1aed534aa1e49a60237f37ed481b#diff-64f46b3b3327bc5d43491adc535e5131) was not accurate.

Then in order to preview the uploaded file on the modal the javascript function need to de-serialize the file. To do this the app need this code:
```javascript
var routePict = event.target.result;
```
this code is to make a variable routePict that will hold the pict URL. Then we need to bind it into the element that has preview class in this case the plain image element in the modal add user. 
```javascript
$(".preview").attr("src", routePict);
```
the .attr method is a JQuery method that according to the [w3schools](https://www.w3schools.com/jquery/html_attr.asp#:~:text=The%20attr()%20method%20sets,of%20the%20FIRST%20matched%20element.) The attr() method sets or returns attributes and values of the selected elements.

When this method is used to return the attribute value, it returns the value of the FIRST matched element. In  this case the attribute is src which in the HTML term is used to reference an URL. In this case the URL is the reference to the pict uploaded.

## Encrypting Password

In order to increase security in the app the password need to be encrypted. To encrypt the password input form the user when we added a user we use in house PHP method crypt() like this:
```php
 // ENCRYPT THE PASSWORD INPUT:
          $salt = '$2a$07$usesomesillystringforsalt$'; // NOTE: blowfish salt!
          $encryptor = crypt($_POST['newPass'], $salt);
          // crypt ( string $str [, string $salt ] ) : string
          // crypt() will return a hashed string using the standard Unix DES-based
          // algorithm or alternative algorithms that may be available on the system.

          // UPLOAD NEW USER DATA TO THE DATABASE;
```
This salt is the default salt for blowfish encryption algorithm. This is located in the user add section. After using this method the password input in the login section will also need to be encrypted with the same salt and encryption method:
```php
// encrypt the password input;
          $salt = '$2a$07$usesomesillystringforsalt$'; // NOTE: blowfish salt!
          $encryptedLogin = crypt($_POST['txtpass'], $salt);
```
Note that in the login section the input that will be encrypted is the $_POST['txtpass'] which is the user input from the login form.

## Session Variables
This time since the app already use encryption method thus the previous debugging user created for testing will be invalid to be use for login. Thus it will be wiser to delete them all:
1. Delete their user image folders
2. Delete their data from the user table in the database.

For the record, it still has one invalid user left just in case I need to workaround when the encryption failed to work.

Next is the Session variables. Session are an array of data that has the nature as global variable. We already have one Session variable that is login. We will add 5 more based on the user table headers: (controller/controluser.php)
```php
        // SESSION VARIABLES:
            $_SESSION['login'] = 'ok';
            // $_SESSION['username'] = $response['username'];
            $_SESSION['userid'] = $response['userid'];
            $_SESSION['fullname'] = $response['fullname'];
            $_SESSION['username'] = $response['username'];
            $_SESSION['picture'] = $response['picture'];
            $_SESSION['role'] = $response['role'];
```

The first use of these session variables are in the header module (view/module/header.php).
```php
            <?php echo '<img src="'.$_SESSION["picture"].'" class="user-image">'; ?>
            <span class="hidden-xs"><?php echo "Hello: ".$_SESSION['fullname']; ?></span>
```
The code change the full name of the logged user and their respective photo. Since I still add default profile picture although the added users did not add theirs when registered, thus I still can use the similar src referral syntax as png or jpeg images. Note this is different with the course.

## Edit User

To edit user we incorporate JQuery AJAX to do the job. This and being supported with php will make handling the data and displaying it in the modal for editing user much easier.

But first we need to build the modal for editing user data. Basically, this modal is the same as the Add User modal, thus we can use it as a basic. To call this user edit modal we put the class in the user edit button which is the button with the pencil icon on it: (view\module\user.php)
```html
<button class="btn btn-warning btnEditUser" idUser="'.$data["userid"].'" data-toggle="modal"
                        data-target="#modalEditUser"><i class="fa fa-pencil"></i></button>
```
As you can see the data-target attribute targeting the modalEditUser which is the name of our modal. Note also we add new class btnEditUser which will be used in the Javascript as reference to capture event in this case when user click the button. Also we created new new attribute idUser which is not the standard HTML attribute for a button. This new attribute will also be used to store a value in this case userid from the database for the respective user. This userid will be the key to determine which user will be edited.

Then we make a javascript to capture and handle click event for the edit button: (view\js\user.js)
```javascript
$(".btnEditUser").click(function() {
  //capture the inputs using the HTML attribute idUser;
  var idUser = $(this).attr("idUser");

 
})
```
Note the event click is being handled by a function that first capture the data in the attribute "idUser" from the HTML and store it in variable idUser. Then we prepare a specialized object to list the data in the javascript called [FormData](https://developer.mozilla.org/en-US/docs/Web/API/FormData/FormData)() class:
```javascript
  var datos = new FormData();

  // append userid which is stored in idUser variable;
  datos.append('idUser', idUser);
```
Then we call [Ajax for JQuery](https://api.jquery.com/jquery.ajax/) after making sure that we did not install the lite version of JQuery. Pass some parameters also. 
```javascript
 $.ajax({
    url:"ajax/userajax2.php",
    method: "POST",
    data: datos,
    cache: false,
    contentType: false,
    processData: false,
    dataType: "json",
    success: function(response){
      // console.log("response", response); // NOTE: debug!
      $("#editName").val(response["fullname"]);
      // NOTE: the #editName denotes the input id not the name!
      // NOTE: the response is just an array form of the data from the database thus the key of
      // NOTE: the full name data is still fullname
      $("#editUser").val(response["username"]);
      $("#editRole").html(response["role"]);
      // NOTE: this one uses html instead of val since the id is int he option not in select ot input!
    }
  });
```
Basically AJAX will sent the data named datos using POST method to the URL specified in parameter to be handled there and wait for response. If the response is success ti will call a function to handle what the response from the URL is. Note that the response from the handler is formatted in JSON.

Make file in the AJAX folder which has 4 alternatives since we want to use the best practice: (ajax\userajax2.php)
```php
<?php
  require_once "../controller/controluser.php";
  require_once "../model/usermodel.php";

  // code...make a class;
  /**
   *Class ajaxUser to operate the ajax through method;
   */
  class AjaxUser
  {
    // properties;
    private $idUser;

    // setter;
    public function setIdUser($input='')
    {
      // code...set the idUser variable;
      $this->idUser = $input;
    }

    public function ajaxEditUser()
    {
      // code...
      $item = "userid";
      $value = $this->idUser;

      $response = UserController::ctrDataUser($item, $value);

      echo json_encode($response);
    }

  }

  if (isset($_POST["idUser"])) {
    $editor = new AjaxUser();
    $editor -> setIdUser($_POST["idUser"]);
    $editor -> ajaxEditUser();
  }
 ?>
```
this is the best practice since we use setter to pass he idUser variable from javscript to class AjaxUser. Note in the method ajaxEditUser() return using echo rather than return. The echo being encoded in JSON format is being captured by the AJAX function JQuery in view\js\user.js.

## Edit Photo
Here some changes and answer form previous problems. The first problem is the failure to override default picture when creating New user. The problem lies here: (controller/controluser.php):
```php
 $route = '';
          if (isset($_FILES["newPict"]["tmp_name"])) {
            // code...upload the photo to the view/img/user folder;
```
this code supposedly set the $route='' if there is no file selected. Unfortunately the variable $_FILES["newPict"]["tmp_name"] will always be set whenever the Save new user button is pressed. Thus that if statement will always return true. In order to avoid getting bug of no picture processed I decided to specified else as alternative scenario when a user does not upload their image. Therefore, it does not matter if a user upload a profile picture or not, he or she will still obtain a unique folder with user default profile picture inside. 

Next bug is the failure to generate random number. This is a pure syntax error which was not being detected prior to the run. here is the syntax error: (controller/controluser.php)
```php
if ($_FILES["newPict"]["type"] == "image/jpeg") {
              // code...save the image inside the folder created earlier;
              // the filename will be a random number between 100 to 999;
              $randomNumber = at_rand(100,999); // NOTE: at_rand is a php method;
```
The at_rand function does not exist in the PHP library. The correct name function for generating random integer is [mt_rand()](https://www.w3schools.com/php/func_math_mt_rand.asp). Since I already set the first upload of the picture as string name profile followed by extension according to the image type I then faced with the second bug when creating the edit user method.

The general rule of file management stated that if a user upload a file with the same path as the previous file the later will be overwritten. Although this rule does apply there is one big caveat to notice. That is the cache after the page was loaded. This caused problem when the test run for editing the user picture is being run. 

Although the image in the file system of the server has already changed, the user profile picture displayed in the browser still remain as the old one. Only after I clear the cache and refresh the page the picture then changed. Refreshing the browser page will result the same bug as previous. Even as I add PHP function [clearstatcache()](https://www.w3schools.com/php/func_filesystem_clearstatcache.asp) in the response ok handler the bug still persist. 

Thus it is clear that the problem is the cache. In order to do this I need to save the modified user photo with different path name from the previous. Fortunately,  the random number generator is already fixed. The problem here is to delete the previous profile picture. In order to conserve space we need to use the PHP function [unlink()](https://www.php.net/manual/en/function.unlink.php). At first the unlink process is done after if statement to test whether the edit picture value is set which above already explained why this is always TRUE. This creates bug when we edit a user and click save even as we did not include the modification of the picture it still delete the picture and change it to default user picture. 

There are two proposed solution: (controller/controluser.php)
```php
if (isset($_FILES["editPict"]["tmp_name"]) && !empty($_FILES["editPict"]["tmp_name"])) {
```
this solution also test even if the ($_FILES["editPict"]["tmp_name"]) is set but if it is empty it will still not being processed thus the $route will remain the same and the picture is preserved.

I choose the second solution: (controller/controluser.php)
```php
if ($_FILES["editPict"]["type"] == "image/jpeg") {
              // code...save the image inside the folder created earlier;
              // delete the existing pict file if new one exist;
              unlink($_POST['currentPict']);
....
 } elseif ($_FILES["editPict"]["type"] == "image/png") {
              // code...file png;
              // delete the existing pict file if new one exist;
              unlink($_POST['currentPict']);
....
} else {
              // code...just use the current user picture;
              $route = $_POST['currentPict'];
```
I only unlink when it is clear that the picture uploaded is a type of jpg or png. If it is empty it will fall to else category thus I set the route to remain the same and not to delete (unlink) the old profile pic.

NOTE: as I only modify the edit user picture code to incorporate random number the new added user will still have profile.png or profile.jpg as their first profile picture. As long as the file name changed in the edit process the new profile picture will automatically showed in the browser right away. This is the main function of a random generated number, to ensure the file path is different than the one in the cache thus tell the browser they need to fetch a new user profile picture from the server not from the cache.

## Activate/Deactivate User
To do this once again I need to use Ajax. The main challenge here is the Activate/Deactivate button is not part of any form. Thus in order to respond to click event I need javascript which will use Ajax to create POST request. 

First I need to modify the button on the user.php:
```php
if ($data['status'] != 0) {
                    // code...user is activated
                    echo '<td><button class="btn btn-success btn-xs btnActivate"
                    idUser="'.$data["userid"].'" statusUser="0">Activated</button></td>';
                  } else {
                    // code...user is not activated;
                    echo '<td><button class="btn btn-danger btn-xs btnActivate"
                    idUser="'.$data["userid"].'" statusUser="1">Deactivated</button></td>
```
The code basically said if the user status is other than zero means he or she has been activated. Thus the button needs to turn into green button with activated written on it. Else is the opposite.

As the users are now have active binding with the status data, then we can account them to be activated in order to gain login access. 

