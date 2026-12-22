---
title: "Your own component kinds"
editUrl: false
---

A component kind gives authors a named item in **Add Component**, with a field and a default value for each setting.

| Stage | What happens to a custom kind such as `"kind": "acme.SignalLamp"` |
| --- | --- |
| Register | Bells and Whistles (B&W) registers the kind for your pack. Railroader cannot register a pack’s custom kinds on its own. |
| Configure | Authors use `Definitions.json`, `Data.rl` or the car editor. The editor saves the typed fields. |
| Run | Each component runs the Relay script your pack exports. It receives the settings in `parameters`, just like a native `Script` component. |

Relay is Railroader’s scripting language. It uses `.rl` files.

## Before you choose this

A plain `Script` component can do everything a custom kind can do. Choose a custom kind only if the nicer editing is worth these costs:

- **Your pack needs Bells and Whistles.** Without it, the game can't read your `Definitions.json`, so none of your pack's definitions load. A `Script` component, by contrast, loads anywhere and only logs a script error.
- **Same script capabilities.** A custom kind runs a Relay script; registering it does not grant new engine access. Runtime scripts can use the [B&W Relay application programming interfaces (APIs)](/BellsAndWhistles-Docs/0.4.1/relay-api/) for their supported controls, including connectors and locomotive bells.
- **It may break after a game update.** The game has no public way to add kinds. Bells and Whistles changes some of the game's private lists instead, and a game update can change those. After an update, the mod's maintainers need to check compatibility again.
- **Kind names are shared by every loaded pack.** Each name must start with your pack's domain, so names from different authors can't clash.

## Set up a pack

The example registers **Car Greeting** so it appears in the editor. It doesn’t supply a car. Use an existing car in a pack you can edit.

1. [Info.json](/BellsAndWhistles-Docs/0.4.1/component-kinds/example/Info.json)
2. [ComponentKinds.json](/BellsAndWhistles-Docs/0.4.1/component-kinds/example/ComponentKinds.json)
3. <a href="/BellsAndWhistles-Docs/0.4.1/component-kinds/example/Scripts/CarGreeting.rl" download="CarGreeting.rl">Scripts/CarGreeting.rl</a> (download)
4. [car-greeting-component.json](/BellsAndWhistles-Docs/0.4.1/component-kinds/example/car-greeting-component.json)

### Try the example on one car

1. Create `car-greeting` in the [game’s Mods folder](/BellsAndWhistles-Docs/0.4.1/installing/#install-the-mod). Put the example’s `Info.json` and `ComponentKinds.json` in `car-greeting`. Put `CarGreeting.rl` in its `Scripts` folder.
2. Enable B&W and the example pack. In your own car pack, require both B&W and `example/car-greeting`.
3. Add the `greeting` entry from `car-greeting-component.json` to the car’s `definition.components` in `Definitions.json`. Keep the car’s other components. The snippet is one entry, not a complete car.
4. Reload the pack and load the car in the game. After 2.5 seconds of game time, look in **Log** for two lines that start with `Good morning from` and name the car.

The next sections show how to make your own component kind.

### 1. Set up Info.json

In your pack's `Info.json`, list Bells and Whistles as `required`. Players who don't have it then get a clear "missing mod" message instead of a `Definitions.json` error. Also export the script that runs your kind:

```json
"dependencies": {
  "required": ["rr/game >=0.6.2", "alex6511/bells-and-whistles >=0.3.0"]
},
"exports": {
  "./CarGreeting": "Scripts/CarGreeting.rl"
}
```

### 2. Declare the kind

Put a `ComponentKinds.json` file next to `Info.json`:

```json
{
  "kinds": [
    {
      "kind": "example.CarGreeting",
      "displayName": "Car Greeting",
      "script": "./CarGreeting",
      "appliesTo": ["car"],
      "settings": [
        { "name": "greeting", "type": "text", "default": "Hello from", "description": "Written to the log before the car's name." },
        { "name": "repeat", "type": "wholeNumber", "default": 1 },
        { "name": "delaySeconds", "type": "decimal", "default": 2.5 },
        { "name": "asWarning", "type": "trueFalse", "default": false },
        { "name": "tags", "type": "textList", "default": ["example"] }
      ]
    }
  ]
}
```

| Field | Required | Meaning |
| --- | --- | --- |
| `kind` | yes | The name used in `"kind"`. It must start with your pack's domain and a dot, then a capital letter, using only letters and digits, up to 64 characters after the dot. For pack `example/car-greeting` the domain is `example`, so `example.CarGreeting` is valid. |
| `displayName` | no | The name in the editor's **Add Component** menu. Use words made of letters and digits, each starting with a capital letter. Without it, the menu shows the part of `kind` after the dot, split into words. |
| `script` | yes | The exported Relay module that runs the component, written like a `Script` component's `scriptAsset`: `domain/Export`, or `./Export` for your own pack. |
| `appliesTo` | no | Where the editor offers the kind: `car` (the default), `prop`, `truck`, or `any`. Give one value or a list. |
| `settings` | no | The fields your script needs, in the order the editor shows them. |

Each setting has:

| Field | Required | Meaning |
| --- | --- | --- |
| `name` | yes | The name in `Definitions.json` and in `parameters`. Start with a small letter. The second character must be a small letter or a digit, so `hoseLength` works but `aBc` doesn't. Use only letters and digits, up to 64 characters. It can't be `kind`, `name`, `transform`, `parent` or `enabled`, because every component already has those. |
| `type` | yes | One of the types below. |
| `default` | no | The value used when a definition leaves the setting out. Without it, the default is empty text, `0`, `false` or an empty list. |
| `description` | no | Shown as a tooltip in the editor. |

| `type` | Holds | Example default |
| --- | --- | --- |
| `text` | text | `"Hello from"` |
| `wholeNumber` | a whole number | `3` |
| `decimal` | a number with a fractional part | `2.5` |
| `trueFalse` | `true` or `false` | `false` |
| `textList` | a list of text values | `["Body", "Lamp"]` |

Capital letters, spaces, dashes, underscores and slashes in `type` are ignored, so `whole number` and `true/false` work too.

### 3. Write the script

Write the script as you would for a `Script` component. Every setting is in `parameters`, under its `name`, with its type. Settings a definition leaves out have their defaults. The example's script reads all five of its settings this way:

<details>
<summary>Scripts/CarGreeting.rl</summary>


```text
// Example script for the "example.CarGreeting" component kind declared in ../ComponentKinds.json.
//
// Bells and Whistles runs it the way the game runs a Script component's script. The component's
// settings arrive in `parameters` with their declared types: text, whole number, decimal,
// true/false and list of text. Settings a definition leaves out have their declared defaults.

import log

var greeter = null

func onObjectLoad(car) {
    if greeter != null { return }
    greeter = Coroutine(() => {
        yield parameters["delaySeconds"]
        let text = "\(parameters["greeting"]) \(car.name) \(parameters["tags"])"
        for i in 0..<parameters["repeat"] {
            if parameters["asWarning"] {
                log.warning(text)
            } else {
                log.info(text)
            }
        }
    })
}

func onObjectUnload(car) {
    if greeter != null {
        greeter.stop()
        greeter = null
    }
}
```

<a href="/BellsAndWhistles-Docs/0.4.1/component-kinds/example/Scripts/CarGreeting.rl" download="CarGreeting.rl">Download CarGreeting.rl</a>

</details>

The game calls handlers such as `onObjectLoad(car)` at the same times as for a `Script` component.

### 4. Use the kind

In the in-game editor, choose **Add Component → Car Greeting**. Or write it in `Definitions.json`:

```json
"greeting": {
  "kind": "example.CarGreeting",
  "name": "Greeting",
  "greeting": "Good morning from",
  "repeat": 2,
  "tags": ["flatcar", "demo"]
}
```

`name`, `enabled`, `transform` and `parent` work as on any component. Settings left out, here `delaySeconds` and `asWarning`, get their defaults.

The kind can be used in any pack, not only in the one that declares it. A pack that uses another pack's kind should require both that pack and Bells and Whistles.

## When something is wrong

Bells and Whistles reads `ComponentKinds.json` from every enabled pack each time the game loads the mod set. Mistakes appear in the game's **Log** window under the declaring pack. A kind with a mistake is not registered. If any of your cars use that kind, your `Definitions.json` then fails to load as well, so fix the first message first.

If the kind is missing from **Add Component**, check for these errors.

- The name must start with the pack’s domain and a dot. Start the next part with a capital letter. Use only letters and digits after that.
- Check for a duplicate name in the game, B&W or another pack. Changing only the case won’t make it unique.
- Supply a valid `script`. Check each setting and make sure its `default` matches its `type`.
- If you include `appliesTo`, use a valid target. If you leave it out, the editor offers the kind on cars.
- Give each setting a unique name.

You get a warning, but the kind still works, when:

- your `Info.json` doesn't require Bells and Whistles;
- no loaded pack exports the `script`. Each component then fails to start its script;
- the editor can't show your `displayName` exactly as written, or two kinds would appear under the same name;
- the file has a field Bells and Whistles doesn't know, which is usually a typo.

## Good to know

- Values in a definition must match the setting's type, as with the game's own kinds. For example, `"repeat": 2.5` for a `wholeNumber` setting stops the whole `Definitions.json` from loading.
- If you remove or rename a setting, existing definitions keep the old value. Saving in the editor keeps it too, but the script no longer receives it.
- Changes to `ComponentKinds.json` apply the next time the game loads the mod set, for example after a restart.
- B&W's native carrier readers require real `Script` components. Giving a custom kind the script `alex6511/FlexibleConnector` does not make it a connector declaration. Use the real carrier, and use the runtime APIs from a separate script when needed.
