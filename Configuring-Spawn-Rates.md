# Configuring Spawn Rates

For modpack developers or just customizing your single player content I tried my best to make this datapack easily configurable for adjusting spawn rates.

In the datapack there is a boss_addition file for raid tiers TWO through SEVEN (this datapack has no TIER_ONE raids).

You can find them at `radical-red-raids\data\cobblemonraiddens\raid\boss_additions`

You can adjust the frequency of raids by increasing or lowering the `weight` within or adding other additions at your leisure. (See doc [here](https://github.com/necro50n3/cobblemon-raiddens/wiki/Raid-Bosses#boss-additions))

```
"additions": {
    "weight": 1.0 //Multiplier Weight of special raids, normal base weights are 20, radical raids are base 5
},
```