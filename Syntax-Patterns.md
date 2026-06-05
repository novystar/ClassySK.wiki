## Syntax Patterns
Class Definition
```ts
class <Name>:
```
<br>

Field Definition
```ts
(public|private) [static] <name>: %type% [= %objects%]
```
Field Access 
```ts
%class%::<name>
<Class>::<name>
```
<br>

Method Definition
```ts
(public|private) [static] <name>(<args>) [(::|returns) %type%]:
```
Method Access
```ts
%class%::<name>(<args>)
<Class>::<name>(<args>)
```
<br>

New Class Instance
```ts
new [instance of [class]] %abstract class%
new instance of [class] <Name>
```
<br>

This Class Instance
```ts
[this] instance
```
<br>

Static instance of class
```ts
(static|abstract) instance of [class] <Name>
```
<br>

Check class instance type
```ts
%class% [is|isn[']t|is not] [a[n]] instance of [class] <Name>
%class% [is|isn[']t|is not] [a[n]] instance of [class] %abstract class%
```
