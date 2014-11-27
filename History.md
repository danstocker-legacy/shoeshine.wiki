0.1.13
------

Adds `.reRenderContents()` to `Renderable` and `Widget`, to replace the `Renderable`'s DOM's contents without replacing the main element.

0.1.12
------

- `Renderable.setInlineStyle()` accepts `undefined` as argument to remove style.
- Removing `style` or `class` attribute from a `Renderable` also clears the corresponding collections. Clearing the `class` attribute will remove auto-assigned attributes as well. Use this feature with caution.

0.1.11
------

- Adds events to be triggered on widget addition and removal.
    - `shoeshine.Widget.EVENT_CHILD_ADD`
    - `shoeshine.Widget.EVENT_CHILD_REMOVE`
    - Payload: `{childWidget: widgetAddedOrRemoved}`
- Fixes setting CSS class names in `Widget.setChildName()`.
- Fixes rendering last child widget.

0.1.10
------

Documentation, various fixes and improvements.

0.1.9
-----

IE9 related fixes.

0.1.8
-----

Fixes root widget removal.

0.1.7
-----

Fixes root widget removal.

0.1.6
-----

Adds conversion from `Element` to `Widget`.

0.1.5
-----

- Fixes widget removal from parent.
- Various improvements and fixes.

0.1.4
-----

Fixes `Event` to `Widget` conversion.

0.1.3
-----

Various fixes.
