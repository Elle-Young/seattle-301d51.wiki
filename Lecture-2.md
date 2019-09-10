# Warm-up!

* CSS - overflow: auto; (when you float, overflow: auto will detect this. use this on your parent elements of floats).


# Whiteboarding:

Steps of whiteboarding

1. problem domain (what's your problem?)
2. visual (show the inputs and desired outputs)
3. algorithm (the 'human' language of how you will solve the problem)
4. pseudo-code (almost code) 
5. code (the actual code!)
6. testing (never forget!)
7. efficiency (how to make this better)(BIGO)


# smacss notes
your @media query is ADDING css styles to your default. There is no need to restate information in a media query. 

# Selecting an attribute of a tag:

...< a href='google.com'> < /a >...

_becomes this in css files:_

...a[href='google.com] {}...


# Jquery

$('//this is your selector//')

$(div) = selecting ALL divs
$('div')[0] = selects only the first div
$('.small') = selects all elements with class of small and returns them as an arr
$('#big') = selects the element with ID of big
$('div p') = selects all p tags that ar descendants of div.

$('a[herf="google.com"]') = selects only anchor tags with an href attribute that links to google. 

$("select[name='username']") = selects only the tags with a name attribute of 'username'

"Select the second li on your page"
-$('li:nth-child(2)') //this will list ALL of the 2nd li children//


add data-anything='whatever-you-want' to any tag and select that attribute using the data-anything tab. 

<li data-favoriteFood='cherries'>Cherries</li> ././. $('li[data-favoriteFood="cherries"]')
<li data-favoriteFood='Thai'>Thai</li> ././. $('li[data-favoriteFood="Thai"]')

Developers use data-anything to create specific identification to html elements, creating attributes for html tags. Think of this as a class selector in CSS 

# Setters and Getters

Setter = sets a value $('li).text('I am new text') //this is SETTING new text in the li

Getter = gets a value $('li').text() //this is empty so it gets

# Events

# Delegation
$('parent').on('event', 'child', callback)

# AJAX calls
$.get('//where//') // $.get('https://google.com') // $.get('/path/to/file/')

You must have a server running in order to use AJAX. 

$.get('/filepath', (data) => {//do something}, json);

# JQUERY THIS
'this' is the event target!

$'li').on('click', function(){ //this is an anon callback
   $(this).fadeout(750);
}

