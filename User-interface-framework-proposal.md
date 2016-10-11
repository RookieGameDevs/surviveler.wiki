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

## UI items

This is *still* a **work in progress**.

We will have a set of basic items, the user is going to compose them to
create the UI.

* **Item**: the abstract base class for all the items (defines the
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

## Imperative definition and instantiation of items

Example of imperative definition of Button, and instantiation.

```python
class Button(Item):
    """Button item class.

    A simple button with colored background a text.
    """

    def __init__(
            self,
            parent=None, position=None, size=None, anchor=None, margin=None,
            background=None, font=None, color=None, text=''):
        """Constructor.

        FIXME: find a proper way to define fonts.

        :param parent: The parent item
        :type parent: :class:`ui.item.Item`

        :param position: The item position relative to the parent
        :type position: :class:`tuple`

        :param size: The position width and height
        :type size: :class:`tuple`

        :param anchor: The item anchor override
        :type anchor: :class:`ui.item.Anchor`

        :param margin: The item margin override
        :type margin: :class:`ui.item.Margin`

        :param background: The background color
        :type background: :class:`tuple`

        :param font: The text font
        :type font: :class:`str`

        :param color: The text color
        :type color: :class:`tuple`

        :param text: The text
        :type text: :class:`str`
        """
        super().__init__(parent, position, size, anchor, margin)

        # We are setting the fill anchor, so that the child item will fill the
        # parent one.
        self.add_child(
            'background',
            Rect(self, background=background, anchor=Anchor.fill()),
            # The color property of the child Rect instance is bound to the
            # background property of the Button instance.
            background='color')

        # We are setting the fill anchor, so that the child item will fill the
        # parent one.
        self.add_child(
            'label',
            Text(self, font=font, color=color, text=text, anchor=Anchor.fill()),
            # The font, color and text properties of the child Text instance are
            # bound to the font, color and text properties of the Button
            # instance.
            font='font', color='color', text='text')

    def update(self, dt):
        """Button update method.

        NOTE: this is a noop

        :param dt: The time delta since last update (in seconds)
        :type dt: :class:`float`
        """
        pass

# Here btn is a rect button with a green text saying "Button text" on it,
# filling the whole screen.
btn = Button(
    background=(255, 0, 0),
    font=REPRESENTATION_TO_BE_DEFINED,
    color=(0, 255, 0),
    text='Button text')

# We can access (in read/write or read-only, depending on the original
# definition) to the properties of the child items directly, thanks to property
# binding.
print(btn.font)
btn.background = (0, 255, 0)
btn.color = (0, 0, 255)
```

## UI resource format

### Outdated: better to rethink the format after prototyping the imperative definition of ui

A generic ui resource is going to work like all the resources we have right now.
Few considerations:

 1. Items are built by composition.
 1. Child items can be both reference to other resources, or defined
    inline.
 1. While defining the anchor, we can refer to a generic *sibling*, in this case
    the sibling defined just before the current widget is used. In case thera
    are not yet sibilings defined, the parent is used. **ORDER MATTERS**.

## Dynamic import of widget implementations

In order to change the behavior of a widget we should provide a simple way to
add plugins that could be loaded at runtime. The implementation of the widget
should be declared into the ui resource.

## Optional support for modding

This is *still* **to be defined**.