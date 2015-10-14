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
  dist/
    ├── angular-file.css
    ├── angular-file.min.css
    ├── angular-file.js
    └── angular-file.min.js
```

##Usage

####Load CSS

```html
<link rel="stylesheet" href="bower_components/angular-file/dist/angular-file.min.css">
```

###Load JS

```html
<link rel="stylesheet" href="bower_components/angular-file/dist/angular-file.min.js">
```

####Code

```js
var myAppModule = angular.module('MyApp', ['mdr.file'])
```

####HTML View or Templates

_Simple_

```html
<mdr-file url="upload.php"></mdr-file>
```

_Complete_

```html
<mdr-file url="upload.php" mode="modelo" headers="{token:'shhh'}" size="5" limit="10" formats="'jpg,png,gif'" disabled="true" multiple="false" text="Arrastra o haz clic aquí"></mdr-file>
```

##API

####Attributes

Attribute | Type | Description
--- | --- | ---
url | `string` | *Is the path on the server where the file will be uploaded.* **Note:** *The parameter received on the server is* `file`
model | `object` | *It is the scope model where uploaded files will be saved.*
headers | `object` | *Send headers to the server.*
size | `number` | *Max size in MB to file.*
limit | `number` | *Max number files to upload.*
formats | `string,array` | *Extensions permitted to the file.*
text | `string` | *Text into area drag and drop.*
multiple | `boolean` | *If required to upload a single file this attribute is marked as false, the default value is true.*
disabled | `boolean` | *If required disable the component is marked as true.*