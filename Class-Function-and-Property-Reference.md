# Properties

**$header (DynamicContent)**

This variable stores the string or function for the content above the form. Can be set upon instantiation or with the _set_head()_ function.

**$footer (DynamicContent)**

This variable stores the string or function for the content below the form. Can be set upon instantiation or with the _set_foot()_ function.

**$Input (array)**

This is an associative array with the user's input, which will be either the POST or the GET variable, or a combination of the two depending on what was set for the _$method_ property.

**$Sanitized (array)**

Upon initialization, the $Input array is copied to _$Sanitized_ and its values are sanitized for safe output to HTML.

**$form_name (string)**

The _name_ attribute of the form is stored here. Can be set upon instantiation.

**$method (string)**



**$enctype (string)**

**$ajax (bool)**

**$ajax_as_you_go (bool)**

**$submit_label (string)**

**$errors (array)**

When validation is called, this array is populated with error messages. The key is name of the field, and the values are the text to be displayed for the error message.

**$fields (array)**

**$robot_delay (int)**

The number of seconds which must elapse after page load for a submission to be accepted. This helps to protect the form from automated robot submissions. If set to zero, this feature is disabled (not recommended).

**$pages (int)**

The number of separate pages which comprise the form.

**$form_valid (bool)**

**$Province_List (array)**

List of Canadian provinces and territories. Key is the two letter province code (BC, AB, etc) and the values are the name of the province or territory.

**$State_List (array)**

List of US states. Key is the two letter state code (WA, NY, etc) and the values are the name of the state.

**$Country_List (array)**

List of countries. Key is the two letter country code (CA, US, etc) and the values are the name of the country.

# Functions

**__invoke(array $Fields = []):bool**

Invoking the class as a function will call head(), then display the form, and call foot(). It also handles the POST for AJAX validation. There should not be any other output.

**sanitize(array|string $Input):array|string**

Runs htmlspecialchars on

**validate(string $up_to = ""):array**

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


**set_inp($var, $val)**

Set a variable for key _$var_ in the _$Input_ array. When you set a value, the equivalent value in the _$Sanitized_ array will be updated and sanitized.

**unset_inp($var)**

Unsets a variable for key _$var_ in the _$Input_ array. Will also unset the equivalent value from the _$Sanitized_ array.