## Usage
Variables are declared like so: 
```cfg
$name=value #<- This is valid
$no = value #<- This is not valid
```
Notice how spaces aren't allowed.

Variables declared in a preset will always be declared regardless of whether the preset is being used.
Basically, there's no point in declaring a variable inside of a preset.

Variables can then be called:
```cfg
[$name] #<- Will return a value, if no value was declared, panic.
[ $nname ] #<- This is not valid
```

Variables can also be joined together like so:
```cfg
# These should all be valid
[$a][$b]
-file /dir/to/[$file]
-skill [$difficulty]
-loadgame [$dir]/to/[$save]
```

It should be noted that you can't declare 2 or more variables with the same name.


## Special Variables
There are 2 special variables:
`$srcprt` and `$preset`

### `$srcprt`
The `$srcprt` variable is used to tell dPlayR where your preferred source port is located.

It has to be declared, or else dPlayR will throw an error.

Example: `$srcprt=/path/to/doom/source/port`

### `$preset`
The `$preset` variable is used for stating what presets you want to use.

It doesn't have to be declared, you can leave it blank if you'd like: `$preset=`

Unlike normal variables, it can take multiple values.
Each value is seperated by a comma`,`.

Example: `$preset=preset1,preset2,preset3`