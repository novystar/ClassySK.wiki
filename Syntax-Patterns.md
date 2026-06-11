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
%class instance%::<name>
<Class>::<name>
```
<br>

Method Definition
```ts
(public|private) [static] <name>(<args>) [(::|returns) %type%]:
```
Method Access
```ts
%class instance%::<name>(<args>)
<Class>::<name>(<args>)
```
<br>

New Class Instance
```ts
new [instance of [class]] %class%
new instance of [class] <Name>
```
<br>

This Class Instance
```ts
self
this instance
```
<br>

Static instance of class
```ts
static instance of [class] <Name>
```
<br>

Check class instance type
```ts
%class instance% [is|isn[']t|is not] [a[n]] instance of [class] <Name>
%class instance % [is|isn[']t|is not] [a[n]] instance of [class] %class%
```
