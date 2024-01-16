# Getting Resources 

## Loading Paks

To get started with extracting Resources, click the "Load File" Button. 

Navigate to your Apex install. In `Apex Legends/paks/Win64`you will find a lot of .rpaks. 
For easier use, sort the paks after size not name. 

* Normal Skins and other Common Items are found in different variations of `Common.rpak`.
They might have a (01)(02) in the name. 
* Legendary Skins are located in `root_lgnd_skins.rpak` and variations (early)(01)(..)
* Maps start with **mp_** followed by their codename, 
  * **mu** is the Version of the Map Update
  * **hu** is short for Health Update
    * Canyonlands is Kings Canyon
    * Olympus is Olympus
    * Tropical_island is Stormpoint 

## About Skins 

The files use different Names for Skins than you see in Game. 
You can find a list with some of the names here: https://bit.ly/3K1cItR 

Skins that use the base model and only change the texture (Common, Rare, Epic) can be found using the _s,d_ keys when previewing the base model of a legend. Some legends have a different name than in game, the names are shown below. 

Legend Name | Legion Base Model Name | Legion Material Name | Legion Animation Name
-- | -- | -- | --
  |   |   |  
Ash | ash_base_w | ash_base | pilot_medium_ash
Ballistic | ballistic_base_w | ballistic_base | pilot_medium_ballistic
Bangalore | pilot_medium_bangalore | bangalore_base | pilot_medium_bangalore
Bloodhound | pilot_medium_bloodhound | bloodhound_base | pilot_medium_bloodhound
Catalyst | catalyst_base_w | catalyst_base | pilot_medium_catalyst
Caustic | pilot_heavy_caustic | caustic_base | pilot_heavy_caustic
Crypto | pilot_medium_crypto | crypto_base | pilot_medium_crypto
Fuse | pilot_medium_fuse | fuse_base | pilot_medium_fuse
Gibraltar | pilot_heavy_gibraltar | gibraltar_base | pilot_heavy_gibraltar
Horizon | pilot_medium_nova_01 | horizon_base | pilot_medium_nova
Lifeline | pilot_light_support | lifeline_base | pilot_light_support
Loba | pilot_medium_loba | loba_base | pilot_medium_loba
Mad Maggie | madmaggie_base_w | madmaggie_base | pilot_medium_madmaggie
Mirage | pilot_medium_holo | mirage_base | pilot_medium_holo
Newcastle | newcastle_base_w | newcastle_base | pilot_heavy_newcastle
Octane | pilot_medium_stim | octane_base | pilot_medium_stim
Pathfinder | pilot_heavy_pathfinder | pathfinder_base | pilot_heavy_pathfinder
Rampart | pilot_medium_rampart | rampart_base | pilot_medium_rampart
Revenant | pilot_heavy_revenant | revenant_base | pilot_heavy_revenant
Seer | seer_base_w | seer_base | pilot_medium_seer
Valkyrie | pilot_medium_valkyrie | valkyrie_base | pilot_medium_valkyrie
Vantage | vantage_base_w | vantage_base | pilot_medium_vantage
Wattson | pilot_light_wattson | wattson_base | pilot_light_wattson
Wraith | pilot_light wraith | wraith_base | pilot_light_wraith


* Models that end with _w or start with ptpov_ are Third Person models
* Models that end with _v or start with pov_ are POV (First Person) models (Only use for 1st person inspect animation)

## Installing needed addons 
* Blender: Make sure to install the chosen Addons as a Zip File, do not extract them.
  * Recommended Model importer: [Cast Importer](https://github.com/dtzxporter/cast) for Both Models and Animations
  * Fallback if cast does not work for you: [SEModel](https://github.com/dtzxporter/io_model_semodel/tree/blender-28) and [SEAnim](https://github.com/SE2Dev/io_anim_seanim) importer
  * [Apex Toolbox](https://github.com/Gl2imm/Apex-Toolbox) for texturing Models and other features to assist with creating apex renders
  * [Apex Shader]( https://github.com/seilotte/Blender-Stuff/tree/main/Group%20Nodes/shader%20editor)
  * [Map Importer](https://github.com/llennoco22/Apex-mprt-importer-for-Blender ) for [importing Maps](https://www.youtube.com/watch?v=8cNTJZtdnEs)
* Maya
  * [SEModel & SEAnim importer: ](https://github.com/dtzxporter/SETools)
  * [Cast Importer](https://github.com/dtzxporter/cast)
