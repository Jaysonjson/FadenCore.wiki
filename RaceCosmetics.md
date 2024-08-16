RaceCosmetics are the "Cosmetics" the Players will have including their Race Skin (if set), they are 3D Models which will be rendered as a Feature to PlayerEntities and NPCs.

For Races you need a RaceCosmeticPalette which then can be extended using #addCosmetic

```java
RaceCosmeticPalette EXAMPLE_PALETTE = new RaceCosmeticPalette();
EXAMPLE_PALETTE.addCosmetic("race_sub_id", "examplemod:path/to/cosmetic/my_cosmetic", RaceCosmeticSlot.HEAD, "cosmetic_id");
```
**race_sub_id** is the sub_id of the Race\
 **examplemod:path/to/cosmetic/my_cosmetic** will point to the model path of your model which is in `assets/examplemod/models/item/path/to/cosmetic/my_cosmetic.json` in this case\
**RaceCosmeticSlot.HEAD** will determine which FeatureRenderer it should use, think of it like Armour.\
**cosmetic_id** will be the id used for storing/caching

Using this your Race will only choose 1 Cosmetic randomly for each Slot that has a Cosmetic when using RaceUtil.setPlayerRace, to allow custom cosmetic setting you can override
Race#randomizeCosmetics\
Which will look like this by default
```java
    public PlayerData.RaceDataCosmetics randomizeCosmetics(String subId) {
        Map<RaceCosmeticSlot, List<RaceCosmetic>> categorizedCosmetics = categorizeCosmetics(getCosmeticPalette().getCosmetics(subId));
        Random random = new Random();
        PlayerData.RaceDataCosmetics dataCosmetics = new PlayerData.RaceDataCosmetics();

        categorizedCosmetics.forEach((slot, cosmetics) -> {
            if (!cosmetics.isEmpty()) {
                RaceCosmetic selectedCosmetic = cosmetics.get(random.nextInt(cosmetics.size()));
                switch (slot) {
                    case HEAD -> dataCosmetics.getHead().add(selectedCosmetic.getId());
                    case CHEST -> dataCosmetics.getChest().add(selectedCosmetic.getId());
                    case LEG -> dataCosmetics.getLeg().add(selectedCosmetic.getId());
                    case BOOTS -> dataCosmetics.getBoots().add(selectedCosmetic.getId());
                }
            }
        });

        return dataCosmetics;
    }
```

For multiple Cosmetics, the addCosmetic function has a **type** value which can be used.
```java
RaceCosmeticPalette EXAMPLE_PALETTE = new RaceCosmeticPalette();
EXAMPLE_PALETTE.addCosmetic("race_sub_id", "examplemod:path/to/cosmetic/my_cosmetic", RaceCosmeticSlot.HEAD, "type_id", "cosmetic_id");
EXAMPLE_PALETTE.addCosmetic("other_race_sub_id", "examplemod:path/to/cosmetic/my_other_cosmetic", RaceCosmeticSlot.HEAD, "other_type_id", "my_cosmetic_id");
```
Now inside your Race class you can add this

```java
    @Override
    public PlayerData.RaceDataCosmetics randomizeCosmetics(String subId) {
        List<RaceCosmetic> types = new ArrayList<>();
        List<RaceCosmetic> other_types = new ArrayList<>();
        getCosmeticPalette().getCosmetics(subId).stream()
                .filter(cosmetic -> cosmetic.getSlot() == RaceCosmeticSlot.HEAD)
                .forEach(cosmetic -> {
                    switch (cosmetic.getType()) {
                        case "type_id" -> types.add(cosmetic);
                        case "other_type_id" -> other_types.add(cosmetic);
                    }
                });

        Random random = new Random();
        PlayerData.RaceDataCosmetics dataCosmetics = new PlayerData.RaceDataCosmetics();
        if (!ears.isEmpty()) dataCosmetics.getHead().add(ears.get(random.nextInt(types.size())).getId());
        if (!mouths.isEmpty()) dataCosmetics.getHead().add(mouths.get(random.nextInt(other_types.size())).getId());
        return dataCosmetics;
    }
```

this is just an example, of course you can add your own logic however you want, you have full controll over it