0.2.1
-----

Extends documentation. Functionally identical to 0.2.0.

0.2.0
-----

Breaking changes:

- Removes `.placeholders` & `.setPlaceholders()` from `Renderable`. It was used internally by candystore, so it's unlikely that this will actually break your code.
- Renames `Template` to `HandlebarsTemplate`, and changes some of its methods. Migration:
    - Replace `shoeshine.Template` with `shoeshine.HandlebarsTemplate`
    - Replace `.toTemplate` with `.toHandlebarsTemplate`
    - Replace `.fillPlaceholders` with `.setContent`
    - Replace `.fillPlaceholder('ph', content)` (singular) calls with: `.setContent({ph: content})`

Other changes:

- Introduces `MarkupTemplate`, for container-based templates.
- Refactors markup generation mechanism in `Renderable` and hence `Widget` to (optionally) rely on a static `.contentTemplate` property, which is expected to be a `MarkupTemplate` instance, so implementing / overriding `.contentMarkup` is no longer necessary, though it would still work.

0.1.25 - 0.1.26
---------------

Identical to previous version.

0.1.24
------

Various fixes.

0.1.23
------

Changes default widget markup to child widgets' markup instead of empty string.

0.1.21 - 0.1.22
--------------

Various fixes

0.1.19 - 0.1.20
---------------

Prepares `shoeshine` for back-end use.

0.1.18
------

Fixes child addition in `Progenitor`. With this change, when adding a child to a parent, it is removed from any other parent it was previously added to.

0.1.17
------

Sets `eventSpace` individually on each widget instance rather than setting it on the class. This is to avoid circular dependencies when resolving the class' `postpone`.

0.1.16
------

Adds root path for widget events. From now on you may capture widget events globally:

- on `widget>attached` for events triggered in widgets added to the hierarchy
- on `widget>detached` for events triggered in widgets not in the hierarchy
- on `widget` for all widget events triggered

0.1.15
------

- Adds `troop` 0.8.0 as optional dependency (in conjunction with 0.7.x).
- Various fixes.

0.1.14
------

Fixes WidgetEvent surrogate.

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
