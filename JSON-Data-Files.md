Currently there are two main files that contain the Data to feed the application:

###  HitzoneJS.json
Each Hitzone is currently attributed to a race and contains a String-Integer of Hitzones-Hitvalues.

```
{
"Mensch": {
    "Kopf, Scheitel": 15,
    "Kopf, Seite/Hinten": 45,
    "Kopf, Gesicht": 60,
    "Nacken": 2,
    "Hals": 28,
    ...
    },
...
}
```

The Hitvalues X determine on how likely it is to get hit. The Chance to get hit is X divided by the sum of all Hitvalues of a race.

### WeaponsJS.json
Each weapon a few attributes and a list of status effects that can be applied

```
{
  "Hammer": {
    "Name": "Hammer",
    "PierceDamage": 0,
    "BashDamage": 10,
    "CutDamage": 1,
    "Weight": 1000,
    "Length": 40,
    "StatusEffects": [
      "BreakBones",
      "Unconsciousness",
      ...
    ]
  },
...
}
```

Currently the following status effects are available
* BreakBones
* Unconsciousness
* Bleed