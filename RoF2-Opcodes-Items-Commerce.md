[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Loot, items, trade and merchants

51 source-order assignments. The full index supports Ctrl+F by opcode name or hexadecimal value.

### OP_LootRequest

`0x0adf` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L440) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L374)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L391)

### OP_EndLootRequest

`0x30f7` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L441) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L187)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L290)

### OP_LootItem

`0x4dc9` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L442) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L373)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L99) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L2429) · Types referenced: [LootingItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#lootingitem_struct-l1863) (shared), [LootingItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#lootingitem_struct-l2058) (RoF2) · [C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L194) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L6150) · Types referenced: [LootingItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#lootingitem_struct-l2058) (RoF2), [LootingItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#lootingitem_struct-l1863) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L390)

### OP_LootComplete

`0x55c4` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L443) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L372)

[Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L10981)

### OP_BazaarSearch

`0x39d6` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L446) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L83)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L44) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L623) · Types referenced: [BazaarSearchResultsFromDB_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#bazaarsearchresultsfromdb_struct-l6487) (shared), [BazaarSearchMessaging_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#bazaarsearchmessaging_struct-l6534) (shared), [BazaarWelcome_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#bazaarwelcome_struct-l3304) (RoF2), [BazaarWelcome_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#bazaarwelcome_struct-l3082) (shared), [RoF2BazaarTraderBuyerActions](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#rof2bazaartraderbuyeractions-l3131) (RoF2), [BazaarDeliveryCost_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#bazaardeliverycost_struct-l3138) (shared) · [C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L154) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L5291) · Types referenced: [NewBazaarInspect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#newbazaarinspect_struct-l3344) (RoF2), [NewBazaarInspect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#newbazaarinspect_struct-l3120) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L230)

### OP_TraderDelItem

`0x5829` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L447) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L622)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L25) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L4388) · Types referenced: [TraderDelItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#traderdelitem_struct-l3830) (shared), [TraderDelItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#traderdelitem_struct-l3675) (RoF2)

### OP_BecomeTrader

`0x61b3` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L448) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L85)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L45) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L717) · Types referenced: [BecomeTrader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#becometrader_struct-l3764) (shared), [BecomeTrader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#becometrader_struct-l3608) (RoF2), [BazaarWindowRemoveTrader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#bazaarwindowremovetrader_struct-l3613) (RoF2)

### OP_TraderShop

`0x31df` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L449) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L626)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L24) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L4406) · Types referenced: [TraderClick_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#traderclick_struct-l3837) (shared), [TraderClick_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#traderclick_struct-l3683) (RoF2), [RoF2BazaarTraderBuyerActions](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#rof2bazaartraderbuyeractions-l3131) (RoF2), [TraderBuy_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#traderbuy_struct-l3640) (RoF2), [TraderBuy_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#traderbuy_struct-l3786) (shared) · [C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L30) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L6438) · Types referenced: [RoF2BazaarTraderBuyerActions](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#rof2bazaartraderbuyeractions-l3131) (RoF2), [BazaarSearch_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#bazaarsearch_struct-l3311) (RoF2), [BazaarSearchCriteria_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#bazaarsearchcriteria_struct-l3090) (shared), [TraderClick_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#traderclick_struct-l3683) (RoF2), [TraderClick_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#traderclick_struct-l3837) (shared), [BazaarInspect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#bazaarinspect_struct-l3334) (RoF2), [BazaarInspect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#bazaarinspect_struct-l3112) (shared), [TraderBuy_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#traderbuy_struct-l3640) (RoF2), [TraderBuy_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#traderbuy_struct-l3786) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L495)

### OP_TraderBulkSend

`0x6a96` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L450) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L620)

Direction and payload layout are undetermined in this index.

### OP_OfflineBazaarTrader

`0x53d3` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L451) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L618)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L490)

### OP_Trader

`0x4ef5` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L452) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L619)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L131) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L4215) · Types referenced: [Trader_ShowItems_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#trader_showitems_struct-l3779) (shared), [Trader_ShowItems_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#trader_showitems_struct-l3626) (RoF2), [RoF2BazaarTraderBuyerActions](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#rof2bazaartraderbuyeractions-l3131) (RoF2), [Trader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#trader_struct-l3744) (shared), [ClickTrader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#clicktrader_struct-l3597) (RoF2), [TraderPriceUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#traderpriceupdate_struct-l3814) (shared), [TraderPriceUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#traderpriceupdate_struct-l3618) (RoF2), [TraderStatus_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#traderstatus_struct-l3633) (RoF2), [TraderBuy_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#traderbuy_struct-l3640) (RoF2) · [C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L208) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L6356) · Types referenced: [RoF2BazaarTraderBuyerActions](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#rof2bazaartraderbuyeractions-l3131) (RoF2), [BeginTrader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#begintrader_struct-l3590) (RoF2), [ClickTrader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#clicktrader_struct-l3751) (shared), [TraderItemSerial_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#traderitemserial_struct-l3580) (RoF2), [Trader_ShowItems_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#trader_showitems_struct-l3626) (RoF2), [Trader_ShowItems_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#trader_showitems_struct-l3779) (shared), [TraderPriceUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#traderpriceupdate_struct-l3618) (RoF2), [TraderPriceUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#traderpriceupdate_struct-l3814) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L491)

### OP_Barter

`0x243a` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L453) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L80)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L43) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L532) · Types referenced: [BuyerInspectRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#buyerinspectrequest_struct-l3472) (shared), [Buyer_SetAppearance_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#buyer_setappearance_struct-l3185) (RoF2), [RoF2BuyerActions](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#rof2buyeractions-l3148) (RoF2), [BuyerRemoveItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#buyerremoveitem_struct-l3212) (shared), [BuyerRemoveItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#buyerremoveitem_struct-l3192) (RoF2), [BuyerItemSearchResults_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#buyeritemsearchresults_struct-l3511) (shared), [BuyerGeneric_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#buyergeneric_struct-l3224) (shared), [BuyerItemSearchResultEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#buyeritemsearchresultentry_struct-l3255) (RoF2) · [C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L153) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L5231) · Types referenced: [RoF2BuyerActions](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#rof2buyeractions-l3148) (RoF2), [BuyerGeneric_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#buyergeneric_struct-l3224) (shared), [BuyerWelcomeMessageUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#buyerwelcomemessageupdate_struct-l3271) (shared), [BuyerWelcomeMessageUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#buyerwelcomemessageupdate_struct-l3178) (RoF2), [BarterItemSearchLinkRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#barteritemsearchlinkrequest_struct-l3463) (shared), [BarterItemSearchLinkRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#barteritemsearchlinkrequest_struct-l3167) (RoF2) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L228)

### OP_BuyerItems

`0x1a6a` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L454) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L96)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L49) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L872) · Types referenced: [BuyerLineItems_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#buyerlineitems_struct-l3299) (shared), [BuyerGeneric_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#buyergeneric_struct-l3224) (shared), [RoF2BuyerActions](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#rof2buyeractions-l3148) (RoF2), [BuyerLineSearch_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#buyerlinesearch_struct-l3436) (shared), [BuyerBuyLines_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#buyerbuylines_struct-l3327) (shared), [BuyerRemoveItemFromMerchantWindow_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#buyerremoveitemfrommerchantwindow_struct-l3217) (shared), [BuyerLineSellItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#buyerlinesellitem_struct-l3346) (shared) · [C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L159) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L5369) · Types referenced: [RoF2BuyerActions](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#rof2buyeractions-l3148) (RoF2), [BuyerBuyLines_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#buyerbuylines_struct-l3327) (shared), [BuyerLineItems_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#buyerlineitems_struct-l3299) (shared), [BuyerLineTradeItems_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#buyerlinetradeitems_struct-l3276) (shared), [BuyerGeneric_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#buyergeneric_struct-l3224) (shared), [BuyerLineSellItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#buyerlinesellitem_struct-l3346) (shared)

### OP_TraderBuy

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L455) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L621)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L132) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L4360) · Types referenced: [TraderBuy_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#traderbuy_struct-l3786) (shared), [TraderBuy_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#traderbuy_struct-l3640) (RoF2) · [C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L209) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L6416) · Types referenced: [TraderBuy_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#traderbuy_struct-l3640) (RoF2), [TraderBuy_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#traderbuy_struct-l3786) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L492)

### OP_ShopItem

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L456) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L568)

Direction and payload layout are undetermined in this index.

### OP_BazaarInspect

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L457) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L82)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L229)

### OP_Bazaar

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L458) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L81)

Direction and payload layout are undetermined in this index.

### OP_TraderItemUpdate

`0x0000` · Zero / unmapped · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L459) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L625)

Direction and payload layout are undetermined in this index.

### OP_TradeRequest

`0x77b5` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L462) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L623)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L493)

### OP_TradeAcceptClick

`0x69e2` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L463) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L614)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L488)

### OP_TradeRequestAck

`0x14bf` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L464) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L624)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L494) · [Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L16761) · Shared construction type [TradeRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#traderequest_struct-l2601)

### OP_TradeCoins

`0x4206` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L465) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L616)

Direction and payload layout are undetermined in this index.

### OP_FinishTrade

`0x3993` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L466) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L206)

[Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L16446)

### OP_CancelTrade

`0x354c` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L467) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L101)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L50) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L1112) · Types referenced: [CancelTrade_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#canceltrade_struct-l2620) (shared), [CancelTrade_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#canceltrade_struct-l2717) (RoF2) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L241)

### OP_TradeMoneyUpdate

`0x68c2` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L468) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L617)

Direction and payload layout are undetermined in this index.

### OP_MoneyUpdate

`0x640c` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L469) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L418)

Direction and payload layout are undetermined in this index.

### OP_TradeBusy

`0x5505` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L470) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L615)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L489)

### OP_FinishWindow

`0x7349` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L473) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L207)

Direction and payload layout are undetermined in this index.

### OP_FinishWindow2

`0x40ef` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L474) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L208)

Direction and payload layout are undetermined in this index.

### OP_ItemVerifyRequest

`0x189c` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L478) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L332)

[C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L192) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L6123) · Types referenced: [ItemVerifyRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#itemverifyrequest_struct-l4731) (RoF2), [ItemVerifyRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#itemverifyrequest_struct-l5308) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L369)

### OP_ItemVerifyReply

`0x097b` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L479) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L331)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L96) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L2374) · Types referenced: [ItemVerifyReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#itemverifyreply_struct-l5314) (shared), [ItemVerifyReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#itemverifyreply_struct-l4738) (RoF2) · [Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L10105) · Shared construction type [ItemVerifyReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#itemverifyreply_struct-l5314)

### OP_ItemAdvancedLoreText

`0x023b` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L481)

Direction and payload layout are undetermined in this index.

### OP_ShopPlayerSell

`0x791b` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L484) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L570)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L121) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L3804) · Types referenced: [Merchant_Purchase_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#merchant_purchase_struct-l2255) (shared), [Merchant_Purchase_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#merchant_purchase_struct-l2296) (RoF2) · [C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L206) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L6327) · Types referenced: [Merchant_Purchase_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#merchant_purchase_struct-l2296) (RoF2), [Merchant_Purchase_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#merchant_purchase_struct-l2255) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L471) · [Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L15398) · Shared construction type [Merchant_Purchase_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#merchant_purchase_struct-l2255)

### OP_ShopRequest

`0x4fed` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L485) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L576)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L472) · [Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L15603) · Shared construction type [MerchantClick_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#merchantclick_struct-l2155)

### OP_ShopEnd

`0x30a8` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L486) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L566)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L469)

### OP_ShopEndConfirm

`0x3196` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L487) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L567)

[Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L16875)

### OP_ShopPlayerBuy

`0x0ddd` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L488) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L569)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L120) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L3790) · Types referenced: [Merchant_Sell_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#merchant_sell_struct-l2247) (shared), [Merchant_Sell_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#merchant_sell_struct-l2284) (RoF2) · [C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L205) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L6313) · Types referenced: [Merchant_Sell_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#merchant_sell_struct-l2284) (RoF2), [Merchant_Sell_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#merchant_sell_struct-l2247) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L470) · [Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L15191) · Shared construction type [Merchant_Sell_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#merchant_sell_struct-l2247)

### OP_ShopDelItem

`0x724f` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L489) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L565)

[Zone packet construction](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L15294) · Shared construction type [Merchant_DelItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#merchant_delitem_struct-l2261)

### OP_ShopSendParcel

`0x3a5d` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L490) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L571)

[C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L207) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L6341) · Types referenced: [Parcel_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#parcel_struct-l5489) (RoF2), [Parcel_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#parcel_struct-l2171) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L414)

### OP_ShopDeleteParcel

`0x47f1` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L491) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L572)

Direction and payload layout are undetermined in this index.

### OP_ShopRetrieveParcel

`0x7013` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L492) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L574)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L415)

### OP_ShopParcelIcon

`0x46f0` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L493) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L575)

Direction and payload layout are undetermined in this index.

### OP_ClickObject

`0x4aa1` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L496) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L119)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L249)

### OP_ClickObjectAction

`0x0c1e` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L497) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L120)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L54) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L1228) · Types referenced: [ClickObjectAction_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#clickobjectaction_struct-l2888) (shared), [ClickObjectAction_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#clickobjectaction_struct-l2987) (RoF2) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L250)

### OP_ClearObject

`0x7a11` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L498) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L116)

Direction and payload layout are undetermined in this index.

### OP_RecipeDetails

`0x6e02` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L499) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L489)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L443)

### OP_RecipesFavorite

`0x71b1` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L500) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L491)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L444)

### OP_RecipesSearch

`0x6290` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L501) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L492)

[Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L445)

### OP_RecipeReply

`0x1db6` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L502) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L490)

Direction and payload layout are undetermined in this index.

### OP_RecipeAutoCombine

`0x40d7` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L503) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L488)

[S→C encode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L110) · [S→C encode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L3490) · Types referenced: [RecipeAutoCombine_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#recipeautocombine_struct-l4347) (shared), [RecipeAutoCombine_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#recipeautocombine_struct-l3997) (RoF2), [InventorySlot_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#inventoryslot_struct-l57) (RoF2) · [C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L200) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L6254) · Types referenced: [RecipeAutoCombine_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#recipeautocombine_struct-l3997) (RoF2), [RecipeAutoCombine_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#recipeautocombine_struct-l4347) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L442)

### OP_TradeSkillCombine

`0x579a` · Assigned · [Mapping](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/utils/patches/patch_RoF2.conf#L504) · [Server enum](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/emu_oplist.h#L627)

[C→S decode registered](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_ops.h#L210) · [C→S decode body](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2.cpp#L6558) · Types referenced: [NewCombine_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#newcombine_struct-l3953) (RoF2), [NewCombine_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#newcombine_struct-l4305) (shared) · [Zone input](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/zone/client_packet.cpp#L496)
