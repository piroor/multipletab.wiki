This describes about Multiple Tab Handler 2.x API for other WebExtensions-based addons.
See also [old documentation about Legacy MTH 0.x](http://piro.sakura.ne.jp/xul/_multipletab.html.en#api) ([Japanese translation](http://piro.sakura.ne.jp/xul/_multipletab.html#api))

- [Abstract](#abstract)
- [Control Selection of Tabs](#control-selection-of-tabs)
  * [Set Selection](#set-selection)
  * [Get Selection](#get-selection)
  * [Clear Selection](#clear-selection)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>






## Abstract

To communicate with MTH, your addon can send messages to MTH via `browser.runtime.sendMessage()`.
You need to specify MTH's internal ID `multipletab@piro.sakura.ne.jp` as the first argument of the method.

Any API message for MTH is an object with a string property named `type`, which indicates the type of the message.
For example:

```javascript
const kMTH_ID = 'multipletab@piro.sakura.ne.jp';
var success = await browser.runtime.sendMessage(kMTH_ID, {
  type: 'clear-tab-selection'
});
```

You'll receive returned value from MTH APIs as a promise.


## Control Selection of Tabs

### Set Selection

`set-tab-selection` message changes selection status of tabs in a window.
For example:

```javascript
var success = await browser.runtime.sendMessage(kMTH_ID, {
  type:     'set-tab-selection',
  unselect: '*',
  select:   [1, 2, 3]
});
```

Here is the list of parameters:

 * `select`(Optional):
   A constant string `"*"` (means "all tabs in the window"), an integer `tabs.Tab.id`, or an array of `tabs.Tab.id`s.
   This specifies which tabs should be newly selected. Already selected tabs will stay selected.
   This parameter is processed after `unselect` is successfully processed.
 * `unselect`(Optional):
   A constant string `"*"` (means "all tabs in the window"), an integer `tabs.Tab.id`, or an array of `tabs.Tab.id`s.
   This specifies which tabs should be unselected.
   This parameter is processed before `select`.
 * `window`(Optional):
   An integer `windows.Window.id`.
   If you omit this parameter, tabs in the active window will be processed by default.
   Tabs specified via `select` or `unselect` in other windows are simply ignored.

Here are more valid examples:

 * Select all tabs in the active window: `{ select: '*' }`
 * Unselect two tabs and select other three tabs in the active window: `{ unselect: [1, 2], select [5, 6, 8] }`

### Get Selection

`get-tab-selection` message requests last selection status of tabs.
For example:

```javascript
var selection = await browser.runtime.sendMessage(kMTH_ID, {
  type: 'get-tab-selection'
});
console.log(selection.selected); // [{id: 1, ...}, {id: 2, ...}, ...]
console.log(selection.unselected); // [{id: 5, ...}, {id: 6, ...}, ...]
```

The returned response will have these two properties:

 * `selected`: An array of `tabs.Tab`s which are selected.
 * `unselected`: An array of `tabs.Tab`s which are not selected.

Note that this returns selection in the active window. In other words, if you select some tabs in a window and you open a new window, this API still returns the selection in previous window until selection status is updated.


### Clear Selection

`clear-tab-selection` message clears last selection status of tabs completely.
For example:

```javascript
var success = await browser.runtime.sendMessage(kMTH_ID, {
  type: 'clear-tab-selection'
});
```

This message doesn't accept any optional parameter.
