Shoeshine Manual
================

Shoeshine implements a basic set of classes and traits for creating *widgets*.

Widgets are *stateful*, self-containing, *view-controller* objects. The purpose of the widget is to represent a user interface element’s appearance *and* behavior independently of the environment. This does not mean that widgets cannot behave differently in different environments, but in those cases it is the responsibility of the environment (usually parent widgets) to modify the widget as needed.

From a code point of view, widgets are subclasses of the troop-based class `shoeshine.Widget`. Widgets often make use of traits, modifying their behavior, or adding reusable features to them, such as `candystore.Disableabe` (for disabling and enabling widgets, in conjunction with `candystore.BinaryStateful`), `candystore.Highlightable` (for highlighting), `bookworm.EntityBound`, etc.

The figure below shows an inheritance chart of basic shoeshine widgets implemented in [candystore](https://github.com/danstocker/candystore).

![Candystore widgets](https://dl.dropboxusercontent.com/u/9258903/CodePristine/candystore-widgets-0.5.6.png)

Statefulness
------------

Widget classes, unlike DOM elements or jQuery plugins, operate independently from the presence of an actual user interface. (As a result of that, shoeshine offers isomorphic markup generation.)

It is the responsibility of each widget, to

- generate its own markup (view, or views) according to the current state
- inject its markup into the DOM (rendering)
- keep its DOM in sync with the state as the state changes
- update widget state (instance properties, child widgets, DOM) in response to
    - direct method calls (usually by parent widget)
    - events (DOM, widget, cache, etc.)

Markup
------

Every widget has markup, consisting at least of a main HTML tag (defaults to ‘div’), and optional contents. Markup contents break down to container elements and child widgets.

The main widget tag has programmatically alterable attributes. In fact, some of its attributes are automatically set
- the ID: unique identifier prefixed with “w”, eg. “w5”
- CSS classes: listing all classes and widget traits on the widget’s inheritance chain, eg. “Button” for instances of the class `candystore.Button`.

Other CSS classes, such as “widget-disabled” on the figure below, are delegated and maintained by certain traits. (Eg. `Highlightable`)

To define the widget’s markup, one has to

1. apply the necessary attributes, CSS classes, inline styles via the Widget API
2. and either
    - define a public static `.contentTemplate` property, and add child widgets to its containers, or,
    - override the `.contentMarkup()` method

### Through `.contentTemplate`

As of shoeshine 0.2.0, this is the preferred method for defining markup. The content template is expected to be an instance of `shoeshine.MarkupTemplate`, and added to the class as a public property.

    contentTemplate: [
         '<div class="arrow-container"></div>',
         '<span class="button-title-container"></span>'
    ].join('').toMarkupTemplate()

As described later in the templating section, child widgets that have their `containerCssClass` defined, will automatically find their way to the right containers. There is an option though to insert extra, non-widget markup in a container, by overriding `.contentMarkupAsTemplate`:

    contentMarkupAsTemplate: function () {
        return base.contentMarkupAsTemplate.call(this)
            .setContent({
                'button-title-container': "This is a button"
            });
    }

### Through `.contentMarkup()`

For bespoke widget markup, and to ensure backwards compatibility, you may still override `.contentMarkup()`. Beware though that in this case you also need to make sure that dynamic child addition (after render) either does not happen, or is managed from within the widget.

    contentMarkup: function () {
        return [
            '<div class="arrow-container"></div>',
            '<span class="button-title-container">',
            "This is a button",
            '</span>',
            '{{extra-button-content}}'
        ].join('');
    }

When you're overriding `.contentMarkup()`, you have the opportunity to fill in handlebars placeholders that were placed there by either the template or the base class' `.contentMarkup()`. More about that in the templating section.

Hierarchy
---------

Widgets arrange into a parent-children based hierarchy, much like the DOM they generate. Unlike the DOM, however, the widget hierarchy is a logical hierarchy, reflecting the relationship between functional units.

Parent-children relationships between widgets usually map to similar relationships in the DOM, although there are some exceptions. Popups, for instance, need to maintain a connection to the widget that created them, so that

- the parent may be notified of any events triggered in the Popup, and that
- the `Popup` may go through its own lifecycle (more about the widget lifecycle later in this chapter)

but they get to be rendered outside of the DOM of their parents (usually right under the `<body>` element).

### Encapsulation

For widgets to remain fully self-contained, the following rule must be observed at all times.

> **Widgets should be aware of only those associations that they themselves define.**

This limits a widget's freedom to:

- Controlling children through their APIs
- Listening to and triggering *widget events* on themselves
- Listening to data nodes that they have the key to
- Controlling model classes they have a key or reference to
- Listening to DOM events within their own UI element, excluding children’s DOM
- Listening to other global events where the widget maintains the relevant event paths throughout its life cycle

**In no circumstance should a widget access its parent or any other descendant other than its children directly.**

Lifecycle
---------

Widgets go through a life cycle. They get created, placed in the hierarchy, removed from the hierarchy, then cleaned up; with its state changing between stages.

![Widget lifecycle](https://dl.dropboxusercontent.com/u/9258903/CodePristine/widget-lifecycle.png)

### 1. Creation

A new widget instance is created, or an existing one fetched from the class’ instance registry. If it’s a new instance, the class’ `.init()` method will be called with the constructor arguments. Subclasses that override `.init()` must call the base method.

> **Method .init() is the place to**
>
> - initialize instance properties,
> - add non-volatile child widgets,
> - and subscribe to events that must be listened to throughout the entire lifespan of the widget

Widgets, right after being created, are usually given a name that identifies it in the context of the parent (`.setChildName()`), so that it can be accessed via `.getChild()` or `.getChildren()`.

**It is strongly encouraged to access child widgets only through .getChild() and .getChildren(), to avoid possible memory leaks.**

Using instance properties (eg. `this.popup` instead of `this.getChild(‘popup’)`) may only be justified when a widget changes its sub-hierarchy while being attached to a parent of its own. In which case, an instance-level reference to the child widget is necessary for re-attachment.

A great example for this is the popup (widgets that have the `candystore.Popup` trait), which is taken off the hierarchy when it closes and needs to be re-added before opening it.

    // adding popup as instance property in .init()
    this.popup = app.widgets.MyPopup.create();

    // ...closing popup
    this.popup.closePopup();

    // ...re-opening popup
    this.popup.addToParent(this).openPopup();

### 2. Attaching to parent

Each widget must be attached to a parent widget, or as a root widget to be part of the hierarchy. Once a widget was created, it may be attached by calling `.addToParent()` on itself, specifying the parent widget, or, .addChild() on the would be parent, passing itself as first argument. There is a second argument, a CSS class name specifying the element (or first of elements) within the DOM node of the parent, in which the widget will be rendered. This CSS class name is used only when the parent is already rendered at the time of attachment.

#### The `.afterAdd()` callback

When the framework has finished attaching the widget but it hasn’t yet come to render it, the callback method `.afterAdd()` will be invoked on the child widget. Subclasses that override `.afterAdd()` must call the base’ version of it.

> **Method .afterAdd() is the place to**
>
> - subscribing to widget events
> - binding to cache events, or any event that that’s only listened to while the widget is in the hierarchy
> - restore widget state after being detached

The following example does all the above:

- updates the widget’s state so that when it gets re-attached to the hierarchy it will reflect the underlying data or state (route, session, etc)
- subscribes to a widget event, so it will get notified when any of its descendants fire that event
- binds the widget to a cache node (assuming the widget has the `bookworm.EntityBound` trait), so whenever the model changes, the widget gets a chance to update its state


    afterAdd: function () {
        base.afterAdd.call(this); // must call base
        this._updateWidgetState();
        this.subscribeTo(candystore.Popup.EVENT_POPUP_OUTSIDE_CLICK, ‘onOutsideClick’);
        this.bindToChangeStrictlyOn(this.entityKey, ‘onFieldChange’);
    }

### 3. Rendering

After the widget’s been placed in the hierarchy, it will be rendered by the framework, under its parent’s DOM node, or, when specified, within the first element matching the CSS class provided on attachment.

A widget’s markup consists of two parts:

1. the enclosing tag is generated automatically based on the current state (printed in red in the example below), containing:
    1. the widget ID as ID attribute (`w37`)
    2. the widget’s class names (including names of base classes and traits) as CSS class (`Button Widget Disableable`”)
    3. the widget’s widget name as CSS class (`right-button`)
    4. any custom CSS class (`arrow-right`)
    5. any custom style (`style=”left: 0”`)
    6. any custom attribute
2. the inner markup defined by the user either in `.contentTemplate` and child widgets' markup, or the `.contentMarkup()` method override.


    <span class="arrow-right right-button Button Widget Disableable widget-enabled" id="w37" style="left: 0">
        <div class="arrow-content"></div>
        <span class="button-title">OK</span>
    </span>

Any widget’s current markup may be obtained via calling .toString() on it. Which means, implicit type conversions will yield the markup in any operation that expects a string, and is passed widget, eg. `Array.prototype.join()`.

#### Overriding `.contentMarkup()`

Normally, you rely on `.contentTemplate` and child widgets, so the widget markup will be constructed automatically, and you needn't bother with `.contentMarkup()` at all. But in case you need bespoke markup for a given widget, because it either does not define a `.contentTemplate`, or has to deviate from it for some reason, you may still override `.contentMarkup()` to define the widget's content. Whenever you choose to do this, there are a number of things to consider.

**Markup of child widgets must be included explicitly in the return value when overriding `.contentMarkup()`.**

**The markup is a snapshot of the widget’s current state. Therefore .contentMarkup() must stay away from changing the widget’s state.** (Including, but not limited to: adding/removing children, updating properties, or direct DOM manipulation.) It can however (and should in order to function properly), access widget instance properties and cache nodes to generate the correct string.

The example below illustrates a typical `.contentMarkup()` method, as it includes

- an instance property, HTML escaped
- a cache field value, HTML escaped
- and the markup of a child widget (widgets’ `.toString()` method is overridden to return their full markup)


    contentMarkup: function () {
        return [
            this.stringProperty.toHtml(),
            String(this.fieldEntity.getValue()).toHtml(),
            ‘<div class=”some-child-container”>’,
                this.getChild(‘some-child’),
            ‘</div>’
        ].join(‘’)
    }

There are also reasons for using `Array.join` rather than string concatenation, as `Array.join` skips undefined elements. When a child widget to be included in the markup is not present, it will simply not appear in the markup. With concatenation, you’d get the string “undefined” without checking.

#### The `.afterRender()` callback

Right after generating the markup and adding it to the DOM, the framework will call `.afterRender()` on the widget. At this time the widget has its user interface rendered, and the corresponding element may be fetched through `.getElement()`. In fact, this is the only point in the widget’s life cycle where having a UI can be taken for granted.

> **Method `.afterRender()` is the place to**
>
> - subscribe to instance-level DOM events
> - perform operations on the widget’s UI that cannot be achieved from markup

The following example binds the widget to DOM events, and performs some animation on the widget.

    init: function () {
        //..
        this.elevateMethod(‘onClick’); // binds onClick to instance
    },
    //..
    afterRender: function () {
        base.afterRender.call(this);
        $(this.getElement())
            .on(‘click’, this.onClick)
            .animate(‘top’, -10);
    }

### 4. Active UI stage

From the time a widget’s been rendered, until having it removed from the hierarchy, it is ready to intercept

- DOM events from the user interface,
- widget events from its children,
- data events from the cache
- other custom events

In most cases, all instances of a widget class handle DOM events the same way. To this end, the trait `shoeshine.JqueryWidget` provides an API to subscribe to DOM events on the class level. Simply call `.on()` on your widget class, in a similar manner to jQuery, passing three arguments:

1. event name, eg. “click”
2. single selector relative to the widget; if more selectors are specified though, each will be treated as global
3. name of the method to be invoked

When the subscribed event fires, the specified method will be called, with the same arguments that the jQuery event handler would receive, but with the context set to the widget instance. Note that since class-level subscription uses delegated events, the order in which handlers will be called cannot be determined.

The example below subscribes the widget to any click event triggered within the widget.

    var self = fw.widgets.Widget.extend(‘MyWidget’);
    MyClass = self
        .addMethods({
            //...
            onClick: function () {
                // `this` will refer to instance
            }
        });

    self.on(‘click’, ‘’, ‘onClick’);

### 5. Detaching from parent and the `.afterRemove()` callback

Widget events are automatically unsubscribed from by the framework.

> **Method .afterRemove() is the place to**
>
> - unsubscribe from instance-level DOM events
> - unbind from cache events
> - reset the widget state (optionally)

### 6. Final cleanup

Widget instances, as any other JavaScript object, gets garbage collected some time after all references to it have been released. As a result, we have no control over the destruction of our instances the same way we do over their creation.

There is a possibility however to prepare instances for garbage collection, and mimic the behavior of a destructor, but only in the case of memoized classes. Memoized classes maintain an instance registry, which may be cleared by the application via `.clearInstanceRegistry()`. In the majority of cases it is the instance registry that holds the last reference to the instance, and so we can do whatever is necessary to clean up all instances of the class in its override. Even if the instance registry’s reference is not the last one, cleanup is expected to be done before releasing all instance references, such as logout.

**In the .init() of non-memoized classes, there shouldn’t be any event subscriptions or other operations that affect global objects. In memoized classes, such operations must be counter-acted in .clearInstanceRegistry().**

Templating
----------

Shoeshine supports two kinds of templating.

- Container-based templating for XML markup
- General placeholder-based templating, and

### Container-based templating

As of shoeshine 0.2.0, container-based templating is the preferred way of giving structure to widgets' markup. The advantages of this kind of templating is that:

- It's just markup, no templating language is required.
- Performs well, as templates are pre-processed.
- *Encourages widget composition* as opposed to re-implementing the same or similar functionality in different widgets.

In a general case, a widget has one public static property `.contentTemplate`, which defines the content's structure, and is an instance of `shoeshine.MarkupTemplate`. There may be deviations from this, for instance when a widget needs to switch between templates in runtime, but fundamentally even those are processed the same way: eventually the widget is (re-)rendered based on an instance-level `.contentTemplate` property.

The template may be very simple, or very complex. The point is, that it is not supposed to contain anything dynamic, as dynamic content are implemented by the child widgets. The template is a set of containers, potentially nested, so the widget may identify which child widget goes into which one, based on the CSS classes of these containers.

    contentTemplate: [
         '<div class="arrow-container"></div>',
         '<span class="button-title-container"></span>'
    ].join('').toMarkupTemplate()

As suggested before in the "Markup generation" section, child widgets, based on their `.containerCssClass` property, will find their way to the correct containers, in the order of their `.childName` property, at rendering, as well as at dynamic addition. Child widgets that don't have a `.containerCssClass` set, will be rendered as the child of the parent widget's DOM element.

    namespace.ArrowWidget.create()
        .setChildName('B') // will be rendered or added after child 'A'
        .setContainerCssClass('arrow-container')
        .addToParent(this);

    namespace.ArrowWidget.create()
        .setChildName('A') // will be rendered or added before child 'B'
        .setContainerCssClass('arrow-container')
        .addToParent(this);

Normally, the template and widget composition should be enough to construct new widgets. However, it may be necessary to add custom markup to any of the containers, say, because the custom markup can't be incorporated into the template, nor can it (or is not economical to) be implemented as a separate widget. When that is the case, overriding `.contentMarkupAsTemplate()` is the solution.

    contentMarkupAsTemplate: function () {
        return base.contentMarkupAsTemplate.call(this)
            .setContent({
                'button-title-container': "This is a button"
            });
    }

### Placeholder-based templating

Originally the only kind of templating offered by shoeshine, the now obsolete placeholder-based templating may still be of use in special cases. Simply convert the template string to an instance of `shoeshine.HandlebarsTemplate`, and set the placeholder content.

    ‘Hello {{name}}!’.toHandlebarsTemplate()
        .setContent({name: “John”}) // returns “Hello John!”

This is a suitable solution when a widget and its subclass both override `.contentMarkup()`, and the subclass needs to alter the base's result. The subclass treats the base's (or a trait's) content markup as a template, and fills it with its custom content, which by the way could contain further placeholders for *its* subclasses to define.

    contentMarkup: function () {
        return base.contentMarkup.call(this).toHandlebarsTemplate()
            .setContent({name: “{{first-name}} {{last-name}}”});
    }

It’s also a common practice to put the placeholder back while filling it, so the next subclass may expect the same placeholder to still be there.

    contentMarkup: function () {
        return base.contentMarkup.call(this).toHandlebarsTemplate()
            .setContent({‘more-content’: “Hello World! {{more-content}}”});
    }

On rendering, all remaining placeholders will be replaced with an empty string.

Widget collections
------------------

Widget collections make use of the *specified collection* feature of [sntls](https://github.com/danstocker/sntls), endowing `Collection` instances with the Widget API, so both collection methods, and widget methods may be called on them.

Any array of widgets might be converted to a `WidgetCollection` as:

    [widget1, widget2].toWidgetCollection()

From then on, widget collection can be treated as single widgets.

One frequently used example of `WidgetCollection` is the `children` property of any widget. Note that operations performed on Collections that also return a Collection do not change the class, ie. filtering a `WidgetCollection` will return a filtered `WidgetCollection`.

Widget events
-------------

In accordance with the encapsulation rule that *widgets should only be aware of associations that they define*, in order for widgets to be notified of events occurring in descendants, those descendants should trigger *widget events*, which can be listened to by the parent widget on itself.

**In practical terms, a widget’s job is to listen to events, and in response to those, either change the state of its own or its children’s, and/or trigger widget event(s) when finished.**

For example, when a `Button` widget registers a ‘click’ DOM event, all it’s supposed to do is trigger a widget event

- specifying a meaningful event name
- adding the UI event as original event
- specifying some payload, eg. some aspect of the original event

![Channeling event](https://dl.dropboxusercontent.com/u/9258903/CodePristine/event-channeling.png)

To channel a UI event into a widget event, in the `Button` widget class’ definition:

    EVENT_BUTTON_CLICK: 'button-click'
    // ...
    onClick: function (event) {
        this
            .setNextOriginalEvent(event)
            .triggerSync(this.EVENT_BUTTON_CLICK)
            .clearNextOriginalEvent();
    }

To listen to this event, one only needs to set up an event subscription in the parent widget’s .afterAdd() method.

    afterAdd: function () {
        base.afterAdd.call(this);
        this.subscribeTo(candystore.Button.EVENT_BUTTON_CLICK, ‘onButtonClick’);
    },
    onButtonClick: function () {
        console.log(“button widget clicked”);
    }

Server-side rendering
---------------------

The architecture of shoeshine allows rendering widgets, including entire pages on the server, without having to rely on additional tools, such as [PhantomJS](http://phantomjs.org/), or external snapshot services.

Widgets' states are independent from the DOM by design, hence both manipulation and markup generation is possible in the absence of the `window` object.

Obtaining a widget's markup is as easy as `widget.toString()`, or `'' + widget`. The root widget is always accessible as `shoeshine.Widget.rootWidget`, so the following code

    shoeshine.Widget.rootWidget.toString()

will always yield the entire contents of the page.

The library [candystore](https://github.com/danstocker/candystore) for instance, which implements a set of common widgets and tools based on shoeshine, introduces `DocumentBody`, a singleton that, albeit not a widget, is a `Renderable`, and thus offers the same rendering API as `Widget`. Through `DocumentBody`, the entire `<body>` tag may be obtained, with attributes delegated and maintained by other widgets on the page.

> **To prepare your code for server-side use, make sure**
>
> - to protect direct DOM manipulation by checking `window` or `document`
> - all asynchronous processes (loading files, API calls) finish before returning the markup in the response
> - you deal with the full HTML template, as the above only gets you the root widget or the body

Best practices
--------------

### Managing volatile child widgets

Widgets usually have a fix structure of children. When they don’t, it’s either because

1. we need to switch between adding and removing the child based on some condition
2. the child widget’s presence is bound to the presence of a cache field or collection item

The first case is more straightforward  to handle. We create the widget and set it as an instance property in the widget’s init(), and when the conditions are met or failed, we add or remove the widget using the instance property. **It’s worth noting that in no other case should child widgets be stored as properties.**

    init: function () {
        // ...
        this.volatileWidget = widgets.SomeWidget.create();
    },
    // ..
    someMethod: function () {
        if (someCondition) {
            this.volatileWidget.addToParent(this);
        } else {
            this.volatileWidget.removeFromParent();
        }
    }

In the second case, we need to consider how the underlying data is expected to behave. Usually when the widget is added to the hierarchy, we try to update the volatile widgets, and at the same time, bind handlers to the corresponding data changes that will do the same. For example:

    _updateVolatileWidgets: function () {
        this.getSomeData() // returns collection
            .mapValues(function (itemData) {
                return SomeWidget.create(itemData);
            })
            .callOnEachItem(‘addToParent’, this);
    },
    // ...
    afterAdd: function () {
        // ...
        this._updateVolatileWidgets();
        this.bindToChangeStrictlyOn(this.documentKey, ‘onDocumentReplace’);
    },
    // ...
    onDocumentReplace: function () {
        this._updateVolatileWidgets();
    }

### Complex widget binding

Data binding, especially in widgets, can turn out to be quite complex, as widgets might need to listen to data changes outside the purview of the key(s) it's identified with. Sometimes, there's a document reference in the widget's relevant data node, and so it needs to listen to the changes of the referred document in addition to its own.

- Bind to keys in `.afterAdd()` that are available in `.init()`.
- In your method that is depending on cache nodes, check whether the data is there.
- If it is, perform the intended operation.
- If it's not,
    - and key is already bound, do nothing (no else branch). Call the method you're in from the handler method bound to that key.
    - and key is not bound, eg. because it was not known in `.init()`, bind to that key. Make sure to call current method from bound handler, and to unbind from the key in `.afterRemove()`.

When a widget maintains more than a few such bindings, it's a clear indication that some parts of that widget should be broken out into separate widget classes, and added as children.

### Communicating with parent widgets

The framework provides the means to construct hierarchical structures of widgets, but does not impose rules on how those widgets communicate with each other.

It is generally understood, that an application’s maintainability largely depends on the separation of concerns among its components. In the case of widgets, this boils down to the following guidelines:

1. Widgets should only access or modify other widgets that they themselves created. This usually means first-level children, ie widgets should not “see” beyond their own children.
2. Widgets should never directly access, nor modify their parents. Instead, trigger meaningful events in the child, that might be responded to in the parent.
3. A generalization of point 2: whenever a widget is doing something, eg. through an event handler, after having done its job, trigger an event about it rather than continue doing something that might not be its responsibility. For instance, a Button widget, having captured and processed the click DOM event, should trigger a widget event.
4. Another generalization of point 2: make widgets independent of their context. For instance a button should not know of its specific purpose. Even the widget’s appearance should be customizable by the context (parent widgets).

### Applying state changes to the DOM

There are two ways of reflecting the state changes of a widget in its DOM:

1. Re-rendering the widget, or
2. Modifying the DOM directly

The first option is arguably simpler to perform, however, among the several of its drawbacks, we find:

- Risk of memory leaks: rendering replaces the DOM, and any event handlers still holding a reference to the old DOM, will keep it in memory.
- Disrupted continuity of the DOM makes it extremely difficult to implement transitions and animations.

The second side steps the problems above, significantly decreasing the chance for memory leaks, and making transitions possible, but introduces a maintenance overhead as we now have to keep the DOM in sync with the widget state, for all widgets, in both directions.

Most of the extra effort may be reduced however, if the DOM manipulation is deferred to basic widgets, each implementing something very simple, like displaying a label, input field, or button. This way more complex widgets will be freed from the burden of having to keep their state and DOM in sync. As an effect, option 2 is preferred unless the DOM cannot be kept in sync with the state (eg. the widget is an irregular ad-hoc widget, like a form with hidden elements for POST-ing classic form data).

See the library [candystore](https://github.com/danstocker/candystore) for examples of reusable basic widgets.

### Deferred widget creation

Widgets may create child widgets in the following ways:

- Fixed: The parent widget instantiates a specific widget class. Subclasses of the parent may instantiate subclasses of the child, provided that fitting surrogates are in place.
- Deferred: The parent implements child spawner methods, and calls those to instantiate child widgets. Subclasses of the parent may override the spawners to instantiate different child classes. Spawner methods receive as arguments sufficient information to instantiate the child. (For example: an item key in case of data-bound lists, or a name field key in case of a widget that displays a person document.)

When subclasses are not expected to change the children’s type, spawners should not be used.

**Example**

    //...
    
    /**
     * @ignore
     */
    init: function () {
        //...
    
        /**
         * @type {candystore.Label}
         */
        this.warningLabel = candystore.Label.create()
            .setChildName('field-warning');
    
        this.spawnInputWidget()
            .setChildName('field-input')
            .addToParent(this);
    },
    
    //...
    
    /**
     * @returns {candystore.Input}
     */
    spawnInputWidget: function () {
        return candystore.Input.create(this.inputType);
    },
    
    //...

### Bulk widget addition

When generating child widgets in bulk (eg. for a list, or grid), make sure that

- Child widgets are fully initialized in their `.init()` (eg. adding further child widgets), and that the data on which they are based is available.
- Child widgets are not rendered one by one, but in one go. To do that,
    - Add children via `shoeshine.Progenitor.addToParent.call(child, parent)`, which will add the child without calling lifecycle methods and rendering
    - Re-render the parent widget after after all children have been added. (calling `.reRender()` or `.reRenderContent()`)

Adding child widgets in bulk is usually just for initialization time. The widget should still be able to handle adding/removing children individually.

### Data binding

The general approach to data binding is the following. When the widget is inserted into the hierarchy (ie. in .afterAdd()),

1. Attempt to perform the action(s) as if the data were present in the cache.
    1. Implement action as private method.
    2. Do not read data silently (via Entity.getSilentNode()), as this might just be what triggers loading of the missing data.
    3. Fail silently when the data was not there.
2. Bind to the entity key(s) the widget relies on.
    1. Use different callback handlers for each key, even if they perform the same actions. They may take a different course later.
    2. In the handlers, set the captured event as next original event on the current widget. Clear it when done processing the event. (Think about async.)
    3. Have handlers call the appropriate private methods.

And when the widget is removed from the hierarchy, unbind from relevant entity keys.

**Example**

    var base = candystore.Label,
        self = base.extend(className)
            .addTrait(bookworm.EntityBound)
            .addTrait(candystore.EntityWidget);

    /**
     * @name app.widgets.Badge.create
     * @function
     * @param {bookworm.FieldKey} fieldKey
     * @returns {app.widgets.Badge}
     */

    /**
     * @class
     * @extends candystore.Label
     * @extends bookworm.EntityBound
     * @extends candystore.EntityWidget
     */
    app.widgets.Badge = self
        .addPrivateMethods(/** @lends app.widgets.Badge# */{
            /** @private */
            _updateBadge: function () {
                this
                    .addCssClass(this.entityKey.fieldName)
                    .setLabelText(this.entityKey.toField().getValue());
            }
        })
        .addMethods(/** @lends app.widgets.Badge# */{
            /**
             * @param {bookworm.FieldKey} fieldKey
             * @ignore
             */
            init: function (fieldKey) {
                candystore.EntityWidget.init.call(this, fieldKey);
                base.init.call(this);
                bookworm.EntityBound.init.call(this);
            },

            /** @ignore */
            afterAdd: function () {
                base.afterAdd.call(this);
                this._updateBadge();
                this.bindToEntityNodeChange(this.entityKey, 'onFieldChange');
            },

            /** @ignore */
            afterRemove: function () {
                base.afterRemove.call(this);
                this.unbindAll();
            },

            /** @ignore */
            onFieldChange: function (event) {
                this.setNextOriginalEvent(event);
                this._updateBadge();
                this.clearNextOriginalEvent();
            }
        });

### DOM events

Responding to DOM events, with a few exceptions, should be via the use of the trait `shoeshine.JqueryWidget`. This trait adds the methods `.on()` and `.off()` to the host class, which work in a way very similar to jQuery’s corresponding methods, except that instead of a handler function, it expects a handler method name.

`JqueryWidget.on()` binds to events in a delegated way, so there’s no need for widget instances to subscribe individually. However, because of the delegated subscription, the order in which event handlers of different widgets get processed is not deterministic.

In certain cases, where we’re relying on event bubbling, eg. because a handler in a widget deeper in the hierarchy might stop propagation, DOM events must be bound on a per instance basis, in `.afterRender()`.
