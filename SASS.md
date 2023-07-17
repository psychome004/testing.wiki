### Topics

#### Variables
1. $var-name: css_property_value
2. $varName: css_property_value

***

#### Nesting

nav{
 background-color: black;
 font-weight: 500;
 
 li{
  color: #fff;
  padding: 10px;
 }

}

***

#### Partials
1. Filename prefixed with `_` . Example: _filename.scss

***

#### Modules [How to import a partial-file / normal-file]
1. `@import './filename'`. No need to add `_` and `file-extension` . The entire file will be imported. If it's pure css then the css will be generated for the same. If it contains scss code then css will not be generated
2. `@use './filename';` . With this  nothing will be imported. For importing variables we need to use `filename.$var-name`
***

#### Mixins

* @mixin sample{
   color: #fff;
   background-color: yellow;
  }

* @mixin sample($direction: row){
   display: flex;
   flex-direction: $direction;
  }

* How to use mixins ??
* @include mixin-name (If the argument is required then pass )


***

#### Functions[Same as js functions. But the syntax is different]

* Used to return a computed result

@fnName(){
 @return map-get("font-weights", bold);
}

***

#### Operators

***

#### Inheritance / Extends

***

#### If-else

@if $var-name{
 @return map-get("font-weights", bold);
}

***

#### Built-in Functions
* Simple map

`$font-weights: (`
  `"regular": 400,`
  `"medium": 500,`
  `"bold": 700,`
`);`

* map-get("map-name", key);

* lighten("color", percentage)

* darken("color", percentage)

***

#### How to replcate 

* > 
* nth-child
* pseudo-selector
* hover


