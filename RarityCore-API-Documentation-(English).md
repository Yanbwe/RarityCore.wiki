# RarityCore API Documentation

**This document is written for raritycore version 1201.8.2**

## Main API Classes

### 1. RarityRegistry (Core Registration Class)
Package path: `org.yanbwe.raritycore.registry.RarityRegistry`

#### Public Fields
```java
// Item rarity mapping table
public static final ConcurrentHashMap<ResourceLocation, Integer> ITEM_RARITY_MAP
```

#### Public Methods

##### Rarity Registration and Management
```java
// Get item stack rarity level (pass NBT data, perform NBT matching based on ID matching)
// The rarity obtained using this method may be null or outside the range of 1~7. If using this method, you need to handle these situations yourself.
public static @NotNull Integer getRarity(@Nullable ItemStack itemStack)

// Get item rarity level (without NBT data, only ID matching)
// The rarity obtained using this method may be null or outside the range of 1~7. If using this method, you need to handle these situations yourself.
public static @NotNull Integer getRarity(@Nullable Item item)

// Get standardized item rarity (without NBT data, only ID matching)
// Standardization means: null is treated as 1, less than 1 is treated as 1, greater than 7 is treated as 7. It is recommended to use this method to get rarity to simplify code.
public static @NotNull Integer getNormalizedRarity(@Nullable Item item)

// Get standardized item rarity (pass NBT data, perform NBT matching based on ID matching)
// Standardization means: null is treated as 1, less than 1 is treated as 1, greater than 7 is treated as 7. It is recommended to use this method to get rarity to simplify code.
public static @NotNull Integer getNormalizedRarity(@Nullable ItemStack itemStack)

// Register item rarity (sync to clients by default)
public static void register(@Nullable Item item, int rarity)

// Register item rarity (can specify whether to sync to clients)
public static void register(@Nullable Item item, int rarity, boolean syncToClients)

// Unregister item rarity
public static void unregister(@Nullable Item item, boolean syncToClients)

// Get complete rarity tooltip string for item (supports localization)
public static @NotNull String getLocalizedRarityTooltip(@Nullable Item item)

// Check if item has rarity configuration
public static boolean hasRarity(@Nullable Item item)

// Get all registered item rarity mappings
public static Map<ResourceLocation, Integer> getAllRarities()
```

##### Network Synchronization
```java
// Sync rarity data to all clients (full sync)
public static void syncRarityToClients()

// Sync rarity data to all clients with retry mechanism
public static void syncRarityToClientsWithRetry()

// Sync incremental changes to all clients
public static void syncIncrementalChangesToClients()

// Sync incremental changes to all clients with retry mechanism
public static void syncIncrementalChangesToClientsWithRetry()

// Get current number of operations in change buffer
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
- 2 (Uncommon): Green (GREEN) - 0xFF00AA00
- 3 (Rare): Dark Aqua (DARK_AQUA) - 0xFF00AAAA
- 4 (Epic): Light Purple (LIGHT_PURPLE) - 0xFFC870FF
- 5 (Legendary): Gold (GOLD) - 0xFFFFAA00
- 6 (Mythical): Red (RED) - 0xFFFF5555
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

// Item border style (0: Hollow, 1: Solid)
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

// Get whether tooltip insertion is enabled
public static boolean isEnableTooltipInsert()

// Set whether tooltip insertion is enabled
public static void setEnableTooltipInsert(boolean enable)

// Vanilla rarity check
public static boolean isCheckVanillaRarity()
public static void setCheckVanillaRarity(boolean check)

// Skip unconfigured items
public static boolean isSkipUnconfiguredItems()
public static void setSkipUnconfiguredItems(boolean skip)

// Cache system
public static boolean isEnableCacheSystem()
public static void setEnableCacheSystem(boolean enable)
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

// Modify item rarity (client-side only)
// Note: This method can only be called in client environment
@OnlyIn(Dist.CLIENT)
public static boolean modifyItemRarity(ItemStack itemStack)

// Reset edit mode status
public static void reset()
```

### 6. RarityCoreCommands (Command Utility Class)
**Package path**: `org.yanbwe.raritycore.command.RarityCoreCommands`

#### Public Methods
```java
// Save rarity to configuration file (for external calls)
public static void saveRarityToConfigPublic(String itemId, int rarity)
```

### 7. SyncBatchManager (Synchronization Batch Manager)
**Package path**: `org.yanbwe.raritycore.network.SyncBatchManager`

#### Public Enum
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
// Add operation to batch queue (normal priority by default)
public static boolean addOperation(ChangeOperation operation)

// Add operation to batch queue (specify priority)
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

// Get batch statistics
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
// Get NBT-matched rarity for item (with cache)
public static Integer getNbtMatchedRarity(ItemStack itemStack)

// Calculate rarity directly (without cache, for internal cache calls)
public static Integer calculateWithoutCache(ItemStack itemStack)

// Register matching rule
public static void registerRule(NbtMatchRule rule)

// Clear all rules for specified item ID
public static void clearRulesForResource(ResourceLocation itemId)

// Reload all rules
public static void reloadRules()

// Get current cached rule count statistics
public static Map<ResourceLocation, Integer> getRuleStatistics()

// Validate rule validity
public static boolean validateRule(NbtMatchRule rule)

// Get total rule count
public static int getRuleCount()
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

### 15. ImprovedRenderCacheManager (Improved Render Cache Manager)
**Package path**: `org.yanbwe.raritycore.client.ImprovedRenderCacheManager`

#### Public Methods
```java
// Smart cache preload
public static void smartPreloadCache()

// Get cache statistics
public static CacheStats getCacheStats()

// Cache health check
public static void checkCacheHealth()

// Get cached rarity for item stack
public static Integer getCachedItemStackRarity(ItemStack itemStack)

// Cache item stack rarity
public static void cacheItemStackRarity(ItemStack itemStack, Integer rarity)

// Smart cache cleanup
public static void smartCleanup()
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

// Get item rarity
ItemStack diamondStack = new ItemStack(Items.DIAMOND);

Integer rarity = RarityRegistry.getRarity(diamondStack);
// The rarity obtained using getRarity() method may be null or outside the range of 1~7, please handle it yourself.
if (rarity != null) {
    System.out.println("Diamond rarity: " + rarity); // Output: 4
}

// Get standardized rarity
Integer normalizedRarity = RarityRegistry.getNormalizedRarity(diamondStack);
// The rarity obtained using getNormalizedRarity() method is always within the range of 1~7, no handling required.
System.out.println("Normalized rarity: " + normalizedRarity); // Output: 4
```

### 2. NBT Matching System Usage
```java
import org.yanbwe.raritycore.nbtmatching.NbtRarityMatcher;
import org.yanbwe.raritycore.nbtmatching.NbtMatchRule;
import net.minecraft.world.item.ItemStack;

// Get NBT-matched rarity for item
ItemStack enchantedSword = player.getMainHandItem();
Integer nbtRarity = NbtRarityMatcher.getNbtMatchedRarity(enchantedSword);

// Create custom matching rule
NbtMatchRule customRule = new NbtMatchRule();
// Configure rule...
NbtRarityMatcher.registerRule(customRule);

// Reload all NBT rules
NbtRarityMatcher.reloadRules();
```

### 3. Cache System Usage
```java
import org.yanbwe.raritycore.client.ImprovedRenderCacheManager;

// Smart cache preload
ImprovedRenderCacheManager.smartPreloadCache();

// Get cache statistics
ImprovedRenderCacheManager.CacheStats stats = ImprovedRenderCacheManager.getCacheStats();
System.out.println("Cache hit rate: " + stats.getHitRate() + "%");

// Manual cache cleanup
ImprovedRenderCacheManager.smartCleanup();
```

### 4. Color Retrieval
```java
import org.yanbwe.raritycore.util.RarityColorUtil;

// Get color corresponding to rarity
int rarityLevel = 5; // Legendary level
ChatFormatting chatColor = RarityColorUtil.getRarityChatColor(rarityLevel);
int argbColor = RarityColorUtil.getRarityArgbColor(rarityLevel);
```

### 5. Configuration Management
```java
import org.yanbwe.raritycore.config.ConfigManager;

// Check if border rendering is enabled
if (ConfigManager.isEnableItemBorderRendering()) {
    // Border rendering is enabled
}

// Modify configuration
ConfigManager.setEnableItemNameColor(false);
ConfigManager.saveClientConfig(); // Save to file
```

### 6. Edit Mode Operations
```java
import org.yanbwe.raritycore.edit.EditModeManager;
import net.minecraft.world.item.ItemStack;

// Enable edit mode and set rarity
EditModeManager.setEditMode(true);
EditModeManager.setRarity(6); // Set to Mythical level

// Modify item rarity (client environment)
ItemStack itemStack = player.getMainHandItem();
boolean success = EditModeManager.modifyItemRarity(itemStack);
```

### 7. Configuration File Operations
```java
import org.yanbwe.raritycore.util.ConfigFileUtils;
import com.google.gson.JsonObject;

// Safely update configuration file
Path configFile = Paths.get("config/example.json");
ConfigFileUtils.updateJsonConfig(configFile, jsonObject -> {
    jsonObject.addProperty("custom_setting", "value");
}, "Example Operation");
```

## Important Notes

1. `EditModeManager.modifyItemRarity()` can only be called in client environment;
2. Rarity changes will automatically sync to all clients;
3. Configuration changes require calling `saveClientConfig()` or `saveServerConfig()` to save to file;
4. `getLocalizedRarityTooltip()` method returns fully localized tooltip string, can be used directly for display;
5. Configuration files will automatically undergo version control and upgrades when mod version changes;
6. Use `/raritycore config version` to view current configuration version information;
7. Use `/raritycore config upgrade` to force upgrade configuration files;
8. NBT matching system has highest priority and will override other rarity sources;
9. Cache system is enabled by default, can be disabled through configuration file;
10. NBT rules support complex condition matching, including equals, contains, range and other conditions;
11. **Important**: `getNormalizedRarity(Item item)` does not support NBT matching. For NBT matching, please use `getNormalizedRarity(ItemStack itemStack)` version;
12. ItemStack version of API can access complete rarity information sources, including NBT matching, Apotheosis mod rarity, etc.

## Dependencies

To use these APIs, add dependency in `mods.toml`:
```toml
[[dependencies.your_mod]]
    modId="raritycore"
    mandatory=true
    versionRange="[1.0,)"
    ordering="AFTER"
    side="BOTH"
```