_**This page references features which are not included in the latest release of Blish HUD and are still in development.**_

# Details

Pathing activators allow you to conditionally enable or disable a marker/trail's behavior.  Activators are applied by appending a behavior attribute with `*-when`/`*-whenAny`, `*-whenAll`, or `*-whenNot`/`*-whenNone`.

For example, the following activator will only apply to the "bounce" behavior and will enable the behavior when the player is within 5 units from the marker:  
`bounce-when="inradius(5)"`

Multiple activators can be applied to a single behavior by separating each activator with a `,` like in the following:  
`text-when="inradius(5),time(night)"`

Activator declarations accept parameters that are documented and are in strict positions.  In some cases, parameters will be optional or will have a default value.  If you would like to pass an argument that is after one that you would like to leave alone, you can skip it by providing no value:  
`show-when="level(,44)"` (level activator has a default minimum value of 0)  
`show-when="inradius(5,)"` _**or**_  
`show-when="inradius(5)"` (second parameter determines if it is the radius from the player or the radius from the player's camera).

## Activator Types

### `*-when`/`*-whenAll`

When all of the supplied activators are active, the target behavior will be activated.  Both types will do the same thing, `*-whenAll` just makes it more clear the intent when specifying multiple activators.

`bounce-whenAll="inradius(5),time(night)"` will bounce the marker when the player is within 5 units of the marker **and** it is currently night time in game.

### `*-whenAny`

Activates the target behavior if any of the supplied activators are active.  

`bounce-when="inradius(5),time(day)"` will bounce the marker when the player is within 5 units of the marker **or** it is day time in game.

### `*-whenNot`/`*-whenNone`

When none of the supplied activators are active, the target behavior will be activated.  Both types will do the same thing, `*-whenNone` just makes it more clear the intent when specifying multiple activators.

## Built-in Activators

### Always()
Always activated. On most behaviors this is the default.

### Once()
Activates the behavior once and then removes the behavior from the marker/trail.

### InRadius(radius, fromTarget)
Activates when the [_fromTarget_] is within [_radius_] units from the marker.

Parameter | Description | Accepted Values | Default Value
-- | -- | -- | --
radius | The radius that the `fromTarget` will activate the activator if it is within. | _float_ | 5.00  
fromTarget | The position the distance is determined from. | player, camera | player

### OnMount(mount)
_**Requires the [arcdps service](https://github.com/blish-hud/arcdps-bhud/releases) to be enabled!**_  
Activates when the player is currently riding the specified [_mount_].  If no [_mount_] is specified, any mount will activate the activator.

Parameter | Description | Accepted Values | Default Value
-- | -- | -- | --
mount | The mount that will activate the activator. | any, raptor, springer, skimmer, jackal, griffon, rollerbeetle, warclaw, skyscale, none | any

### IsCommander()
Activates when the player has their commander tag on.

### Time(timeOfDay)
Activates at the specified [time of day](https://wiki.guildwars2.com/wiki/Day_and_night).

Parameter | Description | Accepted Values | Default Value
-- | -- | -- | --
timeOfDay | The named time range to activate during. | dawn, day, dusk, night | _none - required_