## using HTML5 input types

In order to have native UI inputs, that is especially useful on mobile devices, you can use on of the following new HTML5 input types :
* email
* tel
* date
* time
* datetime-local
* month
* week
* number
* color

**NOTE**: On IOS, it is not possible to change the width of a native date/time component. The only way you can force
that, is to disable the WebKit appearance on it, by adding " -webkit-appearance: none;" to its CSS class 

## using autocomplete values
Autocomplete is a feature for completing forms, which fills in a field automatically.
By default the autocomplete attribute is set to off (that means it will never appear).