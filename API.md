# Properties

```luau
FrameRate: number | string
```
**Speed Of The Detection.**
_____________________________________
```luau
PartEntered: Signal
```
**Fires When Something Is Detected. It has one argument which is the part that was detected.**
_____________________________________
```luau
PlayerEntered: Signal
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
_This is Optional And Can Be Set To Nothing._

**Sets The How The Hitbox Should Act.**
_____________________________________
# Methods

```luau
Enable: (number) -> void
```
**Activates The Hitbox. After The Time Argument Has Passed It Will Disable The Hitbox.**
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

```luau
Cooldown: (number) -> void
```
Disables the ability to Enable the hitbox for a certain amount of time. Calling the Disable method will stop the cooldown and reactivate the Enable method.

```luau
Once: () -> void
```
Disables The Hitbox After Hitting Anything Once.

```luau
Wait: () -> void
```
Yields The Current Script Until The Hitbox Has Hit Something. It Then Disables The Hitbox.

