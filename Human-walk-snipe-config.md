Draft - TBD

This feature allow bot pull data from pokemap site, if pokemon match with your config. bot will walk to pokemon's location to catch him. below is the config for this feature.

# Global config
```
"HumanWalkSnipeConfig": {

    "DisplayPokemonList": true, //dump pokemon list if match with your filters

    "MaxDistance": 1500.0, //max distance that bot allow to walk to catch pokemon, will be overwrite by filter config

    "MaxEstimateTime": 900.0,//max timethat bot allow to walk to catch pokemon, will be overwrite by filter config

    "CatchEmAllMinBalls": 50, //min ball to activate catchemall

    "TryCatchEmAll": true, //if true, bot will try to catch all pokemon in the list match with filter. otherwise, bot will catch first pokemon base on priority & distance

    "CatchPokemonWhileWalking": true, // allow catch pokemon when while walking

    "SpinWhileWalking": true, //allow spin pokestop while bot walking

    "AlwaysWalkback": false, // if bot walk to far to catch rare pokemon, then this option allow you control bot walk back to farm zone or farm at the bot location.

    "SnipingScanOffset": 0.025, //0.015 = 3km2, don't make this too big because bot won't able to walk too far depend on your walk speed setting

    "Enable": true, //activate this feature

    "WalkbackDistanceLimit": 300.0, //define the distance bot will walk back

    "IncludeDefaultLocation": false //if bot location is far from default. turn on this option will include rare pokemon around defautl location ,
"UsePokeRadar": true, //use data feed from pokeradar.io
    "UseSkiplagged": true, //use data feed from skiplagged.com
    "UseSnipePokemonList": false // use the pokemon to snipe list (if you lazy to config your own.

  },
```
# Filters
```
 "HumanWalkSnipeFilters": {

    "Magikarp": {
      "MaxDistance": 300.0,
      "Priority": 10,
      "MaxWalkTimes": 100.0,
      "CatchPokemonWhileWalking": true,
      "SpinPokestopWhileWalking": true
    },
    "Electabuzz": {
      "MaxDistance": 1500.0, 
      "Priority": 2,
      "MaxWalkTimes": 600.0,
      "CatchPokemonWhileWalking": true,
      "SpinPokestopWhileWalking": true
    },
    "Dragonite": {
      "MaxDistance": 3000.0,
      "Priority": 1,
      "MaxWalkTimes": 900.0,
      "CatchPokemonWhileWalking": false,
      "SpinPokestopWhileWalking": false
    },

.....

```
Priority will b from 1-10 up to your. 1 is highest Pokemon will be sort base on priority then distance. that will allow you control which pokemon you want to catch. these others option will be overwrite the global distance.

If you not define the filter for pokemon in the list, and pokemon is in PokemonToSnip.Pokemon then those pokemon will use global config.

# What pokemon will be sniped?

Basically, all pokemon in the filters option + pokemon that in PokemonToSnipe->Pokemon
```
 },
  "PokemonToSnipe": {
    "Pokemon": [
      "venusaur",
      "charizard",
..........
]
}
```
# What walk speed and strategy bot use

Bot will use same config that you use for farm