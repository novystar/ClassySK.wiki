## Syntax Patterns
Class Definition
```ts
class <name>:
```
<br>

Field Definition
```ts
[private] [static] field <name>: %type% [= %objects%]
```
Field Access 
```ts
%class%::<name>
```
<br>

Method Definition
```ts
[private] [static] method <name>(<args>) [(::|returns) %type%]:
```
Method Access
```ts
%class%::<name>(<args>)
```
<br>

New Class Instance
```ts
new [instance of [class]] %abstract class%
new instance of [class] <name>
```
<br>

This Class Instance
```ts
[this] instance
```

