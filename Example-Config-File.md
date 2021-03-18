```cfg
# Variables
$srcprt=gzdoom
$preset=vanilla,default
$skill=3 $map=01

# Parameters
-skill [$skill]
-file /home/user/doom-mod.wad

# Presets
start;vanilla
    -warp [$map]
end;

start;default -file /home/user/doom-mod3.pk3 end;
```