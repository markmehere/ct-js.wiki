My near-term wishlist for ct-js (from favourite to least favourite):

1. Editable text in the editor
2. Ability to build a user interface in the editor
3. Layers/z-index
4. Ability to add graphic primitives to the editor
5. External scripts (scripts that reside in the file system not project file)
6. Light-touch git support (init/commit only; so I can retrieve lost data)
7. Universal search-and-replace
8. Use Tauri instead of Electron [(liked this idea of FlipFloop's)](https://github.com/ct-js/ct-js/issues/379)
9. Hotspots on textures (so you can develop click-on-an-image adventure games)
10. Scripting (as in from an external program)
11. Modernise and simplify the code-base
12. Revised font and style editor (including allowing support for fonts downloaded in-game from Google Fonts)

### Approach to get there

My [enhanced previewing](https://github.com/ct-js/ct-js/pull/441) is a way to get to:

1. Light-touch git support (init/commit only; so I can retrieve lost data)
2. Universal search-and-replace

The following will are difficult but may come together:

1. Editable text in the editor
2. Ability to build a user interface in the editor
3. Ability to add graphic primitives to the editor

The following aren't too difficult but require a little thought:

1. Layers/z-index
2. External scripts (scripts that reside in the file system not project file)
3. Use Tauri instead of Electron [(liked this idea of FlipFloop's)](https://github.com/ct-js/ct-js/issues/379)
4. Hotspots on textures (so you can develop click-on-an-image adventure games)

The external scripting is low-priority and probably very far off. The modernising the code base will probably happen incrementally.