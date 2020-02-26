## Sextant 2.0 settings

### JournalDirectoryOverride
Default: ""

Sextant 2.0 automatically watches Elite Dangerous' journal entries from your home directory. If, for some reason you have this file in a non-default place, you can override it.
```
  "JournalWatcher": {
    "JournalDirectoryOverride": "Z:\\path\\to\\Saved Games\\Frontier Developments\\Elite Dangerous\\"
  }
```

### VoiceCommunicatorVoice
Default: "Microsoft Zira Desktop"

If you have a custom text-to-speech voice, you can override it.
```
 "VoiceCommunicator": {
    "Voice": "IVONA 2 Amy"
  }
```

### Communicate Skippable Systems
Default: "true"

While you're on an expedition, communicate whether the system you're jumping to has scannable planets.

### EnableSRVCommands
Default: "false"

Communicate cute phrases when you're docking/undocking the SRV.

### OnlyCommunicateDuringExpedition
Default: "true"

Only speak while you have an expedition planned.

```
"Preferences": {
    "CommunicateSkippableSystems": "true",
    "EnableSRVCommands": "false",
    "OnlyCommunicateDuringExpedition": "true"
  }
```



