# revision_cheatsheets

Python_04wrongcorrect.png=https://github.com/rakesh1166-cm/rakesh/blob/master/interview%20prepartion/python/Python_04wrongcorrect.png
path github--rakesh
1.print a string and integer=runtime type error when balance is an int
while concatenation + in print both are string or both integer otherwise convert int to string or string to int or float
2.to display data with f"" or simply print or return
3.invalid python syntax error== (1)misplaced colon or semicolon inside print (II) unclosed parenthesis
(iii)assignment after return
4.misplaced indentation error
wrong missing indentation==after if raise in same line
5.runtime numeric text and missing keys
(i) run time typeerror if divide numeric text /int str.int or addition sub or concatenation b/w string integer
(ii) value error float("five hundred")
(iii) raises key error if key error absent
6.Runtime callable and attribute
in string not use append =attribute error .only list can append
7. program runs but gives wrong result
(i) after finally use print not return otherwise order of output mismatch
(ii)wrong if u want  function need return a value

```text
========Python Common Mistakes Reference-2.png============
1.missing return or print stmt in function block
2.missing self in instance method parameter
3.missing stored attribute==store data on self when other method need it(inside init fun self.name=name) otherwise below error come
error=expected an indented block after function definition on line 2 so use pass to avoid error
solution use=pass or assgn stored attribute
4.constructor argument   mismatch in init method and while create object
TypeError=missing 1 required positional argument:
5.keyword only parameter=parameters after *arg must supplied by name
ElectricCar("honda", battery="75 kWh") where battery is parameter for def __init__(self, *args,battery):
6.duplicate and misplaced argument in keyword parameter
ElectricCar(battery="75 kWh","honda") for def __init__(self, *args,battery):
SyntaxError: positional argument follows keyword argument
7.reading parent attribute too early using super and self =not use self.brand inside super
super().__init__(brand)
8.text container names=print(b) rasises name error
how to add element in existing list and dictionary using self in instance method block
9.return expects a value or expression not an assignment operation
SyntaxError: invalid syntax== return b=self.a + b 
10.To give each object its own empty container, initialize it as an instance attribute inside __init__. For example, write self.history = []
==========Python OOP syntax cheat sheet-1.png==================
```

object and attribute
how to create instance
how to read instance attribute
how to call instance method
update a shared class list

instance method
how to call method on same or own object
how to check object identity

default and state====
how to declare default value,list and dictionary in regular construrctor init

in dictionary how to assign default value
formula to update and return balance =balance-amount

inheritance=========
how to reuse parents regular constructor initialization by position=here initialization use init after super
how to reuse parents regular constructor initialization by keyword
how to reuse parents regular constructor initialization by unpack forward arg and karg

method reuse================
how to reuse parent method and transform returned text like capital letter
how to reuse parent class attribute

classmethod===============
how classmethod creates and use instance varible syntax=return cls(12, "red") or return cls(12)
how to initilize class varible in class method=cls.school = name where school is global class varible
how class method updates class attributes

alternate constructor and regular method============
alternate constructor=classmethod return instance from dictionary like name and age=syntax
static method=checks utility=syntax
how to check email validity using static method
How can you use split("@") to check whether the part after @ contains a dot (.)? ==>"." in email.split("@")[-1]
How can you check multiple conditions to validate that an email contains @ and a dot (.) after @?

formatting and polymorphism============
format a string with f"string format how to print two instance varible
How can you combine multiple variables into a list?=sku, name, price = line.split(",")=product = [sku, name, price]
how to call same method on different object using for loop and list comprhension ==polymorphism , car and bike both have start method

Python cheat sheet_ closures and pipelines.png=======================
closure factory==remember multiply and multiplier
inner fun remember outer fun varible
return inner fun not instance varible while use closure concept
syntax car("red") not a.7  ==no meed to call inner function just supply value

replace closure============
text.replace(old,new) where old and new outer fun parmeter and text inner fun val or parameter

pipeline================
cleans each name in raw_names through a pipeline or list that removes leading and trailing spaces, converts the text to lowercase, and replaces internal spaces with underscores. Each function receives the previous function’s result, and the list comprehension stores the cleaned names in clean_names.
list conatining all filtering parmeter  and listcomprhension pass pipeline function=print([run_pipeline(name, steps) for name in raw_names])

```text
Nested class method call=============
print("Add:", self.UserDefined().add(2, 3))
lambda inside instance method================
how to call lambda fun with instance attribute x(self.no)
=====dictionary data======
how to create list of dictionary for models where parameter is  name and accuracy == initialize
how to sorted with order above dictionary and find  best model and wrost model based on accuracy syntax or formula to remember
first find formula then apply for loop on result
to sorting dictionary use lambda fun but for tuple direct formulla=sorted(products) where dictionary==>sorted(models, key=lambda model: model["accuracy"], reverse=True)
how to creates three Model objects s passes two positional arguments,each with a name and an accuracy score. It puts those objects in a list and passes the
entire list as one argument to ModelBoard
(a list contain model instance while mdoelboard stores list)
how to sort objects and numbers inside instance method  where objects is dictionnary or tuple format and number in list.
========Argument unpacking===============
positional and keyword argument are optional =*args and **kwargs
===different way========= 
Pass each tag separately==log_event("random", "web", "mobile")    
Unpack a list into separate tags==log_event("random", *["web", "mobile"])  
===Ways to pass values when creating the object for keywordargument===
 Pass keyword arguments directly== Event("random", name="ram", age=34)
 Unpack an inline dictionary with == Event("random", **{"name": "ram", "age": 34})
```

```text
====Python cheat sheet_ objects, strings, scores.png========
Object collections
how to creates three Model objects as passes two positional arguments to the constructor., each with a name and an accuracy score. It puts those objects in a list and passes the entire list as one argument to ModelBoard
a list contain model instance while mdoelboard stores list=> board=ModelBoard(models)  ||ModelBoard([models1,or models2,models3])
===display object attributes=======
using for loop
using dunder method=__repr__
join list or tuple
joing list or tuple based on space or creteria comma, slashes "/". one item per line("\n".join(items))
joining extra positional argument(*tags) inside instance method then append text using concatenation +
============keyword argument and dictionaries==========================
how to collect keyword argument in instance method then iterate over dictionary then get item in formatted string
apply joing keyword argument after getting formatted string in list in above==  return ", ".join(f"{key}={value}" for key, value in kwargs.items())
we can append and concatenate also
===========average and pass counts=============
formulla to find average, passed and failed .where given data is in list format , 
========strip surrounding whitespace================
formulla use list comprhension to apply strip given data in list =2 way without str, with str
formmaula use list comprhension to get data in lowecase,uppercase or replace data given data in list==2 way without str, with str
```

=================TIPS=====================
1.plan the class =lists data ,objects ,action perdorms on it
list data =attribute initialization on regular constructor
objects,then action what perform like animal has attribute color, leg, hand action bark ,run with 2 leg  or four leg animal type stay on earth stay on water
bank account-owner,balnce,history{list]
action=deposit,withdraw,methods
2. write method signature first use pass
```text
3.store data needed later
4.start container per object create empty container when init starts for listing  and dictionary
5.what to return=decide wheather caller needs to return string,list dictionary or objects
6.build on action at time update, append and return
7 create call inspect =supply constructor required arguments in regular constructor what or instance method after creating object
8 predict result expected output before running
9.reuse = use inherited member and parnnt initialization and method
======Python_01_Exception_Flow.png======================
=====basic syntax exception handling= try--->except-->else---->finally
try=handle operation
except= handle exception
else= give result if try successfully handle operation
finally =control leaves statement
note in finally =use print rather than return otherwise wrong sequence of output
====validate inside try===================
validation inside try use if inside try block,then raise custom exception inside if statement in wi
in withdraw case balance is less than amount then use  insuffiecienbalance error custom exception
==mcq=======
where raise error in which block try-except-else--finally ==>all four
inside else and finally use if and raise to use raise
what finally does return==
use print stmt in finally otherwise wrong reorder result if u use return
return updated balance===
if withdraw amount is less than balance then return balance -amount otherwise raise  custom exception
 calculate discount======
while calculating discount using formula avoid type  error we cannot divide or subtract str/int
to convert string int use float(text) or int(text)
calculate discount==
price-price *discount/100
```

```text
handle invalid text and missing keys===========
invalid text pass after object creation assign "five hundred"= raise value error =text is unsuitable for conversion
missing key after object creation assign==dictionary lacks the key ==empty dictionary =={}
eight common run time exception==
value error,keyerror, type error, zero division error, attribute error,index error, filenotfound error, name error
 calculate discount======
while calculating discount using formula avoid type  error we cannot divide or subtract str/int
to convert string int use float(text) or int(text)
```

```text
define  chain and raise=======
how to define or syntax of custom error=== InvalidAgeError(value error) it is example of chain invalidage error is part of valueerror
except ValueError as error
       raise InvalidAgeError
```

# cutom exception example invalidageerror,invalidpricetyperror,missingorderfielderror,invalidcartindexerror,zerocustomercounterror,missingreqdattributeerror

how to catch several error or exception type inside one handler /inside one except
## ======================================Python_03_Unpacking_and_Callables.png========================== unpack tuple and dictionary entries unpack tuple using for loop list of tuple == two or more tuple inside list how to print each one using for loop

## ======================================Python_03_Unpacking_and_Callables.png========================== unpack tuple and dictionary entries unpack tuple using for loop list of tuple == two or more tuple inside list how to print each one using for loop while unpacking list of tuple how to unpack dictionary using  for loop how to unpack list of dictionary here access the fields by key after apply for loop

call a function stored on varaible
wheather varible stored while calling instance method or second lambda fun stored on variable

```text
stored named function and lambda function in tuples=========
in dictionary key value pair , value may be list,tuple set any things
named function(instance method and and  lambda fun use as tuple and put inside list of tuples as labels and operation
then unpack list of tuples
========inherit from parent custom exception
insuufficienfundseror(paymenterror)==payemnterror(exception)
Python_Cheat_Sheet_47-62.png
replacement closure can handle by call dunder method
readable text for one object--use str method ==print(book)
readable object inside list==__repr__dunder method  or using for loop you can read object inside list
sort tuples and dictionary by field
sorting without key allowed for tuple but not allowed for dictionary
how to convert list of tuples into list of dictionary using list comprehension ==>to find che 
how to find chepest ,expensive items
how to find topper and weakest student
to compare product sorting ,min,max we use lt or gt dunder method
how to declare list of tupple where each tuple is class objects
```

============IMPORTANT TOPIC==================
how to building data processing pipeline for data enginnering
