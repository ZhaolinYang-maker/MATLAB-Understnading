# get and set — object property access

2026-12-24

## Personal interpretation（转述）
get() 是一个 function，接收某个对象作为 input，然后返回所指定的具体信息。

## Refined understanding
`value = get(obj,'PropertyName')` retrieves a named property of an object supporting get (e.g. a MATLAB graphics handle). It does not generally operate on ordinary numeric vectors, and it does not execute the event whose state it reads. `get(obj)` displays or returns the accessible properties (for a scalar graphics object, a structure when assigned).

```matlab
fig = figure;
c = get(fig,'Color');
set(fig,'Color',[0 0 0]);
c = fig.Color; % direct property access for modern graphics objects
```

For modern MATLAB graphics objects, dot notation is often an alternative to get/set. `get` retrieves a property value; `set` changes a property and ordinarily does not return that value.

## Research application
In PSYC484, `waitforbuttonpress` waits for a user action; after confirming a key press, `pressedKey = get(ExperimentWindowScreen,'CurrentCharacter')` reads the figure's last recorded character. The return value is assigned to pressedKey and subsequently compared with the response keys. get alone does not wait for or guarantee a new key event.

## Generalizable intuition
Objects bundle state and properties; select the source object and property name to retrieve a particular value. Distinguish reading state from changing state, and distinguish a value-producing expression from its assignment destination. For tables use named-variable dot notation, and for numeric arrays use indexing. Examples illustrative, not executed in MATLAB.
