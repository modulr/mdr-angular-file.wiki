# Welcome to the angular-file wiki!

##Required

- [Angularjs](https://angularjs.org/)
- [Bootstrap 3.](http://getbootstrap.com/)

## Install

- [Download the latest release](https://github.com/Modulr/angular-file/archive/master.zip)
- Clone the repo: `git clone https://github.com/Modulr/angular-file.git`.
- Install with [Bower](http://bower.io/): `bower install angular-file`.
- Install with [npm](https://www.npmjs.com): `npm install angular-file`.

##What's included

```
angular-file/
  ├── file.css
  ├── file.min.css
  ├── file.js
  └── file.min.js
```

##Usage

###Load CSS

```html
<link rel="stylesheet" href="bower_components/angular-file/dist/angular-file.min.css">
```

###Load JS

```html
<link rel="stylesheet" href="bower_components/angular-file/dist/angular-file.min.js">
```

###Code

```js
var myAppModule = angular.module('MyApp', ['mdr.file'])
```

###HTML View or Templates

```html
<mdr-file url="upload.php"></mdr-file>
```

##API

###Attributes

Attribute | Type | Description
--- | --- | ---
url | `string` | *Is the path on the server where the file will be uploaded.*
model | `object` | *It is the scope response model where uploaded files will be saved.
headers | `object` | *It is the scope response model where uploaded files will be saved.*
size | `number` | *Max size in MB to file.*
limit | `number` | *Max number files to upload.*
formats | `string,array` | *Extensions permitted to the file.*
text | `string` | *Text into area drag and drop.*
multiple | `boolean` | *It is the scope response model where uploaded files will be saved.*
disabled | `boolean` | *It is the scope response model where uploaded files will be saved.*
