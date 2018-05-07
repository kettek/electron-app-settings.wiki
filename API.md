## Modules

<dl>
<dt><a href="#module_Main">Main</a></dt>
<dd><p>A module that contains the code to run when electron-app-settings is loaded by the main process.</p>
</dd>
<dt><a href="#module_Renderer">Renderer</a></dt>
<dd><p>A module that contains the code to run when electron-app-settings is loaded by a renderer process.</p>
</dd>
<dt><a href="#module_Settings">Settings</a></dt>
<dd><p>This module contains the main Settings class.</p>
</dd>
</dl>

<a name="module_Main"></a>

## Main
A module that contains the code to run when electron-app-settings is loaded by the main process.

<a name="module_Renderer"></a>

## Renderer
A module that contains the code to run when electron-app-settings is loaded by a renderer process.

<a name="module_Settings"></a>

## Settings
This module contains the main Settings class.

* [Settings](#module_Settings)
    * [~Settings](#module_Settings..Settings) ⇐ <code>EventEmitter</code>
        * [.set(key, [value], [is_default])](#module_Settings..Settings+set)
        * [.unset(key)](#module_Settings..Settings+unset) ⇒ <code>boolean</code>
        * [.get(key)](#module_Settings..Settings+get) ⇒ <code>any</code>
        * [.has(key)](#module_Settings..Settings+has) ⇒ <code>boolean</code>
        * ["set"](#module_Settings..Settings+event_set)
        * ["unset"](#module_Settings..Settings+event_unset)
    * [~StoragePair](#module_Settings..StoragePair) : <code>Object</code>
    * [~StorageKey](#module_Settings..StorageKey) : <code>string</code>

<a name="module_Settings..Settings"></a>

### Settings~Settings ⇐ <code>EventEmitter</code>
Settings class used to manage configuration.

**Kind**: inner class of [<code>Settings</code>](#module_Settings)  
**Extends**: <code>EventEmitter</code>  

* [~Settings](#module_Settings..Settings) ⇐ <code>EventEmitter</code>
    * [.set(key, [value], [is_default])](#module_Settings..Settings+set)
    * [.unset(key)](#module_Settings..Settings+unset) ⇒ <code>boolean</code>
    * [.get(key)](#module_Settings..Settings+get) ⇒ <code>any</code>
    * [.has(key)](#module_Settings..Settings+has) ⇒ <code>boolean</code>
    * ["set"](#module_Settings..Settings+event_set)
    * ["unset"](#module_Settings..Settings+event_unset)

<a name="module_Settings..Settings+set"></a>

#### settings.set(key, [value], [is_default])
Sets the given key to the provided value in the store.
If there is only one parameter, it is presumed that the entire storage
should be set to that value.

**Kind**: instance method of [<code>Settings</code>](#module_Settings..Settings)  
**Emits**: [<code>set</code>](#module_Settings..Settings+event_set)  
**See**: Uses [module:Settings~Settings#_set](module:Settings~Settings#_set) internally  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| key | <code>StorageKey</code> |  |  |
| [value] | <code>any</code> |  |  |
| [is_default] | <code>boolean</code> | <code>false</code> | Whether or not the value should overwrite existing data |

**Example**  
```js
settings.set("my_object.prop", "my_value");
settings.set("my_object.prop", "new_value", true);
// Returns "my_value" :
settings.get("my_object.prop");
```
**Example**  
```js
settings.set({"my_key": "my_value"});
settings.set({"my_other_key": "my_other_value"});
// Returns {"my_key: "my_value", "my_other_key": "my_other_value"} :
settings.get()
```
<a name="module_Settings..Settings+unset"></a>

#### settings.unset(key) ⇒ <code>boolean</code>
Unsets the given key from the store.

**Kind**: instance method of [<code>Settings</code>](#module_Settings..Settings)  
**Returns**: <code>boolean</code> - Whether or not the object was unset  
**Emits**: [<code>unset</code>](#module_Settings..Settings+event_unset)  
**See**: Uses [module:Settings~Settings#_unset](module:Settings~Settings#_unset) internally  

| Param | Type |
| --- | --- |
| key | <code>StorageKey</code> | 

<a name="module_Settings..Settings+get"></a>

#### settings.get(key) ⇒ <code>any</code>
Gets the given key's value from the store

**Kind**: instance method of [<code>Settings</code>](#module_Settings..Settings)  
**Returns**: <code>any</code> - - null if key doesn't exist  

| Param | Type |
| --- | --- |
| key | <code>StorageKey</code> | 

<a name="module_Settings..Settings+has"></a>

#### settings.has(key) ⇒ <code>boolean</code>
Checks if the given key is in the store

**Kind**: instance method of [<code>Settings</code>](#module_Settings..Settings)  

| Param | Type |
| --- | --- |
| key | <code>StorageKey</code> | 

<a name="module_Settings..Settings+event_set"></a>

#### "set"
set event.

**Kind**: event emitted by [<code>Settings</code>](#module_Settings..Settings)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| key | <code>StorageKey</code> | The dot-syntax key string. |
| value | <code>any</code> | The value to set. |
| is_default | <code>boolean</code> | If it was a default value. |

<a name="module_Settings..Settings+event_unset"></a>

#### "unset"
unset event.

**Kind**: event emitted by [<code>Settings</code>](#module_Settings..Settings)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| key | <code>StorageKey</code> | The dot-syntax key that was unset. |

<a name="module_Settings..StoragePair"></a>

### Settings~StoragePair : <code>Object</code>
**Kind**: inner typedef of [<code>Settings</code>](#module_Settings)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| obj | <code>Object</code> | The object that parents element |
| element | <code>string</code> | The element key |

<a name="module_Settings..StorageKey"></a>

### Settings~StorageKey : <code>string</code>
A dot-syntax formatted string representing an object/associative array structure.

**Kind**: inner typedef of [<code>Settings</code>](#module_Settings)  
**Example**  
```js
"grandparent.parent.child" -> "grandparent": { "parent": { "child": ... } }
```
**Example**  
```js
"grandparent.another\\.parent" -> "grandparent": { "another\.parent": ... }
```
