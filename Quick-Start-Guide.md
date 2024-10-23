This guide will show you the basics of getting your first region setup for rent.  
## Requirements
In order to follow this guide you will need to have the following:
* You will need world guard installed on your server.
* You will need to create at least 1 deed type.
  * You can use the following deed example for this guide, just copy it to your /plugins/homestead/deeds.yml folder.
  * Under **`enabled-worlds`** in the code below make sure you set the name of your world or this will not work.
### Deed Example
```yaml
enabled-worlds:
- alleria
types:
  cottage:
    display-name: '&1Cottage'
    description:
    - '&3A cottage'
    friends: 10
    tax: 100.0
    drop-chance: 10.0
    maximum-extension-time: 24
    initial-extension-time: 24
    extension-time: 24
    limited-blocks:
      chest: 10
      smooth_brick:
        data: 3
        amount: 5
    custom-data: -1
```

## Renting Un-Built regions
These World Guard regions do not have anything built on them and will allow the player to build their own home.
* This would be a world guard region that you create that has nothing prebuilt on it.

## Renting Pre-Built Regions
These World Guard regions are for pre-built regions that you as the server owner have created. 
* This could be a home, a castle, a hotel, etc

## Creating Your Regions
This works the same way whether you are using a pre-built region or an un-built region.
* Use world guard to create a region.

### Cheat Sheet
I keep this saved on my computer for setting up regions to rent quickly.
* I copy/paste the region name for each command
* I use a region parent in world guard
  * This is so that I don't have to add add flags to every region
  * This is optional
* I set the deed type, in this guide we are using **`cottage`** for the **`<deedType>`**
```yaml
/region define <regionName>
/region setparent <regionName> <regionParent>
/house admin create <regionName> <deedType>

# While looking at a sign, type
/house admin sign <regionName>

# While standing inside your region, type:
/house admin sethome <regionName>
/deed save
```
## Setting up Rentable Region
* If you are using parent regions:
  * Make the first rentable region your parent region in world guard.
* If you are using the deed example I posted above, then your deed type is **`cottage`**.
 
1. Select your region for rent with WorldGuard, then type **`/region define TestRegion`**
1. Optional: Set your parent region with WorldGuard **`/region setparent TestRegion TestRegion`**
1. Create the rentable region within Homestead, type **`/house admin create TestRegion cottage`**
1. In order to let players rent this region, look at a sign and type: **`/house admin sign TestRegion`**
1. You may need to right click the sign one time to see the rent info generate.
1. Stand inside your region and type: **`/house admin sethome TestRegion`**
  
### Tutorial Recap
* If you followed the above steps correctly you will now have a world gaurd region called TestRegion.
* You will have a Homestead rentable region called TestRegion
* Your sign will have the rent info and is how players will rent the region.
  * A player needs to be holding the correct deed type and right click the rent sign while holding it.
* Once a player rents the region, they can teleport to the regions home block with **`/house home`**