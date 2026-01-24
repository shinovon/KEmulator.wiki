Format of properties: `key: value`, separated by line breaks.
```
device.name: KEmulator
nomusic: true
```

Supports mapping to another property, by starting value with colon character (`:`)
```
microedition.platform: :os.name
microedition.m3g.version: :null
```

In this example, `microedition.platform` will be mapped to `os.name` property defined by JRE,<br>
and `microedition.m3g.version` will be mapped to `null` property, which effectively undefines it.

