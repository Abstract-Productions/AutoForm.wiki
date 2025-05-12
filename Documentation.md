# Form Setup

To use AutoForm, include the PHP file and instantiate an object of class AutoForm:

```
<?php
  require "AutoForm.php";
  $AF = new AutoForm();
```

The constructor of the AutoForm class takes one optional parameter, which is an associative array which can have the following variables as its elements:

**method** (default value: "BOTH")

AutoForm will use this variable to determine whether to send and interpret data via GET or POST. This will determine the _method_ attribute of the HTML _form_ tag.

"GET": sends and receives data from the URL string only\
"POST": sends and receives data via HTTP POST method\
"BOTH": sends and receives data via HTTP POST, looks at both GET and POST variables, with POST taking precedence

**form_name** (default value: "form1")

Determines the _name_ attribute of the form, which is used by the JavaScript side to access the form fields.

**enctype** (default value: "")

Determines the _enctype_ attribute of the form. This will automatically be set to _multipart/form-data_ if there is at least one _file_ element in the form. You will not need to explicitly set this variable in most cases.

**ajax** (default value: true)

Determines whether or not to perform AJAX validation. If set to true, then fields are validated by AJAX when the user hits the submit button, without reloading the page first. If there are errors in the AJAX validation, error messages are shown. If the form passes AJAX validation, the form will be submitted. NOTE: validation will be performed again upon form submission.

If _ajax_ is set to false, then the form is simply submitted when the user hits the submit button.

**ajax_as_you_go** (default value: false)

If _ajax_ and _ajax_as_you_go_ are both true, then validation will be performed on all fields up to the currently focused field as soon as the user makes changes on the field (this will be triggered when a checkbox or radio button is checked, when a select menu option is selected, and when a text field loses focus)

**submit_label** (default value: "Submit")
Determines the text visible on the submit button.

**header** (default value: "")

This determines the HTML content that appears above the form. It can be a string or an anonymous function. If you use an anonymous function, it takes one optional parameter, which references the current instance of the AutoForm class.

**footer** (default value: "")

This determines the HTML content that appears below the form. It can be a string or an anonymous function. If you use an anonymous function, it takes one optional parameter, which references the current instance of the AutoForm class.

**robot_delay** (default: value 5)

By default, an anti-robot measure is included that will generate a validation error if the user submits less than 5 seconds after page load. If you feel this is too long or too short, you can change the number of seconds by setting _robot_delay_ to a different value. If you set it to 0 then this feature is disabled (not recommended)

# Setting Fields

# Pages

# Validation
