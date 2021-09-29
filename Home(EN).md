Welcome to the TW5-CodeMirror-Enhanced wiki!

This plugin implements a framework on CodeMirror and uses some great features of TiddlyWiki to simplify the API usage. The homepage try to make you understand the framework structure.

## Framework Structure

![Framework Structure](https://raw.githubusercontent.com/Gk0Wk/TW5-CodeMirror-Enhanced/main/media/wiki/framework.svg)

The framework can be divided into four bottom-up layers.

* The bottom layer is the system layer of the original CodeMirror and TiddlyWiki.
* On top of the system layer, using some hacking means to build the core layer, which implements service management, text syntax parsing, syntax highlighting, and so on.
* Based on the various APIs provided by the core layer (especially the `ServiceManager` module), various editor service modules are registered, such as the auto-completion service module, the WYSIWYG service module, etc. These service modules in turn will provide a series of further APIs. the responsibility of the various service modules is to load and execute their respective extension plugins.
* Each service module provides a set of plug-in interface implementation specifications, anyone can follow the specification to write and register a plug-in of the service. These plug-ins form the fourth layer of the framework.

The following tiddler names auto-completion plug-in as an example of how the framework works.

The `src/addon/hint/hint-tw5-tiddler.js` plugin implements the interface specification of the service module `src/core/services/hint/RealtimeHint.ts` and registers it as a service by adding the `$:/CodeMirrorEnhanced/ RealtimeHint` tag to register as a plugin for this service module. When your Wiki loads, the framework will first load the `RealtimeHint` service module and do the initialization work. When some tiddler enters the editing state and instantiates a CodeMirror editor instance, `RealtimeHint` will enter the working state and, as you type each character, call all the registered plugins to get a list of complimentary suggestions, and pops up the complementary suggestions box, and renders the complementary suggestions preview box (on the right side of the complementary suggestions list box).

Later chapters explain in a hierarchy how each of these modules works, and how to create and register a service and plug-in.