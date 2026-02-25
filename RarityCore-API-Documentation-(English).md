# RarityCore API Documentation

**Written for RarityCore 1201.9.2**

## Main API Classes

### 1. RarityRegistry (Core Registration Class)
Package path: `org.yanbwe.raritycore.registry.RarityRegistry`

#### Public Fields
```java
// Item rarity mapping table
public static final ConcurrentHashMap<ResourceLocation, Integer> ITEM_RARITY_MAP

// Change operation buffer
private static final List<ChangeOperation> CHANGE_OPERATIONS_BUFFER
```

#### Public Methods

##### Rarity Registration and Management
```java
// Register item rarity (sync to clients by default)
public static void register(@Nullable Item item, int rarity)

// Register item rarity (can specify whether to sync to clients)
public static void register(@Nullable Item item, int rarity, boolean syncToClients)

// Unregister item rarity registration
public static void unregister(@Nullable Item item, boolean syncToClients)

// Get item stack rarity level (pass NBT data, match based on ID and then NBT)
// Rarity obtained using this method may be null or outside the range of 1-7. If using this method, you need to handle these situations yourself.
public static @NotNull Integer getRarity(@Nullable ItemStack itemStack)

// Get item rarity level (without NBT data, only ID matching)
// Rarity obtained using this method may be null or outside the range of 1-7. If using this method, you need to handle these situations yourself.
public static @NotNull Integer getRarity(@Nullable Item item)

// Get standardized item rarity (without NBT data, only ID matching)
// Standardization means: null is treated as 1, less than 1 is treated as 1, greater than 7 is treated as 7. Recommended to use this method to get rarity for simplified code.
public static @NotNull Integer getNormalizedRarity(@Nullable Item item)

// Get standardized item rarity (pass NBT data, match based on ID and then NBT)
// Standardization means: null is treated as 1, less than 1 is treated as 1, greater than 7 is treated as 7. Recommended to use this method to get rarity for simplified code.
public static @NotNull Integer getNormalizedRarity(@Nullable ItemStack itemStack)

// Get complete localized rarity tooltip string for items (supports localization)
public static @NotNull String getLocalizedRarityTooltip(@Nullable Item item)
```

##### Network Synchronization
```java
// Synchronize all rarity data to clients (full synchronization)
public static void syncRarityToClients()

// Synchronize all rarity data to clients with retry mechanism (full synchronization)
public static void syncRarityToClientsWithRetry()

// Synchronize incremental changes to clients
public static void syncIncrementalChangesToClients()

// Synchronize incremental changes to clients with retry mechanism
public static void syncIncrementalChangesToClientsWithRetry()

// Get the number of operations in current change buffer
public static int getPendingChangeCount()

// Clear change buffer
public static void clearChangeBuffer()
```

### 2. RarityColorUtil (Color Utility Class)
**Package path**: `org.yanbwe.raritycore.util.RarityColorUtil`

#### Public Methods
```java
// Get chat format color based on rarity
public static ChatFormatting getRarityChatColor(int rarity)

// Get ARGB color value based on rarity
public static int getRarityArgbColor(int rarity)
```

**Rarity Color Mapping**:
- 1 (Common): White (WHITE) - 0xFFA0A0A0
- 2 (Rare): Green (GREEN) - 0xFF00AA00
- 3 (Uncommon): Dark Aqua (DARK_AQUA) - 0xFF00AAAA
- 4 (Epic): Light Purple (LIGHT_PURPLE) - 0xFFC870FF
- 5 (Legendary): Gold (GOLD) - 0xFFFFAA00
- 6 (Mythic): Red (RED) - 0xFFFF5555
- 7 (Unique): Dark Red (DARK_RED) - 0xFFAA0000

### 3. RarityValidator (Validation Utility Class)
**Package path**: `org.yanbwe.raritycore.util.RarityValidator`

#### Public Methods
```java
// Validate if rarity value is valid (1-7)
public static boolean isValidRarity(int rarity)

// Normalize rarity value (less than 1 becomes 1, greater than 7 becomes 7)
public static int normalizeRarity(int rarity)

// Validate if item is valid
public static boolean isValidItem(Item item)

// Get resource location identifier for item
public static ResourceLocation getItemId(Item item)

// Validate if border style is valid (0 or 1)
public static boolean isValidBorderStyle(int borderStyle)

// Validate and return valid border style
public static int validateBorderStyle(int borderStyle)
```

### 4. ConfigManager (Configuration Management Class)
**Package path**: `org.yanbwe.raritycore.config.ConfigManager`

#### Public Methods

##### Configuration Initialization and Loading
```java
// Initialize all configurations
public static void initializeConfigs()

// Load client configuration
public static void loadClientConfig()

// Save client configuration to file
public static void saveClientConfig()
```

##### Path Retrieval
```java
// Get client configuration path
public static Path getClientConfigPath()

// Get configuration directory path
public static Path getConfigDirPath()

// Get final rarity configuration path
public static Path getFinalRarityConfigPath()

// Get FinalRarityConfig folder path
public static Path getFinalRarityConfigFolderPath()
```

##### Client Rendering Configuration
```java
// Item border rendering
public static boolean isEnableItemBorderRendering()
public static void setEnableItemBorderRendering(boolean enable)

// Item border style (0: hollow, 1: solid)
public static int getItemBorderStyle()
public static void setItemBorderStyle(int style)

// Texture border
public static boolean isUseTextureBorder()
public static void setUseTextureBorder(boolean useTexture)

// Item name coloring
public static boolean isEnableItemNameColor()
public static void setEnableItemNameColor(boolean enable)

// Tooltip insertion
public static boolean isEnableTooltipInsert()
public static void setEnableTooltipInsert(boolean enable)

// Skip unconfigured items
public static boolean isSkipUnconfiguredItems()
public static void setSkipUnconfiguredItems(boolean skip)

// Cache system
public static boolean isEnableCacheSystem()
public static void setEnableCacheSystem(boolean enable)
```

##### Star Display Configuration
```java
// Star display master switch
public static boolean isEnableStarDisplay()
public static void setEnableStarDisplay(boolean enable)

// Star display mode
public static String getStarMode()
public static void setStarMode(String mode)

// Repeat mode character
public static String getRepeatCharacter()
public static void setRepeatCharacter(String character)

// Custom mode string mapping
public static Map<Integer, String> getCustomStarStrings()
public static void setCustomStarStrings(Map<Integer, String> strings)

// Get custom string for specified rarity
public static String getCustomStarString(int rarity)
public static void setCustomStarString(int rarity, String string)
```

##### Validation Methods
```java
// Validate if rarity value is valid
public static boolean isValidRarity(int rarity)
```

### 5. EditModeManager (Edit Mode Management Class)
**Package path**: `org.yanbwe.raritycore.edit.EditModeManager`

#### Public Methods
```java
// Edit mode control
public static boolean toggleEditMode()
public static void setEditMode(boolean enabled)
public static boolean isEditModeEnabled()

// Rarity level operations
public static void nextRarity()
public static void previousRarity()
public static void setRarity(int rarity)
public static int getCurrentRarity()
public static List<Integer> getAvailableRarities()

// Delete mode operations
public static boolean toggleDeleteMode()
public static void setDeleteMode(boolean enabled)
public static boolean isDeleteModeEnabled()

// Modify item rarity (client-side only)
// Note: This method can only be called in client environment
@OnlyIn(Dist.CLIENT)
public static boolean modifyItemRarity(ItemStack itemStack)

// Reset edit mode status
public static void reset()
```

### 6. Command System

RarityCore provides a rich command system for managing and debugging rarity configurations.

#### 6.1 Rarity Management Commands
**Package path**: `org.yanbwe.raritycore.command.RarityManagementCommands`

```bash
# Set hand item rarity
/raritycore sethand <rarity>

# Remove hand item rarity
/raritycore removehand

# Set specified item rarity
/raritycore setrarity <item_id> <rarity>

# Remove specified item rarity
/raritycore removerarity <item_id>
```

#### 6.2 Configuration Management Commands
**Package path**: `org.yanbwe.raritycore.command.ConfigManagementCommands`

```bash
# Reload rarity data
/raritycore reload

# Show configuration version information
/raritycore config version

# Force upgrade configuration files
/raritycore config upgrade

# Reload client configuration
/raritycore-client reload
```

#### 6.3 Export Management Commands
**Package path**: `org.yanbwe.raritycore.command.ExportManagementCommands`

```bash
# Export all rarity data
/raritycore export all

# Export all mod rarity data
/raritycore export all-mod

# Export specified mod rarity data
/raritycore export mod <modid>

# Show rarity configuration details
/raritycore details

# Show NBT matching configuration details
/raritycore details nbt
```

#### 6.4 Utility Commands
**Package path**: `org.yanbwe.raritycore.command.UtilityCommands`

```bash
# Edit mode control
/raritycore edit enable
/raritycore edit disable
/raritycore edit toggle
/raritycore edit status

# Performance statistics
/raritycore perf stats
/raritycore perf optimize

# Texture border toggle
/raritycore-client texture toggle
```

### 7. SyncBatchManager (Synchronization Batch Manager)
**Package path**: `org.yanbwe.raritycore.network.SyncBatchManager`

#### Public Enums
```java
// Synchronization priority enum
public enum SyncPriority {
    IMMEDIATE,    // Send immediately
    HIGH,         // High priority
    NORMAL,       // Normal priority
    LOW           // Low priority
}
```

#### Public Methods
```java
// Add change operation to batch queue (normal priority by default)
public static boolean addOperation(ChangeOperation operation)

// Add change operation to batch queue (specify priority)
public static boolean addOperation(ChangeOperation operation, SyncPriority priority)

// Get and clear pending operations list (sorted by priority)
public static List<ChangeOperation> getAndClearPendingOperations()

// Get and clear pending operations list
public static List<ChangeOperation> getAndClearPendingOperations(boolean sortByPriority)

// Get current pending operation count
public static int getPendingOperationCount()

// Clear all pending operations
public static void clearAllOperations()

// Merge duplicate operations to reduce network transmission
public static List<ChangeOperation> optimizeOperations(List<ChangeOperation> operations)

// Get batch statistics information
public static BatchStats getBatchStats()
```

### 8. NetworkRetryManager (Network Retry Manager)
**Package path**: `org.yanbwe.raritycore.network.NetworkRetryManager`

#### Public Methods
```java
// Incremental sync packet sending with retry mechanism
public static void sendIncrementalSyncWithRetry(IncrementalSyncPacket packet)

// Full sync packet sending with retry mechanism
public static void sendFullSyncWithRetry(RaritySyncPacket packet)

// Send packet to specific player (with retry)
public static <T> void sendToPlayerWithRetry(Object channel, T packet, ServerPlayer player)
```

### 9. DelayedSyncManager (Delayed Synchronization Manager)
**Package path**: `org.yanbwe.raritycore.network.DelayedSyncManager`

#### Public Methods
```java
// Schedule delayed synchronization
public static void scheduleDelayedSync()

// Execute delayed synchronization immediately (force execution)
public static void forceImmediateSync()

// Shutdown synchronization manager
public static void shutdown()

// Check if there are pending synchronization operations
public static boolean hasPendingOperations()

// Get current synchronization status information
public static SyncStatus getStatus()
```

### 10. NbtRarityMatcher (NBT Matching Core Class)
**Package path**: `org.yanbwe.raritycore.nbtmatching.NbtRarityMatcher`

#### Public Methods
```java
// Get NBT matched rarity for items (with cache)
public static Integer getNbtMatchedRarity(ItemStack itemStack)

// Calculate rarity directly (without cache, for internal cache use)
public static Integer calculateWithoutCache(ItemStack itemStack)

// Register matching rules
public static void registerRule(NbtMatchRule rule)

// Clear all rules for specified item ID
public static void clearRulesForResource(ResourceLocation itemId)

// Reload all rules
public static void reloadRules()

// Get current cached rule count statistics
public static Map<ResourceLocation, Integer> getRuleStatistics()

// Validate rule validity
public static boolean validateRule(NbtMatchRule rule)

// Get rule count
public static int getRuleCount()

// Get rule cache (for synchronization use only)
public static Map<ResourceLocation, List<NbtMatchRule>> getRulesCacheForSync()

// Clear all rules (for synchronization use only)
public static void clearAllRules()
```

### 11. NbtCondition (NBT Condition Interface)
**Package path**: `org.yanbwe.raritycore.nbtmatching.NbtCondition`

#### Public Methods
```java
// Check if NBT tag matches condition
public boolean matches(CompoundTag nbt)
```

### 12. SimpleNbtCache (NBT Cache Class)
**Package path**: `org.yanbwe.raritycore.nbtmatching.SimpleNbtCache`

#### Public Methods
```java
// Get cached item rarity
public static Integer getCachedRarity(ItemStack itemStack)

// Clear cache
public static void clearCache()
```

### 13. NbtMatchRule (NBT Matching Rule Class)
**Package path**: `org.yanbwe.raritycore.nbtmatching.NbtMatchRule`

#### Public Methods
```java
// Get item ID
public ResourceLocation getItemId()

// Get rarity level
public int getRarity()

// Get priority
public int getPriority()

// Check if rule is enabled
public boolean isEnabled()

// Check if item matches this rule
public boolean matches(ItemStack itemStack)

// Get matching conditions list
public List<NbtCondition> getConditions()
```

### 14. ConfigFileUtils (Configuration File Utility Class)
**Package path**: `org.yanbwe.raritycore.util.ConfigFileUtils`

#### Public Methods
```java
// Ensure directory exists
public static boolean ensureDirectoryExists(Path directoryPath, String operationName)

// Read JSON configuration file
public static JsonObject readJsonConfig(Path configFile, String operationName)

// Write JSON configuration file
public static boolean writeJsonConfig(Path configFile, JsonObject jsonObject, String operationName)

// Safely read and update JSON configuration file
public static boolean updateJsonConfig(Path configFile, JsonUpdater updater, String operationName)
```

### 15. DualCacheManager (Dual Cache Management System)
**Package path**: `org.yanbwe.raritycore.cache.DualCacheManager`

#### Public Methods
```java
// Initialize dual cache system
public static void initialize()

// Get cached rarity
public static Integer getCachedRarity(ItemStack itemStack)

// Cache rarity
public static void cacheRarity(ItemStack itemStack, Integer rarity)

// Handle configuration reload
public static void handleConfigReload()

// Get cache statistics information
public static CacheStatistics getStatistics()

// Get cache configuration instance
public static CacheConfig getConfig()
```

#### Cache Statistics Class
```java
public static class CacheStatistics {
    public long getIdCacheSize()
    public long getNbtCacheSize()
    public double getIdHitRate()
    public double getNbtHitRate()
    public double getOverallHitRate()
}
```

### 16. RenderCacheManager (Rendering Cache Manager)
**Package path**: `org.yanbwe.raritycore.client.RenderCacheManager`

#### Public Methods
```java
// Get cache statistics information
public static CacheStats getCacheStats()

// Get cached rarity
public static Integer getCachedRarity(ItemStack itemStack)

// Cache item stack rarity
public static void cacheItemStackRarity(ItemStack itemStack, Integer rarity)

// Clear all cache
public static void clearAllCache()
```

#### Cache Statistics Class
```java
public static class CacheStats {
    public long getHits()
    public long getMisses()
    public long getClears()
    public long getRarityCacheSize()
    public long getItemStackCacheSize()
    public double getHitRate()
}
```

## Usage Examples

### 1. Basic Rarity Query
```java
import org.yanbwe.raritycore.registry.RarityRegistry;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.item.Items;

// Get item rarity (supports NBT matching)
ItemStack diamondStack = new ItemStack(Items.DIAMOND);

Integer rarity = RarityRegistry.getRarity(diamondStack);
// Rarity acquisition follows priority: NBT matching > Apotheosis mod > This mod configuration > Vanilla mapping
System.out.println("Diamond rarity: " + rarity);

// Get standardized rarity (recommended to use)
Integer normalizedRarity = RarityRegistry.getNormalizedRarity(diamondStack);
// Standardized rarity is always within 1-7 range, no additional processing needed
System.out.println("Normalized rarity: " + normalizedRarity);
```

### 2. Rarity Registration and Management
```java
import org.yanbwe.raritycore.registry.RarityRegistry;
import net.minecraft.world.item.Items;

// Register item rarity
RarityRegistry.register(Items.DIAMOND, 4); // Set diamond to epic level

// Unregister item rarity
RarityRegistry.unregister(Items.DIAMOND, true); // Remove and sync to clients

// Get localized tooltip
String tooltip = RarityRegistry.getLocalizedRarityTooltip(Items.DIAMOND);
System.out.println(tooltip); // Output similar to: "Epic ⭐⭐⭐⭐"
```

### 3. NBT Matching System Usage
```java
import org.yanbwe.raritycore.nbtmatching.NbtRarityMatcher;
import org.yanbwe.raritycore.nbtmatching.NbtMatchRule;
import org.yanbwe.raritycore.nbtmatching.NbtCondition;
import net.minecraft.world.item.ItemStack;

// Get NBT matched rarity for items
ItemStack enchantedSword = player.getMainHandItem();
Integer nbtRarity = NbtRarityMatcher.getNbtMatchedRarity(enchantedSword);

// Create custom matching rule
NbtMatchRule.Builder ruleBuilder = NbtMatchRule.builder()
    .itemId(new ResourceLocation("minecraft", "diamond_sword"))
    .priority(100)
    .rarity(6) // Mythic level
    .fuzzyMatch(true); // Fuzzy matching

// Add matching conditions
List<NbtCondition> conditions = new ArrayList<>();
conditions.add(NbtCondition.exists("Enchantments"));
conditions.add(NbtCondition.range("Damage", 0, 500));

ruleBuilder.conditions(conditions);
NbtMatchRule customRule = ruleBuilder.build();

// Register and validate rule
if (NbtRarityMatcher.validateRule(customRule)) {
    NbtRarityMatcher.registerRule(customRule);
}

// Reload all NBT rules
NbtRarityMatcher.reloadRules();
```

### 4. Cache System Usage
```java
import org.yanbwe.raritycore.cache.DualCacheManager;
import org.yanbwe.raritycore.client.RenderCacheManager;

// Initialize dual cache system
DualCacheManager.initialize();

// Get cache statistics information
DualCacheManager.CacheStatistics dualStats = DualCacheManager.getStatistics();
System.out.println("ID cache size: " + dualStats.getIdCacheSize());
System.out.println("NBT cache size: " + dualStats.getNbtCacheSize());
System.out.println("Overall hit rate: " + dualStats.getOverallHitRate() + "%");

// Use rendering cache
ItemStack itemStack = player.getMainHandItem();
Integer cachedRarity = RenderCacheManager.getCachedRarity(itemStack);
if (cachedRarity == null) {
    // Cache miss, get from registry and cache
    cachedRarity = RarityRegistry.getRarity(itemStack);
    RenderCacheManager.cacheItemStackRarity(itemStack, cachedRarity);
}
```

### 5. Color Acquisition
```java
import org.yanbwe.raritycore.util.RarityColorUtil;

// Get color corresponding to rarity
int rarityLevel = 5; // Legendary level
ChatFormatting chatColor = RarityColorUtil.getRarityChatColor(rarityLevel);
int argbColor = RarityColorUtil.getRarityArgbColor(rarityLevel);

System.out.println("Chat format color: " + chatColor);
System.out.println("ARGB color value: " + String.format("0x%08X", argbColor));
```

### 6. Configuration Management
```java
import org.yanbwe.raritycore.config.ConfigManager;

// Check and modify rendering configuration
if (ConfigManager.isEnableItemBorderRendering()) {
    System.out.println("Border rendering enabled");
}

ConfigManager.setEnableItemNameColor(false);
ConfigManager.setItemBorderStyle(1); // Solid border
ConfigManager.setEnableStarDisplay(true); // Enable star display
ConfigManager.setStarMode("custom"); // Use custom mode

// Save configuration to file
ConfigManager.saveClientConfig();
```

### 7. Edit Mode Operations
```java
import org.yanbwe.raritycore.edit.EditModeManager;
import net.minecraft.world.item.ItemStack;

// Enable edit mode and set rarity
EditModeManager.setEditMode(true);
EditModeManager.setRarity(6); // Set to mythic level

// Switch to delete mode
EditModeManager.toggleDeleteMode();

// Modify item rarity (client-side only)
ItemStack itemStack = player.getMainHandItem();
boolean success = EditModeManager.modifyItemRarity(itemStack);
if (success) {
    System.out.println("Item rarity modified successfully");
}

// Get current status
System.out.println("Edit mode: " + EditModeManager.isEditModeEnabled());
System.out.println("Current rarity: " + EditModeManager.getCurrentRarity());
System.out.println("Delete mode: " + EditModeManager.isDeleteModeEnabled());
```

### 8. Command System Usage
```java
// Use the following commands in game:

// Rarity management
// /raritycore sethand 5          # Set hand item to legendary level
// /raritycore setrarity minecraft:diamond 4  # Set diamond to epic level

// Configuration management
// /raritycore reload             # Reload configuration
// /raritycore config version     # View configuration version

// Export functionality
// /raritycore export all         # Export all rarity data
// /raritycore export mod minecraft  # Export Minecraft mod data

// Edit mode
// /raritycore edit enable        # Enable edit mode
// /raritycore edit status        # View edit mode status

// Performance monitoring
// /raritycore perf stats         # View performance statistics
// /raritycore perf optimize      # Trigger performance optimization
```

## Important Notes

### Core Features
1. **Rarity Priority**: NBT matching > Apotheosis mod rarity > This mod configuration > Vanilla rarity mapping
2. **Standardized Processing**: All `getNormalizedRarity` methods automatically handle boundary values (<1 becomes 1, >7 becomes 7)
3. **Network Synchronization**: Rarity changes automatically synchronize to all clients
4. **Localization Support**: Tooltips and UI elements support multilingual localization

### API Usage Points
1. `EditModeManager.modifyItemRarity()` can only be called in client environment
2. Configuration changes need to call `saveClientConfig()` to persist to file
3. `getLocalizedRarityTooltip()` returns complete localized tooltip string
4. ItemStack version of API supports complete rarity information sources, including NBT matching
5. Item version of API only supports basic rarity queries, excluding NBT matching

### Configuration Management
1. Configuration files support automatic version control and upgrades
2. Use `/raritycore config version` to view current configuration version
3. Use `/raritycore config upgrade` to force upgrade configuration files
4. Client and server configurations are managed independently

### Cache System
1. Dual cache system enabled by default: ID cache (permanent) + NBT cache (LRU)
2. Cache system can be disabled through configuration file
3. Cache automatically refreshed when configuration changes
4. Provides detailed cache statistics information

### NBT Matching System
1. NBT matching has highest priority
2. Supports multiple matching conditions: equals, exists, range, contains, etc.
3. Supports precise matching and fuzzy matching modes
4. Rules support priority sorting
5. Provides rule validation and statistics functionality

### Command System
1. Most commands require OP permission (permission level 2)
2. Client commands don't require special permissions
3. Supports batch operations and data export
4. Provides performance monitoring and debugging functionality

### Compatibility
1. Supports Apotheosis mod rarity mapping
2. Supports Sophisticated Core compatibility
3. Supports Refined Storage integration
4. Provides Mixin extension points for other mod integration

## Dependencies

To use these APIs, add dependencies in `mods.toml`:
```toml
[[dependencies.your_mod]]
    modId="raritycore"
    mandatory=true
    versionRange="[1.0,)"
    ordering="AFTER"
    side="BOTH"
```