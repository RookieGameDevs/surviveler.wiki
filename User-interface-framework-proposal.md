# UI super-simple framework proposal

## Abstract

We need a simple and easy to use ui framework that would work on top of our
rendering engine. Typical use cases are:

 1. game menu
 1. avatar + health bar
 1. class-specific stuff (buildings for engineers...)
 1. interaction with in-game objects (computers, posters...)

## Main idea

We will have a single ui container that will handle the whole ui (**single
global ui**). The ui is used to keep track of the widgets that are actually
displayed. Click picking, widget creation and updates are its main concern.

## The UI tree

The UI class is going to be the container of the whole user interface. It's not
a widget, but will implicitly build a window during it's construction. The
window is going to be the root widget of the ui tree. While it's possible to
create multiple windows, my idea is that we will need only one, that will cover
the whole space on the viewport.

After the window we will have complex widgets that are just composition of more
simple widgets. Being them resources they are going to be cached and never
re-created.

If the renderer, or the game package will expose a simple wrapper around
textured rectangles, the ui framework will be generic and can be redistributed
for fun and profit.

## UI components

This is *still* a **work in progress**.

We will have a set of basic components, the user is going to compose them to
create the UI.

* **Item**: the abstract base class for all the components (defines the
  geometry)
  * **Rect**: a rectangle item (defines a background color)
  * **Text**: just a simple text objects (defines the font, text size and color)
  * **Image**: a simple image

Examples:

* **Avatar**: just a simple **Image**.
* **Button**: **Rect** containing a **Text**. The whole **Rect** will trigger an
  event when clicked.
* **HealthBar**: **Rect** with** with the foreground color to show the
  percentage of health.
* **Timer**: **Rect** containing a **Text** that changes accordingly to the
  business logic.

## Sizing and positioning

In order to keep things simple we are going to use either **relative positioning**
on the parent or anchors (only with parents and siblings, *qml-style*).
In my idea we won't need *rows*, *columns* or *grids*. We could make use of the
**positioners** with the same semantic they have in qml, but I would not like to
introduce them until we have a specific use case for them. We would need
*margins* with the same semantic they have in qml, either specific to a single
anchor or to all the anchors.

## Interaction handling

This is *still* a **work in progress**.

## UI resource format

### Outdated: better to rethink the format after prototyping the imperative definition of ui

A generic ui resource is going to work like all the resources we have right now.
Few considerations:

 1. A widget can be both a container of a group of widgets or a single widget.
 1. The widgets contained inside the the parent widget defined in the resource
 can be both pointers to other resources, or inline definitions of widgets.
 **NOTE**: in case of inline definitions we are not caching it anymore.
 1. While defining the anchor, we can refer to a generic *sibling*, in this case
 the sibling defined just before the current widget is used. In case no sibling
 are defined still, the parent is used. **ORDER MATTERS**.

### A (pretty stupid) example of complex widget definition


Note that no anchor is defined here, because this widget is supposed to be
reused.

```javascript
{
    "type": "ui.widgets.Timer",
    // Rect should be able to handle either a background color or an image
    "background": [255, 0, 0, 1],
    "foreground": [0, 255, 0, 1],
    "height": 20,
    "margin": 10,
    // Simply hours and minutes one next to the other
    "children": [
        {
            // This id can be used internally in the ui.widgets.Timer class to
            // set the appropriate value.
            "id": "hour",
            "type": "ui.widgets.Text",
            "text": "12",
            "anchor.hCenter": "parent.hCenter",
            "anchor.up": "parent.up",
            "anchor.left": "parent.left",
            "anchor.right": "parent.vCenter",
            "anchor.down": "parent.down"
            "font_size": 10,
            "margin": 5
        },
        {
            // This id can be used internally in the ui.widgets.Timer class to
            // set the appropriate value.
            "id": "minute",
            "type": "ui.widgets.Text",
            "text": "30",
            "anchor.hCenter": "parent.hCenter",
            "anchor.up": "parent.up",
            // The following is the same as parent.vCenter because it refers
            // to the previously defined sibling. In this specific case it could
            // also refer to the sibilng using it's widget-relative id:
            // hour.left
            "anchor.left": "sibling.left",
            "anchor.right": "parent.right",
            "anchor.down": "parent.down"
            "font_size": 10,
            "margin": 5
        }
    ]
}
```

### An example of a widget containing both inline definitions and references (with overrides)

```javascript
{
    "type": "ui.widgets.Rect",
    "background": [0, 0, 255, 1]
    "anchor": {
        "vCenter": "parent.vCenter",
        "hCenter": "parent.hCenter"
    },
    "width": 100,
    "height": 100,
    "children": [
        {
            "type": "ui.widgets.Rect",
            // Rect should be able to handle either a background color or an image
            "image": "/ui/images/header.png",
            "anchor.vCenter": "parent.vCenter",
            "anchor.hCenter": "parent.hCenter",
            "anchor.up": "parent.up",
            "anchor.left": "parent.left",
            "anchor.right": "parent.right",
            "height": 20,
            "margin": 10
        },
        {
            "type": "ui.widgets.Text",
            "text": "The award winning game",
            "anchor.vCenter": "parent.vCenter",
            "anchor.hCenter": "parent.hCenter",
            // Refers to the previously defined sibling
            "anchor.up": "sibling.down",
            "anchor.left": "parent.left",
            "anchor.right": "parent.right",
            "font_size": 16,
            "height": 20,
            "margin": 10
        },
        {
            "type": "ui.widgets.Button",
            "text": "Start new game",
            "anchor.vCenter": "parent.vCenter",
            "anchor.hCenter": "parent.hCenter",
            // Refers to the previously defined sibling
            "anchor.up": "sibling.down",
            "anchor.left": "parent.left",
            "anchor.right": "parent.right",
            "font_size": 10,
            "height": 20,
            "margin": 10
        },
        {
            // We are referencing a widget defined in its own resource
            "ref": "/ui/widgets/timer"
            // And here we add the positioning information.
            "anchor.vCenter": "parent.vCenter",
            "anchor.hCenter": "parent.hCenter",
            // Refers to the previously defined sibling
            "anchor.up": "sibling.up",
            "anchor.left": "parent.left",
            "anchor.right": "parent.right",
            // The data defined here is going to be used to override the data
            // defined in the widget resource.
        }
    ]
}
```

In this example the declared resource defines a widget of type Rect with both
width and height 100. It contains an image header, a text subtitle and a button:
all defined inline. Then there's the timer, right after the button.

## Dynamic import of widget implementations

In order to change the behavior of a widget we should provide a simple way to
add plugins that could be loaded at runtime. The implementation of the widget
should be declared into the ui resource.

## Optional support for modding

This is *still* **to be defined**.