
### onSwagCounter(sira,spr)

Triggers on countdown.
sira: 0 = three, 1 = two, 2 = one, 3 = go, 4 = after countdown

spr: number sprite ("three.png", "go.png")

EX:
```
function onSwagCounter(sira,spr)
     debugPrint(sira)
     setProperty(spr..".x",200)
end
```