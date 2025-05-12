# Properties

**$header**

This variable stores the string or function for the content above the form. Can be set upon instantiation or with the _set_head()_ function.

**$footer**

This variable stores the string or function for the content below the form. Can be set upon instantiation or with the _set_foot()_ function.

**$Input**

This is an associative array with the user's input, which will be either the POST or the GET variable, or a combination of the two depending on what was set for the _$method_ property.

**$Sanitized**

Upon initialization, the $Input array is copied to _$Sanitized_ and its values are sanitized for safe output to HTML.

**$form_name**

The _name_ attribute of the form is stored here. Can be set upon instantiation.

**$method**



**$enctype**

**$ajax**

**$ajax_as_you_go**

**$submit_label**

**$errors**

**$fields**

**$robot_delay**

**$pages**

**$form_valid**

**$Province_List**

**$State_List**

**$Country_List**

# Functions

**sanitize($Input)**

**execute($Fields = [])**

**validate($up_to = "")**

**head()**

Prints the contents of the _$head_ property. If the value is an anonymous function, the function is called with the current instance of the AutoForm class as an optional argument.

**foot()**

Prints the contents of the _$foot_ property. If the value is an anonymous function, the function is called with the current instance of the AutoForm class as an optional argument.

**wrap($content)**

Calls the _head()_ function, prints _$content_, and then calls the _foot()_ function.

**set_head($header)**

Sets the _$header_ variable. Can use a string or an anonymous function.

**set_foot($footer)**

Sets the _$footer_ variable. Can use a string or an anonymous function.

**display_form()**



**add_fields($Arr = [])**

**add_field($field_name, $type = "text", $label = NULL, $validate = false, $values = [], $default = "", $Attributes = [])**

**new_page()**

Starts a new page while setting up form fields. Does not need to be called for the first page.

**add_validation($field_name, $validate)**



**att($Attribs = [])**

**tag($tag_name, $Attribs = [], $close_after = NULL, $xtra = "")**



**inp_set($var, $val)**

**inp_unset($var)**


