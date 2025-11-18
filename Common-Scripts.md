# Common Script

## Basic Concept
Common Script (common scripts) is a special script folder provided by KubeLoader. It is **not** an independent **script type**.

When you write scripts inside `kubejs/common_scripts`, these script files are actually loaded independently in the `startup`, `server`, and `client` script environments—exactly as if you had placed identical script files directly into each of those respective folders (`startup_scripts/`, `server_scripts/`, `client_scripts/`). Their load order and scope behave identically to native scripts located in those directories.

For example: If you create a file named `Functions.js` inside `common_scripts`, it is effectively equivalent to having created a `Functions.js` file in each of the `startup_scripts/`, `server_scripts/`, and `client_scripts/` folders, with identical loading behavior and execution context.

## Comments / Annotations
Because of the existence of Common Scripts, KubeLoader introduces a new comment-based annotation (multiple annotations can be used together) to control on which sides a script should be loaded.

By default—when no annotations are present—the script will be loaded on all three sides: `startup`, `server`, and `client`. However, if any annotation is specified, the loading sides are determined exclusively by those annotations.

Examples:

```javascript
//side:client
//side:server
// This script will be loaded only on the client and server sides.
```

```javascript
//side:-client
// This script will NOT be loaded on the client side.
```