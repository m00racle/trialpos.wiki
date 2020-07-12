# USER MODULE
The user module needs to:
1. List all of users
2. Add user
3. Activate or Deactivate user
4. Delete user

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

