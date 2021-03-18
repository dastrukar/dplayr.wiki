This is a preset with the name `presetname`:
```cfg
start;presetname
    parameter1
    parameter2
end;
```

A preset can also be written in one line:
```cfg
start;presetname parameter1 parameter2 end;
```

It should be noted that presets can't contain other presets.
Doing so will cause an error.

## Preset names
A preset's name is determined by any character after `start;`
```cfg
start;default #<- This preset will be named "default" with the parameter "parameter1"
    parameter1
end;

start; #<- This preset doesn't have a name, an error will occur
end;

start;preset name #<- This preset will be named "preset" with the parameter "name"
end;

start; presetname #<- This preset won't have a name, an error will occur
end;
```
Note how the third preset example is named `preset`, not `preset name`.
This is because, preset names can't have any whitespace.

However, you may do this: `start;preset_name`

## Using variables
You can also use variables in presets.

```cfg
start;presetname
    parameter1
    [$variable1]
end;
```