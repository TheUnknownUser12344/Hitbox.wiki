# Properties

```luau
FrameRate: number | string
```
**Speed Of The Detection.**
_____________________________________
```luau
Signal: Signal
```
**Fires When Something Is Detected. It has one argument which is the part that was detected.**
_____________________________________
```luau
PlayerSignal: Signal
```
**Fires When A Character Is Detected. It has two argument which is the character and part that was detected.**
_____________________________________
```luau
Parts: {BasePart}
```
**The Parts To Create The Hitbox Out Of.**
_____________________________________
```luau
OverlapParams: OverlapParams
```
**OverlapParams For GetPartInPart.**
_____________________________________
```luau
Completed: Signal
```
**Fires When The Time Argument Of Enable Has Passed.**
_____________________________________
```luau
Options: string
```
**Currently Only One Option**

**"Once": Disables The Hitbox After Hitting Anything Once.**
_____________________________________
# Methods

```luau
Enable: (Time) -> void
```
**Activates The Hitbox. After The Time Argument Has Passed It Will Disabled The Hitbox.**
_____________________________________

```luau
Disable: () -> void
```
**Disables The Hitbox.**
_____________________________________

```luau
Destroy: () -> void
```
**Destroys The Hitbox.**
_____________________________________