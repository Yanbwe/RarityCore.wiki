# RarityCore API 文档

**为 RarityCore 1201.9.2 编写**

## 主要API类

### 1. RarityRegistry (核心注册类)
包路径: `org.yanbwe.raritycore.registry.RarityRegistry`

#### 公共字段
```java
// 物品稀有度映射表
public static final ConcurrentHashMap<ResourceLocation, Integer> ITEM_RARITY_MAP

// 变更操作缓冲区
private static final List<ChangeOperation> CHANGE_OPERATIONS_BUFFER
```

#### 公共方法

##### 稀有度注册与管理
```java
// 注册物品稀有度（默认同步到客户端）
public static void register(@Nullable Item item, int rarity)

// 注册物品稀有度（可指定是否同步到客户端）
public static void register(@Nullable Item item, int rarity, boolean syncToClients)

// 删除物品稀有度注册
public static void unregister(@Nullable Item item, boolean syncToClients)

// 获取物品堆的稀有度等级（传入NBT数据，在id匹配的基础上进行nbt匹配）
// 使用该方法获取的稀有度可能为null，也可能不在1~7的范围内，如果使用该方法，你需要自行处理这些情况。
public static @NotNull Integer getRarity(@Nullable ItemStack itemStack)

// 获取物品的稀有度等级（不传入NBT数据，只获取id匹配）
// 使用该方法获取的稀有度可能为null，也可能不在1~7的范围内，如果使用该方法，你需要自行处理这些情况。
public static @NotNull Integer getRarity(@Nullable Item item)

// 获取标准化的物品稀有度（不传入NBT数据，只获取id匹配）
// 标准化是指：null的视为1，小于1的视为1，大于7的视为7。推荐使用这个方法来获取稀有度，以便简化代码。
public static @NotNull Integer getNormalizedRarity(@Nullable Item item)

// 获取标准化的物品稀有度（传入NBT数据，在id匹配的基础上进行nbt匹配）
// 标准化是指：null的视为1，小于1的视为1，大于7的视为7。推荐使用这个方法来获取稀有度，以便简化代码。
public static @NotNull Integer getNormalizedRarity(@Nullable ItemStack itemStack)

// 获取物品的完整稀有度工具提示字符串（支持本地化）
public static @NotNull String getLocalizedRarityTooltip(@Nullable Item item)
```

##### 网络同步
```java
// 将所有稀有度数据同步到客户端（全量同步）
public static void syncRarityToClients()

// 使用重试机制将所有稀有度数据同步到客户端（全量同步）
public static void syncRarityToClientsWithRetry()

// 将增量变更同步到客户端
public static void syncIncrementalChangesToClients()

// 使用重试机制将增量变更同步到客户端
public static void syncIncrementalChangesToClientsWithRetry()

// 获取当前变更缓冲区中的操作数量
public static int getPendingChangeCount()

// 清空变更缓冲区
public static void clearChangeBuffer()
```

### 2. RarityColorUtil (颜色工具类)
**包路径**: `org.yanbwe.raritycore.util.RarityColorUtil`

#### 公共方法
```java
// 根据稀有度获取聊天格式颜色
public static ChatFormatting getRarityChatColor(int rarity)

// 根据稀有度获取ARGB颜色值
public static int getRarityArgbColor(int rarity)
```

**稀有度对应颜色表**:
- 1 (普通): 白色 (WHITE) - 0xFFA0A0A0
- 2 (稀有): 绿色 (GREEN) - 0xFF00AA00
- 3 (罕见): 深青色 (DARK_AQUA) - 0xFF00AAAA
- 4 (史诗): 浅紫色 (LIGHT_PURPLE) - 0xFFC870FF
- 5 (传说): 金色 (GOLD) - 0xFFFFAA00
- 6 (神话): 红色 (RED) - 0xFFFF5555
- 7 (唯一): 深红色 (DARK_RED) - 0xFFAA0000

### 3. RarityValidator (验证工具类)
**包路径**: `org.yanbwe.raritycore.util.RarityValidator`

#### 公共方法
```java
// 验证稀有度值是否有效 (1-7)
public static boolean isValidRarity(int rarity)

// 标准化稀有度值 (小于1视为1，大于7视为7)
public static int normalizeRarity(int rarity)

// 验证物品是否有效
public static boolean isValidItem(Item item)

// 获取物品的资源位置标识符
public static ResourceLocation getItemId(Item item)

// 验证边框样式是否有效 (0或1)
public static boolean isValidBorderStyle(int borderStyle)

// 验证并返回有效的边框样式
public static int validateBorderStyle(int borderStyle)
```

### 4. ConfigManager (配置管理类)
**包路径**: `org.yanbwe.raritycore.config.ConfigManager`

#### 公共方法

##### 配置初始化与加载
```java
// 初始化所有配置
public static void initializeConfigs()

// 加载客户端配置
public static void loadClientConfig()

// 保存客户端配置到文件
public static void saveClientConfig()
```

##### 路径获取
```java
// 获取客户端配置路径
public static Path getClientConfigPath()

// 获取配置目录路径
public static Path getConfigDirPath()

// 获取最终稀有度配置路径
public static Path getFinalRarityConfigPath()

// 获取FinalRarityConfig文件夹路径
public static Path getFinalRarityConfigFolderPath()
```

##### 客户端渲染配置
```java
// 物品边框渲染
public static boolean isEnableItemBorderRendering()
public static void setEnableItemBorderRendering(boolean enable)

// 物品边框样式 (0:空心, 1:实心)
public static int getItemBorderStyle()
public static void setItemBorderStyle(int style)

// 纹理边框
public static boolean isUseTextureBorder()
public static void setUseTextureBorder(boolean useTexture)

// 物品名称变色
public static boolean isEnableItemNameColor()
public static void setEnableItemNameColor(boolean enable)

// 工具提示插入
public static boolean isEnableTooltipInsert()
public static void setEnableTooltipInsert(boolean enable)

// 跳过未配置物品
public static boolean isSkipUnconfiguredItems()
public static void setSkipUnconfiguredItems(boolean skip)

// 缓存系统
public static boolean isEnableCacheSystem()
public static void setEnableCacheSystem(boolean enable)
```

##### 星星显示配置
```java
// 星星显示总开关
public static boolean isEnableStarDisplay()
public static void setEnableStarDisplay(boolean enable)

// 星星显示模式
public static String getStarMode()
public static void setStarMode(String mode)

// 重复模式字符
public static String getRepeatCharacter()
public static void setRepeatCharacter(String character)

// 自定义模式字符串映射
public static Map<Integer, String> getCustomStarStrings()
public static void setCustomStarStrings(Map<Integer, String> strings)

// 获取指定稀有度的自定义字符串
public static String getCustomStarString(int rarity)
public static void setCustomStarString(int rarity, String string)
```

##### 验证方法
```java
// 验证稀有度值是否有效
public static boolean isValidRarity(int rarity)
```

### 5. EditModeManager (编辑模式管理类)
**包路径**: `org.yanbwe.raritycore.edit.EditModeManager`

#### 公共方法
```java
// 编辑模式控制
public static boolean toggleEditMode()
public static void setEditMode(boolean enabled)
public static boolean isEditModeEnabled()

// 稀有度等级操作
public static void nextRarity()
public static void previousRarity()
public static void setRarity(int rarity)
public static int getCurrentRarity()
public static List<Integer> getAvailableRarities()

// 删除模式操作
public static boolean toggleDeleteMode()
public static void setDeleteMode(boolean enabled)
public static boolean isDeleteModeEnabled()

// 物品稀有度修改 (仅客户端)
// 注意：此方法只能在客户端环境调用
@OnlyIn(Dist.CLIENT)
public static boolean modifyItemRarity(ItemStack itemStack)

// 重置编辑模式状态
public static void reset()
```

### 6. 命令系统

RarityCore提供丰富的命令系统用于管理和调试稀有度配置。

#### 6.1 稀有度管理命令
**包路径**: `org.yanbwe.raritycore.command.RarityManagementCommands`

```bash
# 设置手中物品稀有度
/raritycore sethand <rarity>

# 删除手中物品稀有度
/raritycore removehand

# 设置指定物品稀有度
/raritycore setrarity <item_id> <rarity>

# 删除指定物品稀有度
/raritycore removerarity <item_id>
```

#### 6.2 配置管理命令
**包路径**: `org.yanbwe.raritycore.command.ConfigManagementCommands`

```bash
# 重新加载稀有度数据
/raritycore reload

# 显示配置版本信息
/raritycore config version

# 强制升级配置文件
/raritycore config upgrade

# 重新加载客户端配置
/raritycore-client reload
```

#### 6.3 导出管理命令
**包路径**: `org.yanbwe.raritycore.command.ExportManagementCommands`

```bash
# 导出所有稀有度数据
/raritycore export all

# 导出所有模组的稀有度数据
/raritycore export all-mod

# 导出指定模组的稀有度数据
/raritycore export mod <modid>

# 显示稀有度配置详情
/raritycore details

# 显示NBT匹配配置详情
/raritycore details nbt
```

#### 6.4 实用工具命令
**包路径**: `org.yanbwe.raritycore.command.UtilityCommands`

```bash
# 编辑模式控制
/raritycore edit enable
/raritycore edit disable
/raritycore edit toggle
/raritycore edit status

# 性能统计
/raritycore perf stats
/raritycore perf optimize

# 纹理边框切换
/raritycore-client texture toggle
```

### 7. SyncBatchManager (同步批处理管理器)
**包路径**: `org.yanbwe.raritycore.network.SyncBatchManager`

#### 公共枚举
```java
// 同步优先级枚举
public enum SyncPriority {
    IMMEDIATE,    // 立即发送
    HIGH,         // 高优先级
    NORMAL,       // 正常优先级
    LOW           // 低优先级
}
```

#### 公共方法
```java
// 添加变更操作到批处理队列（默认正常优先级）
public static boolean addOperation(ChangeOperation operation)

// 添加变更操作到批处理队列（指定优先级）
public static boolean addOperation(ChangeOperation operation, SyncPriority priority)

// 获取并清空待处理的操作列表（按优先级排序）
public static List<ChangeOperation> getAndClearPendingOperations()

// 获取并清空待处理的操作列表
public static List<ChangeOperation> getAndClearPendingOperations(boolean sortByPriority)

// 获取当前待处理操作数量
public static int getPendingOperationCount()

// 清空所有待处理操作
public static void clearAllOperations()

// 合并重复操作以减少网络传输
public static List<ChangeOperation> optimizeOperations(List<ChangeOperation> operations)

// 获取批处理统计信息
public static BatchStats getBatchStats()
```

### 8. NetworkRetryManager (网络重试管理器)
**包路径**: `org.yanbwe.raritycore.network.NetworkRetryManager`

#### 公共方法
```java
// 带重试机制的增量同步包发送
public static void sendIncrementalSyncWithRetry(IncrementalSyncPacket packet)

// 带重试机制的全量同步包发送
public static void sendFullSyncWithRetry(RaritySyncPacket packet)

// 发送包到特定玩家（带重试）
public static <T> void sendToPlayerWithRetry(Object channel, T packet, ServerPlayer player)
```

### 9. DelayedSyncManager (延迟同步管理器)
**包路径**: `org.yanbwe.raritycore.network.DelayedSyncManager`

#### 公共方法
```java
// 调度延迟同步
public static void scheduleDelayedSync()

// 立即执行延迟同步（强制执行）
public static void forceImmediateSync()

// 关闭同步管理器
public static void shutdown()

// 检查是否有待处理的同步操作
public static boolean hasPendingOperations()

// 获取当前同步状态信息
public static SyncStatus getStatus()
```

### 7. NbtRarityMatcher (NBT匹配核心类)
**包路径**: `org.yanbwe.raritycore.nbtmatching.NbtRarityMatcher`

#### 公共方法
```java
// 获取物品的NBT匹配稀有度（带缓存）
public static Integer getNbtMatchedRarity(ItemStack itemStack)

// 直接计算稀有度（不使用缓存，供缓存内部调用）
public static Integer calculateWithoutCache(ItemStack itemStack)

// 注册匹配规则
public static void registerRule(NbtMatchRule rule)

// 为指定物品ID清除所有规则
public static void clearRulesForResource(ResourceLocation itemId)

// 重新加载所有规则
public static void reloadRules()

// 获取当前缓存的规则数量统计
public static Map<ResourceLocation, Integer> getRuleStatistics()

// 验证规则的有效性
public static boolean validateRule(NbtMatchRule rule)

// 获取规则总数
public static int getRuleCount()

// 获取规则缓存（仅供同步使用）
public static Map<ResourceLocation, List<NbtMatchRule>> getRulesCacheForSync()

// 清空所有规则（仅供同步使用）
public static void clearAllRules()
```

### 11. NbtCondition (NBT条件接口)
**包路径**: `org.yanbwe.raritycore.nbtmatching.NbtCondition`

#### 公共方法
```java
// 检查NBT标签是否匹配条件
public boolean matches(CompoundTag nbt)
```

### 12. SimpleNbtCache (NBT缓存类)
**包路径**: `org.yanbwe.raritycore.nbtmatching.SimpleNbtCache`

#### 公共方法
```java
// 获取缓存的物品稀有度
public static Integer getCachedRarity(ItemStack itemStack)

// 清空缓存
public static void clearCache()
```

### 13. NbtMatchRule (NBT匹配规则类)
**包路径**: `org.yanbwe.raritycore.nbtmatching.NbtMatchRule`

#### 公共方法
```java
// 获取物品ID
public ResourceLocation getItemId()

// 获取稀有度等级
public int getRarity()

// 获取优先级
public int getPriority()

// 检查规则是否启用
public boolean isEnabled()

// 检查物品是否匹配此规则
public boolean matches(ItemStack itemStack)

// 获取匹配条件列表
public List<NbtCondition> getConditions()
```

### 14. ConfigFileUtils (配置文件工具类)
**包路径**: `org.yanbwe.raritycore.util.ConfigFileUtils`

#### 公共方法
```java
// 确保目录存在
public static boolean ensureDirectoryExists(Path directoryPath, String operationName)

// 读取JSON配置文件
public static JsonObject readJsonConfig(Path configFile, String operationName)

// 写入JSON配置文件
public static boolean writeJsonConfig(Path configFile, JsonObject jsonObject, String operationName)

// 安全地读取并更新JSON配置文件
public static boolean updateJsonConfig(Path configFile, JsonUpdater updater, String operationName)
```

### 8. DualCacheManager (双缓存管理系统)
**包路径**: `org.yanbwe.raritycore.cache.DualCacheManager`

#### 公共方法
```java
// 初始化双缓存系统
public static void initialize()

// 获取缓存的稀有度
public static Integer getCachedRarity(ItemStack itemStack)

// 缓存稀有度
public static void cacheRarity(ItemStack itemStack, Integer rarity)

// 处理配置重载
public static void handleConfigReload()

// 获取缓存统计信息
public static CacheStatistics getStatistics()

// 获取缓存配置实例
public static CacheConfig getConfig()
```

#### 缓存统计类
```java
public static class CacheStatistics {
    public long getIdCacheSize()
    public long getNbtCacheSize()
    public double getIdHitRate()
    public double getNbtHitRate()
    public double getOverallHitRate()
}
```

### 9. RenderCacheManager (渲染缓存管理器)
**包路径**: `org.yanbwe.raritycore.client.RenderCacheManager`

#### 公共方法
```java
// 获取缓存统计信息
public static CacheStats getCacheStats()

// 获取缓存的稀有度
public static Integer getCachedRarity(ItemStack itemStack)

// 缓存物品栈稀有度
public static void cacheItemStackRarity(ItemStack itemStack, Integer rarity)

// 清空所有缓存
public static void clearAllCache()
```

#### 缓存统计类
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

## 使用示例

### 1. 基本稀有度查询
```java
import org.yanbwe.raritycore.registry.RarityRegistry;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.item.Items;

// 获取物品稀有度（支持NBT匹配）
ItemStack diamondStack = new ItemStack(Items.DIAMOND);

Integer rarity = RarityRegistry.getRarity(diamondStack);
// 稀有度获取遵循优先级：NBT匹配 > 神化模组 > 本模组配置 > 原版映射
System.out.println("Diamond rarity: " + rarity);

// 获取标准化稀有度（推荐使用）
Integer normalizedRarity = RarityRegistry.getNormalizedRarity(diamondStack);
// 标准化稀有度始终在1-7范围内，无需额外处理
System.out.println("Normalized rarity: " + normalizedRarity);
```

### 2. 稀有度注册与管理
```java
import org.yanbwe.raritycore.registry.RarityRegistry;
import net.minecraft.world.item.Items;

// 注册物品稀有度
RarityRegistry.register(Items.DIAMOND, 4); // 钻石设为史诗级别

// 删除物品稀有度
RarityRegistry.unregister(Items.DIAMOND, true); // 删除并同步到客户端

// 获取本地化工具提示
String tooltip = RarityRegistry.getLocalizedRarityTooltip(Items.DIAMOND);
System.out.println(tooltip); // 输出类似："史诗 ⭐⭐⭐⭐"
```

### 3. NBT匹配系统使用
```java
import org.yanbwe.raritycore.nbtmatching.NbtRarityMatcher;
import org.yanbwe.raritycore.nbtmatching.NbtMatchRule;
import org.yanbwe.raritycore.nbtmatching.NbtCondition;
import net.minecraft.world.item.ItemStack;

// 获取物品的NBT匹配稀有度
ItemStack enchantedSword = player.getMainHandItem();
Integer nbtRarity = NbtRarityMatcher.getNbtMatchedRarity(enchantedSword);

// 创建自定义匹配规则
NbtMatchRule.Builder ruleBuilder = NbtMatchRule.builder()
    .itemId(new ResourceLocation("minecraft", "diamond_sword"))
    .priority(100)
    .rarity(6) // 神话级别
    .fuzzyMatch(true); // 模糊匹配

// 添加匹配条件
List<NbtCondition> conditions = new ArrayList<>();
conditions.add(NbtCondition.exists("Enchantments"));
conditions.add(NbtCondition.range("Damage", 0, 500));

ruleBuilder.conditions(conditions);
NbtMatchRule customRule = ruleBuilder.build();

// 注册并验证规则
if (NbtRarityMatcher.validateRule(customRule)) {
    NbtRarityMatcher.registerRule(customRule);
}

// 重新加载所有NBT规则
NbtRarityMatcher.reloadRules();
```

### 4. 缓存系统使用
```java
import org.yanbwe.raritycore.cache.DualCacheManager;
import org.yanbwe.raritycore.client.RenderCacheManager;

// 初始化双缓存系统
DualCacheManager.initialize();

// 获取缓存统计信息
DualCacheManager.CacheStatistics dualStats = DualCacheManager.getStatistics();
System.out.println("ID缓存大小: " + dualStats.getIdCacheSize());
System.out.println("NBT缓存大小: " + dualStats.getNbtCacheSize());
System.out.println("总体命中率: " + dualStats.getOverallHitRate() + "%");

// 使用渲染缓存
ItemStack itemStack = player.getMainHandItem();
Integer cachedRarity = RenderCacheManager.getCachedRarity(itemStack);
if (cachedRarity == null) {
    // 缓存未命中，从注册表获取并缓存
    cachedRarity = RarityRegistry.getRarity(itemStack);
    RenderCacheManager.cacheItemStackRarity(itemStack, cachedRarity);
}
```

### 5. 颜色获取
```java
import org.yanbwe.raritycore.util.RarityColorUtil;

// 获取稀有度对应的颜色
int rarityLevel = 5; // 传说级别
ChatFormatting chatColor = RarityColorUtil.getRarityChatColor(rarityLevel);
int argbColor = RarityColorUtil.getRarityArgbColor(rarityLevel);

System.out.println("聊天格式颜色: " + chatColor);
System.out.println("ARGB颜色值: " + String.format("0x%08X", argbColor));
```

### 6. 配置管理
```java
import org.yanbwe.raritycore.config.ConfigManager;

// 检查和修改渲染配置
if (ConfigManager.isEnableItemBorderRendering()) {
    System.out.println("边框渲染已启用");
}

ConfigManager.setEnableItemNameColor(false);
ConfigManager.setItemBorderStyle(1); // 实心边框
ConfigManager.setEnableStarDisplay(true); // 启用星星显示
ConfigManager.setStarMode("custom"); // 使用自定义模式

// 保存配置到文件
ConfigManager.saveClientConfig();
```

### 7. 编辑模式操作
```java
import org.yanbwe.raritycore.edit.EditModeManager;
import net.minecraft.world.item.ItemStack;

// 启用编辑模式并设置稀有度
EditModeManager.setEditMode(true);
EditModeManager.setRarity(6); // 设置为神话级别

// 切换到删除模式
EditModeManager.toggleDeleteMode();

// 修改物品稀有度 (仅客户端)
ItemStack itemStack = player.getMainHandItem();
boolean success = EditModeManager.modifyItemRarity(itemStack);
if (success) {
    System.out.println("物品稀有度修改成功");
}

// 获取当前状态
System.out.println("编辑模式: " + EditModeManager.isEditModeEnabled());
System.out.println("当前稀有度: " + EditModeManager.getCurrentRarity());
System.out.println("删除模式: " + EditModeManager.isDeleteModeEnabled());
```

### 8. 命令系统使用
```java
// 在游戏中使用以下命令：

// 稀有度管理
// /raritycore sethand 5          # 设置手中物品为传说级别
// /raritycore setrarity minecraft:diamond 4  # 设置钻石为史诗级别

// 配置管理
// /raritycore reload             # 重新加载配置
// /raritycore config version     # 查看配置版本

// 导出功能
// /raritycore export all         # 导出所有稀有度数据
// /raritycore export mod minecraft  # 导出Minecraft模组数据

// 编辑模式
// /raritycore edit enable        # 启用编辑模式
// /raritycore edit status        # 查看编辑模式状态

// 性能监控
// /raritycore perf stats         # 查看性能统计
// /raritycore perf optimize      # 触发性能优化
```

## 注意事项

### 核心特性
1. **稀有度优先级**：NBT匹配 > 神化模组稀有度 > 本模组配置 > 原版稀有度映射
2. **标准化处理**：所有`getNormalizedRarity`方法自动处理边界值（<1视为1，>7视为7）
3. **网络同步**：稀有度变更会自动同步到所有客户端
4. **本地化支持**：工具提示和界面元素支持多语言本地化

### API使用要点
1. `EditModeManager.modifyItemRarity()` 只能在客户端环境调用
2. 配置更改后需要调用 `saveClientConfig()` 才会持久化到文件
3. `getLocalizedRarityTooltip()` 返回完整的本地化工具提示字符串
4. ItemStack版本的API支持完整的稀有度信息源，包括NBT匹配
5. Item版本的API仅支持基础稀有度查询，不包含NBT匹配

### 配置管理
1. 配置文件支持自动版本控制和升级
2. 使用 `/raritycore config version` 查看当前配置版本
3. 使用 `/raritycore config upgrade` 强制升级配置文件
4. 客户端和服务端配置独立管理

### 缓存系统
1. 双缓存系统默认启用：ID缓存（永久）+ NBT缓存（LRU）
2. 可通过配置文件禁用缓存系统
3. 配置变更时自动刷新缓存
4. 提供详细的缓存统计信息

### NBT匹配系统
1. NBT匹配具有最高优先级
2. 支持多种匹配条件：等于、存在、范围、包含等
3. 支持精确匹配和模糊匹配模式
4. 规则支持优先级排序
5. 提供规则验证和统计功能

### 命令系统
1. 大部分命令需要OP权限（权限等级2）
2. 客户端命令无需特殊权限
3. 支持批量操作和数据导出
4. 提供性能监控和调试功能

### 兼容性
1. 支持神化模组(Apotheosis)稀有度映射
2. 支持精妙核心(Sophisticated Core)兼容
3. 支持精致存储(Refined Storage)集成
4. 提供Mixin扩展点供其他模组集成

## 依赖关系

要使用这些API，需要在 `mods.toml` 中添加依赖：
```toml
[[dependencies.your_mod]]
    modId="raritycore"
    mandatory=true
    versionRange="[1.0,)"
    ordering="AFTER"
    side="BOTH"
```
