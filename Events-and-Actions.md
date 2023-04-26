Events and actions are the main way anything happens in your game. This system is inspired by GameMaker Studio, as that is the commercial engine I'm the most familiar with.

Events are the cause, and actions are the effect. An object can have many events, and each event can trigger many actions. The formatting of the JSON within an object is pretty confusing, so just go look at the example. The goal for the future is to have an editor that will generate this stuff automatically.

<ins>**Events:**</ins>

collision: Triggers when this object collides with any other. Can only happen if physics is enabled on the object. Will trigger for both objects involved in the collision.

quit: Triggers when the OS wants the game to quit. On Windows that's clicking X on the window, on Linux that's SIGTERM. If you have no objects that use this event, by default nothing will happen. Should probably be paired with the "close" action to have expected behaviour.

key_*: Triggers if the key is being pressed. Will keep triggering if the key is held down. Currently only w, a, s, d, space and enter work.

mouse_*: Same as key but for mouse buttons. Currently only left and right work.

creation: Triggers when the spawn action is used on this object. Actions put here happen after the object is created.

destruction: Triggers when the destroy action is used on this object. Actions put here happen before the object is destroyed.

check_ui: WIP

leave: Triggers if the object leaves the window view.

<ins>**Actions:**</ins>