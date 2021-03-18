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