
### onSwagCounter()

### Syntax

***
`onSwagCounter(int tick,FlxSprite sprite)`

Triggers on countdown.
tick: 0 = three, 1 = two, 2 = one, 3 = go, 4 = after countdown

spr: number sprite ("three.png", "go.png")

Example

***
```
function onSwagCounter(tick,spr)
     debugPrint(tick)
     setProperty(spr..".x",200)
end
```