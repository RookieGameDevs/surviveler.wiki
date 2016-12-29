# UI super-simple framework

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
create multiple windows, the idea is that we will need only one, that will cover
the whole space on the viewport.

After the window we will have complex widgets that are just composition of more
simple widgets. Being them resources they are going to be cached and never
re-created.

If the renderer, or the game package will expose a simple wrapper around
textured rectangles, the ui framework will be generic and can be redistributed
for fun and profit.

## UI items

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
* **HealthBar**: **Rect** with the foreground color to show the percentage of
  health.
* **Timer**: **Rect** containing a **Text** that changes accordingly to the
  business logic.

## Sizing and positioning

In order to keep things simple we are going to use either **relative positioning**
on the parent or anchors (only with parents and siblings, *qml-style*).
In my idea we won't need *rows*, *columns* or *grids*. We could make use of the
**positioners** with the same semantic they have in qml, but I would not like to
introduce them until we have a specific use case for them. We would need
*margins* with the same semantic they have in qml, either specific to a single
anchor or to all the anchors. Margins are applyied only to anchors.

## Interaction handling

The UI object exposes getters for functions to be called for event handling.
Each event handler will take different parameters (depending on the event they
are supposed to handle) and returns a bool: **True** in case the event needs to
stop the propagation or **False** in case the event should be propagated. It's
responsibility of the caller to take care of the propagation of the event after
that.

Actually the implemented functions are:

* **mouse_click_event_handler**: the returned event handler is a function that
  takes button, state and pos (type to be defined) and returns a bool.
* **mouse_move_event_handler**: the returned event handler is a function that
  takes pos as parameter and returns a bool.
* **key_press_event_handler**: the returned event handler is a function that
  takes key and state as parameters and returns a bool.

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
            Rect(self, background=background, anchor=Anchor.fill()))

        # We are setting the fill anchor, so that the child item will fill the
        # parent one.
        self.add_child(
            'label',
            Text(
              self, font=font, color=color, text=text,
              anchor=Anchor.fill(), margin=Margin.symmetric(10)))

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
```
