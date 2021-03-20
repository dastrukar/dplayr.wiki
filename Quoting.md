By default, all arguments are split by any whitespace char.
```cfg
-file C:/Users/Example User/thing  # Note the space
```
The value `C:/Users/Example User/thing` will be processed as:

`C:/Users/Example` and `User/thing`


A simple way to fix this, is to use quotation marks.
```cfg
-file "C:/Users/Example User/thing"
```
The value above will now be interpreted as:


`C:/Users/Example User/thing`


Quoting is not supported for variables and presets. (yet)