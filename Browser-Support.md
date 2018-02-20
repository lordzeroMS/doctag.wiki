# Supported Browsers
* Firefox
* Chrome
* Edge 

We do not support _IE11_ or _Safari_. This does not mean those browsers won't work with docTag. But some features are not available.

At the moment we are aware of 2 features which wont work in IE11 or Safari.
1. The HTML5 datepicker - Comfortably picking a date is not possible here. You need to manually enter a value like this: YYYY-MM-DD 
2. The datalist - Normally we offer already used tags as recommendations as a autocomplete list. HTML5 does provide a native solution, the datalist. This datalist is not yet supported by IE11 and Safari.

Those are HTML5 features. So support for those features might be around the corner. But we do not want to add libraries to make up for lacking browser support. We want to keep it slim and simple and since it won't break the show...