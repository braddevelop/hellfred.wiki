# API Contents
1. [Hellfuzz](#hellfuzz)
2. [Hellfire](#hellfire)
3. [Hellprompt](#hellprompt)

<a name="hellfuzz"/>

# Hellfuzz
## API Overview
### Methods
* init
* addSubscriber
* addSubscribers
* setQueryInterceptor
### Subscribers
* ChoiceHandler

## API Documentation
### Methods
#### init
| Hellfuzz        | init           |
| ------------- |-------------|
| Signature      | `init(keySpec)` |
| Description      | Initialises a Hellfuzz object, binding a hotkey spec to a configured [hs.chooser](https://www.hammerspoon.org/docs/hs.chooser.html) object      |
| Parameters | `keySpec` A table as specified in [hs.hotkey.bindSpec()](https://www.hammerspoon.org/docs/hs.hotkey.html#bindSpec)|

Example usage
```lua
hellfuzz.init({{'shift','cmd'},'h'})
-- or
hellfuzz.init({{''},'h'})
-- or
hellfuzz.init({{'⇧','⌘'},'h'})
-- or
hellfuzz.init({'alt,cmd','h'})
-- or
hellfuzz.init({'⇧⌘','h'})
```

#### addSubscriber
| Hellfuzz        | addSubscriber |
| ------------- |-------------|
| Signature      | `addSubscriber(subscriber)` |
| Description      | Registers a 'ChoiceHandler' object as a subscriber  |
| Parameters | `subscriber` A 'ChoiceHandler' object as specified in [ChoiceHandler](#)|

#### addSubscribers
| Hellfuzz        | addSubscribers |
| ------------- |-------------|
| Signature      | `addSubscribers(subscribers)` |
| Description      | Batch register 'ChoiceHandler' objects as subscribers  |
| Parameters | `subscribers` An array of 'ChoiceHandler' objects |
| Notes | Wraps [addSubscriber](#) |

#### setQueryInterceptor
| Hellfuzz        | setQueryInterceptor |
| ------------- |-------------|
| Signature      | `setQueryInterceptor(fn)` |
| Description      | Provide a function that is called every time the user's search input (query) changes.<br>On change, the query will be piped through this function.<br>It provides an opportunity for the search query string to be inspected before it is passed onto the fuzzy search algorithm.  |
| Parameters | `fn` A function that expects a string as an argument.<br><br>Each time the search query updates, it is passed to this function.<br>The function should return: <ul><li>Firstly, a string which is returned back to Hellfuzz to be used in the fuzzy search.</li><li>A second optional value of any datatype. This value is stored by Hellfuzz and ultimately passed back to the `callback` function of the selected 'ChoiceHandler' as metadata.</li></ul> |

Example usage
```lua
local inspectorFunc = function (query)
	local userMeta = somethingTheUserTyped(query)
	-- return the original query back to Hellfuzz, and the metadata that Hellfuzz will store ephemerally
	return query, userMeta
end

hellfuzz.setQueryInterceptor(inspectorFunc)
```

### Subscribers
#### ChoiceHandler
The structure of the configuration object that acts as a subscriber.
```lua
{
        choice,
        callback,
        nextChoicesFn,
        showInFirstChoiceSet,
}
```
| Key        | Value |
| ------------- |-------------|
| choice      | As specified in [hs.chooser.choices](https://www.hammerspoon.org/docs/hs.chooser.html#choices) |
| callback | A function that will be called if this choice is selected. It can expect two arguments, first the `ChoiceHandler.choice` object is passed back. Secondly, if it exists,  any meta generated from a [queryInterceptor] function |
| nextChoicesFn | Optional. A function that returns an array of ChoiceHandler objects. Overrides `callback`. Note: If defined then internally this `ChoiceHandler.choice.valid` will be set to `false` |
| showInFirstChoiceSet | Optional. Boolean. If `true`, this choice will show each time Hellfuzz opens. If omitted, assumed as `false`. |

Example usage
```lua
-- Simple usage

local openHackernoon = {
        choice = {
        	text = "Open Hackernoon"
	},
        callback = function(choice) hs.urlevent.openURL("https://hackernoon.com") end,
        showInFirstChoiceSet = true,
}

hellfuzz.addSubscriber(openHackernoon)
```

```lua
--- Example using `nextChoicesFn`

-- A function that returns a subset of choices. (nextChoicesFn)
local getLinks = function()
	return {
		-- Choice for Hackernoon
		{
			choice = { text = "Hackernoon" },
        	callback = function(choice) hs.urlevent.openURL("https://hackernoon.com") end,
		}
		-- Choice for TechCrunch
		{
			choice = { text = "TechCrunch" },
        	callback = function(choice) hs.urlevent.openURL("https://techcrunch.com") end,
		}
	}
end

local commonLinks = {
        choice = {
        	text = "Common Links",
		},
        callback = function(choice) hs.urlevent.openURL("https://hackernoon.com") end,
        nextChoicesFn = getLinks,
        showInFirstChoiceSet = true,
}

hellfuzz.addSubscriber(openHackernoon)
```
<a name="hellfire"/>

# Hellfire
## API Overview
### Methods
* init
* addSubscriber
* addSubscribers
* setMode
### Subscribers
* KeyfireHandler
###  Modes
* Hellfire Modes


## API Documentation
### Methods
#### init
| Hellfire        | init           |
| ------------- |-------------|
| Signature      | `init(keySpec)` |
| Description      | Initialises a Hellfire object |
| Parameters | `keySpec` A table as specified in [hs.hotkey.bindSpec()](https://www.hammerspoon.org/docs/hs.hotkey.html#bindSpec)|
| Notes | The `escape` key is a reserved key |

Example usage
```lua
hellfire.init({{'shift','cmd'},'h'})
-- or
hellfire.init({{''},'h'})
-- or
hellfire.init({{'⇧','⌘'},'h'})
-- or
hellfire.init({'alt,cmd','h'})
-- or
hellfire.init({'⇧⌘','h'})
```

#### addSubscriber
| Hellfire        | addSubscriber |
| ------------- |-------------|
| Signature      | `addSubscriber(subscriber)` |
| Description      | Registers a 'KeyfireHandler' object as a subscriber  |
| Parameters | `subscriber` A 'KeyfireHandler' object as specified in [KeyfireHandler](#)|

#### addSubscribers
| Hellfire        | addSubscribers |
| ------------- |-------------|
| Signature      | `addSubscribers(subscribers)` |
| Description      | Batch register 'KeyfireHandler' objects as subscribers  |
| Parameters | `subscribers` An array of 'KeyfireHandler' objects |
| Notes | Wraps [addSubscriber](#) |

#### setMode
| Hellfire        | setMode |
| ------------- |-------------|
| Signature      | `setMode(mode)` |
| Description      | Set the mode (context) that Hellfire is running  |
| Parameters | `mode` A configuration for a [Hellfire Mode](#) |


### Subscribers
#### KeyfireHandler
The structure of the configuration object that acts as a subscriber.
```lua
{
        trigger, -- An array of one or more strings.
        fireIfModeIs, -- Optional. A Hellfire Mode object.
        callback -- A function that will be called if `trigger` is fired.
}
```
| Key        | Value |
| ------------- |-------------|
| trigger      | An array of one or more strings. <br>Each string represents a key or keychord (a key with modifiers). <br>Keychords use the `+` symbol as a separator. <br>With keychords, the order of the modifier keys does not matter and as a convention they should preceed the letter that represents the non-modifier character. |
| fireIfModeIs | Optional. A Hellfire Mode object. If Hellfire is not in this mode when `trigger` is fired, the trigger is ignored. When nil is assigned, Hellfire's `ANY` mode is assigned|
| callback | A function that will be called if this `trigger` is fired. The function should expect a context object as an argument.<br> The context object contains the following properties:<br><ul> <li>`hellfire`: A reference to Hellfire for access to its methods.</li> <li>`mode`: The mode that Hellfire was in when the `trigger` fired.</li> <li>`trigger`: The `trigger` in the format configured in the KeyfireHandler.</li> <li>`triggerAsString`: The `trigger` reduced to a more readable string.</li> <li>`app`: The frontmost app that was in focus when the `trigger` fired.</li> <li>`window`: The frontmost window that was in focus when the `trigger` fired.</li> </ul> <br>The function can optionally return a table with the following properties:<ul><li>`exitAfterCallback`: Boolean. If `true`, Hellfire will stay open after the callback is called, ready for further triggers</li></ul> |

Example usage
```lua
-- Examples of KeyfireHandler trigger formats:
-- A single key trigger
trigger = {'h'}

-- A single keychord trigger
trigger = {'shift+x'}
-- or
trigger = {'cmd+x'}

-- A single keychord trigger with multiple modifiers
trigger = {'cmd+shift+x'}
-- or
trigger = {'alt+cmd+h'}

-- A sequence of keys and/or keychords
trigger = {'cmd+x','x'}
-- or
trigger = {'cmd+x','cmd+x'}
```

```lua
-- Example of a KeyfireHandler object.
-- If Hellfire is in 'Tech Mode', use `cmd` + `h` to open Hackernoon.com
local keyfireHandler = {
	trigger = {'cmd+h'},
	fireIfModeIs = { name = 'Tech Mode' },
	callback = function() hs.urlevent.openURL("https://hackernoon.com") end
}

hellfire.addSubscriber(keyfireHandler)
```
```lua
-- Example of a callback that will keep 
-- Hellfire open after it is triggered

local carryOnCallback = function()
	hs.alert('🤘')
	
	return { exitAfterCallback = false } -- keep Hellfire open
end
```

### Modes
#### Hellfire Modes
The structure of a Hellfire Mode configuration object
```lua
{
        name = 'My Mode',
        style = {
            background = {
                color = { hex = "#000000" }
            },
            modeDisplay = {
                color = { hex = "#FFFFFF" }
            },
            casterText = {
                color = { hex = "#F1B51C" }
            }
        }
    }
```
| Key        | Value |
| ------------- |-------------|
| name | String. The display name of the mode |
| style | Optional. Table of values to style the color of background, modeDisplay text and key caster text |

<a name="hellprompt"/>

# Hellprompt
## API Overview
### Methods
* init
* addSubscriber
* addSubscribers
### Subscribers
* CommandHandler


## API Documentation
### Methods
#### init
| Hellprompt        | init           |
| ------------- |-------------|
| Signature      | `init(keySpec)` |
| Description      | Initialises a Hellprompt object |
| Parameters | `keySpec` A table as specified in [hs.hotkey.bindSpec()](https://www.hammerspoon.org/docs/hs.hotkey.html#bindSpec)|
| Notes | The `escape` key is a reserved key |

Example usage
```lua
hellprompt.init({{'shift','cmd'},'h'})
-- or
hellprompt.init({{''},'h'})
-- or
hellprompt.init({{'⇧','⌘'},'h'})
-- or
hellprompt.init({'alt,cmd','h'})
-- or
hellprompt.init({'⇧⌘','h'})
```
#### addSubscriber
| Hellprompt        | addSubscriber |
| ------------- |-------------|
| Signature      | `addSubscriber(subscriber)` |
| Description      | Registers a 'CommandHandler' object as a subscriber  |
| Parameters | `subscriber` A 'CommandHandler' object as specified in [CommandHandler](#)|

#### addSubscribers
| Hellprompt        | addSubscribers |
| ------------- |-------------|
| Signature      | `addSubscribers(subscribers)` |
| Description      | Batch register 'CommandHandler' objects as subscribers  |
| Parameters | `subscribers` An array of 'CommandHandler' objects |
| Notes | Wraps [addSubscriber](#) |


### Subscribers
#### CommandHandler
The structure of the configuration object that acts as a subscriber.
```lua
{
	filters,
	callback,
}
```
| Key        | Value |
| ------------- |-------------|
| filters      | Optional. A table of filters that must all match (using `string.match`) in order for `callback` to be called|
| callback | A function that expects the full unfiltered command as an argument |

```lua
-- Example of a CommandHandler object.
-- If the command input starts with 'hn', then open Hackernoon website
local commandHandler = {
	filters = {'^hn'},
	callback = function(command) hs.urlevent.openURL("https://hackernoon.com") end
}

hellprompt.addSubscriber(commandHandler)
```
