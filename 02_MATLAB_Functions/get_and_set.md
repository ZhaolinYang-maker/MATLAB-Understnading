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


## In-place modification versus property retrieval (2026-12-24)

### Personal interpretation（转述）
set 接收指定 figure，以及需要修改的属性名称与新值（例如颜色、尺寸），相当于直接对原有 figure 动刀。get 则提取输入对象的指定属性。

### Refined understanding
For a MATLAB graphics handle, set(fig,'Color',[0 0 0]) changes the existing object in place. It does not return a newly processed figure; the ordinary property-setting syntax requires no output assignment. Property/value pairs can be repeated in a single call. get(fig,'Color') retrieves the current property value without changing the figure. FontSize, for example, belongs to applicable graphics objects such as axes or text rather than being a general figure property.

```matlab
fig = figure;
set(fig,'Color',[0 0 0],'Name','Experiment');
c = get(fig,'Color');
fig.Color = [1 1 1]; % equivalent direct property modification
```

Transferable intuition: distinguish a value-producing operation (get) from a state-changing operation (set). The graphics handle identifies the existing object; modifying its properties does not require constructing or assigning a new object. Examples illustrative, not executed in MATLAB.
