### General instructions
If you are unsure what something does, hover the mouse over it for ToolTips showing information about that item.

### Before you start
Make sure that in MWO, the 1-6 keys on the number strip above the letters are bound to fire weapon groups 1 to 6. It is recommended that you *DO NOT* use the Numpad keys.  

### Main tab
![alt text](https://raw.githubusercontent.com/evilC/Fire-Control/master/firectrl_m.png "The Main Tab")

The main tab is where you configure the various features of FC

##### Fire Sequence
This is used to configure the *Fire Timing* feature.

A comma separated list of weapon groups to fire.

When the user holds the key bound to the *Fire* action in the *Bindings* tab, this sequence of keys will be sent at the rate specified in the *Fire Rate* box.

For example, in these images, when the user holds the *Right Mouse Button*, the buttons `3` `4` will be sent at a rate of 500 milliseconds.
###### SubCommands:
In addition to weapon groups in the comma-separated list, you can use these commands:
* reset - Resets the sequence when the *Fire* button is released.

eg: `3,4,5,reset` To cause the *Fire Sequence* to always start with `3` when you press the *Fire* button.
* groupmode(key) - Toggles between sending *Fire Sequence* (At a rate specified by the *Fire Rate*) and `Key` (No Fire Timing, just holds and releases the key as you press and release the *Fire* button) when the *Fire Mode* hotkey is pressed.
The idea of this mode is to allow you to switch between "Chain Fire" and "Alpha" fire modes.

eg: `3,4,5,groupmode(2)` To toggle between sending `3,4,5` and `2` when *Fire Mode* is pressed.

* stagger(index, time) - Inserts a delay of `time` after the `index` shot in each fire.

eg: `3,4,5,stagger(1,10000)` - A fire sequence of `3,4,5`, but each time the button is pressed, after the `1`st shot, a delay of `10000`ms is inserted.

##### Fire Rate
This is used to configure the *Fire Timing* feature.
The speed at which the *Fire Sequence* is sent (in milliseconds).

For example, in these images, when the user holds the *Right Mouse Button*, the buttons *3* *4* will be sent at a rate of `500` milliseconds.

##### Send key up on Fire
If enabled, when you press the key bound to the Fire action, an up event is sent for that key.

This has the effect of stopping it from triggering actions in MWO.

For example, If the Fire action was bound to Right Mouse (RMB)...

OFF: When you press RMB, weapon group 2 will fire in addition to the Fire Sequence.

ON: When you press RMB, weapon group 2 will not fire, but the Fire Sequence will.

##### Limit fire rate to specified rate (Stop 'Over-Clicking')
This is used with the *Fire Timing* feature.

If you release the button bound to the *Fire* action and click it again quicker than the rate specified in the *Fire Rate* box, this function will delay the shot until the specified delay has elapsed.

This is useful with UACs to stop them jamming, and is also useful with LRMs and such that require a specific timing to maintain a constant stream.

##### Weapon Toggle Group
This is used to configure the *Weapon Toggle* feature.

Select the weapon group that you wish to toggle on or off from the drop-down list.
Whatever is bound to the *Weapon Group Toggle* action in the *Bindings* tab will toggle the weapon on or off.

#### Arm Lock Toggle key
This one is slightly more complicated, but very useful.

The "Arm Lock Toggle" binding in MWO (We will call this the "MWO Binding" in future to avoid confusion) is not **not really a toggle**.

You have to hold it to change the state of arm lock.

This function allows you to have a true toggle on the key of your choice.

To understand how this feature works, let us first make two definitions:

* The *FC Binding*: The key you use to trigger this function (Whatever you bound to the *Arm Lock Toggle* setting on the *Bindings* tab of Fire Control)
* The *MWO Binding*: The key you bound in MWO to *Arm Lock Toggle*.

The *FC Binding* and the *MWO Binding* must be **different**.
You will need to change your *MWO Binding* to one of the options in the *Arm Lock Toggle* dropdown (eg L).
Then, on the *Main* tab of FC, you set this *Arm Lock Toggle* option to the same as you set above (eg L).
Then you set your *FC Binding* to the key you normally would use in MWO for Arm Lock Toggle (ie Left Shift).

```
Please be aware that when using this function, the toggle status may become out of sync if:
1) You open the chat box or map in game.
2) You show the scoreboard.
3) Power down.

Simply tapping the button twice will get it back in sync.
```

##### Scroll Lock indicates status of
You can use this setting to have the Scroll Lock light on your keyboard reflect the state of the various toggles.

```
Please be aware that this actually changes the status of Scroll Lock.
Some programs (eg SweetFX) use the status of Scroll Lock to toggle functionality, and this can interfere.
If you are having problems, try setting this option to *None*
```

##### MWO Jump Jet key
This is used to configure the *Jump Jet Spam* feature.
If you change the *Jump Jet* binding in MWO from the default of *Space*, you will need to configure this to use this feature.
Keys are AHK key names - http://ahkscript.org/docs/KeyList.htm

This feature will give you a hotkey that will spam the jump jets quickly. Useful for climbing hills.

##### Jump Jet Spam Rate
When using the *Jump Jet Spam* Feature, the speed at which the Jump Jets are spammed (in milliseconds).

---
### Bindings tab
![alt text](https://raw.githubusercontent.com/evilC/Fire-Control/master/firectrl_b.png "The Bindings Tab")

This is where you set which keys you would like to use to trigger the various macro functions ("Actions").

If you do not wish to use a feature, leave the hotkey unbound.

To bind a hotkey, simply click the *Bind* button on that row, and then press the key (or mouse) combination that you wish to use.

To unbind a hotkey, click it's *Bind* button and hold *Escape*

###### Limit to Application
This stops the hotkeys from triggering in applications other than MWO.

You want this setting ON unless you are trying to test.

###### Wild Mode
Wild Mode lets your hotkeys work, even when extra modifiers (Ctrl, Alt, Shift, Win) are held.

For example, if you bound `F1` to an action, with *Wild Mode* off, if you were holding *Ctrl* while you hit `F1`, the action would not trigger. With *Wild Mode* on, it would.

##### Fire
Triggers the *Fire Timing* feature. Will send the contents of the *Fire Sequence* box at a rate of *Fire Rate*

##### Change Fire Rate
Hotkey to double the *Fire Rate*

##### Weapon Toggle
Hotkey to trigger *Weapon Toggle*.

##### Arm Lock Toggle
Hotkey to trigger *Arm Lock Toggle*

### Fire Mode Toggle
This binding turns on and off the *Group Mode* subcommand of the *Fire Sequence* box.

---
## Profiles tab
![alt text](https://raw.githubusercontent.com/evilC/Fire-Control/master/firectrl_p.png "The Profile Tab")

This is where you can configure profiles for Fire Control.

The contents of the *Main* and *Bindings* tabs are stored for each profile.

```
Note that it is advised that you make profiles for each *Weapon Loadout*, not each mech.

That way, you will be able to share profiles across similar mechs.

Also, when creating profiles for weapon loadouts, it is advised to list the weapon first, before the amount.

eg:
*AC2x3*, not *3xAC2*

This way, all AC2 configs will be listed together, as the profile list is sorted alphabetically.

```