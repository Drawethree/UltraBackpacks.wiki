```yaml
debug-mode: false
backpack-slot: 8
backpack-item: CHEST
#If you would like to use Base64 custom player skulls, just uncomment this line an change the Material in backpack-item to PLAYER_HEAD
#backpack-item-base64: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvN2YzY2E0ZjdjOTJkZGUzYTc3ZWM1MTBhNzRiYThjMmU4ZDBlYzdiODBmMGUzNDhjYzZkZGRkNmI0NThiZCJ9fX0=
backpack-name: "&eBackpack &7(Click)"
backpack-lore:
  - " "
  - "&a&lInformation:"
  - " &a&l| Storage &8[%progress_bar%&8]"
  - " "
  - "&c&lEnchantments:"
  - " &c&l| &fAuto Sell %autosell%"
  - " &c&l| &fCapacity %capacity%"
  - " &c&l| &fSell Multi %sellmulti%"
  - " "
  - "&e&lBlocks:"
  - "%blocks%"
sell-all-cooldown: 5
autosell-interval: 5
auto-pickup:
  - world
auto-smelt: true
fortune-blocks:
  - COBBLESTONE
  - STONE
  - COAL
  - REDSTONE
  - IRON_INGOT
  - GOLD_INGOT
  - DIAMOND
  - EMERALD
  - COAL_BLOCK
  - REDSTONE_BLOCK
  - IRON_BLOCK
  - GOLD_BLOCK
  - DIAMOND_BLOCK
  - EMERALD_BLOCK
sellable-items:
  COBBLESTONE: 85.0
  STONE: 100.0
  COAL: 150.0
  REDSTONE: 215
  IRON_INGOT: 390
  GOLD_INGOT: 550
  DIAMOND: 780
  EMERALD: 900
  COAL_BLOCK: 1350
  REDSTONE_BLOCK: 1935
  IRON_BLOCK: 3510
  GOLD_BLOCK: 4950
  DIAMOND_BLOCK: 7020
  EMERALD_BLOCK: 8100
  PRISMARINE: 10000
  OBSIDIAN: 12000
  QUARTZ: 50000
sell_all_message:
  - '&8&m------&e&lUltraBackpacks&8&m------'
  - '&bItems Sold&7: &f%items%'
  - '&bAmount&7: &a$&f%amount%'
  - '&8&m-----------------------------'
enchants:
  autosell:
    Name: Auto Sell
    MaxLevel: 1000
    DefaultLevel: 1
    LevelPriceIncrease: 1000
    ItemsSoldIncrease: 50
    BaseItemsSold: 50
  sellmulti:
    Name: Sell Multi
    MaxLevel: 1000
    DefaultLevel: 1
    LevelPriceIncrease: 1000
    BaseMulti: 1.0
    MultiIncreasePerLevel: 0.01
  capacity:
    Name: Capacity
    MaxLevel: -1
    DefaultLevel: 1
    LevelPriceIncrease: 50
    BaseStorage: 1000
    StorageIncreasePerLevel: 1000
backpack_gui:
  title: "&a&lYour Backpack"
  FillItem: LIME_STAINED_GLASS_PANE
  EnchantItem:
    Slot: 10
    Material: BOOK
    Name: "&b&lEnchant"
    Lore:
      - "&7Click to go to &benchant &7your backpack"
  EmptyItem:
    Slot: 13
    Material: ENDER_CHEST
    Name: "&c&lEmpty Backpack"
    Lore:
      - "&7Click to &cempty your backpack &7into your inventory"
  SellItem:
    Slot: 16
    Material: GOLD_INGOT
    Name: "&a&lSell All"
    Lore:
      - "&7Click to &asell your backpack contents"
enchant_gui:
  title: "&9&lUpgrade Shop"
  AutoSell:
    Material: CHEST
    Name: "&b&lAutoSell"
    Lore:
      - " "
      - "&7Automatically sell your mined blocks every 5 seconds."
      - " "
      - "&fPrice: &2$&a%cost%"
      - "&fLevel: &c%level%&7/&a%max_level%"
      - " "
      - "&eExtras"
      - " &e&l| &fPress &e&lQ &fto purchase as many levels of this"
      - " &e&l| &fenchantment as you can afford."
      - " "
      - "&aLeft Click to enchant"
      - "&eRight click to preview upgrade"
  SellMulti:
    Material: CHEST
    Name: "&b&lSell Multi"
    Lore:
      - " "
      - "&7Increase the amount of money you make from each block."
      - " "
      - "&fPrice: &2$&a%cost%"
      - "&fLevel: &c%level%&7/&a%max_level%"
      - " "
      - "&eExtras"
      - " &e&l| &fPress &e&lQ &fto purchase as many levels of this"
      - " &e&l| &fenchantment as you can afford."
      - " "
      - "&aLeft Click to enchant"
      - "&eRight click to preview upgrade"
  Capacity:
    Material: CHEST
    Name: "&b&lCapacity"
    Lore:
      - " "
      - "&7Increase your virtual block storage size."
      - " "
      - "&fPrice: &2$&a%cost%"
      - "&fLevel: &c%level%&7/&a%max_level%"
      - " "
      - "&eExtras"
      - " &e&l| &fPress &e&lQ &fto purchase as many levels of this"
      - " &e&l| &fenchantment as you can afford."
      - " "
      - "&aLeft Click to enchant"
      - "&eRight click to preview upgrade"
enchant_gui_preview:
  title: "&9&lPreview: %enchant%"
  BackItem:
    Slot: 8
    Material: ARROW
    Name: "&c&lBack"
    Lore:
      - "&7Click to go back to previous gui"
  CurrentItem:
    AutoSell:
      Material: CHEST
      Name: "&a&lCurrent"
      Lore:
        - "&7Automatically sell your backpack's"
        - "&7content every 5 seconds."
        - " "
        - "&a&lCurrent Stats:"
        - " &a&l| &fEnchant: &aAuto Sell"
        - " &a&l| &fLevel: &a%enchant_level%"
        - " &a&l| &fMax Level: &a%enchant_max_level%"
        - " &a&l| &fSell up to &a%blocks% &fblocks/proc."
    SellMulti:
      Material: CHEST
      Name: "&a&lCurrent"
      Lore:
        - "&7Increases the amount of money"
        - "&7made from each block broken."
        - " "
        - "&a&lCurrent Stats:"
        - " &a&l| &fEnchant: &aSell Multi"
        - " &a&l| &fLevel: &a%enchant_level%"
        - " &a&l| &fMax Level: &a%enchant_max_level%"
        - " &a&l| &fSell Multiplier: &a%multiplier%x"
    Capacity:
      Material: CHEST
      Name: "&a&lCurrent"
      Lore:
        - "&7Increases your backpack's"
        - "&7storage capacity."
        - " "
        - "&a&lCurrent Stats:"
        - " &a&l| &fEnchant: &aCapacity"
        - " &a&l| &fLevel: &a%enchant_level%"
        - " &a&l| &fMax Level: &a%enchant_max_level%"
        - " &a&l| &fStore up to &a%blocks% &fblocks"
  PreviewItem:
    AutoSell:
      Material: GREEN_STAINED_GLASS_PANE
      Name: "&e&lPreview &7(+%levels% Levels)"
      Lore:
        - "&7Automatically sell your backpack's"
        - "&7content every 5 seconds."
        - " "
        - "&a&lCurrent Stats:"
        - " &a&l| &fEnchant: &aAuto Sell"
        - " &a&l| &fLevel: &a%enchant_level%"
        - " &a&l| &fMax Level: &a%enchant_max_level%"
        - " &a&l| &fSell up to &a%blocks% &fblocks/proc."
        - " "
        - "&e&lUpgraded Stats:"
        - " &e&l| &fEnchant: &eAuto Sell"
        - " &e&l| &fLevel: &e%enchant_level_new%"
        - " &e&l| &fMax Level: &e%enchant_max_level%"
        - " &e&l| &fSell up to &e%blocks_new% &fblocks/proc."
        - " "
        - "&7Price to upgrade: &a$%price%"
        - "&a[Left-Click to Enchant]"
    SellMulti:
      Material: GREEN_STAINED_GLASS_PANE
      Name: "&e&lPreview &7(+%levels% Levels)"
      Lore:
        - "&7Increases the amount of money"
        - "&7made from each block broken."
        - " "
        - "&a&lCurrent Stats:"
        - " &a&l| &fEnchant: &aSell Multi"
        - " &a&l| &fLevel: &a%enchant_level%"
        - " &a&l| &fMax Level: &a%enchant_max_level%"
        - " &a&l| &fSell Multiplier: &a%multiplier%x"
        - " "
        - "&e&lUpgraded Stats:"
        - " &e&l| &fEnchant: &eSell Multi"
        - " &e&l| &fLevel: &e%enchant_level_new%"
        - " &e&l| &fMax Level: &e%enchant_max_level%"
        - " &e&l| &fSell Multiplier: &a%multiplier_new%x"
        - " "
        - "&7Price to upgrade: &a$%price%"
        - "&a[Left-Click to Enchant]"
    Capacity:
      Material: GREEN_STAINED_GLASS_PANE
      Name: "&e&lPreview &7(+%levels% Levels)"
      Lore:
        - "&7Increases your backpack's"
        - "&7storage capacity."
        - " "
        - "&a&lCurrent Stats:"
        - " &a&l| &fEnchant: &aCapacity"
        - " &a&l| &fLevel: &a%enchant_level%"
        - " &a&l| &fMax Level: &a%enchant_max_level%"
        - " &a&l| &fStore up to &a%blocks% &fblocks"
        - " "
        - "&e&lUpgraded Stats:"
        - " &e&l| &fEnchant: &eCapacity"
        - " &e&l| &fLevel: &e%enchant_level_new%"
        - " &e&l| &fMax Level: &e%enchant_max_level%"
        - " &e&l| &fStore up to &a%blocks_new% &fblocks"
        - " "
        - "&7Price to upgrade: &a$%price%"
        - "&a[Left-Click to Enchant]"
enchant_gui_upgrade:
  title: "&9&lUpgrade: %enchant%"
  BackItem:
    Slot: 8
    Material: ARROW
    Name: "&c&lBack"
    Lore:
      - "&7Click to go back to previous gui"
  UpgradeItem:
    Material: GREEN_STAINED_GLASS_PANE
    Name: "&7[&eUpgrade %levels% Levels&7]"
    Lore:
      - "&7Add %levels% levels of this enchantment to this item."
      - "&7Price: &a$%price%"
messages:
  no_permission: "&cYou do not have permission to do that."
  autosell_on: "&7You have turned &aon &7autosell"
  autosell_off: "&7You have turned &coff &7autosell"
  autosell_msg_on: "&7You have turned &aon &7autosell messages"
  autosell_msg_off: "&7You have turned &coff &7autosell messages"
  no_money: "&cYou do not have enough money!"
  no_tokens: "&cYou do not have enough tokens!"
  enchant_buy: "&fYou have bought &e%levels% levels &fof &e%enchant%&f."
  enchant_max: "&cYou have maxed this enchant!"
  enchant_buy_exceed: "&cThat transaction would exceed the max level for this enchant."
  sell_cooldown: "&cPlease wait &e%time% second(s) &cto use &e/sellall &cagain."
  backpack_empty: "&cYou have no items in your backpack!"
  backpack_empty_done: "&fYou have moved items from your backpack to your inventory!"
  backpack_received: "&aYou have received backpack!"
  backpack_removed: "&cYour backpack was removed!"
  sell_all_no_items: "&cYou have no items to sell."
```