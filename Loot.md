## Format
Loot formatting is as follows `<chance/weight>:<loot_type>[:<value>]`

## Loot Types

### Gear
|Argument| 1st Value Type | 2nd Value Type |  
|---|---|---|
| Tier | [GEAR_TIER](GearData#gear_tier) |  
| Type| [GEAR_TYPE](GearData#gear_type) |  
| TierAndType | [GEAR_TIER](GearData#gear_tier) | [GEAR_TYPE](GearData#gear_type) |
| Catalog | [CATALOG_ID](GearData#catalog_id)|

#### Example
```yaml
- <chance>:GEAR[:ANY] | Any catalog item
- <chance>:GEAR:TIER:<GEAR_TIER> | item with this gear tier
- <chance>:GEAR:TYPE:<GEAR_TYPE>[:ANY] | item with this gear type
- <chance>:GEAR:TIERANDTYPE:<GEAR_TIER>:<GEAR_TYPE> | item with this gear tier and
  type
- <chance>:GEAR:CATALOG:<ID> | Specific catalog item
```

### Catalyst

|Argument| 1st Value Type | 2nd Value Type |  
|---|---|---|
| Any | NONE or Level (1-5) |  
| [ELEMENT_TYPE](GearData#element_type) | ANY or Level (1-5) |  

#### Example
```yaml
- <chance>:CATALYST:ANY & <chance>:CATALYST:ANY:ANY | Any catalyst element and level
- <chance>:CATALYST:ANY:<1-5> | Any catalyst element with specific level
- <chance>:CATALYST:<ELEMENT_TYPE>:ANY | Catalyst with this element and ANY level
- <chance>:CATALYST:<ELEMENT_TYPE>:<LEVEL> | Catalyst with this element and this level
```

### Coins

|Argument| 1st Value Type |  
|---|---|  
| Amount | Positive Integer |  
| Range | <int-from>:<int-to> |  

#### Example
```yaml
- <chance>:COINS:<AMT> | Coins with set amount
- <chance>:COINS:<MIN>:<MAX> | Coins with random amount
```
- <chance>:GEODE_FRAGMENTS:ANY:<AMOUNT> | Random fragment with set amount
- <chance>:GEODE_FRAGMENTS:<FRAGMENT_TYPE>:<AMOUNT> | Fragment with set amount
- <chance>:GEODE:ANY | Create any type of geode
- <chance>:GEODE:<GEODE_TYPE> | Create a specific geode
- <chance>:TRACKER:ANY | Create any tracker
- <chance>:TRACKER:<TRACKER_TYPE> | Create specific tracker
- <chance>:LAYOUT:ANY | Create any layout
- <chance>:LAYOUT:<LayoutName> | Create specific layout
- <chance>:XP_BOOST:<Multiplier>:<DurationInMinutes> | Create specific xp boost multiplier
  and duration