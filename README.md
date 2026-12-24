# Hi, I’m a solo MMO developer from Taiwan 👋

I build and run online worlds, from writing the C++ client, server, and tools to maintaining the databases, operating the servers, and helping players.

## [Death Infection Online (DI)](https://store.steampowered.com/app/3261390)

**A fully 3D survival MMO where players and AI-driven NPCs will live side by side.** I’m targeting September 2027 for Steam Early Access.

In a city overrun by zombies, what would make an NPC feel like a neighbor? I want players to be able to head out with an AI companion, fight zombies together, and share the work of gathering supplies.

### What I’m building and testing

- **Prototype observation** — In a VR viewing test with 30 player characters on screen, I noticed almost no visible lag. This was a visual check. I didn’t measure network latency or server capacity in that test.
- **Engine design targets** — Up to 10,000 concurrent players per city and up to 2,000 players and zombies combined on screen. Both figures are design targets for DI.
- **Planned AI companions** — I plan to use my game master tool, `DIGMTools`, to run AI NPCs in designated areas. The first tasks I want to try are accompanying players on hunts, fighting zombies, and picking up loot.

### Under the hood

My C++ engine puts the server in charge of movement and combat. Separate worker threads handle network traffic, world simulation, and database operations. That lets the server apply the same movement and combat rules to every player.

DI’s design also includes 200 skills that players can mix and match, home building, PNG-based mods, and chat in English, Japanese, Traditional Chinese, and Simplified Chinese.

## [數碼精靈 Online (Digital Monster Online)](http://www.neadea.tw/)

I continue to develop and operate this long-running online game. I also maintain its member services and administer its servers.

---

<details>
<summary>繁體中文｜關於我與開發中的作品</summary>

## 我是來自台灣的獨立 MMO 開發者 👋

我一個人開發並營運線上遊戲。從撰寫 C++ 客戶端、伺服器與開發工具，到維護資料庫、管理伺服器和處理玩家問題，都由我負責。

## [死亡感染 Online（DI）](https://store.steampowered.com/app/3261390)

**我正在打造一個讓玩家與 AI NPC 共同生活的全 3D 末日生存世界。** 目前目標是於 2027 年 9 月在 Steam 開放搶先體驗。

在一座滿是殭屍的城市裡，怎樣的 NPC 會讓人覺得像是住在附近的鄰居？我希望玩家出門時，能約一位 AI 夥伴同行，一起對付殭屍，分工蒐集物資。

### 開發與測試進度

- **原型測試觀察** — 在 VR 檢視測試中，同一畫面顯示 30 名玩家角色時，我幾乎感覺不到畫面延遲。這次僅做目視觀察，未量測網路延遲或伺服器負載上限。
- **引擎設計目標** — 每座城市最多容納 10,000 名玩家同時在線，同一畫面最多顯示合計 2,000 名玩家與殭屍。這兩項都是 DI 的設計目標。
- **AI 夥伴規劃** — 我計畫以自行開發的遊戲管理工具 `DIGMTools` 作為 AI NPC 的執行主體，讓它們在指定區域內活動。初期想先試做陪玩家練功、協同打殭屍與撿拾戰利品。

### 自製引擎

我的 C++ 引擎由伺服器統一判定移動與戰鬥，讓所有玩家遵循相同規則。網路收發、世界模擬與資料庫操作則交由不同的工作執行緒分工處理。

DI 的設計也包含 200 種可自由搭配的技能、房屋建造、PNG 模組，以及支援英文、日文、繁體中文和簡體中文的聊天系統。

## [數碼精靈 Online（Digital Monster Online）](http://www.neadea.tw/)

這是我長期開發並持續營運的線上遊戲，會員服務與伺服器管理也由我負責。

</details>
