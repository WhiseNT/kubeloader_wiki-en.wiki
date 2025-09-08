# KLM

KubeLoader offers a "KubeLoader Mixin" tool similar to "Spongepowered Mixin", designed for injecting and modifying code in JavaScript script files.

Its primary application is within the content pack system, enabling content packs to have modification capabilities over other content packs, akin to mods.

**Note: This is not a module that allows the use of Spongepowered Mixins in JS; do not confuse it with the prohibited "MixinJS".**

## Components of KLM

### Script Location

Mixin scripts are located in the `kubejs/mixin_scripts` folder, at the same level as server_scripts, startup_scripts, etc.

When Startup scripts reload, KLM reloads as well. Upon entering the world, using commands to reload scripts will also reload all KLM scripts.

### KLM Comments

The most crucial part of writing a KLM script is crafting the Mixin comments, structured as follows:

```javascript
//mixin(value = "file_path")
```
You can find the file path in the kubejs log:

For example, in `[INFO] Loaded script startup_scripts:ts.js in 0.004 s`, the file path is "startup_scripts:ts.js".

Note: Each KLM script file allows only one Mixin comment. If multiple Mixin comments exist in a single KLM script file, the first comment is chosen.

### KLM Object
Use the KLM keyword to create a KLM object. A single KLM script file can create multiple KLM objects.
Each KLM object includes these attributes:
- Type
- Position (at)
- Target (in)
- Position Identification (locate)
- Priority
- Injected Code (inject)

Attributes of the KLM object are assigned through method chaining.

### Type

Specifies the type of the Mixin target.

| Value | Description |
|-------|-------------|
| FunctionDeclaration | Function declaration |
| EventSubscription | Event subscription |

### Position (at)

Specifies the relative position for injecting code into the target location.

For function declarations, the head and tail refer to the beginning and end of the function body.

Example:
```javascript
function testFunc() {
  //head injection point
  console.log("Original function code")
  //tail injection point
}
```

For event subscriptions, the head refers to the start of its callback function and the tail to the end.

Example:
```javascript
StartupEvents.init(event=>{
  //head injection point
  console.log("Original event code")
  //tail injection point
})
```

| Value | Description |
|-------|-------------|
| head | Injects code at the beginning of the Mixin target |
| tail | Injects code at the end of the Mixin target |

### Target (in)

Specifies the name of the target for injection, which can be:
- Function names (for FunctionDeclaration types), e.g., `testFunc` for `function testFunc() {}`
- Event names (for EventSubscription types), e.g., `StartupEvents.init`

### Position Identification (locate)

When there are multiple events of the same type in the target file, this parameter specifies the exact position for injection. Positions start counting from 0.

For instance, if a file contains three `StartupEvents.init` event subscriptions, you can use:
- `.locate(0)` - Inject into the first
- `.locate(1)` - Inject into the second
- `.locate(2)` - Inject into the third

### Priority

Defines the priority of the KLM object. Higher numbers represent higher priority. The default value is 0.
Mixins with higher priority are applied first, effectively appearing earlier in execution order.

### Injected Content (inject)

For the specific content to inject, use `.inject(...)` wrapping around a function declaration (the function name can be arbitrary, only the function body gets injected).

You can use jsdoc and add corresponding parameters (matching those of the injected code) to assist in writing.


Such as:
```javascript
.inject(/**@param {Internal.RegistryEventJS_} event */
    function testMixin(event) {
    console.log('InjectToRegistry')
    function outerFunc() {
       console.log("inject outerFunc")
    }
    outerFunc()
})
```


## KLM Syntax

KLM uses a chain call syntax, with the basic structure as follows:

```javascript
KLM.type('Type')
     .at('Position')
     .in('Target')
     .locate(Index)     // Optional, defaults to 0
     .priority(PriorityLevel)     // Optional, defaults to 0
     .inject(function InjectionFunction() {
         // Code to inject
     })
```

### Example for FunctionDeclaration Type

```javascript
KLM.type('FunctionDeclaration')
     .at('head')
     .in('myFunction')
     .inject(function onMyFunction() {
         console.log('Code injected at the beginning of myFunction');
     })
```

### Example for EventSubscription Type

```javascript
KLM.type('EventSubscription')
     .at('head')
     .in('StartupEvents.init')
     .locate(1)
     .priority(10)
     .inject(function onInit() {
         console.log('Code injected at the beginning of the second StartupEvents.init event subscription');
     })
```