# Endstone v0.11.18 feasibility

The default SDK is Endstone v0.11.18 for BDS 1.26.71 (protocol 2259). The C++ SDK and Python test plugin use API version 0.11.
The public CMake target `endstone::endstone` supplies the libc++ flags and expected-lite configuration. The UMoney gateway uses pybind11 3.0.1 and links the Python embedding library. Use the same Python minor version at build time and runtime, starting with Python 3.11.

| Requirement | Endstone v0.11.18 API | Implementation |
| --- | --- | --- |
| Right-click a block | `PlayerInteractEvent` and `Action::RightClickBlock` | Public API |
| Right-click an actor | `PlayerInteractActorEvent` | Public API |
| Detect a stick named `exchanger` | `ItemStack`, `ItemType`, and `ItemMeta::getDisplayName()` | Public API |
| Read/write player inventory | `PlayerInventory`, slot access, offhand access and `addItem` | Public API; exact identity is compared from type, data value and NBT instead of runtime `ItemMeta::isSimilar` state |
| Preserve custom item data | `ItemStack::getNbt()` / `setNbt()` | Public API plus a deterministic plugin-side codec for SQL storage |
| Trading UI | `ActionForm`, `MessageForm`, `Button`, `ModalForm`, and `TextInput` | Public API; the overview is compact, direct-trade input contains quantity only, and confirmation uses two buttons |
| Client language | `Player::getLocale()`, `ItemStack::getTranslationKey()`, and `Server::getLanguage()` | Public API; custom plugin messages use complete embedded catalogs for simplified Chinese, English, traditional Chinese and Japanese, while vanilla item names reuse Minecraft translations |
| Floating trade text | `Dimension::spawnActor`, `Dimension::getLoadedChunks`, `ChunkLoadEvent`, `PlayerMoveEvent`, `Actor::setNameTag*`, `Player::sendPacket`, scheduler | One protected armor-stand nameplate per loaded trade point; its metadata name is generated per recipient locale, with delayed appearance re-sync after chunk load, player movement and reconnect |
| Persistent targets | Block coordinates or persistent scoreboard tags on actors | Public API + MySQL |
| UMoney balance integration | `PluginManager::getPlugin`, pybind11's live Python subclass recovery, `api_get_player_money(player_name)` and `api_change_player_money(player_name, delta)` | Optional direct plugin call on the Endstone thread; no HTTP bridge |
| Read an item frame's displayed item | Not exposed by `Block`/`BlockState` | Public `Server::dispatchCommand()` saves a namespaced structure; after an asynchronous 80-tick delay the plugin reads that structure's BlockActor NBT from the world LevelDB log, then deletes the capture |

The public API can mark any clicked block or actor. A real exchange also has to deliver a real inventory item, so activation is accepted only when the target maps to an item: a block with an item form, an item-frame item, a dropped item, the actor's direct item form, or a matching spawn egg. Targets such as projectiles that have no deliverable item are rejected with an explanation.

Bedrock exposes buttons and text inputs in separate native form types and does not provide arbitrary font-size or side-by-side layout controls. The plugin therefore uses a stable three-step flow: choose an action from a compact normal-text overview, fill integer fields, then confirm or return to those fields from a two-button message form. The action form omits direct purchase/sale buttons when the matching side is empty, and the direct-trade modal is constructed with exactly one field—the quantity—so a hidden or forged price cannot enter that path.

Vanilla Bedrock armor stands include normal physics and gravity. The plugin therefore places block labels directly on the target's top surface and does not teleport them during price refreshes. It also checks `Dimension::getLoadedChunks()` before spawning, waits 20 ticks for persisted actors to return, and reconciles duplicate tagged actors after `ChunkLoadEvent`. Because a raw metadata update is ignored when a reconnecting Bedrock client has not received that actor's `AddActor` packet, labels in chunks that were already loaded when the player joined are recreated once after spawn or the first chunk crossing; the replacement waits five ticks after removal and then retries appearance metadata. Newly loaded chunks use their normal `AddActor` flow without an unnecessary recreation. This avoids the former one-second vertical jump, the unloaded-chunk duplicate race, and missing labels after reconnect.

Since Endstone 0.11.13, `Level::getActors()` includes players. Exchange excludes players before looking up market tags, updating labels or removing duplicate actors. The [protocol 2259 DataItemEntry format](https://mojang.github.io/bedrock-protocol-docs/1.26.70/types/data-item-entry/) encodes a variant selector and a separate one-byte payload type for each metadata value. The packet tests cover the full payload with and without a localized label.

Item-frame contents still require a structure capture. Bedrock Dedicated Server stores a `structure save ... disk` result under a `structuretemplate_<namespace:name>` key in the world's LevelDB. The capture runs asynchronously so LevelDB can flush the write without blocking the server thread. A second exchanger click while capture is pending cancels it. If the frame's `Item` tag is absent, the market item is `minecraft:frame`.

## Primary references

- [Endstone v0.11.18 release](https://github.com/EndstoneMC/endstone/releases/tag/v0.11.18)
- [C++ PlayerInteractEvent](https://endstone.dev/latest/reference/cpp/classendstone_1_1PlayerInteractEvent/)
- [C++ PlayerInteractActorEvent](https://endstone.dev/latest/reference/cpp/classendstone_1_1PlayerInteractActorEvent/)
- [C++ Actor API](https://endstone.dev/latest/reference/cpp/classendstone_1_1Actor/)
- [C++ Player locale API](https://endstone.dev/latest/reference/cpp/classendstone_1_1Player/#function-getlocale)
- [Endstone forms reference](https://endstone.dev/latest/reference/python/form/)
