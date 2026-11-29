[Protocol home](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Protocol) · [Opcode index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Opcode-Index) · [Layout index](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layout-Index) · [Serialized formats](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Wire-Formats)

## Packet layout index

Use **Ctrl+F** for a type name. Each entry links to fields and the pinned declaration.

### RoF2 patch layouts

- [AA_Ability to Animation_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01) (30 declarations)
- [AnnoyingZoneUnknown_Struct to BandolierItem_Struct_Old](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02) (30 declarations)
- [BandolierSet_Struct to BuyerItemSearchResults_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03) (30 declarations)
- [BuyerLineItemsSearch_Struct to Consent_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04) (30 declarations)
- [ConsentResponse_Struct to EvolveItemToggle_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05) (30 declarations)
- [EvolveXPWindowReceive_Struct to GMTrainee_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06) (30 declarations)
- [GMTrainEnd_Struct to GuildMakeLeader](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07) (30 declarations)
- [GuildManageRemove_Struct to ItemPacketType](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08) (30 declarations)
- [ItemProperties_Struct to Membership_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09) (30 declarations)
- [MemorizeSpell_Struct to MobHealth_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10) (30 declarations)
- [MobRename_Struct to PotionBelt_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11) (30 declarations)
- [PotionBelt_Struct_Old to SayLinkBodyFrame_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12) (30 declarations)
- [SelectTributeReply_Struct to Stun_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13) (30 declarations)
- [Surname_Struct to TintProfile](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14) (30 declarations)
- [TintProfile anonymous union at L185 to TypelessInventorySlot_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15) (30 declarations)
- [Underworld_Struct to ZoneUnavail_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16) (30 declarations)

| Type | Kind | Size or scope |
| --- | --- | --- |
| [AA_Ability](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#aa_ability-l4581) | struct | 16 B (packed declaration) |
| [AA_Action](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#aa_action-l4633) | struct | 16 B (packed declaration) |
| [AA_Array](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#aa_array-l911) | struct | 12 B (packed declaration) |
| [AA_List](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#aa_list-l4629) | struct | Size not derived |
| [AAExpUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#aaexpupdate_struct-l4642) | struct | 12 B (packed declaration) |
| [AATable_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#aatable_struct-l4663) | struct | Size not derived |
| [AcceptNewTask_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#acceptnewtask_struct-l4186) | struct | 12 B (packed declaration) |
| [Action_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#action_struct-l1464) | struct | 39 B (packed declaration) |
| [ActionAlt_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#actionalt_struct-l1486) | struct | 56 B (packed declaration) |
| [Adventure_Purchase_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#adventure_purchase_struct-l2423) | struct | 16 B (packed declaration) |
| [Adventure_Sell_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#adventure_sell_struct-l2430) | struct | 24 B (packed declaration) |
| [AdventureFinish_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#adventurefinish_struct-l2451) | struct | 8 B (packed declaration) |
| [AdventureInfo](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#adventureinfo-l143) | struct | Size not derived |
| [AdventureLeaderboard_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#adventureleaderboard_struct-l2483) | struct | 20 B (packed declaration) |
| [AdventureLeaderboardEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#adventureleaderboardentry_struct-l2475) | struct | 72 B (packed declaration) |
| [AdventureMerchant_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#adventuremerchant_struct-l4551) | struct | 8 B (packed declaration) |
| [AdventurePoints_Update_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#adventurepoints_update_struct-l2439) | struct | 260 B (packed declaration) |
| [AdventureRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#adventurerequest_struct-l2456) | struct | 8 B (packed declaration) |
| [AdventureRequestResponse_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#adventurerequestresponse_struct-l2460) | struct | 2084 B (packed declaration) |
| [AltAdvStats_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#altadvstats_struct-l4650) | struct | 12 B (packed declaration) |
| [AltCurrencyDefinition_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#altcurrencydefinition_struct-l2310) | struct | 8 B (packed declaration) |
| [AltCurrencyPopulate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#altcurrencypopulate_struct-l2336) | struct | Size not derived |
| [AltCurrencyPopulateEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#altcurrencypopulateentry_struct-l2324) | struct | 25 B (packed declaration) |
| [AltCurrencyPurchaseItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#altcurrencypurchaseitem_struct-l2399) | struct | 12 B (packed declaration) |
| [AltCurrencyReclaim_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#altcurrencyreclaim_struct-l2407) | struct | 16 B (packed declaration) |
| [AltCurrencySelectItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#altcurrencyselectitem_struct-l2356) | struct | 80 B (packed declaration) |
| [AltCurrencySelectItemReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#altcurrencyselectitemreply_struct-l2384) | struct | 88 B (packed declaration) |
| [AltCurrencySellItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#altcurrencysellitem_struct-l2414) | struct | 20 B (packed declaration) |
| [AltCurrencyUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#altcurrencyupdate_struct-l2344) | struct | 88 B (packed declaration) |
| [Animation_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-01#animation_struct-l1454) | struct | 4 B (packed declaration) |
| [AnnoyingZoneUnknown_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#annoyingzoneunknown_struct-l4690) | struct | 8 B (packed declaration) |
| [Anonymous enum at L3268](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#anonymous-enum-at-l3268-l3268) | enum | Size not derived |
| [Anonymous enum at L3284](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#anonymous-enum-at-l3284-l3284) | enum | Size not derived |
| [Anonymous enum at L4489](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#anonymous-enum-at-l4489-l4489) | enum | Size not derived |
| [Anonymous enum at L936](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#anonymous-enum-at-l936-l936) | enum | Size not derived |
| [Anonymous struct at L1023](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#anonymous-struct-at-l1023-l1023) | struct | 64 B (packed declaration) |
| [Anonymous struct at L1047](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#anonymous-struct-at-l1047-l1047) | struct | Size not derived |
| [Anonymous struct at L1091](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#anonymous-struct-at-l1091-l1091) | struct | 440 B (packed declaration) |
| [Anonymous struct at L173](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#anonymous-struct-at-l173-l173) | struct | 4 B (packed declaration) |
| [Anonymous struct at L186](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#anonymous-struct-at-l186-l186) | struct | Size not derived |
| [Anonymous struct at L493](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#anonymous-struct-at-l493-l493) | struct | 180 B (packed declaration) |
| [Anonymous struct at L999](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#anonymous-struct-at-l999-l999) | struct | 64 B (packed declaration) |
| [ApplyPoison_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#applypoison_struct-l4725) | struct | 12 B (packed declaration) |
| [ApproveWorld_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#approveworld_struct-l3462) | struct | 544 B (packed declaration) |
| [ApproveZone_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#approvezone_struct-l3853) | struct | 72 B (packed declaration) |
| [Arrow_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#arrow_struct-l4519) | struct | 116 B (packed declaration) |
| [AugmentInfo_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#augmentinfo_struct-l5062) | struct | 76 B (packed declaration) |
| [AugmentItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#augmentitem_struct-l2799) | struct | 40 B (packed declaration) |
| [AugSlotStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#augslotstruct-l4886) | struct | 6 B (packed declaration) |
| [AvailableTaskData1_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#availabletaskdata1_struct-l4230) | struct | 16 B (packed declaration) |
| [AvailableTaskData2_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#availabletaskdata2_struct-l4237) | struct | Size not derived |
| [AvailableTaskHeader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#availabletaskheader_struct-l4224) | struct | 12 B (packed declaration) |
| [AvailableTaskTrailer_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#availabletasktrailer_struct-l4241) | struct | Size not derived |
| [AvaliableTask_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#avaliabletask_struct-l4200) | struct | Inactive example |
| [Bandolier_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#bandolier_struct-l960) | struct | Size not derived |
| [Bandolier_Struct_Old](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#bandolier_struct_old-l966) | struct | Size not derived |
| [BandolierCreate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#bandoliercreate_struct-l4496) | struct | 40 B (packed declaration) |
| [BandolierDelete_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#bandolierdelete_struct-l4505) | struct | 40 B (packed declaration) |
| [BandolierItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#bandolieritem_struct-l944) | struct | Size not derived |
| [BandolierItem_Struct_Old](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-02#bandolieritem_struct_old-l952) | struct | 72 B (packed declaration) |
| [BandolierSet_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#bandolierset_struct-l4512) | struct | 40 B (packed declaration) |
| [BankerChange_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#bankerchange_struct-l4348) | struct | 32 B (packed declaration) |
| [BarterItemSearchLinkRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#barteritemsearchlinkrequest_struct-l3167) | struct | 32 B (packed declaration) |
| [BazaarDeliveryCost_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#bazaardeliverycost_struct-l3297) | struct | 16 B (packed declaration) |
| [BazaarInspect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#bazaarinspect_struct-l3334) | struct | 40 B (packed declaration) |
| [BazaarReturnDone_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#bazaarreturndone_struct-l3354) | struct | 20 B (packed declaration) |
| [BazaarSearch_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#bazaarsearch_struct-l3311) | struct | Size not derived |
| [BazaarSearchDetails_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#bazaarsearchdetails_struct-l3362) | struct | Size not derived |
| [BazaarSearchResults_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#bazaarsearchresults_struct-l3373) | struct | Size not derived |
| [BazaarWelcome_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#bazaarwelcome_struct-l3304) | struct | 16 B (packed declaration) |
| [BazaarWindowRemoveTrader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#bazaarwindowremovetrader_struct-l3613) | struct | 8 B (packed declaration) |
| [BazaarWindowStart_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#bazaarwindowstart_struct-l3291) | struct | 4 B (packed declaration) |
| [BecomeCorpse_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#becomecorpse_struct-l1558) | struct | 16 B (packed declaration) |
| [BecomeNPC_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#becomenpc_struct-l3076) | struct | 8 B (packed declaration) |
| [BecomeTrader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#becometrader_struct-l3608) | struct | 8 B (packed declaration) |
| [BeginCast_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#begincast_struct-l720) | struct | 10 B (packed declaration) |
| [BeginTrader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#begintrader_struct-l3590) | struct | Size not derived |
| [BindStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#bindstruct-l1059) | struct | 20 B (packed declaration) |
| [BindWound_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#bindwound_struct-l1410) | struct | 8 B (packed declaration) |
| [BlockedBuffs_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#blockedbuffs_struct-l4700) | struct | Size not derived |
| [BookButton_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#bookbutton_struct-l2931) | struct | 16 B (packed declaration) |
| [BookRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#bookrequest_struct-l2919) | struct | 8216 B (packed declaration) |
| [BookText_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#booktext_struct-l2911) | struct | Size not derived |
| [BuffIcon_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#bufficon_struct-l802) | struct | Inactive example |
| [BuffIconEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#bufficonentry_struct-l792) | struct | Inactive example |
| [BuffRemoveRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#buffremoverequest_struct-l783) | struct | 8 B (packed declaration) |
| [BulkItemPacket_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#bulkitempacket_struct-l1774) | struct | Size not derived |
| [Buyer_SetAppearance_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#buyer_setappearance_struct-l3185) | struct | 76 B (packed declaration) |
| [BuyerItemSearchResultEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#buyeritemsearchresultentry_struct-l3255) | struct | 76 B (packed declaration) |
| [BuyerItemSearchResults_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-03#buyeritemsearchresults_struct-l3262) | struct | Size not derived |
| [BuyerLineItemsSearch_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#buyerlineitemssearch_struct-l3220) | struct | Size not derived |
| [BuyerLineSearch_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#buyerlinesearch_struct-l3233) | struct | Size not derived |
| [BuyerLineSellItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#buyerlinesellitem_struct-l3199) | struct | Size not derived |
| [BuyerRemoveItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#buyerremoveitem_struct-l3192) | struct | 16 B (packed declaration) |
| [BuyerStart_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#buyerstart_struct-l3239) | struct | Size not derived |
| [BuyerWelcomeMessageUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#buyerwelcomemessageupdate_struct-l3178) | struct | 328 B (packed declaration) |
| [CancelTask_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#canceltask_struct-l4193) | struct | 8 B (packed declaration) |
| [CancelTrade_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#canceltrade_struct-l2717) | struct | 8 B (packed declaration) |
| [CastSpell_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#castspell_struct-l728) | struct | 44 B (packed declaration) |
| [ChannelMessage_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#channelmessage_struct-l1353) | struct | Size not derived |
| [CharacterSelect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#characterselect_struct-l276) | struct | Size not derived |
| [CharacterSelectEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#characterselectentry_struct-l237) | struct | Size not derived |
| [CharCreate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#charcreate_struct-l870) | struct | 96 B (packed declaration) |
| [CharCreate_Struct_Temp](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#charcreate_struct_temp-l904) | struct | Size not derived |
| [Charm_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#charm_struct-l681) | struct | 12 B (packed declaration) |
| [CharSelectEquip](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#charselectequip-l235) | struct | Size not derived |
| [Checksum_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#checksum_struct-l5484) | struct | 2056 B (packed declaration) |
| [ClickDoor_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#clickdoor_struct-l3057) | struct | 16 B (packed declaration) |
| [ClickEffectStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#clickeffectstruct-l4953) | struct | 30 B (packed declaration) |
| [ClickObject_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#clickobject_struct-l2972) | struct | 8 B (packed declaration) |
| [ClickObjectAction_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#clickobjectaction_struct-l2987) | struct | 92 B (packed declaration) |
| [ClickTrader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#clicktrader_struct-l3597) | struct | Size not derived |
| [ClientError_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#clienterror_struct-l3468) | struct | 32320 B (packed declaration) |
| [ClientTarget_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#clienttarget_struct-l1316) | struct | 4 B (packed declaration) |
| [ClientZoneEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#clientzoneentry_struct-l545) | struct | 76 B (packed declaration) |
| [CloseContainer_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#closecontainer_struct-l3005) | struct | 60 B (packed declaration) |
| [ColoredText_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#coloredtext_struct-l4569) | struct | Size not derived |
| [CombatAbility_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#combatability_struct-l2175) | struct | 12 B (packed declaration) |
| [CombatDamage_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#combatdamage_struct-l1511) | struct | 30 B (packed declaration) |
| [Consent_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-04#consent_struct-l4547) | struct | Size not derived |
| [ConsentResponse_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#consentresponse_struct-l846) | struct | 193 B (packed declaration) |
| [Consider_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#consider_struct-l1531) | struct | 20 B (packed declaration) |
| [Consume_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#consume_struct-l1780) | struct | 24 B (packed declaration) |
| [CrystalCountUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#crystalcountupdate_struct-l5459) | struct | 16 B (packed declaration) |
| [Death_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#death_struct-l1546) | struct | 32 B (packed declaration) |
| [DeleteItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#deleteitem_struct-l1814) | struct | 28 B (packed declaration) |
| [DeleteSpawn_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#deletespawn_struct-l1340) | struct | 5 B (packed declaration) |
| [DeleteSpell_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#deletespell_struct-l695) | struct | 8 B (packed declaration) |
| [Disciplines_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#disciplines_struct-l918) | struct | Size not derived |
| [DisciplineTimer_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#disciplinetimer_struct-l923) | struct | 12 B (packed declaration) |
| [Door_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#door_struct-l3019) | struct | 100 B (packed declaration) |
| [DoorSpawns_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#doorspawns_struct-l3049) | struct | Size not derived |
| [Duel_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#duel_struct-l101) | struct | 8 B (packed declaration) |
| [DuelResponse_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#duelresponse_struct-l107) | struct | 12 B (packed declaration) |
| [DynamicWall_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#dynamicwall_struct-l4471) | struct | 80 B (packed declaration) |
| [DynamicZoneChooseZone_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#dynamiczonechoosezone_struct-l5232) | struct | Size not derived |
| [DynamicZoneChooseZoneEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#dynamiczonechoosezoneentry_struct-l5221) | struct | Size not derived |
| [DynamicZoneChooseZoneReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#dynamiczonechoosezonereply_struct-l5239) | struct | 52 B (packed declaration) |
| [DynamicZoneCompass_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#dynamiczonecompass_struct-l5214) | struct | Size not derived |
| [DynamicZoneCompassEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#dynamiczonecompassentry_struct-l5203) | struct | 24 B (packed declaration) |
| [DynamicZoneInfo_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#dynamiczoneinfo_struct-l5127) | struct | 208 B (packed declaration) |
| [DynamicZoneLeaderName_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#dynamiczoneleadername_struct-l5174) | struct | 72 B (packed declaration) |
| [DynamicZoneMemberEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#dynamiczonememberentry_struct-l5138) | struct | Size not derived |
| [DynamicZoneMemberList_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#dynamiczonememberlist_struct-l5144) | struct | Size not derived |
| [DynamicZoneMemberListName_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#dynamiczonememberlistname_struct-l5151) | struct | 76 B (packed declaration) |
| [Emote_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#emote_struct-l2811) | struct | 1028 B (packed declaration) |
| [EnterWorld_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#enterworld_struct-l46) | struct | 72 B (packed declaration) |
| [EntityId_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#entityid_struct-l95) | struct | 4 B (packed declaration) |
| [EnvDamage2_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#envdamage2_struct-l3115) | struct | 39 B (packed declaration) |
| [EvolveItemToggle_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-05#evolveitemtoggle_struct-l5504) | struct | 24 B (packed declaration) |
| [EvolveXPWindowReceive_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#evolvexpwindowreceive_struct-l5512) | struct | 24 B (packed declaration) |
| [EvolveXPWindowSendDetails_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#evolvexpwindowsenddetails_struct-l5519) | struct | Size not derived |
| [EvolvingItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#evolvingitem_struct-l4777) | struct | 25 B (packed declaration) |
| [ExpansionInfo_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#expansioninfo_struct-l4720) | struct | 68 B (packed declaration) |
| [ExpeditionCommand_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#expeditioncommand_struct-l5181) | struct | 72 B (packed declaration) |
| [ExpeditionCommandSwap_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#expeditioncommandswap_struct-l5188) | struct | 136 B (packed declaration) |
| [ExpeditionExpireWarning](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#expeditionexpirewarning-l5196) | struct | 12 B (packed declaration) |
| [ExpeditionInvite_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#expeditioninvite_struct-l5101) | struct | 272 B (packed declaration) |
| [ExpeditionInviteResponse_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#expeditioninviteresponse_struct-l5114) | struct | 80 B (packed declaration) |
| [ExpeditionLockoutTimerEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#expeditionlockouttimerentry_struct-l5159) | struct | Size not derived |
| [ExpeditionLockoutTimers_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#expeditionlockouttimers_struct-l5167) | struct | Size not derived |
| [ExpUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#expupdate_struct-l1744) | struct | 8 B (packed declaration) |
| [FaceChange_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#facechange_struct-l2673) | struct | 24 B (packed declaration) |
| [FindPerson_Point](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#findperson_point-l4040) | struct | 12 B (packed declaration) |
| [FindPersonRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#findpersonrequest_struct-l4046) | struct | 40 B (packed declaration) |
| [FindPersonResult_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#findpersonresult_struct-l4058) | struct | Size not derived |
| [FormattedMessage_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#formattedmessage_struct-l3690) | struct | Size not derived |
| [GetItems_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#getitems_struct-l3604) | struct | 800 B (packed declaration) |
| [GiveItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#giveitem_struct-l2198) | struct | 8 B (packed declaration) |
| [GMDelCorpse_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#gmdelcorpse_struct-l2884) | struct | 129 B (packed declaration) |
| [GMEmoteZone_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#gmemotezone_struct-l2904) | struct | 512 B (packed declaration) |
| [GMGoto_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#gmgoto_struct-l2132) | struct | 152 B (packed declaration) |
| [GMKick_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#gmkick_struct-l2890) | struct | 129 B (packed declaration) |
| [GMKill_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#gmkill_struct-l2897) | struct | 129 B (packed declaration) |
| [GMLastName_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#gmlastname_struct-l2145) | struct | 232 B (packed declaration) |
| [GMName_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#gmname_struct-l2876) | struct | 196 B (packed declaration) |
| [GMSkillChange_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#gmskillchange_struct-l827) | struct | 12 B (packed declaration) |
| [GMSummon_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#gmsummon_struct-l2121) | struct | 152 B (packed declaration) |
| [GMToggle_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#gmtoggle_struct-l4564) | struct | 68 B (packed declaration) |
| [GMTrainee_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-06#gmtrainee_struct-l811) | struct | Size not derived |
| [GMTrainEnd_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#gmtrainend_struct-l820) | struct | 8 B (packed declaration) |
| [GMTrainSkillConfirm_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#gmtrainskillconfirm_struct-l837) | struct | 76 B (packed declaration) |
| [GMZoneRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#gmzonerequest_struct-l2108) | struct | 88 B (packed declaration) |
| [GroundSpawn](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#groundspawn-l3822) | struct | 52 B (packed declaration) |
| [GroundSpawns](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#groundspawns-l3834) | struct | Size not derived |
| [GroupCancel_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#groupcancel_struct-l2587) | struct | 152 B (packed declaration) |
| [GroupFollow_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#groupfollow_struct-l2648) | struct | 152 B (packed declaration) |
| [GroupGeneric_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#groupgeneric_struct-l2576) | struct | 148 B (packed declaration) |
| [GroupInvite_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#groupinvite_struct-l2565) | struct | 148 B (packed declaration) |
| [GroupJoin_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#groupjoin_struct-l2638) | struct | 148 B (packed declaration) |
| [GroupJoin_Struct_Live](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#groupjoin_struct_live-l2628) | struct | 31 B (packed declaration) |
| [GroupLeadershipAA_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#groupleadershipaa_struct-l997) | struct | Size not derived |
| [GroupLeadershipAA_Struct anonymous union at L998](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#groupleadershipaa_struct-anonymous-union-at-l998-l998) | union | Size not derived |
| [GroupMembers_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#groupmembers_struct-l2620) | struct | 22 B (packed declaration) |
| [GroupUpdate2_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#groupupdate2_struct-l2603) | struct | Size not derived |
| [GroupUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#groupupdate_struct-l2595) | struct | 452 B (packed declaration) |
| [GroupUpdate_Struct_Live](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#groupupdate_struct_live-l2613) | struct | 8 B (packed declaration) |
| [GuildBankAck_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#guildbankack_struct-l1910) | struct | 12 B (packed declaration) |
| [GuildBankClear_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#guildbankclear_struct-l2007) | struct | 20 B (packed declaration) |
| [GuildBankDepositAck_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#guildbankdepositack_struct-l1917) | struct | 16 B (packed declaration) |
| [GuildBankItemUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#guildbankitemupdate_struct-l1970) | struct | Size not derived |
| [GuildBankPermissions_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#guildbankpermissions_struct-l1935) | struct | 88 B (packed declaration) |
| [GuildBankPromote_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#guildbankpromote_struct-l1925) | struct | 24 B (packed declaration) |
| [GuildBankViewItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#guildbankviewitem_struct-l1947) | struct | 24 B (packed declaration) |
| [GuildBankWithdrawItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#guildbankwithdrawitem_struct-l1958) | struct | 24 B (packed declaration) |
| [GuildCommand_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#guildcommand_struct-l2096) | struct | 140 B (packed declaration) |
| [GuildDemoteStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#guilddemotestruct-l3778) | struct | 132 B (packed declaration) |
| [GuildInviteAccept_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#guildinviteaccept_struct-l2086) | struct | 136 B (packed declaration) |
| [GuildJoin_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#guildjoin_struct-l2075) | struct | 92 B (packed declaration) |
| [GuildMakeLeader](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-07#guildmakeleader-l3794) | struct | 128 B (packed declaration) |
| [GuildManageRemove_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#guildmanageremove_struct-l2092) | struct | 68 B (packed declaration) |
| [GuildManageStatus_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#guildmanagestatus_struct-l2068) | struct | 76 B (packed declaration) |
| [GuildMemberEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#guildmemberentry_struct-l3705) | struct | Size not derived |
| [GuildMemberLevelUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#guildmemberlevelupdate_struct-l3765) | struct | 72 B (packed declaration) |
| [GuildMembers_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#guildmembers_struct-l3725) | struct | Size not derived |
| [GuildMemberUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#guildmemberupdate_struct-l3755) | struct | 80 B (packed declaration) |
| [GuildMOTD_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#guildmotd_struct-l3732) | struct | Size not derived |
| [GuildRemoveStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#guildremovestruct-l3785) | struct | 140 B (packed declaration) |
| [GuildSetRank_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#guildsetrank_struct-l3801) | struct | 80 B (packed declaration) |
| [GuildsList_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#guildslist_struct-l1900) | struct | Size not derived |
| [GuildsListEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#guildslistentry_struct-l1896) | struct | 64 B (packed declaration) |
| [GuildStatus_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#guildstatus_struct-l3749) | struct | 140 B (packed declaration) |
| [GuildTributeAbility_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#guildtributeability_struct-l3890) | struct | Size not derived |
| [GuildTributeDonateItemReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#guildtributedonateitemreply_struct-l2030) | struct | 24 B (packed declaration) |
| [GuildTributeDonateItemRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#guildtributedonateitemrequest_struct-l2016) | struct | 36 B (packed declaration) |
| [GuildUpdate_PublicNote](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#guildupdate_publicnote-l3771) | struct | 232 B (packed declaration) |
| [GuildUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#guildupdate_struct-l1905) | struct | 68 B (packed declaration) |
| [GuildURL_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#guildurl_struct-l3740) | struct | 4120 B (packed declaration) |
| [Illusion_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#illusion_struct-l2500) | struct | 336 B (packed declaration) |
| [IncreaseStat_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#increasestat_struct-l2847) | struct | 141 B (packed declaration) |
| [Inspect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#inspect_struct-l2818) | struct | 8 B (packed declaration) |
| [InspectBuffs_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#inspectbuffs_struct-l2660) | struct | Size not derived |
| [InspectResponse_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#inspectresponse_struct-l2824) | struct | 1860 B (packed declaration) |
| [Instill_Doubt_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#instill_doubt_struct-l2182) | struct | 12 B (packed declaration) |
| [InterruptCast_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#interruptcast_struct-l688) | struct | 8 B (packed declaration) |
| [InventorySlot_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#inventoryslot_struct-l57) | struct | 12 B (packed declaration) |
| [ItemBodyStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#itembodystruct-l4798) | struct | 255 B (packed declaration) |
| [ItemNamePacket_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#itemnamepacket_struct-l1789) | struct | 72 B (packed declaration) |
| [ItemPacket_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#itempacket_struct-l1767) | struct | Size not derived |
| [ItemPacketType](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-08#itempackettype-l1755) | enum | Size not derived |
| [ItemProperties_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#itemproperties_struct-l1806) | struct | 8 B (packed declaration) |
| [ItemProperties_Struct_Old](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#itemproperties_struct_old-l1797) | struct | 16 B (packed declaration) |
| [ItemQuaternaryBodyStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#itemquaternarybodystruct-l4998) | struct | 171 B (packed declaration) |
| [ItemSecondaryBodyStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#itemsecondarybodystruct-l4893) | struct | 74 B (packed declaration) |
| [ItemSerializationHeader](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#itemserializationheader-l4754) | struct | 77 B (packed declaration) |
| [ItemSerializationHeaderFinish](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#itemserializationheaderfinish-l4786) | struct | 26 B (packed declaration) |
| [ItemTertiaryBodyStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#itemtertiarybodystruct-l4919) | struct | 76 B (packed declaration) |
| [ItemVerifyReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#itemverifyreply_struct-l4738) | struct | 20 B (packed declaration) |
| [ItemVerifyRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#itemverifyrequest_struct-l4731) | struct | 16 B (packed declaration) |
| [ItemViewRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#itemviewrequest_struct-l3395) | struct | 52 B (packed declaration) |
| [KickPlayers_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#kickplayers_struct-l5257) | struct | 72 B (packed declaration) |
| [LeadershipAA_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#leadershipaa_struct-l1045) | struct | Size not derived |
| [LeadershipAA_Struct anonymous union at L1046](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#leadershipaa_struct-anonymous-union-at-l1046-l1046) | union | Size not derived |
| [LeadershipExpUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#leadershipexpupdate_struct-l4360) | struct | 28 B (packed declaration) |
| [leadExpUpdateStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#leadexpupdatestruct-l4380) | struct | 32 B (packed declaration) |
| [LevelAppearance_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#levelappearance_struct-l4007) | struct | 64 B (packed declaration) |
| [LevelUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#levelupdate_struct-l1732) | struct | 12 B (packed declaration) |
| [LFG_Appearance_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#lfg_appearance_struct-l2226) | struct | 8 B (packed declaration) |
| [LFG_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#lfg_struct-l2665) | struct | 80 B (packed declaration) |
| [LoadSpellSet_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#loadspellset_struct-l4695) | struct | 16 B (packed declaration) |
| [LoginInfo_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#logininfo_struct-l38) | struct | 464 B (packed declaration) |
| [LogServer_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#logserver_struct-l3434) | struct | 560 B (packed declaration) |
| [LootingItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#lootingitem_struct-l2058) | struct | 20 B (packed declaration) |
| [Make_Pet_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#make_pet_struct-l3811) | struct | 19 B (packed declaration) |
| [ManaChange_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#manachange_struct-l704) | struct | 20 B (packed declaration) |
| [MaxCharacters_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#maxcharacters_struct-l5266) | struct | 12 B (packed declaration) |
| [Membership_Details_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#membership_details_struct-l297) | struct | 1124 B (packed declaration) |
| [Membership_Entry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#membership_entry_struct-l282) | struct | 8 B (packed declaration) |
| [Membership_Setting_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#membership_setting_struct-l289) | struct | 12 B (packed declaration) |
| [Membership_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-09#membership_struct-l311) | struct | 116 B (packed declaration) |
| [MemorizeSpell_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#memorizespell_struct-l669) | struct | 16 B (packed declaration) |
| [MercenaryAssign_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#mercenaryassign_struct-l5374) | struct | 12 B (packed declaration) |
| [MercenaryAssist_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#mercenaryassist_struct-l5277) | struct | 1 B (packed declaration) |
| [MercenaryAutoAssist_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#mercenaryautoassist_struct-l5276) | struct | 1 B (packed declaration) |
| [MercenaryCommand_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#mercenarycommand_struct-l5393) | struct | 8 B (packed declaration) |
| [MercenaryCostUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#mercenarycostupdate_struct-l5431) | struct | 16 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5448)) |
| [MercenaryCurrencyMessage_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#mercenarycurrencymessage_struct-l5437) | struct | 9 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5449)) |
| [MercenaryData_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#mercenarydata_struct-l5331) | struct | Size not derived |
| [MercenaryDataUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#mercenarydataupdate_struct-l5357) | struct | Size not derived |
| [MercenaryDead_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#mercenarydead_struct-l5421) | struct | 4 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5446)) |
| [MercenaryListEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#mercenarylistentry_struct-l5294) | struct | Size not derived |
| [MercenaryMerchantList_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#mercenarymerchantlist_struct-l5316) | struct | Size not derived |
| [MercenaryMerchantRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#mercenarymerchantrequest_struct-l5412) | struct | 16 B (packed declaration) |
| [MercenaryMerchantResponse_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#mercenarymerchantresponse_struct-l5453) | struct | 4 B (packed declaration) |
| [MercenaryMerchantShopRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#mercenarymerchantshoprequest_struct-l5325) | struct | 4 B (packed declaration) |
| [MercenaryStance_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#mercenarystance_struct-l5289) | struct | 8 B (packed declaration) |
| [MercenaryStatus_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#mercenarystatus_struct-l5383) | struct | 20 B (packed declaration) |
| [MercenarySwitchRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#mercenaryswitchrequest_struct-l5278) | struct | 4 B (packed declaration) |
| [MercenarySwitchResponse_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#mercenaryswitchresponse_struct-l5279) | struct | 12 B (packed declaration) |
| [MercenaryTimerUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#mercenarytimerupdate_struct-l5443) | struct | 4 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5450)) |
| [MercenaryTransfer_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#mercenarytransfer_struct-l5280) | struct | Size not derived |
| [MercenaryUnshroud_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#mercenaryunshroud_struct-l5283) | struct | Size not derived |
| [MercenaryUpkeep_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#mercenaryupkeep_struct-l5428) | struct | 1 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L5447)) |
| [Merchant_DelItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#merchant_delitem_struct-l2304) | struct | 12 B (packed declaration) |
| [Merchant_Purchase_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#merchant_purchase_struct-l2296) | struct | 20 B (packed declaration) |
| [Merchant_Sell_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#merchant_sell_struct-l2284) | struct | 32 B (packed declaration) |
| [MerchantClick_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#merchantclick_struct-l2252) | struct | 24 B (packed declaration) |
| [MerchantList](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#merchantlist-l4026) | struct | 12 B (packed declaration) |
| [MobHealth](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#mobhealth-l3478) | struct | 3 B (packed declaration) |
| [MobHealth_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-10#mobhealth_struct-l4685) | struct | 3 B (packed declaration) |
| [MobRename_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#mobrename_struct-l4063) | struct | 200 B (packed declaration) |
| [moneyOnCorpseStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#moneyoncorpsestruct-l2046) | struct | 20 B (packed declaration) |
| [MoneyUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#moneyupdate_struct-l3668) | struct | 16 B (packed declaration) |
| [MoveCoin_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#movecoin_struct-l1864) | struct | 20 B (packed declaration) |
| [MoveDoor_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#movedoor_struct-l3070) | struct | 2 B (packed declaration) |
| [MoveItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#moveitem_struct-l1822) | struct | 28 B (packed declaration) |
| [MultiMoveItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#multimoveitem_struct-l1838) | struct | Size not derived |
| [MultiMoveItemSub_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#multimoveitemsub_struct-l1830) | struct | 36 B (packed declaration) |
| [NameApproval](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#nameapproval-l82) | struct | 76 B (packed declaration) |
| [NameGeneration_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#namegeneration_struct-l858) | struct | 72 B (packed declaration) |
| [NewBazaarInspect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#newbazaarinspect_struct-l3344) | struct | 88 B (packed declaration) |
| [NewCombine_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#newcombine_struct-l3953) | struct | 24 B (packed declaration) |
| [NewSpawn_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#newspawn_struct-l534) | struct | Size not derived |
| [NewZone_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#newzone_struct-l566) | struct | 948 B (packed declaration) |
| [NoMercenaryHired_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#nomercenaryhired_struct-l5365) | struct | 12 B (packed declaration) |
| [Object_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#object_struct-l2946) | struct | Size not derived |
| [OnLevelMessage_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#onlevelmessage_struct-l2154) | struct | 4310 B (packed declaration) |
| [Parcel_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#parcel_struct-l5489) | struct | 224 B (packed declaration) |
| [PetCommand_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#petcommand_struct-l1329) | struct | 12 B (packed declaration) |
| [Petition_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#petition_struct-l2749) | struct | 2220 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2774)) |
| [PetitionDelete_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#petitiondelete_struct-l2743) | struct | 4 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2747)) |
| [PetitionUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#petitionupdate_struct-l2723) | struct | 184 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/patches/rof2_structs.h#L2735)) |
| [PickPocket_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#pickpocket_struct-l3409) | struct | 18 B (packed declaration) |
| [PlayerAA_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#playeraa_struct-l4659) | struct | Size not derived |
| [PlayerPositionUpdateClient_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#playerpositionupdateclient_struct-l1653) | struct | Size not derived |
| [PlayerPositionUpdateServer_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#playerpositionupdateserver_struct-l1625) | struct | Size not derived |
| [PlayerProfile_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#playerprofile_struct-l1070) | struct | Size not derived |
| [PlayerProfile_Struct anonymous union at L1089](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#playerprofile_struct-anonymous-union-at-l1089-l1089) | union | Size not derived |
| [PlayMP3_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#playmp3_struct-l4072) | struct | Size not derived |
| [PotionBelt_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-11#potionbelt_struct-l987) | struct | Size not derived |
| [PotionBelt_Struct_Old](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#potionbelt_struct_old-l992) | struct | Size not derived |
| [PotionBeltItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#potionbeltitem_struct-l972) | struct | Size not derived |
| [PotionBeltItem_Struct_Old](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#potionbeltitem_struct_old-l980) | struct | 72 B (packed declaration) |
| [ProcEffectStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#proceffectstruct-l4968) | struct | 30 B (packed declaration) |
| [RaidAdd_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#raidadd_struct-l4427) | struct | 136 B (packed declaration) |
| [RaidAddMember_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#raidaddmember_struct-l4399) | struct | 148 B (packed declaration) |
| [RaidCreate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#raidcreate_struct-l4437) | struct | 72 B (packed declaration) |
| [RaidDetails_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#raiddetails_struct-l4455) | struct | Size not derived |
| [RaidGeneral_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#raidgeneral_struct-l4391) | struct | 140 B (packed declaration) |
| [RaidLeadershipAA_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#raidleadershipaa_struct-l1021) | struct | Size not derived |
| [RaidLeadershipAA_Struct anonymous union at L1022](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#raidleadershipaa_struct-anonymous-union-at-l1022-l1022) | union | Size not derived |
| [RaidLeadershipUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#raidleadershipupdate_struct-l4417) | struct | Size not derived |
| [RaidMemberInfo_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#raidmemberinfo_struct-l4443) | struct | Size not derived |
| [RaidMembers_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#raidmembers_struct-l4464) | struct | Size not derived |
| [RaidMOTD_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#raidmotd_struct-l4412) | struct | 1164 B (packed declaration) |
| [RaidNote_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#raidnote_struct-l4407) | struct | 204 B (packed declaration) |
| [RandomReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#randomreply_struct-l2211) | struct | 76 B (packed declaration) |
| [RandomReq_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#randomreq_struct-l2205) | struct | 8 B (packed declaration) |
| [RecipeAutoCombine_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#recipeautocombine_struct-l3997) | struct | 40 B (packed declaration) |
| [RecipeReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#recipereply_struct-l3986) | struct | 84 B (packed declaration) |
| [RecipesSearch_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#recipessearch_struct-l3974) | struct | 80 B (packed declaration) |
| [RequestClientZoneChange_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#requestclientzonechange_struct-l1440) | struct | 176 B (packed declaration) |
| [RespawnOptions_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#respawnoptions_struct-l1598) | struct | Size not derived |
| [RespawnWindow_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#respawnwindow_struct-l1609) | struct | Size not derived |
| [Resurrect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#resurrect_struct-l3088) | struct | 236 B (packed declaration) |
| [RoF2BazaarTraderBuyerActions](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#rof2bazaartraderbuyeractions-l3131) | enum | Size not derived |
| [RoF2BuyerActions](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#rof2buyeractions-l3148) | enum | Size not derived |
| [RoF2SlotStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#rof2slotstruct-l4747) | struct | 5 B (packed declaration) |
| [Save_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#save_struct-l4557) | struct | 484 B (packed declaration) |
| [SayLinkBodyFrame_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-12#saylinkbodyframe_struct-l5467) | struct | Size not derived |
| [SelectTributeReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#selecttributereply_struct-l3901) | struct | Size not derived |
| [SelectTributeReq_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#selecttributereq_struct-l3895) | struct | 12 B (packed declaration) |
| [SendAA_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#sendaa_struct-l4589) | struct | Size not derived |
| [SendExpZonein_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#sendexpzonein_struct-l1692) | struct | 152 B (packed declaration) |
| [ServerSideFilters_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#serversidefilters_struct-l3381) | struct | 4 B (packed declaration) |
| [ServerZoneEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#serverzoneentry_struct-l559) | struct | Size not derived |
| [SetDataRate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#setdatarate_struct-l2834) | struct | 4 B (packed declaration) |
| [SetRunMode_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#setrunmode_struct-l3108) | struct | 4 B (packed declaration) |
| [SetServerFilter_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#setserverfilter_struct-l2839) | struct | 140 B (packed declaration) |
| [SetServerFilterAck_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#setserverfilterack_struct-l2844) | struct | 8 B (packed declaration) |
| [SetTitle_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#settitle_struct-l4101) | struct | 8 B (packed declaration) |
| [SetTitleReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#settitlereply_struct-l4106) | struct | 40 B (packed declaration) |
| [Shielding_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#shielding_struct-l2978) | struct | 4 B (packed declaration) |
| [SimpleMessage_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#simplemessage_struct-l3697) | struct | 12 B (packed declaration) |
| [SkillUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#skillupdate_struct-l2549) | struct | 12 B (packed declaration) |
| [Spawn_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#spawn_struct-l427) | struct | Size not derived |
| [Spawn_Struct anonymous union at L491](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#spawn_struct-anonymous-union-at-l491-l491) | union | Size not derived |
| [Spawn_Struct_Bitfields](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#spawn_struct_bitfields-l337) | struct | Size not derived |
| [Spawn_Struct_Position](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#spawn_struct_position-l404) | struct | Size not derived |
| [SpawnAppearance_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#spawnappearance_struct-l748) | struct | 8 B (packed declaration) |
| [SpawnHPUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#spawnhpupdate_struct-l1679) | struct | 10 B (packed declaration) |
| [SpawnHPUpdate_Struct2](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#spawnhpupdate_struct2-l1713) | struct | 3 B (packed declaration) |
| [SpecialMesg_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#specialmesg_struct-l1378) | struct | Size not derived |
| [SpellBuff_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#spellbuff_struct-l756) | struct | 88 B (packed declaration) |
| [SpellBuffPacket_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#spellbuffpacket_struct-l775) | struct | 100 B (packed declaration) |
| [sPickPocket_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#spickpocket_struct-l3423) | struct | 84 B (packed declaration) |
| [Split_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#split_struct-l3937) | struct | 16 B (packed declaration) |
| [Stamina_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#stamina_struct-l1723) | struct | 8 B (packed declaration) |
| [StartTribute_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#starttribute_struct-l3870) | struct | 12 B (packed declaration) |
| [Stun_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-13#stun_struct-l2790) | struct | 8 B (packed declaration) |
| [Surname_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#surname_struct-l1888) | struct | 100 B (packed declaration) |
| [SuspendMercenary_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#suspendmercenary_struct-l5400) | struct | 1 B (packed declaration) |
| [SuspendMercenaryResponse_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#suspendmercenaryresponse_struct-l5406) | struct | 4 B (packed declaration) |
| [SwapSpell_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#swapspell_struct-l714) | struct | 8 B (packed declaration) |
| [TargetReject_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#targetreject_struct-l1325) | struct | 12 B (packed declaration) |
| [TaskActivity_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#taskactivity_struct-l4150) | struct | Inactive example |
| [TaskActivityComplete_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#taskactivitycomplete_struct-l4310) | struct | 24 B (packed declaration) |
| [TaskActivityData1_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#taskactivitydata1_struct-l4286) | struct | 20 B (packed declaration) |
| [TaskActivityHeader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#taskactivityheader_struct-l4275) | struct | 32 B (packed declaration) |
| [TaskActivityShort_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#taskactivityshort_struct-l4300) | struct | 28 B (packed declaration) |
| [TaskActivityTrailer_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#taskactivitytrailer_struct-l4294) | struct | 8 B (packed declaration) |
| [TaskComplete_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#taskcomplete_struct-l4321) | struct | Inactive example |
| [TaskDescription_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#taskdescription_struct-l4115) | struct | Inactive example |
| [TaskDescriptionData1_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#taskdescriptiondata1_struct-l4255) | struct | 12 B (packed declaration) |
| [TaskDescriptionData2_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#taskdescriptiondata2_struct-l4261) | struct | 14 B (packed declaration) |
| [TaskDescriptionHeader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#taskdescriptionheader_struct-l4247) | struct | 17 B (packed declaration) |
| [TaskDescriptionTrailer_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#taskdescriptiontrailer_struct-l4269) | struct | 5 B (packed declaration) |
| [TaskHistory_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#taskhistory_struct-l4180) | struct | Inactive example |
| [TaskHistoryEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#taskhistoryentry_struct-l4175) | struct | Inactive example |
| [TaskHistoryReplyData1_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#taskhistoryreplydata1_struct-l4336) | struct | 4 B (packed declaration) |
| [TaskHistoryReplyData2_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#taskhistoryreplydata2_struct-l4340) | struct | 20 B (packed declaration) |
| [TaskHistoryReplyHeader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#taskhistoryreplyheader_struct-l4331) | struct | 8 B (packed declaration) |
| [TaskHistoryRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#taskhistoryrequest_struct-l4327) | struct | 4 B (packed declaration) |
| [TaskMemberList_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#taskmemberlist_struct-l4137) | struct | Size not derived |
| [TempMerchantList](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#tempmerchantlist-l4031) | struct | 20 B (packed declaration) |
| [Texture_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#texture_struct-l205) | struct | 20 B (packed declaration) |
| [TimeOfDay_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#timeofday_struct-l2241) | struct | 8 B (packed declaration) |
| [Tint_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#tint_struct-l170) | struct | Size not derived |
| [Tint_Struct anonymous union at L172](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#tint_struct-anonymous-union-at-l172-l172) | union | Size not derived |
| [TintProfile](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-14#tintprofile-l183) | struct | Size not derived |
| [TintProfile anonymous union at L185](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#tintprofile-anonymous-union-at-l185-l185) | union | Size not derived |
| [TitleEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#titleentry_struct-l4077) | struct | Size not derived |
| [TitleList_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#titlelist_struct-l4095) | struct | Size not derived |
| [TitleListEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#titlelistentry_struct-l4089) | struct | Size not derived |
| [Titles_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#titles_struct-l4083) | struct | Size not derived |
| [Track_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#track_struct-l3484) | struct | 76 B (packed declaration) |
| [Tracking_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#tracking_struct-l3495) | struct | Size not derived |
| [TrackTarget_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#tracktarget_struct-l3500) | struct | 4 B (packed declaration) |
| [TradeAccept_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#tradeaccept_struct-l2704) | struct | 8 B (packed declaration) |
| [TradeCoin_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#tradecoin_struct-l1872) | struct | 12 B (packed declaration) |
| [TradeMoneyUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#trademoneyupdate_struct-l1879) | struct | 12 B (packed declaration) |
| [Trader_ShowItems_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#trader_showitems_struct-l3626) | struct | 12 B (packed declaration) |
| [TraderBuy_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#traderbuy_struct-l3640) | struct | 284 B (packed declaration) |
| [TraderClick_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#traderclick_struct-l3683) | struct | 12 B (packed declaration) |
| [TraderDelItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#traderdelitem_struct-l3675) | struct | 29 B (packed declaration) |
| [TradeRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#traderequest_struct-l2698) | struct | 8 B (packed declaration) |
| [TraderItemSerial_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#traderitemserial_struct-l3580) | struct | Size not derived |
| [TraderItemUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#traderitemupdate_struct-l3660) | struct | 12 B (packed declaration) |
| [TraderPriceUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#traderpriceupdate_struct-l3618) | struct | 32 B (packed declaration) |
| [TraderStatus_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#traderstatus_struct-l3633) | struct | 12 B (packed declaration) |
| [TradeskillFavorites_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#tradeskillfavorites_struct-l3967) | struct | 2008 B (packed declaration) |
| [TradeSkillRecipeInspect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#tradeskillrecipeinspect_struct-l3960) | struct | 72 B (packed declaration) |
| [Tribute_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#tribute_struct-l930) | struct | 8 B (packed declaration) |
| [TributeAbility_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#tributeability_struct-l3882) | struct | Size not derived |
| [TributeInfo_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#tributeinfo_struct-l3907) | struct | Size not derived |
| [TributeItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#tributeitem_struct-l3914) | struct | 24 B (packed declaration) |
| [TributeLevel_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#tributelevel_struct-l3876) | struct | 12 B (packed declaration) |
| [TributeMoney_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#tributemoney_struct-l3930) | struct | 12 B (packed declaration) |
| [TributePoint_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#tributepoint_struct-l3923) | struct | 16 B (packed declaration) |
| [TypelessInventorySlot_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-15#typelessinventoryslot_struct-l70) | struct | 8 B (packed declaration) |
| [Underworld_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#underworld_struct-l3081) | struct | 16 B (packed declaration) |
| [UpdateLeadershipAA_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#updateleadershipaa_struct-l4368) | struct | 12 B (packed declaration) |
| [UseAA_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#useaa_struct-l4575) | struct | 12 B (packed declaration) |
| [VeteranClaim](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#veteranclaim-l5093) | struct | 80 B (packed declaration) |
| [VeteranReward](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#veteranreward-l5087) | struct | 4 B (packed declaration) |
| [VeteranRewardEntry](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#veteranrewardentry-l5078) | struct | 13 B (packed declaration) |
| [VeteranRewardItem](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#veteranrewarditem-l5070) | struct | 12 B (packed declaration) |
| [WearChange_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#wearchange_struct-l1393) | struct | Size not derived |
| [Weather_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#weather_struct-l4673) | struct | 12 B (packed declaration) |
| [Who_All_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#who_all_struct-l2777) | struct | 156 B (packed declaration) |
| [WhoAllPlayer](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#whoallplayer-l3519) | struct | Size not derived |
| [WhoAllPlayerPart1](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#whoallplayerpart1-l3554) | struct | Size not derived |
| [WhoAllPlayerPart2](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#whoallplayerpart2-l3561) | struct | Size not derived |
| [WhoAllPlayerPart3](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#whoallplayerpart3-l3566) | struct | Size not derived |
| [WhoAllPlayerPart4](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#whoallplayerpart4-l3576) | struct | 4 B (packed declaration) |
| [WhoAllReturnStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#whoallreturnstruct-l3536) | struct | Size not derived |
| [WorldObfuscator_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#worldobfuscator_struct-l4710) | struct | 24 B (packed declaration) |
| [WorldObjectsSent_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#worldobjectssent_struct-l53) | struct | Size not derived |
| [WornEffectStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#worneffectstruct-l4983) | struct | 30 B (packed declaration) |
| [ZoneChange_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#zonechange_struct-l1425) | struct | 100 B (packed declaration) |
| [ZoneInSendName_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#zoneinsendname_struct-l3858) | struct | 136 B (packed declaration) |
| [ZoneInSendName_Struct2](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#zoneinsendname_struct2-l3864) | struct | 648 B (packed declaration) |
| [ZoneInUnknown_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#zoneinunknown_struct-l4679) | struct | 12 B (packed declaration) |
| [ZonePlayerToBind_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#zoneplayertobind_struct-l1565) | struct | Size not derived |
| [ZonePlayerToBindFooter_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#zoneplayertobindfooter_struct-l1590) | struct | 13 B (packed declaration) |
| [ZonePlayerToBindHeader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#zoneplayertobindheader_struct-l1579) | struct | Size not derived |
| [ZonePoint_Entry](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#zonepoint_entry-l2530) | struct | 32 B (packed declaration) |
| [ZonePoints](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#zonepoints-l2543) | struct | Size not derived |
| [ZoneServerInfo_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#zoneserverinfo_struct-l3513) | struct | 130 B (packed declaration) |
| [ZoneUnavail_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Layouts-16#zoneunavail_struct-l2559) | struct | 24 B (packed declaration) |

### Shared packet header

- [AA_Ability to Anonymous enum at L2102](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01) (38 declarations)
- [Anonymous enum at L2494 to BazaarInspect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02) (38 declarations)
- [BazaarPurchaseActions to BuyerItemSearchResultEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03) (38 declarations)
- [BuyerItemSearchResults_Struct to ClientZoneEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04) (38 declarations)
- [CloseContainer_Struct to Emote_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05) (38 declarations)
- [EnduranceUpdate_Struct to GMName_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06) (38 declarations)
- [GMSearchCorpse_Struct to GuildDemoteStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07) (38 declarations)
- [GuildInformationActions to GuildTributeSaveActive_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08) (38 declarations)
- [GuildTributeSelectReply_Struct to ItemViewRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09) (38 declarations)
- [KickPlayers_Struct to MercenaryData_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10) (38 declarations)
- [MercenaryDataUpdate_Struct to NewSpawn_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11) (38 declarations)
- [NewZone_Struct to QuestReward_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12) (38 declarations)
- [RaceClassAllocation to SetTitleReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13) (38 declarations)
- [SharedTaskAccept_Struct to TaskActivityComplete_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14) (38 declarations)
- [TaskActivityData1_Struct to TradeRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15) (38 declarations)
- [TraderItemUpdate_Struct to ZonePoint_Entry](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16) (38 declarations)
- [ZonePoints to ZoneUnavail_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-17) (3 declarations)

| Type | Kind | Size or scope |
| --- | --- | --- |
| [AA_Ability](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#aa_ability-l5137) | struct | 16 B (packed declaration) |
| [AA_Action](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#aa_action-l5188) | struct | 16 B (packed declaration) |
| [AA_Array](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#aa_array-l727) | struct | 12 B (packed declaration) |
| [AAExpUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#aaexpupdate_struct-l5195) | struct | 12 B (packed declaration) |
| [AARankEffect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#aarankeffect_struct-l5127) | struct | 16 B (packed declaration) |
| [AARankInfo_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#aarankinfo_struct-l5093) | struct | 93 B (packed declaration) |
| [AARankPrereq_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#aarankprereq_struct-l5121) | struct | 8 B (packed declaration) |
| [AATable_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#aatable_struct-l5215) | struct | Size not derived |
| [AcceptNewTask_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#acceptnewtask_struct-l4647) | struct | 12 B (packed declaration) |
| [Action_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#action_struct-l1327) | struct | 31 B (packed declaration) |
| [Adventure_Purchase_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#adventure_purchase_struct-l2267) | struct | 16 B (packed declaration) |
| [Adventure_Sell_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#adventure_sell_struct-l2274) | struct | 20 B (packed declaration) |
| [AdventureCountUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#adventurecountupdate_struct-l2331) | struct | 8 B (packed declaration) |
| [AdventureFinish_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#adventurefinish_struct-l2299) | struct | 8 B (packed declaration) |
| [AdventureLeaderboard_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#adventureleaderboard_struct-l2376) | struct | 7220 B (packed declaration) |
| [AdventureLeaderboardEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#adventureleaderboardentry_struct-l2360) | struct | 72 B (packed declaration) |
| [AdventureLeaderboardRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#adventureleaderboardrequest_struct-l2368) | struct | 12 B (packed declaration) |
| [AdventureMerchant_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#adventuremerchant_struct-l5060) | struct | 8 B (packed declaration) |
| [AdventureObjective](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#adventureobjective-l111) | enum | Size not derived |
| [AdventurePoints_Update_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#adventurepoints_update_struct-l2283) | struct | 140 B (packed declaration) |
| [AdventureRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#adventurerequest_struct-l2311) | struct | 12 B (packed declaration) |
| [AdventureRequestResponse_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#adventurerequestresponse_struct-l2317) | struct | 2084 B (packed declaration) |
| [AdventureStats_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#adventurestats_struct-l2349) | struct | 96 B (packed declaration) |
| [AdventureStatsColumn_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#adventurestatscolumn_struct-l2338) | struct | 24 B (packed declaration) |
| [AltAdvStats_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#altadvstats_struct-l5203) | struct | 12 B (packed declaration) |
| [AltChangeName_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#altchangename_struct-l5879) | struct | Size not derived |
| [AltCurrencyDefinition_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#altcurrencydefinition_struct-l4418) | struct | 8 B (packed declaration) |
| [AltCurrencyPopulate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#altcurrencypopulate_struct-l5920) | struct | Size not derived |
| [AltCurrencyPopulateEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#altcurrencypopulateentry_struct-l5910) | struct | 24 B (packed declaration) |
| [AltCurrencyPurchaseItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#altcurrencypurchaseitem_struct-l5982) | struct | 12 B (packed declaration) |
| [AltCurrencyReclaim_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#altcurrencyreclaim_struct-l5990) | struct | 16 B (packed declaration) |
| [AltCurrencySelectItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#altcurrencyselectitem_struct-l5940) | struct | 80 B (packed declaration) |
| [AltCurrencySelectItemReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#altcurrencyselectitemreply_struct-l5967) | struct | 88 B (packed declaration) |
| [AltCurrencySellItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#altcurrencysellitem_struct-l5997) | struct | 16 B (packed declaration) |
| [AltCurrencyUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#altcurrencyupdate_struct-l5928) | struct | 88 B (packed declaration) |
| [Animation_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#animation_struct-l1317) | struct | 4 B (packed declaration) |
| [AnnoyingZoneUnknown_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#annoyingzoneunknown_struct-l5237) | struct | 8 B (packed declaration) |
| [Anonymous enum at L2102](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-01#anonymous-enum-at-l2102-l2102) | enum | Size not derived |
| [Anonymous enum at L2494](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#anonymous-enum-at-l2494-l2494) | enum | Size not derived |
| [Anonymous enum at L3052](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#anonymous-enum-at-l3052-l3052) | enum | Size not derived |
| [Anonymous enum at L3068](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#anonymous-enum-at-l3068-l3068) | enum | Size not derived |
| [Anonymous enum at L3588](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#anonymous-enum-at-l3588-l3588) | enum | Size not derived |
| [Anonymous enum at L4807](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#anonymous-enum-at-l4807-l4807) | enum | Size not derived |
| [Anonymous enum at L4855](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#anonymous-enum-at-l4855-l4855) | enum | Size not derived |
| [Anonymous enum at L4997](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#anonymous-enum-at-l4997-l4997) | enum | Size not derived |
| [Anonymous enum at L5058](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#anonymous-enum-at-l5058-l5058) | enum | Size not derived |
| [Anonymous enum at L5405](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#anonymous-enum-at-l5405-l5405) | enum | Size not derived |
| [Anonymous enum at L762](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#anonymous-enum-at-l762-l762) | enum | Size not derived |
| [Anonymous struct at L811](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#anonymous-struct-at-l811-l811) | struct | 64 B (packed declaration) |
| [Anonymous struct at L835](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#anonymous-struct-at-l835-l835) | struct | 64 B (packed declaration) |
| [Anonymous struct at L859](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#anonymous-struct-at-l859-l859) | struct | Size not derived |
| [ApplyPoison_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#applypoison_struct-l5297) | struct | 8 B (packed declaration) |
| [ApproveWorld_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#approveworld_struct-l3636) | struct | 544 B (packed declaration) |
| [ApproveZone_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#approvezone_struct-l4078) | struct | 72 B (packed declaration) |
| [Arrow_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#arrow_struct-l5027) | struct | 136 B (packed declaration) |
| [AugmentInfo_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#augmentinfo_struct-l5364) | struct | 72 B (packed declaration) |
| [AugmentItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#augmentitem_struct-l2688) | struct | 24 B (packed declaration) |
| [AuraCreate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#auracreate_struct-l6387) | struct | 80 B (packed declaration) |
| [AuraDestory_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#auradestory_struct-l6397) | struct | 8 B (packed declaration) |
| [AvailableTaskData1_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#availabletaskdata1_struct-l4691) | struct | 12 B (packed declaration) |
| [AvailableTaskData2_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#availabletaskdata2_struct-l4697) | struct | Size not derived |
| [AvailableTaskHeader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#availabletaskheader_struct-l4685) | struct | 12 B (packed declaration) |
| [AvailableTaskTrailer_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#availabletasktrailer_struct-l4701) | struct | Size not derived |
| [AvaliableTask_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#avaliabletask_struct-l4661) | struct | Inactive example |
| [Bandolier_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#bandolier_struct-l779) | struct | Size not derived |
| [BandolierCreate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#bandoliercreate_struct-l5004) | struct | 40 B (packed declaration) |
| [BandolierDelete_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#bandolierdelete_struct-l5013) | struct | 40 B (packed declaration) |
| [BandolierItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#bandolieritem_struct-l771) | struct | 72 B (packed declaration) |
| [BandolierSet_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#bandolierset_struct-l5020) | struct | 40 B (packed declaration) |
| [BankerChange_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#bankerchange_struct-l4826) | struct | 32 B (packed declaration) |
| [BarterBuyerActions](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#barterbuyeractions-l3166) | enum | Size not derived |
| [BarterBuyerSubActions](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#barterbuyersubactions-l3199) | enum | Size not derived |
| [BarterItemSearchLinkRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#barteritemsearchlinkrequest_struct-l3463) | struct | 24 B (packed declaration) |
| [BarterSearchRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#bartersearchrequest_struct-l3478) | struct | 83 B (packed declaration) |
| [BazaarDeliveryCost_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#bazaardeliverycost_struct-l3138) | struct | 14 B (packed declaration) |
| [BazaarInspect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-02#bazaarinspect_struct-l3112) | struct | 80 B (packed declaration) |
| [BazaarPurchaseActions](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#bazaarpurchaseactions-l6463) | enum | Size not derived |
| [BazaarPurchaseSubActions](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#bazaarpurchasesubactions-l6472) | enum | Size not derived |
| [BazaarReturnDone_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#bazaarreturndone_struct-l3130) | struct | 20 B (packed declaration) |
| [BazaarSearchCriteria_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#bazaarsearchcriteria_struct-l3090) | struct | Size not derived |
| [BazaarSearchMessaging_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#bazaarsearchmessaging_struct-l6534) | struct | Size not derived |
| [BazaarSearchResults_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#bazaarsearchresults_struct-l3145) | struct | 160 B (packed declaration) |
| [BazaarSearchResultsFromDB_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#bazaarsearchresultsfromdb_struct-l6487) | struct | Size not derived |
| [BazaarSearchScopes](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#bazaarsearchscopes-l6481) | enum | Size not derived |
| [BazaarTraderBarterActions](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#bazaartraderbarteractions-l6443) | enum | Size not derived |
| [BazaarWelcome_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#bazaarwelcome_struct-l3082) | struct | 20 B (packed declaration) |
| [BazaarWindowStart_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#bazaarwindowstart_struct-l3075) | struct | 4 B (packed declaration) |
| [BecomeCorpse_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#becomecorpse_struct-l1396) | struct | 16 B (packed declaration) |
| [BecomeNPC_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#becomenpc_struct-l2974) | struct | 8 B (packed declaration) |
| [BecomeTrader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#becometrader_struct-l3764) | struct | 80 B (packed declaration) |
| [BeggingResponse_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#beggingresponse_struct-l5494) | struct | 20 B (packed declaration) |
| [BeginCast_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#begincast_struct-l493) | struct | 8 B (packed declaration) |
| [BindStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#bindstruct-l871) | struct | 24 B (packed declaration) |
| [BindWound_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#bindwound_struct-l1276) | struct | 8 B (packed declaration) |
| [BlockedBuffs_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#blockedbuffs_struct-l587) | struct | Size not derived |
| [BookButton_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#bookbutton_struct-l2826) | struct | 6 B (packed declaration) |
| [BookRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#bookrequest_struct-l2817) | struct | 28 B (packed declaration) |
| [BookText_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#booktext_struct-l2805) | struct | Size not derived |
| [BuffIcon_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#bufficon_struct-l5678) | struct | Size not derived |
| [BuffIconEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#bufficonentry_struct-l5669) | struct | 80 B (packed declaration) |
| [BuffRemoveRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#buffremoverequest_struct-l573) | struct | 8 B (packed declaration) |
| [BugReport_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#bugreport_struct-l4005) | struct | 8740 B (packed declaration) |
| [BulkItemPacket_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#bulkitempacket_struct-l1614) | struct | Size not derived |
| [BuyerAddBuyertoBarterWindow_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#buyeraddbuyertobarterwindow_struct-l3248) | struct | 80 B (packed declaration) |
| [BuyerBarter](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#buyerbarter-l3207) | enum | Size not derived |
| [BuyerBrowsing_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#buyerbrowsing_struct-l3261) | struct | 68 B (packed declaration) |
| [BuyerBuyLines_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#buyerbuylines_struct-l3327) | struct | Size not derived |
| [BuyerBuyLines_Struct anonymous union at L3329](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#buyerbuylines_struct-anonymous-union-at-l3329-l3329) | union | 4 B (packed declaration) |
| [BuyerGeneric_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#buyergeneric_struct-l3224) | struct | Size not derived |
| [BuyerGreeting_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#buyergreeting_struct-l3266) | struct | 8 B (packed declaration) |
| [BuyerInspectRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#buyerinspectrequest_struct-l3472) | struct | 12 B (packed declaration) |
| [BuyerItemSearch_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#buyeritemsearch_struct-l3488) | struct | 68 B (packed declaration) |
| [BuyerItemSearchLinkRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#buyeritemsearchlinkrequest_struct-l3528) | struct | 16 B (packed declaration) |
| [BuyerItemSearchResultEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-03#buyeritemsearchresultentry_struct-l3493) | struct | Size not derived |
| [BuyerItemSearchResults_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#buyeritemsearchresults_struct-l3511) | struct | Size not derived |
| [BuyerLineItems_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#buyerlineitems_struct-l3299) | struct | Size not derived |
| [BuyerLineItemsSearch_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#buyerlineitemssearch_struct-l3398) | struct | Size not derived |
| [BuyerLineSearch_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#buyerlinesearch_struct-l3436) | struct | Size not derived |
| [BuyerLineSellItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#buyerlinesellitem_struct-l3346) | struct | Size not derived |
| [BuyerLineTradeItems_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#buyerlinetradeitems_struct-l3276) | struct | Size not derived |
| [BuyerMessaging_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#buyermessaging_struct-l3229) | struct | 248 B (packed declaration) |
| [BuyerRemoveBuyerFromBarterWindow_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#buyerremovebuyerfrombarterwindow_struct-l3256) | struct | 8 B (packed declaration) |
| [BuyerRemoveItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#buyerremoveitem_struct-l3212) | struct | 8 B (packed declaration) |
| [BuyerRemoveItemFromMerchantWindow_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#buyerremoveitemfrommerchantwindow_struct-l3217) | struct | 16 B (packed declaration) |
| [BuyerSetAppearance_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#buyersetappearance_struct-l3456) | struct | 76 B (packed declaration) |
| [BuyerWelcomeMessageUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#buyerwelcomemessageupdate_struct-l3271) | struct | 260 B (packed declaration) |
| [BuylineItemDetails_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#buylineitemdetails_struct-l6548) | struct | 12 B (packed declaration) |
| [Camera_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#camera_struct-l2461) | struct | 8 B (packed declaration) |
| [CancelTask_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#canceltask_struct-l4654) | struct | 8 B (packed declaration) |
| [CancelTrade_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#canceltrade_struct-l2620) | struct | 8 B (packed declaration) |
| [CashReward_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#cashreward_struct-l2452) | struct | 16 B (packed declaration) |
| [CastSpell_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#castspell_struct-l501) | struct | 36 B (packed declaration) |
| [ChangeNameResponse](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#changenameresponse-l5869) | enum | Size not derived |
| [ChangePetName_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#changepetname_struct-l5885) | struct | Size not derived |
| [ChangeSize_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#changesize_struct-l5860) | struct | 16 B (packed declaration) |
| [ChannelMessage_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#channelmessage_struct-l1206) | struct | Size not derived |
| [CharacterSelect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#characterselect_struct-l190) | struct | Size not derived |
| [CharacterSelectEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#characterselectentry_struct-l155) | struct | Size not derived |
| [CharCreate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#charcreate_struct-l683) | struct | 92 B (packed declaration) |
| [Charm_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#charm_struct-l452) | struct | 12 B (packed declaration) |
| [CharSelectEquip](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#charselectequip-l152) | struct | Size not derived |
| [Checksum_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#checksum_struct-l6421) | struct | 2056 B (packed declaration) |
| [ClearObject_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#clearobject_struct-l5372) | struct | 8 B (packed declaration) |
| [ClickDoor_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#clickdoor_struct-l2955) | struct | 16 B (packed declaration) |
| [ClickObject_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#clickobject_struct-l2872) | struct | 8 B (packed declaration) |
| [ClickObjectAction_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#clickobjectaction_struct-l2888) | struct | 92 B (packed declaration) |
| [ClickTrader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#clicktrader_struct-l3751) | struct | Size not derived |
| [ClientError_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#clienterror_struct-l3642) | struct | 32320 B (packed declaration) |
| [ClientMarqueeMessage_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#clientmarqueemessage_struct-l6357) | struct | Size not derived |
| [ClientTarget_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#clienttarget_struct-l1166) | struct | 4 B (packed declaration) |
| [ClientTimeStamp_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#clienttimestamp_struct-l1673) | struct | 12 B (packed declaration) |
| [ClientZoneEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-04#clientzoneentry_struct-l359) | struct | 68 B (packed declaration) |
| [CloseContainer_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#closecontainer_struct-l2904) | struct | 60 B (packed declaration) |
| [ColoredText_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#coloredtext_struct-l5080) | struct | Size not derived |
| [CombatAbility_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#combatability_struct-l2012) | struct | 12 B (packed declaration) |
| [CombatDamage_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#combatdamage_struct-l1352) | struct | 27 B (packed declaration) |
| [Consent_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#consent_struct-l5054) | struct | Size not derived |
| [ConsentResponse_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#consentresponse_struct-l652) | struct | 161 B (packed declaration) |
| [Consider_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#consider_struct-l1368) | struct | 28 B (packed declaration) |
| [Consume_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#consume_struct-l1620) | struct | 16 B (packed declaration) |
| [ControlBoat_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#controlboat_struct-l5358) | struct | Size not derived |
| [CorpseDrag_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#corpsedrag_struct-l5852) | struct | 152 B (packed declaration) |
| [CrystalCountUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#crystalcountupdate_struct-l5486) | struct | 16 B (packed declaration) |
| [CrystalReclaim_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#crystalreclaim_struct-l6010) | struct | 8 B (packed declaration) |
| [CrystalReclaimTypes](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#crystalreclaimtypes-l136) | enum | Size not derived |
| [Death_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#death_struct-l1384) | struct | 32 B (packed declaration) |
| [DelegateAbility_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#delegateability_struct-l4868) | struct | 92 B (packed declaration) |
| [DeleteItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#deleteitem_struct-l1629) | struct | 12 B (packed declaration) |
| [DeleteSpawn_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#deletespawn_struct-l1194) | struct | 5 B (packed declaration) |
| [DeleteSpell_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#deletespell_struct-l466) | struct | 8 B (packed declaration) |
| [Disarm_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#disarm_struct-l2019) | struct | 16 B (packed declaration) |
| [Disciplines_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#disciplines_struct-l750) | struct | Size not derived |
| [DisciplineTimer_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#disciplinetimer_struct-l5449) | struct | 12 B (packed declaration) |
| [DoGroupLeadershipAbility_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#dogroupleadershipability_struct-l4862) | struct | 8 B (packed declaration) |
| [Door_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#door_struct-l2918) | struct | 80 B (packed declaration) |
| [DoorSpawns_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#doorspawns_struct-l2947) | struct | Size not derived |
| [Duel_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#duel_struct-l97) | struct | 8 B (packed declaration) |
| [DuelResponse_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#duelresponse_struct-l103) | struct | 12 B (packed declaration) |
| [DynamicWall_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#dynamicwall_struct-l4979) | struct | 80 B (packed declaration) |
| [DynamicZoneChooseZone_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#dynamiczonechoosezone_struct-l5818) | struct | Size not derived |
| [DynamicZoneChooseZoneEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#dynamiczonechoosezoneentry_struct-l5807) | struct | 208 B (packed declaration) |
| [DynamicZoneChooseZoneReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#dynamiczonechoosezonereply_struct-l5825) | struct | 52 B (packed declaration) |
| [DynamicZoneCompass_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#dynamiczonecompass_struct-l5800) | struct | Size not derived |
| [DynamicZoneCompassEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#dynamiczonecompassentry_struct-l5789) | struct | 24 B (packed declaration) |
| [DynamicZoneInfo_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#dynamiczoneinfo_struct-l5715) | struct | 208 B (packed declaration) |
| [DynamicZoneLeaderName_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#dynamiczoneleadername_struct-l5762) | struct | 72 B (packed declaration) |
| [DynamicZoneMemberEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#dynamiczonememberentry_struct-l5726) | struct | 65 B (packed declaration) |
| [DynamicZoneMemberList_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#dynamiczonememberlist_struct-l5732) | struct | Size not derived |
| [DynamicZoneMemberListName_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#dynamiczonememberlistname_struct-l5739) | struct | 76 B (packed declaration) |
| [Emote_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-05#emote_struct-l2699) | struct | 1028 B (packed declaration) |
| [EnduranceUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#enduranceupdate_struct-l1487) | struct | 10 B (packed declaration) |
| [EnterWorld_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#enterworld_struct-l65) | struct | 72 B (packed declaration) |
| [EntityId_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#entityid_struct-l91) | struct | 4 B (packed declaration) |
| [EnvDamage2_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#envdamage2_struct-l3038) | struct | 31 B (packed declaration) |
| [EParticlePoint](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#eparticlepoint-l4358) | enum | Size not derived |
| [EqGuid](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#eqguid-l50) | struct | 8 B (packed declaration) |
| [EvolveGetNextItem](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#evolvegetnextitem-l6630) | struct | 24 B (packed declaration) |
| [EvolveItemMessaging](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#evolveitemmessaging-l6588) | struct | Size not derived |
| [EvolveItemToggle](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#evolveitemtoggle-l6573) | struct | 24 B (packed declaration) |
| [EvolveTransfer](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#evolvetransfer-l6621) | struct | 24 B (packed declaration) |
| [EvolveXPWindowReceive](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#evolvexpwindowreceive-l6581) | struct | 24 B (packed declaration) |
| [EvolveXPWindowSend](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#evolvexpwindowsend-l6593) | struct | Size not derived |
| [ExpansionInfo_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#expansioninfo_struct-l71) | struct | 4 B (packed declaration) |
| [ExpeditionCommand_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#expeditioncommand_struct-l5769) | struct | 72 B (packed declaration) |
| [ExpeditionCommandSwap_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#expeditioncommandswap_struct-l5776) | struct | 136 B (packed declaration) |
| [ExpeditionExpireWarning](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#expeditionexpirewarning-l5784) | struct | 4 B (packed declaration) |
| [ExpeditionInvite_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#expeditioninvite_struct-l5689) | struct | 272 B (packed declaration) |
| [ExpeditionInviteResponse_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#expeditioninviteresponse_struct-l5702) | struct | 80 B (packed declaration) |
| [ExpeditionLockoutTimerEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#expeditionlockouttimerentry_struct-l5747) | struct | 392 B (packed declaration) |
| [ExpeditionLockoutTimers_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#expeditionlockouttimers_struct-l5755) | struct | Size not derived |
| [ExpUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#expupdate_struct-l1549) | struct | 8 B (packed declaration) |
| [FaceChange_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#facechange_struct-l2576) | struct | 24 B (packed declaration) |
| [FindableNPC_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#findablenpc_struct-l5635) | struct | 112 B (packed declaration) |
| [FindPerson_Point](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#findperson_point-l4430) | struct | 12 B (packed declaration) |
| [FindPersonRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#findpersonrequest_struct-l4436) | struct | 16 B (packed declaration) |
| [FindPersonResult_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#findpersonresult_struct-l4442) | struct | Size not derived |
| [fling_struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#fling_struct-l6373) | struct | 28 B (packed declaration) |
| [FormattedMessage_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#formattedmessage_struct-l3845) | struct | Size not derived |
| [GetItems_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#getitems_struct-l3758) | struct | Size not derived |
| [GiveItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#giveitem_struct-l2044) | struct | 8 B (packed declaration) |
| [GMDelCorpse_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#gmdelcorpse_struct-l2778) | struct | 129 B (packed declaration) |
| [GMEmoteZone_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#gmemotezone_struct-l2798) | struct | 512 B (packed declaration) |
| [GMFind_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#gmfind_struct-l1979) | struct | 152 B (packed declaration) |
| [GMGoto_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#gmgoto_struct-l1990) | struct | 152 B (packed declaration) |
| [GMKick_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#gmkick_struct-l2784) | struct | 129 B (packed declaration) |
| [GMKill_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#gmkill_struct-l2791) | struct | 129 B (packed declaration) |
| [GMLastName_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#gmlastname_struct-l2003) | struct | 200 B (packed declaration) |
| [GMName_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-06#gmname_struct-l2770) | struct | 196 B (packed declaration) |
| [GMSearchCorpse_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#gmsearchcorpse_struct-l5479) | struct | 132 B (packed declaration) |
| [GMSkillChange_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#gmskillchange_struct-l635) | struct | 12 B (packed declaration) |
| [GMSummon_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#gmsummon_struct-l1968) | struct | 152 B (packed declaration) |
| [GMToggle_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#gmtoggle_struct-l5069) | struct | 68 B (packed declaration) |
| [GMTrainee_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#gmtrainee_struct-l619) | struct | Size not derived |
| [GMTrainEnd_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#gmtrainend_struct-l628) | struct | 8 B (packed declaration) |
| [GMTrainSkillConfirm_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#gmtrainskillconfirm_struct-l644) | struct | 73 B (packed declaration) |
| [GMZoneRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#gmzonerequest_struct-l1955) | struct | 88 B (packed declaration) |
| [GroundSpawn](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#groundspawn-l4043) | struct | Size not derived |
| [GroundSpawns](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#groundspawns-l4058) | struct | Size not derived |
| [GroupCancel_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#groupcancel_struct-l2509) | struct | 129 B (packed declaration) |
| [GroupFollow_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#groupfollow_struct-l2555) | struct | 132 B (packed declaration) |
| [GroupGeneric_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#groupgeneric_struct-l2504) | struct | 128 B (packed declaration) |
| [GroupInvite_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#groupinvite_struct-l5074) | struct | 128 B (packed declaration) |
| [GroupJoin_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#groupjoin_struct-l2533) | struct | Size not derived |
| [GroupLeaderChange_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#groupleaderchange_struct-l2563) | struct | 148 B (packed declaration) |
| [GroupLeadershipAA_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#groupleadershipaa_struct-l809) | struct | Size not derived |
| [GroupLeadershipAA_Struct anonymous union at L810](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#groupleadershipaa_struct-anonymous-union-at-l810-l810) | union | Size not derived |
| [GroupLeadershipAAUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#groupleadershipaaupdate_struct-l2545) | struct | Size not derived |
| [GroupLFPMemberEntry](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#grouplfpmemberentry-l5350) | struct | 72 B (packed declaration) |
| [GroupMakeLeader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#groupmakeleader_struct-l5892) | struct | 456 B (packed declaration) |
| [GroupMentor_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#groupmentor_struct-l2570) | struct | Size not derived |
| [GroupRole_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#grouprole_struct-l5649) | struct | 148 B (packed declaration) |
| [GroupUpdate2_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#groupupdate2_struct-l2522) | struct | Size not derived |
| [GroupUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#groupupdate_struct-l2515) | struct | 452 B (packed declaration) |
| [GroupUpdateLeaderAA_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#groupupdateleaderaa_struct-l4880) | struct | Size not derived |
| [GuildBankAck_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#guildbankack_struct-l5503) | struct | 8 B (packed declaration) |
| [GuildBankClear_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#guildbankclear_struct-l5627) | struct | 16 B (packed declaration) |
| [GuildBankDepositAck_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#guildbankdepositack_struct-l5509) | struct | 12 B (packed declaration) |
| [GuildBankItemListEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#guildbankitemlistentry_struct-l5614) | struct | 211 B (packed declaration) |
| [GuildBankItemUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#guildbankitemupdate_struct-l5564) | struct | Size not derived |
| [GuildBankPermissions_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#guildbankpermissions_struct-l5532) | struct | 84 B (packed declaration) |
| [GuildBankPromote_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#guildbankpromote_struct-l5516) | struct | 16 B (packed declaration) |
| [GuildBankViewItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#guildbankviewitem_struct-l5543) | struct | 20 B (packed declaration) |
| [GuildBankWithdrawItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#guildbankwithdrawitem_struct-l5553) | struct | 20 B (packed declaration) |
| [GuildCommand_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#guildcommand_struct-l1899) | struct | 136 B (packed declaration) |
| [GuildDelete_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#guilddelete_struct-l1814) | struct | 4 B (packed declaration) |
| [GuildDemoteStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-07#guilddemotestruct-l3987) | struct | 132 B (packed declaration) |
| [GuildInformationActions](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildinformationactions-l1925) | enum | Size not derived |
| [GuildInviteAccept_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildinviteaccept_struct-l1889) | struct | 136 B (packed declaration) |
| [GuildJoin_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildjoin_struct-l1878) | struct | 92 B (packed declaration) |
| [GuildMakeLeader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildmakeleader_struct-l4000) | struct | 128 B (packed declaration) |
| [GuildManageBanker_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildmanagebanker_struct-l1934) | struct | 136 B (packed declaration) |
| [GuildManageRemove_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildmanageremove_struct-l1895) | struct | 68 B (packed declaration) |
| [GuildManageStatus_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildmanagestatus_struct-l1871) | struct | 76 B (packed declaration) |
| [GuildMemberAdd_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildmemberadd_struct-l1780) | struct | 104 B (packed declaration) |
| [GuildMemberDelete_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildmemberdelete_struct-l1837) | struct | 68 B (packed declaration) |
| [GuildMemberDetails_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildmemberdetails_struct-l1829) | struct | 80 B (packed declaration) |
| [GuildMemberLevel_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildmemberlevel_struct-l1794) | struct | 72 B (packed declaration) |
| [GuildMemberLevelUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildmemberlevelupdate_struct-l3866) | struct | 72 B (packed declaration) |
| [GuildMemberPublicNote_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildmemberpublicnote_struct-l1808) | struct | 324 B (packed declaration) |
| [GuildMemberRank_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildmemberrank_struct-l1800) | struct | 80 B (packed declaration) |
| [GuildMemberUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildmemberupdate_struct-l3857) | struct | 76 B (packed declaration) |
| [GuildMOTD_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildmotd_struct-l3902) | struct | 648 B (packed declaration) |
| [GuildPermission_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildpermission_struct-l3943) | struct | 92 B (packed declaration) |
| [GuildPromoteStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildpromotestruct-l5524) | struct | 136 B (packed declaration) |
| [GuildRemoveStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildremovestruct-l3993) | struct | 136 B (packed declaration) |
| [GuildRenameGuild_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildrenameguild_struct-l1818) | struct | 68 B (packed declaration) |
| [GuildRenameMember_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildrenamemember_struct-l1823) | struct | 132 B (packed declaration) |
| [GuildSetRank_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildsetrank_struct-l1943) | struct | 80 B (packed declaration) |
| [GuildsList_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildslist_struct-l1738) | struct | Size not derived |
| [GuildsListEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildslistentry_struct-l1733) | struct | 64 B (packed declaration) |
| [GuildsListMessaging_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildslistmessaging_struct-l1757) | struct | Size not derived |
| [GuildsListMessagingEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildslistmessagingentry_struct-l1743) | struct | Size not derived |
| [GuildStatus_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildstatus_struct-l3981) | struct | 136 B (packed declaration) |
| [GuildTributeAbility_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildtributeability_struct-l4130) | struct | Size not derived |
| [GuildTributeAbilityDetail_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildtributeabilitydetail_struct-l4122) | struct | Size not derived |
| [GuildTributeDonateItemReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildtributedonateitemreply_struct-l4229) | struct | 24 B (packed declaration) |
| [GuildTributeDonateItemRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildtributedonateitemrequest_struct-l4215) | struct | 36 B (packed declaration) |
| [GuildTributeDonatePlatReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildtributedonateplatreply_struct-l4248) | struct | 12 B (packed declaration) |
| [GuildTributeDonatePlatRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildtributedonateplatrequest_struct-l4240) | struct | 20 B (packed declaration) |
| [GuildTributeFavorTimer_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildtributefavortimer_struct-l4190) | struct | 16 B (packed declaration) |
| [GuildTributeModifyBenefits_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildtributemodifybenefits_struct-l4149) | struct | 80 B (packed declaration) |
| [GuildTributeOptInOutReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildtributeoptinoutreply_struct-l4169) | struct | 88 B (packed declaration) |
| [GuildTributeOptInOutReq_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildtributeoptinoutreq_struct-l4161) | struct | 80 B (packed declaration) |
| [GuildTributeSaveActive_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-08#guildtributesaveactive_struct-l4179) | struct | 48 B (packed declaration) |
| [GuildTributeSelectReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#guildtributeselectreply_struct-l4142) | struct | 13 B (packed declaration) |
| [GuildTributeSelectReq_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#guildtributeselectreq_struct-l4135) | struct | 16 B (packed declaration) |
| [GuildTributeSendActive_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#guildtributesendactive_struct-l4197) | struct | 40 B (packed declaration) |
| [GuildTributeToggleReq_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#guildtributetogglereq_struct-l4209) | struct | 12 B (packed declaration) |
| [GuildUpdate_PublicNote](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#guildupdate_publicnote-l3910) | struct | 388 B (packed declaration) |
| [GuildUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#guildupdate_struct-l1775) | struct | 68 B (packed declaration) |
| [GuildUpdatePermissionsStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#guildupdatepermissionsstruct-l3921) | struct | 12 B (packed declaration) |
| [GuildUpdateRankNamesStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#guildupdateranknamesstruct-l3928) | struct | 80 B (packed declaration) |
| [GuildUpdateRanks_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#guildupdateranks_struct-l3966) | struct | 92 B (packed declaration) |
| [GuildUpdateUCPStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#guildupdateucpstruct-l3933) | struct | Size not derived |
| [GuildUpdateUCPStruct anonymous union at L3936](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#guildupdateucpstruct-anonymous-union-at-l3936-l3936) | union | 512 B (packed declaration) |
| [GuildUpdateURLAndChannel_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#guildupdateurlandchannel_struct-l3952) | struct | 4176 B (packed declaration) |
| [GuildUpdateURLAndChannelStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#guildupdateurlandchannelstruct-l3917) | struct | 512 B (packed declaration) |
| [HideCorpse_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#hidecorpse_struct-l5662) | struct | 8 B (packed declaration) |
| [Illusion_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#illusion_struct-l2393) | struct | Size not derived |
| [Illusion_Struct_Old](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#illusion_struct_old-l2422) | struct | 168 B (packed declaration) |
| [IncreaseStat_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#increasestat_struct-l2741) | struct | 141 B (packed declaration) |
| [Inspect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#inspect_struct-l2706) | struct | 4 B (packed declaration) |
| [InspectBuffs_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#inspectbuffs_struct-l4895) | struct | Size not derived |
| [InspectMessage_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#inspectmessage_struct-l2722) | struct | 256 B (packed declaration) |
| [InspectResponse_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#inspectresponse_struct-l2712) | struct | 1860 B (packed declaration) |
| [Instill_Doubt_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#instill_doubt_struct-l2028) | struct | 12 B (packed declaration) |
| [Internal_GuildMemberEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#internal_guildmemberentry_struct-l3872) | struct | 44 B (packed declaration) |
| [Internal_GuildMembers_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#internal_guildmembers_struct-l3889) | struct | Size not derived |
| [InternalVeteranReward](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#internalveteranreward-l5463) | struct | 588 B (packed declaration) |
| [InternalVeteranRewardItem](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#internalveteranrewarditem-l5456) | struct | 72 B (packed declaration) |
| [InterruptCast_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#interruptcast_struct-l459) | struct | Size not derived |
| [InventorySlot_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#inventoryslot_struct-l1645) | struct | 12 B (packed declaration) |
| [ItemAdvancedLoreText_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#itemadvancedloretext_struct-l3559) | struct | Size not derived |
| [ItemNamePacket_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#itemnamepacket_struct-l604) | struct | 72 B (packed declaration) |
| [ItemPacket_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#itempacket_struct-l1607) | struct | Size not derived |
| [ItemPacketType](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#itempackettype-l1560) | enum | Size not derived |
| [ItemPreview_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#itempreview_struct-l6121) | struct | 80 B (packed declaration) |
| [ItemProperties_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#itemproperties_struct-l612) | struct | 16 B (packed declaration) |
| [ItemRecastDelay_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#itemrecastdelay_struct-l5321) | struct | Size not derived |
| [ItemVerifyReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#itemverifyreply_struct-l5314) | struct | 12 B (packed declaration) |
| [ItemVerifyRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#itemverifyrequest_struct-l5308) | struct | 8 B (packed declaration) |
| [ItemViewRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-09#itemviewrequest_struct-l3549) | struct | 52 B (packed declaration) |
| [KickPlayers_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#kickplayers_struct-l5843) | struct | 72 B (packed declaration) |
| [LDoNChestTypes](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#ldonchesttypes-l120) | enum | Size not derived |
| [LDONItemViewRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#ldonitemviewrequest_struct-l3565) | struct | 72 B (packed declaration) |
| [LDoNTrapTemplate](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#ldontraptemplate-l127) | struct | Size not derived |
| [LeadershipAA_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#leadershipaa_struct-l857) | struct | Size not derived |
| [LeadershipAA_Struct anonymous union at L858](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#leadershipaa_struct-anonymous-union-at-l858-l858) | union | Size not derived |
| [LeadershipExpUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#leadershipexpupdate_struct-l4837) | struct | 32 B (packed declaration) |
| [LevelAppearance_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#levelappearance_struct-l4371) | struct | 64 B (packed declaration) |
| [LevelUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#levelupdate_struct-l1537) | struct | 12 B (packed declaration) |
| [LFG_Appearance_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#lfg_appearance_struct-l2131) | struct | 8 B (packed declaration) |
| [LFG_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#lfg_struct-l2065) | struct | 80 B (packed declaration) |
| [LFGGetMatchesRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#lfggetmatchesrequest_struct-l2095) | struct | 16 B (packed declaration) |
| [LFGuild_GuildToggle_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#lfguild_guildtoggle_struct-l6051) | struct | 616 B (packed declaration) |
| [LFGuild_PlayerToggle_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#lfguild_playertoggle_struct-l6037) | struct | 624 B (packed declaration) |
| [LFGuild_SearchGuild_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#lfguild_searchguild_struct-l6026) | struct | 24 B (packed declaration) |
| [LFGuild_SearchPlayer_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#lfguild_searchplayer_struct-l6015) | struct | 28 B (packed declaration) |
| [LFP_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#lfp_struct-l2107) | struct | 84 B (packed declaration) |
| [LFPGetMatchesRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#lfpgetmatchesrequest_struct-l2118) | struct | 12 B (packed declaration) |
| [LinkedSpellReuseTimer_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#linkedspellreusetimer_struct-l441) | struct | 12 B (packed declaration) |
| [LoadSpellSet_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#loadspellset_struct-l5242) | struct | Size not derived |
| [LoginInfo](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#logininfo-l57) | struct | 464 B (packed declaration) |
| [LogServer_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#logserver_struct-l3608) | struct | 264 B (packed declaration) |
| [LootingItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#lootingitem_struct-l1863) | struct | 16 B (packed declaration) |
| [Make_Pet_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#make_pet_struct-l4031) | struct | 19 B (packed declaration) |
| [ManaChange_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#manachange_struct-l475) | struct | 20 B (packed declaration) |
| [ManaUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#manaupdate_struct-l1479) | struct | 10 B (packed declaration) |
| [MarkNPC_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#marknpc_struct-l4887) | struct | 72 B (packed declaration) |
| [MaxCharacters_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#maxcharacters_struct-l6069) | struct | 12 B (packed declaration) |
| [Membership_Details_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#membership_details_struct-l6107) | struct | 1052 B (packed declaration) |
| [Membership_Entry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#membership_entry_struct-l6092) | struct | 8 B (packed declaration) |
| [Membership_Setting_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#membership_setting_struct-l6099) | struct | 12 B (packed declaration) |
| [Membership_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#membership_struct-l6076) | struct | 104 B (packed declaration) |
| [MemorizeSpell_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#memorizespell_struct-l428) | struct | 16 B (packed declaration) |
| [MercenaryAssign_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#mercenaryassign_struct-l6238) | struct | 12 B (packed declaration) |
| [MercenaryCommand_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#mercenarycommand_struct-l6258) | struct | 8 B (packed declaration) |
| [MercenaryCostUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#mercenarycostupdate_struct-l6328) | struct | 16 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6345)) |
| [MercenaryCurrencyMessage_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#mercenarycurrencymessage_struct-l6334) | struct | 9 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6346)) |
| [MercenaryData_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-10#mercenarydata_struct-l6194) | struct | Size not derived |
| [MercenaryDataUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#mercenarydataupdate_struct-l6221) | struct | Size not derived |
| [MercenaryDead_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#mercenarydead_struct-l6318) | struct | 4 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6343)) |
| [MercenaryList_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#mercenarylist_struct-l6132) | struct | Size not derived |
| [MercenaryListEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#mercenarylistentry_struct-l6154) | struct | Size not derived |
| [MercenaryMerchantList_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#mercenarymerchantlist_struct-l6178) | struct | Size not derived |
| [MercenaryMerchantRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#mercenarymerchantrequest_struct-l6286) | struct | 16 B (packed declaration) |
| [MercenaryMerchantResponse_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#mercenarymerchantresponse_struct-l6350) | struct | 4 B (packed declaration) |
| [MercenaryMerchantShopRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#mercenarymerchantshoprequest_struct-l6188) | struct | 4 B (packed declaration) |
| [MercenaryStance_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#mercenarystance_struct-l6087) | struct | 8 B (packed declaration) |
| [MercenaryStatus_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#mercenarystatus_struct-l6247) | struct | 20 B (packed declaration) |
| [MercenaryTimerUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#mercenarytimerupdate_struct-l6340) | struct | 4 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6347)) |
| [MercenaryUpkeep_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#mercenaryupkeep_struct-l6325) | struct | 1 B ([asserted sizeof](https://github.com/nightstalker6669/EQEmu/blob/d7ac36f9b3a63a107e105f2a0399a49dcba69b29/common/eq_packet_structs.h#L6344)) |
| [Merchant_DelItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#merchant_delitem_struct-l2261) | struct | 16 B (packed declaration) |
| [Merchant_Purchase_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#merchant_purchase_struct-l2255) | struct | 16 B (packed declaration) |
| [Merchant_Sell_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#merchant_sell_struct-l2247) | struct | 24 B (packed declaration) |
| [MerchantActions](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#merchantactions-l2166) | enum | Size not derived |
| [MerchantClick_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#merchantclick_struct-l2155) | struct | 24 B (packed declaration) |
| [MerchantList](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#merchantlist-l4391) | struct | Size not derived |
| [MerchantWindowTabDisplay](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#merchantwindowtabdisplay-l1577) | enum | Size not derived |
| [MobEnduranceUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#mobenduranceupdate_struct-l1509) | struct | 3 B (packed declaration) |
| [MobHealth](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#mobhealth-l1517) | struct | 3 B (packed declaration) |
| [MobHealth_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#mobhealth_struct-l5232) | struct | 3 B (packed declaration) |
| [MobManaUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#mobmanaupdate_struct-l1502) | struct | 3 B (packed declaration) |
| [MobRename_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#mobrename_struct-l4447) | struct | 200 B (packed declaration) |
| [moneyOnCorpseStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#moneyoncorpsestruct-l1847) | struct | 20 B (packed declaration) |
| [MoneyUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#moneyupdate_struct-l3823) | struct | 16 B (packed declaration) |
| [MoveCoin_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#movecoin_struct-l1701) | struct | 20 B (packed declaration) |
| [MoveDoor_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#movedoor_struct-l2968) | struct | 2 B (packed declaration) |
| [MoveItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#moveitem_struct-l1636) | struct | 12 B (packed declaration) |
| [MovePotionToBelt_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#movepotiontobelt_struct-l799) | struct | 12 B (packed declaration) |
| [MultiMoveItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#multimoveitem_struct-l1664) | struct | Size not derived |
| [MultiMoveItemSub_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#multimoveitemsub_struct-l1656) | struct | 36 B (packed declaration) |
| [NameApproval](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#nameapproval-l78) | struct | 76 B (packed declaration) |
| [NameApproval_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#nameapproval_struct-l659) | struct | 72 B (packed declaration) |
| [NameGeneration_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#namegeneration_struct-l670) | struct | 72 B (packed declaration) |
| [NewBazaarInspect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#newbazaarinspect_struct-l3120) | struct | 88 B (packed declaration) |
| [NewCombine_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#newcombine_struct-l4305) | struct | 4 B (packed declaration) |
| [NewSpawn_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-11#newspawn_struct-l354) | struct | Size not derived |
| [NewZone_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#newzone_struct-l374) | struct | 740 B (packed declaration) |
| [NoMercenaryHired_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#nomercenaryhired_struct-l6230) | struct | 12 B (packed declaration) |
| [NPC_Emote_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#npc_emote_struct-l4423) | struct | 521 B (packed declaration) |
| [Object_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#object_struct-l2840) | struct | 102 B (packed declaration) |
| [OnLevelMessage_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#onlevelmessage_struct-l1907) | struct | 4294 B (packed declaration) |
| [OpenContainer_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#opencontainer_struct-l5304) | struct | 4 B (packed declaration) |
| [Parcel_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#parcel_struct-l2171) | struct | 220 B (packed declaration) |
| [ParcelIcon_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#parcelicon_struct-l2214) | struct | 4 B (packed declaration) |
| [ParcelIconActions](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#parceliconactions-l2218) | enum | Size not derived |
| [ParcelMessaging_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#parcelmessaging_struct-l2192) | struct | Size not derived |
| [ParcelRetrieve_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#parcelretrieve_struct-l2184) | struct | 16 B (packed declaration) |
| [PendingTranslocate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#pendingtranslocate_struct-l3014) | struct | 26 B (packed declaration) |
| [PetBuff_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#petbuff_struct-l580) | struct | Size not derived |
| [PetCommand_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#petcommand_struct-l1179) | struct | 8 B (packed declaration) |
| [PetCommandState_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#petcommandstate_struct-l1184) | struct | 8 B (packed declaration) |
| [Petition_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#petition_struct-l2647) | struct | Size not derived |
| [PetitionUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#petitionupdate_struct-l2636) | struct | Size not derived |
| [PickPocket_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#pickpocket_struct-l3574) | struct | 18 B (packed declaration) |
| [PickZone_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#pickzone_struct-l6568) | struct | 12 B (packed declaration) |
| [PickZoneEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#pickzoneentry_struct-l6553) | struct | 12 B (packed declaration) |
| [PickZoneWindow_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#pickzonewindow_struct-l6560) | struct | 216 B (packed declaration) |
| [PlayerAA_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#playeraa_struct-l5211) | struct | Size not derived |
| [PlayerPositionUpdateClient_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#playerpositionupdateclient_struct-l1437) | struct | Size not derived |
| [PlayerPositionUpdateServer_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#playerpositionupdateserver_struct-l1409) | struct | Size not derived |
| [PlayerProfile_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#playerprofile_struct-l955) | struct | Size not derived |
| [PlayerState_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#playerstate_struct-l344) | struct | 8 B (packed declaration) |
| [PlayMP3_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#playmp3_struct-l4456) | struct | Size not derived |
| [PopupResponse_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#popupresponse_struct-l1920) | struct | 8 B (packed declaration) |
| [PotionBelt_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#potionbelt_struct-l794) | struct | Size not derived |
| [PotionBeltItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#potionbeltitem_struct-l786) | struct | 72 B (packed declaration) |
| [PVPLeaderBoard_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#pvpleaderboard_struct-l5413) | struct | 8024 B (packed declaration) |
| [PVPLeaderBoardDetailsReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#pvpleaderboarddetailsreply_struct-l5432) | struct | 168 B (packed declaration) |
| [PVPLeaderBoardDetailsRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#pvpleaderboarddetailsrequest_struct-l5425) | struct | 68 B (packed declaration) |
| [PVPLeaderBoardEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#pvpleaderboardentry_struct-l5395) | struct | 80 B (packed declaration) |
| [PVPLeaderBoardRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#pvpleaderboardrequest_struct-l5407) | struct | 4 B (packed declaration) |
| [PVPStats_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#pvpstats_struct-l5378) | struct | 4612 B (packed declaration) |
| [PVPStatsEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#pvpstatsentry_struct-l735) | struct | 88 B (packed declaration) |
| [QuestReward_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-12#questreward_struct-l2437) | struct | Size not derived |
| [RaceClassAllocation](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#raceclassallocation-l6638) | struct | Size not derived |
| [RaceClassCombos](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#raceclasscombos-l6644) | struct | Size not derived |
| [RaidAdd_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#raidadd_struct-l4935) | struct | 136 B (packed declaration) |
| [RaidAddMember_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#raidaddmember_struct-l4908) | struct | 148 B (packed declaration) |
| [RaidCreate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#raidcreate_struct-l4945) | struct | 72 B (packed declaration) |
| [RaidDetails_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#raiddetails_struct-l4963) | struct | Size not derived |
| [RaidGeneral_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#raidgeneral_struct-l4900) | struct | 140 B (packed declaration) |
| [RaidLeadershipAA_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#raidleadershipaa_struct-l833) | struct | Size not derived |
| [RaidLeadershipAA_Struct anonymous union at L834](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#raidleadershipaa_struct-anonymous-union-at-l834-l834) | union | Size not derived |
| [RaidLeadershipUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#raidleadershipupdate_struct-l4926) | struct | Size not derived |
| [RaidMemberInfo_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#raidmemberinfo_struct-l4951) | struct | Size not derived |
| [RaidMembers_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#raidmembers_struct-l4972) | struct | Size not derived |
| [RaidMOTD_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#raidmotd_struct-l4921) | struct | 1164 B (packed declaration) |
| [RaidNote_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#raidnote_struct-l4916) | struct | 204 B (packed declaration) |
| [RandomReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#randomreply_struct-l2057) | struct | 76 B (packed declaration) |
| [RandomReq_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#randomreq_struct-l2051) | struct | 8 B (packed declaration) |
| [RecipeAutoCombine_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#recipeautocombine_struct-l4347) | struct | 20 B (packed declaration) |
| [RecipeReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#recipereply_struct-l4336) | struct | 84 B (packed declaration) |
| [RecipesSearch_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#recipessearch_struct-l4324) | struct | 80 B (packed declaration) |
| [RemoveNimbusEffect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#removenimbuseffect_struct-l597) | struct | 8 B (packed declaration) |
| [RequestClientZoneChange_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#requestclientzonechange_struct-l1307) | struct | 24 B (packed declaration) |
| [RespawnOptions_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#respawnoptions_struct-l5263) | struct | Size not derived |
| [RespawnWindow_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#respawnwindow_struct-l5274) | struct | Size not derived |
| [Resurrect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#resurrect_struct-l2986) | struct | 228 B (packed declaration) |
| [Sacrifice_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#sacrifice_struct-l3025) | struct | 12 B (packed declaration) |
| [Save_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#save_struct-l5065) | struct | 192 B (packed declaration) |
| [SayLinkBodyFrame_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#saylinkbodyframe_struct-l6404) | struct | Size not derived |
| [SelectTributeReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#selecttributereply_struct-l4254) | struct | Size not derived |
| [SelectTributeReq_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#selecttributereq_struct-l4116) | struct | 12 B (packed declaration) |
| [SendAA_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#sendaa_struct-l5144) | struct | Size not derived |
| [ServerSideFilters_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#serversidefilters_struct-l3535) | struct | 4 B (packed declaration) |
| [ServerZoneEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#serverzoneentry_struct-l369) | struct | Size not derived |
| [SetDataRate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#setdatarate_struct-l2728) | struct | 4 B (packed declaration) |
| [SetRunMode_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#setrunmode_struct-l3031) | struct | 4 B (packed declaration) |
| [SetServerFilter_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#setserverfilter_struct-l2733) | struct | 116 B (packed declaration) |
| [SetServerFilterAck_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#setserverfilterack_struct-l2738) | struct | 8 B (packed declaration) |
| [SetTitle_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#settitle_struct-l4485) | struct | 8 B (packed declaration) |
| [SetTitleReply_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-13#settitlereply_struct-l4490) | struct | 40 B (packed declaration) |
| [SharedTaskAccept_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#sharedtaskaccept_struct-l4548) | struct | 20 B (packed declaration) |
| [SharedTaskAddPlayer_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#sharedtaskaddplayer_struct-l4516) | struct | 72 B (packed declaration) |
| [SharedTaskInvite_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#sharedtaskinvite_struct-l4534) | struct | 136 B (packed declaration) |
| [SharedTaskInviteResponse_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#sharedtaskinviteresponse_struct-l4541) | struct | 12 B (packed declaration) |
| [SharedTaskMakeLeader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#sharedtaskmakeleader_struct-l4522) | struct | 72 B (packed declaration) |
| [SharedTaskMemberList_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#sharedtaskmemberlist_struct-l4496) | struct | Size not derived |
| [SharedTaskQuit_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#sharedtaskquit_struct-l4510) | struct | 12 B (packed declaration) |
| [SharedTaskRemovePlayer_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#sharedtaskremoveplayer_struct-l4528) | struct | 72 B (packed declaration) |
| [Shielding_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#shielding_struct-l2878) | struct | 4 B (packed declaration) |
| [SimpleMessage_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#simplemessage_struct-l3851) | struct | 12 B (packed declaration) |
| [SkillUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#skillupdate_struct-l2482) | struct | 8 B (packed declaration) |
| [Spawn_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#spawn_struct-l223) | struct | Size not derived |
| [Spawn_Struct anonymous union at L297](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#spawn_struct-anonymous-union-at-l297-l297) | union | 1 B (packed declaration) |
| [SpawnAppearance_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#spawnappearance_struct-l536) | struct | 8 B (packed declaration) |
| [SpawnHPUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#spawnhpupdate_struct-l1471) | struct | 10 B (packed declaration) |
| [SpawnHPUpdate_Struct2](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#spawnhpupdate_struct2-l1495) | struct | 3 B (packed declaration) |
| [SpawnPositionUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#spawnpositionupdate_struct-l1458) | struct | Size not derived |
| [spawnShroudOther](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#spawnshroudother-l5290) | struct | Size not derived |
| [spawnShroudSelf](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#spawnshroudself-l5338) | struct | Inactive example |
| [SpecialMesg_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#specialmesg_struct-l1231) | struct | Size not derived |
| [SpecialMesgHeader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#specialmesgheader_struct-l1241) | struct | 11 B (packed declaration) |
| [SpellBuff_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#spellbuff_struct-l546) | struct | 36 B (packed declaration) |
| [SpellBuffPacket_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#spellbuffpacket_struct-l564) | struct | 48 B (packed declaration) |
| [SpellEffect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#spelleffect_struct-l514) | struct | 28 B (packed declaration) |
| [sPickPocket_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#spickpocket_struct-l3598) | struct | 84 B (packed declaration) |
| [Split_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#split_struct-l4288) | struct | 16 B (packed declaration) |
| [Stamina_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#stamina_struct-l1528) | struct | 8 B (packed declaration) |
| [StartTribute_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#starttribute_struct-l4097) | struct | 12 B (packed declaration) |
| [Stun_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#stun_struct-l2684) | struct | 4 B (packed declaration) |
| [Surname_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#surname_struct-l1725) | struct | 100 B (packed declaration) |
| [SuspendedMinion_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#suspendedminion_struct-l881) | struct | Size not derived |
| [SuspendMercenary_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#suspendmercenary_struct-l6266) | struct | 1 B (packed declaration) |
| [SuspendMercenaryResponse_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#suspendmercenaryresponse_struct-l6279) | struct | 4 B (packed declaration) |
| [SwapSpell_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#swapspell_struct-l485) | struct | 8 B (packed declaration) |
| [SwitchMercenary_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#switchmercenary_struct-l6272) | struct | 4 B (packed declaration) |
| [TargetReject_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#targetreject_struct-l1175) | struct | 12 B (packed declaration) |
| [TaskActivity_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#taskactivity_struct-l4578) | struct | Inactive example |
| [TaskActivityComplete_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-14#taskactivitycomplete_struct-l4769) | struct | 24 B (packed declaration) |
| [TaskActivityData1_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#taskactivitydata1_struct-l4745) | struct | 20 B (packed declaration) |
| [TaskActivityHeader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#taskactivityheader_struct-l4734) | struct | 32 B (packed declaration) |
| [TaskActivityShort_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#taskactivityshort_struct-l4759) | struct | 28 B (packed declaration) |
| [TaskActivityTrailer_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#taskactivitytrailer_struct-l4753) | struct | 8 B (packed declaration) |
| [TaskComplete_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#taskcomplete_struct-l4780) | struct | Inactive example |
| [TaskDescription_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#taskdescription_struct-l4559) | struct | Inactive example |
| [TaskDescriptionData1_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#taskdescriptiondata1_struct-l4715) | struct | 12 B (packed declaration) |
| [TaskDescriptionData2_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#taskdescriptiondata2_struct-l4721) | struct | 13 B (packed declaration) |
| [TaskDescriptionHeader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#taskdescriptionheader_struct-l4707) | struct | 17 B (packed declaration) |
| [TaskDescriptionTrailer_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#taskdescriptiontrailer_struct-l4728) | struct | 5 B (packed declaration) |
| [TaskHistory_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#taskhistory_struct-l4641) | struct | Inactive example |
| [TaskHistoryEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#taskhistoryentry_struct-l4636) | struct | Inactive example |
| [TaskHistoryReplyData1_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#taskhistoryreplydata1_struct-l4795) | struct | 4 B (packed declaration) |
| [TaskHistoryReplyData2_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#taskhistoryreplydata2_struct-l4799) | struct | 20 B (packed declaration) |
| [TaskHistoryReplyHeader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#taskhistoryreplyheader_struct-l4790) | struct | 8 B (packed declaration) |
| [TaskHistoryRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#taskhistoryrequest_struct-l4786) | struct | 4 B (packed declaration) |
| [TaskSelectorActivities_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#taskselectoractivities_struct-l4619) | struct | Inactive example |
| [TaskSelectorData_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#taskselectordata_struct-l4607) | struct | Inactive example |
| [TaskSelectorWindowHeader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#taskselectorwindowheader_struct-l4600) | struct | Inactive example |
| [TempMerchantList](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#tempmerchantlist-l4410) | struct | 20 B (packed declaration) |
| [TimeOfDay_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#timeofday_struct-l2146) | struct | 8 B (packed declaration) |
| [TitleEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#titleentry_struct-l4461) | struct | Size not derived |
| [TitleList_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#titlelist_struct-l4479) | struct | Size not derived |
| [TitleListEntry_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#titlelistentry_struct-l4473) | struct | Size not derived |
| [Titles_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#titles_struct-l4467) | struct | Size not derived |
| [Track_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#track_struct-l3652) | struct | 76 B (packed declaration) |
| [Tracking_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#tracking_struct-l3663) | struct | Size not derived |
| [TrackTarget_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#tracktarget_struct-l3667) | struct | 4 B (packed declaration) |
| [TradeAccept_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#tradeaccept_struct-l2607) | struct | 8 B (packed declaration) |
| [TradeBusy_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#tradebusy_struct-l2626) | struct | 12 B (packed declaration) |
| [TradeCoin_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#tradecoin_struct-l1709) | struct | 12 B (packed declaration) |
| [TradeMoneyUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#trademoneyupdate_struct-l1716) | struct | 12 B (packed declaration) |
| [Trader_ShowItems_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#trader_showitems_struct-l3779) | struct | 20 B (packed declaration) |
| [Trader_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#trader_struct-l3744) | struct | Size not derived |
| [TraderBuy_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#traderbuy_struct-l3786) | struct | 284 B (packed declaration) |
| [TraderClick_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#traderclick_struct-l3837) | struct | 16 B (packed declaration) |
| [TraderDelItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#traderdelitem_struct-l3830) | struct | 16 B (packed declaration) |
| [TradeRequest_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-15#traderequest_struct-l2601) | struct | 8 B (packed declaration) |
| [TraderItemUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#traderitemupdate_struct-l3806) | struct | Size not derived |
| [TraderPriceUpdate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#traderpriceupdate_struct-l3814) | struct | 24 B (packed declaration) |
| [TraderStatus_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#traderstatus_struct-l3773) | struct | 12 B (packed declaration) |
| [TradeskillFavorites_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#tradeskillfavorites_struct-l4317) | struct | 2008 B (packed declaration) |
| [TradeSkillRecipeInspect_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#tradeskillrecipeinspect_struct-l4311) | struct | 72 B (packed declaration) |
| [Translocate_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#translocate_struct-l3003) | struct | 92 B (packed declaration) |
| [Tribute_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#tribute_struct-l756) | struct | 8 B (packed declaration) |
| [TributeAbility_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#tributeability_struct-l4109) | struct | Size not derived |
| [TributeInfo_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#tributeinfo_struct-l4260) | struct | Size not derived |
| [TributeItem_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#tributeitem_struct-l4267) | struct | 16 B (packed declaration) |
| [TributeLevel_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#tributelevel_struct-l4103) | struct | 12 B (packed declaration) |
| [TributeMoney_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#tributemoney_struct-l4281) | struct | 12 B (packed declaration) |
| [TributePoint_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#tributepoint_struct-l4274) | struct | 16 B (packed declaration) |
| [UnderWorld](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#underworld-l6435) | struct | Size not derived |
| [Underworld_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#underworld_struct-l2979) | struct | 16 B (packed declaration) |
| [Untargetable_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#untargetable_struct-l6004) | struct | 8 B (packed declaration) |
| [UpdateLeadershipAA_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#updateleadershipaa_struct-l4848) | struct | 12 B (packed declaration) |
| [UpdateMovementEntry](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#updatemovemententry-l6426) | struct | Size not derived |
| [UseAA_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#useaa_struct-l5085) | struct | 12 B (packed declaration) |
| [VeteranClaim](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#veteranclaim-l5471) | struct | 76 B (packed declaration) |
| [VoiceMacroIn_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#voicemacroin_struct-l4809) | struct | 140 B (packed declaration) |
| [VoiceMacroOut_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#voicemacroout_struct-l4817) | struct | 140 B (packed declaration) |
| [WearChange_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#wearchange_struct-l1259) | struct | Size not derived |
| [Weather_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#weather_struct-l5220) | struct | 12 B (packed declaration) |
| [Weblink_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#weblink_struct-l2305) | struct | Size not derived |
| [Who_All_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#who_all_struct-l2670) | struct | 156 B (packed declaration) |
| [WhoAllPlayer](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#whoallplayer-l3685) | struct | Size not derived |
| [WhoAllPlayerPart1](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#whoallplayerpart1-l3705) | struct | Size not derived |
| [WhoAllPlayerPart2](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#whoallplayerpart2-l3711) | struct | Size not derived |
| [WhoAllPlayerPart3](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#whoallplayerpart3-l3716) | struct | Size not derived |
| [WhoAllPlayerPart4](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#whoallplayerpart4-l3726) | struct | 4 B (packed declaration) |
| [WhoAllReturnStruct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#whoallreturnstruct-l3730) | struct | Size not derived |
| [ZoneChange_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#zonechange_struct-l1291) | struct | 88 B (packed declaration) |
| [ZoneInSendName_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#zoneinsendname_struct-l4083) | struct | 136 B (packed declaration) |
| [ZoneInSendName_Struct2](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#zoneinsendname_struct2-l4089) | struct | 648 B (packed declaration) |
| [ZoneInUnknown_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#zoneinunknown_struct-l5226) | struct | 12 B (packed declaration) |
| [ZonePlayerToBind_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#zoneplayertobind_struct-l5253) | struct | Size not derived |
| [ZonePoint_Entry](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-16#zonepoint_entry-l2467) | struct | 24 B (packed declaration) |
| [ZonePoints](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-17#zonepoints-l2477) | struct | Size not derived |
| [ZoneServerInfo_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-17#zoneserverinfo_struct-l3679) | struct | 130 B (packed declaration) |
| [ZoneUnavail_Struct](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Shared-Layouts-17#zoneunavail_struct-l2488) | struct | 24 B (packed declaration) |

### Feature serialization headers

- [Part 1](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01) (30 declarations)
- [Part 2](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02) (30 declarations)
- [Part 3](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-03) (2 declarations)

| Type | Kind | Size or scope |
| --- | --- | --- |
| [Action](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#action-l9) | enum | Size not derived |
| [Action](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#action-l13) | struct | Size not derived |
| [Actor](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#actor-l45) | struct | Size not derived |
| [ActorQuery](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#actorquery-l9) | struct | Size not derived |
| [Anchor](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#anchor-l59) | struct | Size not derived |
| [Bank](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#bank-l8) | struct | Size not derived |
| [Begin](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#begin-l25) | struct | Size not derived |
| [Benefits](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#benefits-l41) | struct | Size not derived |
| [CatalogueHeader](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#catalogueheader-l33) | struct | Size not derived |
| [Commit](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#commit-l30) | struct | Size not derived |
| [CostComponent](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#costcomponent-l26) | struct | Size not derived |
| [CostScheme](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#costscheme-l27) | struct | Size not derived |
| [CostValue](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#costvalue-l25) | struct | Size not derived |
| [Definition](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#definition-l16) | struct | Size not derived |
| [Equipment](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#equipment-l21) | struct | Size not derived |
| [EscrowBalance](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#escrowbalance-l34) | struct | Size not derived |
| [EstateSnapshot](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#estatesnapshot-l35) | struct | Size not derived |
| [GoRequest](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#gorequest-l52) | struct | Size not derived |
| [HouseSwap](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#houseswap-l14) | struct | Size not derived |
| [Inspection](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#inspection-l28) | struct | Size not derived |
| [ItemOperation](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#itemoperation-l15) | struct | Size not derived |
| [Kit](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#kit-l14) | struct | Size not derived |
| [ListEntry](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#listentry-l41) | struct | Size not derived |
| [ListRequest](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#listrequest-l25) | struct | Size not derived |
| [Load](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#load-l31) | struct | Size not derived |
| [Member](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#member-l11) | struct | Size not derived |
| [Message](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#message-l11) | struct | Size not derived |
| [Metadata](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#metadata-l29) | struct | Size not derived |
| [NativeCampfireMetadata](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#nativecampfiremetadata-l18) | struct | Size not derived |
| [OptIn](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#optin-l12) | struct | Size not derived |
| [Packets](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#packets-l6) | struct | Size not derived |
| [PlacementOperation](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#placementoperation-l21) | struct | Size not derived |
| [PlacementType](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#placementtype-l25) | enum | Size not derived |
| [PlantRequest](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#plantrequest-l31) | struct | Size not derived |
| [PlotSearchRequest](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#plotsearchrequest-l49) | struct | Size not derived |
| [PlotSearchRow](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#plotsearchrow-l45) | struct | Size not derived |
| [Preview](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#preview-l51) | struct | Size not derived |
| [PreviewAbility](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#previewability-l41) | struct | Size not derived |
| [PurchaseRequest](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#purchaserequest-l60) | struct | Size not derived |
| [Query](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#query-l8) | struct | Size not derived |
| [QueryProfile](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#queryprofile-l7) | enum | Size not derived |
| [RankPresentation](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-03#rankpresentation-l22) | struct | Size not derived |
| [Reader](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#reader-l73) | struct | Size not derived |
| [Region](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#region-l11) | struct | Size not derived |
| [Request](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#request-l8) | struct | Size not derived |
| [Request](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#request-l9) | struct | Size not derived |
| [Role](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#role-l39) | struct | Size not derived |
| [Row](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#row-l14) | struct | Size not derived |
| [Row](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#row-l30) | struct | Size not derived |
| [SearchRequest](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#searchrequest-l40) | struct | Size not derived |
| [Selection](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#selection-l32) | struct | Size not derived |
| [SelectionResult](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#selectionresult-l23) | enum | Size not derived |
| [Snapshot](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#snapshot-l12) | struct | Size not derived |
| [Source](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#source-l10) | struct | Size not derived |
| [Stance](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#stance-l13) | struct | Size not derived |
| [Template](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-03#template-l23) | struct | Size not derived |
| [Trailer](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#trailer-l9) | struct | Size not derived |
| [Value](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#value-l10) | struct | Size not derived |
| [VotingOptOutRequest](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#votingoptoutrequest-l53) | struct | Size not derived |
| [Wire](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#wire-l7) | struct | Size not derived |
| [Writer](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-02#writer-l18) | struct | Size not derived |
| [Writer](https://github.com/nightstalker6669/EQEmu/wiki/RoF2-Feature-Layouts-01#writer-l69) | class | Size not derived |
