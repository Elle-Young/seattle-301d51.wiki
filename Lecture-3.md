# flexbox

order is set to 0 at default

setting order moves the highest value to the bottom of the 'order' (the bottom of the list, and so rendered last).

ex: left:0, main:0, right:1. will place items left:left, main:main, and right:right. (rather than right being the first div and rendered on the left)

# templating

Our first step was to retrieve JSON data from the JSON file using a JS file. 

Our second step is grabbing a hardcoded template

Third, we then create multiple templates to be rendered on the browser. 

Today we will learn about handlebars

# handlebars
http://tryhandlebarsjs.com/
https://handlebarsjs.com/

-this is a templating library. 

-Handlebars: {{}}

-remember to put your handlebar script tag after your jquery tag


### {{{...}}} - This is used when your object property has any HTML tags inside of it. Three handlebars will allow the program to recognize this and render as normal, instead of rendering everything, including the <tag></tag>. 



