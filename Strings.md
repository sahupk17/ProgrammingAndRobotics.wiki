# String

String literals in python are surrounded by either single quotation marks, or double quotation marks or three single quotes (''') or three double quotes("""). 

The three single\double quotes allow putting put any combination of single or double-quotes and can be multiline. 

Example : 

***
print("This can contain single quote (') ")

print('this can only contain double quote(")')

print('''This string can contain single(') or double quote("). ''')

print("""This string can contain single(') or double quote("). """)

***

# Embedding Values in String using % operator

For % operator formatting, you show where the inserted values should go using a % character followed by a format specifier, to say how and where the value should be inserted.

Example :
***
myscore = 100

message = " I scored %s points"

print(message % myscore)
***



