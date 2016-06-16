1. Download the `jquery.uploadfile.min.js` and `uploadfile.css` from the repository and copy the files in their respective assets folder.
2. Add `//= require jquery.uploadfile` in `application.js` and `*= require uploadfile` in `application.css`(or .scss if using Sass).
3. Lets say that we have a `Review` model with attributes like `description, rating and video`. We would be using this plugin to show the progress bar when a user uploads a video to the website. I would be using Simple Form for this example.

```ruby
<%= simple_form_for @review do |f| %>
    <%= f.input :title, required: true, autofocus: true %>
    <br>
    <%= f.input :description, required: true %>
    <br>
    <div id="fileuploader">Select a file</div>
    <br>
    <%= f.button :submit, id: 'fileUpload', data: { disable_with: 'Submitting Review' } %>
<% end %>
```
In the above example `<div id="fileuploader">Select a file</div>` is where we will be attaching the plugin. When the user clicks on the submit button, the fileuploader id will be triggered. Under the form(or in application.js or review.js), add the following javascript code(if under the form, add the <script> tags)

```javascript
  $(document).ready(function() {
    var uploadObj = $("#fileuploader").uploadFile({
      url: "/reviews", //This is the POST/PUT URL
      fileName: "review[video]", //NAME OF THE FILE
      autoSubmit: false, //SET TO FALSE, If TRUE, it will autosubmit files which will create errors if not properly set up. Only submit when user clicks submit.
      acceptFiles: "video/*", // Can use "image/*" for only image files
      dragDrop:false,
      maxFileCount:1, //Set the maximum number of files permitted
      
      //This is where we have to use caution. If you use the method "formData: {"name":"Ravi","age":31 }" option, it wont work since it only accepts hardcoded strings and integers. Thus, we had to use the below method to submit the params to the server.
      dynamicFormData: function() {
        var data = $('form').serializeArray();
        return data;
      },
      onSuccess: function (files, data, xhr) {
        console.log("Successfully submitted");
      }
    });
    
    //This is triggered when the user clicks the submit button
    $("#fileUpload").click(function (e) {
    
    //Prevents form from being submitted the normal way. The form data(parameters) will be uploaded by the upload file plugin on completion of the upload.
      e.preventDefault();
      
      //Starts the uploading process
      uploadObj.startUpload();
    });
  });
```