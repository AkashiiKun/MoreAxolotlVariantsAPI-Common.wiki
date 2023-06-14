<center>

![Logo](https://github.com/AkashiiKun/MoreAxolotlVariantsAPI-Common/blob/master/img/title.png?raw=true)

[![](https://media.discordapp.net/attachments/895334913560178698/1118530263329288362/wiki.png)](https://github.com/AkashiiKun/MoreAxolotlVariantsAPI-Common/wiki)
[![](https://cdn.discordapp.com/attachments/895334913560178698/915683102192468018/JoinDiscord.png)](https://discord.gg/7BSqZa9r3P)
[![](https://media.discordapp.net/attachments/895334913560178698/915683907649822750/reportissue.png)](https://github.com/AkashiiKun/MoreAxolotlVariantsAPI-Common/issues)

[![Modrinth](https://img.shields.io/modrinth/dt/t4Ybtys2?logo=modrinth&style=for-the-badge)](https://modrinth.com/mod/mavapi)
[![Modrinth](https://img.shields.io/modrinth/game-versions/t4Ybtys2?logo=modrinth&style=for-the-badge)](https://modrinth.com/mod/mavapi)

[![Downloads](http://cf.way2muchnoise.eu/full_709964_downloads.svg?badge_style=for_the_badge)](https://www.curseforge.com/minecraft/mc-mods/mavapi)
[![Versions](http://cf.way2muchnoise.eu/versions/709964.svg?badge_style=for_the_badge)](https://www.curseforge.com/minecraft/mc-mods/mavapi)

</center>
  
&nbsp;

# **Introduction**
- Lightweight API that other mods can use to add new Axolotl Variants bwhile keeping compatibility with each other
- Does not any new variants on its own
- Gives the possibility to add custom Axolotl Bucket Item models for modded variants

# Out-Of-The-Box-Features
- Appends a tooltip for Axolotl Buckets that shows the **age**, **variant** and **mod** it comes from
- Changes the Axolotl Bucket Item Texture for all the vanilla variants to match the variant texture (Textures made by [VRAXX](https://github.com/NewSrVraxx))

&nbsp;

# **Information for everyone**

## **Summoning Command**
Summoning axolotl can be now done with a string value as the "Variant" nbt.

This is similar to the namespace system minecraft uses almost anywhere else but doesn't for some entity variants included the axolotl's.

For example this would be how to summon the vanilla lucy variant:
```
/summon minecraft:axolotl ~ ~ ~ {Variant:"minecraft:lucy"}
```

Or to summon a variant from More Axolotl:
```
/summon minecraft:axolotl ~ ~ ~ {Variant:"more-axolotl:neon"}
```

&nbsp;

# **Information for Modders**

The recommended way of managing your custom axolotl would be to create your own enum or other way of storing all of your variants somehow so you can add them dynamically.

All modded variants are injected into the vanilla Axolotl.Variant enum and will automatically function exactly as they would be from the base game.

Each new variant will be assigned a dynamic id which can be used for temporary algorithms but shouldn't be hardcoded in any way since it can change any time.

## **Importing the API**
Currently importing can only be done by importing the mod jar via gradle.

We are working on a way to implement it into jitpack or similar but because of the use of forgix this sadly comes with some difficulty.

## **Adding a new Variant**
The texture location of your added axolotl variant is: **yourmodid:textures/entity/axolotl/axolotl_yourvariantname.png**

```java
ModdedAxolotlVariant.Builder builder = ModdedAxolotlVariant.register(new ResourceLocation("yourmodid", "yourvariantname"));

// To set it as a natural spawning variant
// (If set to false it will function like the Blue variant which can only be obtained by breeding many times)
builder.natural();

// If your mod has been adding axolotl before with number ids you can use this to automatically make them convert.
// This number is not unique and can be assigned to multiple variants.
builder.setLegacyIndex(5);

// Will be added to the Axolotl.Variant enum and registered into the game
builder.build();
```

## **Adding a Bucket Texture and Tooltip Translations**
The API has the feature of replacing the Axolotl Bucket Item Model based on the axolotl variant.

To use this feature place an item model for a variant in **yourmodid:models/item/axolotl_bucket_yourvariantname.json**

Also you can add translations that are used in the Bucket's tooltip to show the variant and the mods name.

These can be changed from automatically generating based on the internal names to translated ones using these language keys:
- Mod Name: **mavapi.mod.yourmodid**
- Variant Name: **mavapi.variant.yourmodid.yourvariantname**

The api will automatically grab the translations instead of the internal names if they exist.

