## NewHonorv1.6.2.2 Example config

## PlayerData
```
enableEffects=true
honors=[
    default,
    admin,
    鱼塘塘主
]
usehonor=true
using=default
```


## honor
```
admin {
    value="[&1ADMIN&r]"
}
default {
    value="[Player]"
}
鱼塘塘主 {
    effects=鱼塘塘主的光环
    value="[&6鱼塘塘主&f]"
}
```

## effect group 
```
potionEffectsDurationTick=60
effects=[
    "minecraft:water_breathing,10",
    "minecraft:speed,0"
]

halo {
    freename {
        radius=5.0
        effects=[
        "minecraft:speed,0"
        ]
    }
    anynameelse {
        radius=1
        effects=[
        "minecraft:regeneration,1"
        ]
    }
}
```

## config
```
check-update=false
compatibleUChat=false
data-dir-path=default
default-honors-settings {
    enable=true
    honors=[
        default
    ]
}
displayHonor=true
force-enable-default-listener=false
lang="zh_CN"
usePAPI=false
```


