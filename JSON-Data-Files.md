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
Each weapon has a few attributes and a list of status effects that can be applied.
The Damage attributes can be understood by the [dice interpreter](https://github.com/ghosta0815/ComputerAssistedRoleplay/wiki/Dice-Intepreter)

```
{
  "Hammer": {
    "Name": "Hammer",
    "PierceDamage": 1w6+1,
    "BashDamage": 4,
    "CutDamage": 2w2,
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