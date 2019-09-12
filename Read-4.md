# Column end and start
column start and end can be negative or positive numbers, but negative numbers start at the end of a column. ('A:5' is 'A:-1')

# Span 
Span CANNOT use negative numbers

Remember, span goes border to border. One block has two vertical borders, left and right. Super important to remember!

grid-column: 2 //starts at second border '/' span 4 // the '/' is used to say "also" 

grid-column: 2 / 4; //starts at second border and ends at the 4th. 