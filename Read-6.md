Node.js

Check to see if node is installed type: node -v
	displayed is the version number or error message

To test that node is working correctly, open a new file titled hello.js; paste in

Console.log(“Hello World!”);

Then run the example ‘hello.js’ by typing this command in the terminal. 

Node hello.js

If working properly the message “Hello World!” Will display (without quotes).


Another code block to use for testing: 

/////////

function upcase(strings, ...values) {
  return values.map(name => name[0].toUpperCase() + name.slice(1))
    .join(' ') + strings[2];
}

const person = {
  first: 'brendan',
  last: 'eich',
  age: 56,
  position: 'CEO of Brave Software',
};

const { first, last } = person;

console.log(upcase`${first} ${last} is the creator of JavaScript!`);


/////////