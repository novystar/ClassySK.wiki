## Syntax Patterns
Class Definition
```ts
class <name>:
```
<br>

Field Definition
```ts
(public|private) [static] <name>: %type% [= %objects%]
```
Field Access 
```ts
%class%::<name>
<class>::<name>
```
<br>

Method Definition
```ts
(public|private) [static] <name>(<args>) [(::|returns) %type%]:
```
Method Access
```ts
%class%::<name>(<args>)
<class>::<name>(<args>)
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
<br>

Static instance of class
```ts
(static|abstract) instance of [class] <name>
```
