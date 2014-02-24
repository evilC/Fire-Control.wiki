### Main tab
![alt text](http://evilc.com/files/ahk/mwo/firectrl/firectrl_m.png "The Main Tab")

The main tab is where you configure the various features of FC

##### Fire Sequence
This is used to configure the *Fire Timing* feature.

A comma separated list of weapon groups to fire.

When the user holds the key bound to the *Fire* action in the *Bindings* tab, this sequence of keys will be sent at the rate specified in the *Fire Rate* box.

For example, in these images, when the user holds the *Right Mouse Button*, the buttons `3` `4` will be sent at a rate of 500 milliseconds.

##### Fire Rate
This is used to configure the *Fire Timing* feature.
The speed at which the *Fire Sequence* is sent (in milliseconds).

For example, in these images, when the user holds the *Right Mouse Button*, the buttons *3* *4* will be sent at a rate of `500` milliseconds.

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
Please be aware that when using this function, the toggle status may become out of sync if you open the chat box or map in game, or power down.

Simply tapping the button twice will get it back in sync.
```
##### Limit fire rate to specified rate (Stop 'Over-Clicking')
This is used with the *Fire Timing* feature.

If you release the button bound to the *Fire* action and click it again quicker than the rate specified in the *Fire Rate* box, this function will delay the shot until the specified delay has elapsed.

This is useful with UACs to stop them jamming, and is also useful with LRMs and such that require a specific timing to maintain a constant stream.

##### Scroll Lock indicates status of
You can use this setting to have the Scroll Lock light on your keyboard reflect the state of the various toggles.

```
Please be aware that this actually changes the status of Scroll Lock.
```
Some programs (eg SweetFX) use the status of Scroll Lock to toggle functionality, and this can interfere.

If you are having problems, try setting this option to *None*


##### MWO Jump Jet key
This is used to configure the *Jump Jet Spam* feature.
If you change the *Jump Jet* binding in MWO from the default of *Space*, you will need to configure this to use this feature.
Keys are AHK key names - http://ahkscript.org/docs/KeyList.htm

This feature will give you a hotkey that will spam the jump jets quickly. Useful for climbing hills.

##### Jump Jet Spam Rate
When using the *Jump Jet Spam* Feature, the speed at which the Jump Jets are spammed (in milliseconds).

---

![alt text](http://evilc.com/files/ahk/mwo/firectrl/firectrl_b.png "The Bindings Tab")

---
![alt text](http://evilc.com/files/ahk/mwo/firectrl/firectrl_p.png "The Profile Tab")
