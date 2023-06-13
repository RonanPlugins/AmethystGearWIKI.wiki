# Gear Catalog

This catalog.yml file is the core of the plugin! Allowing for creation of all the gear in the `/ag catalog` menu, mob gear, drops and shop rewards!

## Gear Formatting

|Node|Required|Type|
|---|---|---|
|Name|True|String|
|Tier|True|[GEAR_TIER](GearData#gear_tier)|
|Lore|False|String List|
|Element|True|[ELEMENT_TYPE](GearDara#element_type)|
|ModelData|False|Integer|

Example
```yaml
- MyNewWeapon: #The id of the item when spawning or giving players/mobs gear items `/ag mobspawn Zombie 1 MyNewWeapon`
    Name: '&#b56e12&lWeapon'
    Tier: bronze
    Lore:
    - '&7The razor sharp weapon'
    - '&7from the mythical tales'
    Element: fire
    ModelData: 143 #CustomModelData for your custom texture packs!
```

# Gear Types

In the catalog file you will see that each piece of gear is under a certain List. There are 7 Gear Types in total, for more view [Gear Data](GearData) for more!