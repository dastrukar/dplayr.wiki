Variables are declared like so: 
```cfg
$name=value #<- This is valid
$no = value #<- This is not valid
```
Note how spaces aren't allowed.

Variables can then be called:
```cfg
[$name] #<- Will return a value, if no value was declared, panic.
[$a][$b] #<- Each variable will return it's own value.
[ $nname ] #<- This is not valid
```

It should be noted that you can't declare 2 or more variables with the same name.



