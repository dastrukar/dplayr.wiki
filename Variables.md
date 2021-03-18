## Basics Variable Usage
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


## Special Variables
There are 2 special variables:
`$srcprt` and `$preset`

The `$srcprt` variable is used to tell dPlayR where your preferred source port is located.

It has to be declared, or else dPlayR will throw an error.

Example: `$srcprt=/path/to/doom/source/port`