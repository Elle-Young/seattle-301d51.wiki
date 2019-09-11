# Flexbox

flex-shrink
This defines the ability for a flex item to shrink if necessary.

.item {
  flex-shrink: <number>; /* default 1 */
}

Negative numbers are invalid.


flex-flow (Applies to: parent flex container element)
This is a shorthand for the flex-direction and flex-wrap properties, which together define the flex container's main and cross axes. The default value is row nowrap.

flex-flow: <‘flex-direction’> || <‘flex-wrap’>

# Handlebars

Using {{}} brackets will result in escaped (HTML: <button> Hello </button>)

Using {{{}}} will leave the context as it is: [Hello]

