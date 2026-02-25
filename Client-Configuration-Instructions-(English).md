# Client Configuration Instructions

The client configuration file is located at:

`config/raritycore/client.json`

## Configuration Option Descriptions

### 1.  enableItemBorderRendering
- **Type**: Boolean
- **Default**: true
- **Description**: Whether to enable the item frame feature

### 2.  itemBorderStyle
- **Type**: Integer
- **Default**: 1
- **Description**: Controls the style of item frames (only takes effect when texture frames are not enabled)
  - `0`: Hollow border
  - `1`: Solid Fill

### 3.  useTextureBorder
- **Type**: Boolean
- **Default**: true
- **Description**: Whether to use texture borders. When enabled, custom textures will be used to render borders

### 4.  enableItemNameColor
- **Type**: Boolean
- **Default**: true
- **Description**: Whether to enable the item name color change feature, which changes the color of item names based on the rarity of the items

### 5.  enableTooltipInsert
- **Type**: Boolean
- **Default**: true
- **Description**: Whether to enable the tool tip insertion feature, which displays rarity information in item tips

### 6.  skipUnconfiguredItems
- **Type**: Boolean
- **Default**: false
- **Description**: Whether to skip rendering items without configured rarity. When enabled, only items with configured rarity will be displayed

### 7.  enableCacheSystem
- **Type**: Boolean
- **Default**: true
- **Description**: Whether to enable the caching system. If there is a conflict with other optimization mods, please disable this option

### 8.  starDisplay (Star Display Configuration)
- **Type**: Object
- **Description**: Controls the display method of rarity stars

  Sub-configuration items:
  - `enabled`: Whether to enable star display (Boolean value, default true)
  - `mode`: Display mode, selectable from "repeat" (repeat) or "custom" (custom)
  - `repeat.character`: The character used in repeat mode (default "⭐")
  - `custom.strings`: Rarity string mapping in custom mode

### How to Apply Configuration

#### Method 1: Restart the game
Restart the game after modifying the configuration file.

#### Method 2: Using Commands

`/raritycore-client reload`

### Texture Border Configuration
If the texture border is enabled (useTextureBorder=true), corresponding texture files need to be prepared:
- Texture file path: `assets/raritycore/textures/border/`
- Texture file naming: `rarity_1.png` to `rarity_7.png`, corresponding to 7 levels of rarity
- Texture size: 16x16 pixels

### Cache System-Related Information Commands
The status of the caching system can be viewed using the following command:

```
/raritycore-client cache stats     # Displays cache statistics
/raritycore-client cache clear # Clear the cache
```

### Notes
If the configuration file is corrupted or outdated, you can delete it and then reload the configuration to generate a default configuration again