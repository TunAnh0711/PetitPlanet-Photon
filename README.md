<div align="center">

<h1>⚡ Photon · Petit Planet</h1>

<p>
  <a href="https://discord.gg/MKUZWrzP8">
    <img src="https://img.shields.io/badge/JOIN%20MY%20SERVER-Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="JOIN MY SERVER - Discord" />
  </a>
  <br>
  <strong><a href="https://discord.gg/MKUZWrzP8">JOIN MY SERVER · https://discord.gg/MKUZWrzP8</a></strong>
</p>

<p><strong>Petit Planet · 星布谷地</strong> — In-Game Assistant Panel for Windows (PC, x64)<br><strong>Photon v2</strong> — Rust core + xLua + GDI+ standalone overlay + C# WPF control panel</p>

<p>
  <img src="https://img.shields.io/badge/Platform-Windows%20x64-0078D6?style=flat-square" alt="Platform: Windows x64" />
  <img src="https://img.shields.io/badge/Core-Rust%20%2B%20xLua-DEA584?style=flat-square" alt="Core: Rust + xLua" />
  <img src="https://img.shields.io/badge/Overlay-GDI%2B%20Layered%20Window-6C5CE7?style=flat-square" alt="Overlay: GDI+ layered window" />
  <img src="https://img.shields.io/badge/Panel-C%23%20.NET%2010%20WPF%20%2B%20Obfuscar-512BD4?style=flat-square" alt="Panel: C# .NET 10 WPF + Obfuscar" />
  <img src="https://img.shields.io/badge/UI-VI%20%C2%B7%20EN%20%C2%B7%20ZH-00B894?style=flat-square" alt="Languages: VI / EN / ZH" />
  <img src="https://img.shields.io/badge/Build-Cargo%20%2B%20PowerShell-00B4D8?style=flat-square" alt="Build: Cargo + PowerShell" />
</p>

<p>
  <a href="#vi">Tiếng Việt</a> ·
  <a href="#en">English</a> ·
  <a href="#zh">简体中文</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#features">Features</a> ·
  <a href="#safety">Safety</a> ·
  <a href="#build">Build</a> ·
  <a href="#disclaimer">Disclaimer</a> ·
  <a href="#credits">Credits</a>
</p>

</div>

> [!CAUTION]
> **Miễn trừ trách nhiệm · Disclaimer · 免责声明** — Xem kỹ [phần Miễn trừ trách nhiệm](#disclaimer). Việc sử dụng công cụ hỗ trợ bên thứ ba có thể dẫn đến **khóa tài khoản**. Hãy cân nhắc và sử dụng cẩn thận. · Using third-party tools may **ban your account**. Use with care. · 使用第三方辅助工具可能导致**账号封禁**，请谨慎使用。

---

## ✨ Điểm nổi bật · Highlights · 核心亮点

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>👁️ World ESP trên overlay GDI+ riêng</strong><br>
      <sub>Standalone GDI+ ESP Overlay · Iris Pill &amp; 2D Box</sub>
      <ul>
        <li>Hai kiểu hiển thị: <b>Iris Pill</b> (chấm + thẻ tên bo góc) và <b>Khung 2D cổ điển</b>, tự sắp xếp xa → gần, chống đè nhãn.</li>
        <li><b>13 danh mục</b>: Cá, Côn trùng, Hải sản, Quặng, Cây, Nấm, Hoa, Cây trồng, NPC, Người chơi, Rương/Đồ rơi, Sương, Sao băng — mỗi loại một màu.</li>
        <li><b>Đường kẻ ESP (snapline) nét đậm 2 px</b>, chọn gốc <b>Body / Feet / Bottom</b>; làm nổi bật &amp; lọc sinh vật <b>Tím / Vàng / Cầu vồng</b>, phép chiếu hành tinh hình cầu.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <strong>🤖 Tự động hóa, Câu cá &amp; Nấu ăn thông minh</strong><br>
      <sub>Auto Gather, Fishing, Cooking, Dialogue &amp; Daily Claim</sub>
      <ul>
        <li><b>Auto Gather</b>: tự nhặt đồ, chặt cây, rung cây ăn quả, đào quặng, bắt hải sản / côn trùng / sao băng, gom sương, tưới nụ &amp; thu hoạch cây trồng.</li>
        <li><b>Behavior</b>: tự ăn khi hết thể lực, tự vứt túi tạm gọn gàng (multiplayer), tạm dừng khi có người chơi gần, tự tìm &amp; farm đảo, bay Noclip tự động, chỉ bắt sinh vật Hiếm+, hành vi giống người thật.</li>
        <li><b>Câu cá &amp; Nấu ăn</b>: Auto Fish, Auto Recast Rod, Fast NetCast, Ocean Line Anti-Snap; chọn công thức đã học, mục tiêu phần ăn, giữ phẩm chất Vàng/3★, nấu theo mẻ &amp; tự nấu tới mục tiêu.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>🧭 Di chuyển, Dịch chuyển, Xây dựng &amp; Tiện ích</strong><br>
      <sub>Movement, Teleport, Builder, QoL &amp; Outfit</sub>
      <ul>
        <li><b>Di chuyển</b>: Noclip + tốc độ, nhảy cao / nhảy trên không, Free Camera, <b>Alt + Click</b> dịch chuyển tới tâm ngắm, tốc độ game (TimeScale), gỡ kẹt 1 chạm.</li>
        <li><b>Camera &amp; Thế giới</b>: FOV tùy chỉnh, góc nhìn thứ nhất, mở khóa FPS + giới hạn FPS, ẩn HUD game, tắt mờ thế giới, chỉnh giờ trong ngày &amp; thời tiết.</li>
        <li><b>TP &amp; Build</b>: TP tới Quest, lưu Waypoint, TP tới người chơi / NPC trên đảo, nhận thưởng hằng ngày 1 chạm, zoom xây dựng không giới hạn, camera từ trên xuống, cọ địa hình, nới tải &amp; đặt đồ mọi nơi.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <strong>🛡️ Kiến trúc Rust v2 — không vá game, không hook DXGI</strong><br>
      <sub>Zero-Patch Rust Core, xLua Bridge &amp; WPF Control Panel</sub>
      <ul>
        <li><b>Không sửa <code>.text</code>, không MinHook, không hook Present DX11/DX12</b>: mượn luồng chính xLua qua hoán đổi con trỏ <code>lua_pcall</code> / <code>lua_pcallk</code> trong <code>.data</code> và chạy lõi Lua <code>photon_core.lua</code> đã rút gọn.</li>
        <li><b>Overlay độc lập</b> (<code>WS_EX_LAYERED</code> + GDI+ DIB), payload <code>Photon.pht2</code> mã hóa <b>AES-256-GCM</b>, bản <b>Key</b> kích hoạt qua Cloudflare Worker (chữ ký ECDSA P-256, gắn HWID) và bản <b>NoKey</b> mở sẵn.</li>
        <li><b>PhotonPanel.exe</b> — bảng điều khiển C# .NET 10 WPF (10 tab, IPC Named Pipe, xem log, sửa config, kích hoạt key, PANIC STOP), mã hóa tên &amp; chuỗi bằng Obfuscar.</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🚀 Hướng dẫn nhanh · Quick Start · 快速开始

<a id="vi"></a>
### Tiếng Việt

**Photon v2** là bảng hỗ trợ trong game dành cho **Petit Planet (星布谷地)** bản PC (Windows x64). Toàn bộ menu overlay hỗ trợ **Tiếng Việt · English · 简体中文** (chuyển nhanh ở nút **VI / EN / ZH** góc trên bên phải).

1. **Mở game** *Petit Planet* và vào màn hình chính / trong đảo.
2. **Chạy `PhotonPanel.exe`** → chọn đường dẫn `PetitPlanet.exe` (nếu chưa có) → bấm **Chạy Photon_Loader (Inject)**. (Hoặc chạy trực tiếp `Photon_Loader.exe` đặt cùng thư mục với `Photon.pht2` / `Photon.dll`.)
3. Trong cửa sổ game, bấm <kbd>`</kbd> (phím cạnh số `1`) để **bật / tắt Menu**.
4. Bấm <kbd>End</kbd> để **Tắt khẩn cấp (Panic Stop)** toàn bộ tính năng; bấm lại lần nữa để khôi phục.

> Bản **Key** cần kích hoạt key `PHOTON-...` ở màn hình mở đầu (hoặc trong tab **Launcher &amp; Key** của PhotonPanel). Bản **NoKey** dùng được ngay không cần key.

<a id="en"></a>
### English

**Photon v2** is an in-game assistant panel for the PC (Windows x64) version of **Petit Planet (星布谷地)** with full **Vietnamese / English / Simplified Chinese** UI switching (**VI / EN / ZH** in the top-right corner).

1. **Launch** *Petit Planet* first.
2. **Run `PhotonPanel.exe`** → pick `PetitPlanet.exe` (if needed) → click **Run Photon_Loader (Inject)**. (Or run `Photon_Loader.exe` directly, kept in the same folder as `Photon.pht2` / `Photon.dll`.)
3. Press <kbd>`</kbd> (left of `1`) inside the game window to **toggle the menu**.
4. Press <kbd>End</kbd> for an immediate **Emergency Panic Stop** across all active modules; press again to restore.

> The **Key** build requires activating a `PHOTON-...` key on the gate screen (or in the **Launcher &amp; Key** tab of PhotonPanel). The **NoKey** build is unlocked out of the box.

<a id="zh"></a>
### 简体中文

**Photon v2** 是为《星布谷地 (Petit Planet)》PC 版（Windows x64）打造的游戏内辅助面板，支持**越南语 / 英语 / 简体中文**即时切换（面板右上角 **VI / EN / ZH**）。

1. 先**启动游戏**并进入场景。
2. **运行 `PhotonPanel.exe`** → 选择 `PetitPlanet.exe` 路径 → 点击 **运行 Photon_Loader (注入)**（也可直接运行与 `Photon.pht2` / `Photon.dll` 同目录的 `Photon_Loader.exe`）。
3. 在游戏窗口内按 <kbd>`</kbd>（数字 `1` 左侧按键）**显示或隐藏菜单**。
4. 按 <kbd>End</kbd> 键**紧急停止**所有功能，再按一次恢复。

> **Key** 版需在激活界面（或 PhotonPanel 的 **Launcher &amp; Key** 页）输入 `PHOTON-...` 卡密；**NoKey** 版开箱即用。

#### Phím mặc định & Tệp cấu hình · Default Controls & Files · 默认按键与文件

| Mục · Item · 项目 | Giá trị · Value · 说明 |
| :--- | :--- |
| **Bật / tắt Menu · Toggle Menu · 菜单开关** | <kbd>`</kbd> (phím `~` / `VK_OEM_3`) |
| **Tắt khẩn cấp · Panic Stop · 紧急停止** | <kbd>End</kbd> |
| **Click dịch chuyển · Aim Teleport · 准星传送** | <kbd>Alt</kbd> + Click (khi bật Aim Teleport) |
| **Cấu hình · Config · 主配置** | `%TEMP%\photon_ipc\config.json` |
| **Nhật ký · Runtime Log · 运行日志** | `%TEMP%\photon_ipc\photon.log` |
| **IPC Panel ↔ DLL** | Named Pipe `\\.\pipe\PhotonV2Ipc` (NDJSON) |
| **Bản quyền (bản Key) · License cache · 授权缓存** | `photon_license.json` (cạnh DLL, chạy offline tối đa 24 giờ) |

---

<a id="screenshots"></a>
## 📸 Hình ảnh giao diện · Screenshots · 界面预览

> Ảnh chụp trực tiếp từ overlay **Photon v2** (giao diện tiếng Anh, 1100×680), render từ chính mã nguồn UI bằng `cargo run --example ui_preview`.

<table>
  <tr>
    <td align="center" width="50%">
      <strong>ESP &amp; Categories</strong><br>
      <sub>Iris Pill / 2D Box, 13 category chips, Max Range, Max Labels, Snaplines, Snap Origin, Rare filter</sub><br><br>
      <img src="./image/overlay-esp.png" alt="Photon ESP tab" width="420" />
    </td>
    <td align="center" width="50%">
      <strong>ESP in action — Iris Pill + bold snaplines</strong><br>
      <sub>2 px snaplines from Player Body, rare tiers [PURPLE] / [GOLD], tags &amp; distance</sub><br><br>
      <img src="./image/overlay-esp-pill.png" alt="Photon ESP Iris Pill in action" width="420" />
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>ESP in action — Classic 2D Box</strong><br>
      <sub>2D marker boxes with bold snaplines, far-to-near draw order</sub><br><br>
      <img src="./image/overlay-esp-box.png" alt="Photon ESP 2D Box in action" width="420" />
    </td>
    <td align="center" width="50%">
      <strong>Movement &amp; Camera</strong><br>
      <sub>Noclip, Free Jump / Air Jump, Free Camera, Aim Teleport, TimeScale, FOV, FPP, FPS Cap, Time &amp; Weather</sub><br><br>
      <img src="./image/overlay-movement.png" alt="Photon Movement and Camera tab" width="420" />
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>Auto Gather &amp; Behavior</strong><br>
      <sub>Auto Loot, Chop / Shake / Mine, Catch Seafood / Insects / Stars, Dew, Water &amp; Harvest, Human-Like Behavior</sub><br><br>
      <img src="./image/overlay-collect.png" alt="Photon Collector tab" width="420" />
    </td>
    <td align="center" width="50%">
      <strong>Fishing &amp; Cooking</strong><br>
      <sub>Auto Fish, Auto Recast, Fast NetCast, Ocean Anti-Snap, learned recipe picker, Target, Quality, Batch cook</sub><br><br>
      <img src="./image/overlay-fish-cook.png" alt="Photon Fish and Cook tab" width="420" />
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>Teleport &amp; Build</strong><br>
      <sub>TP to Quest, Save Waypoint, Daily Claim, Builder Zoom / Top-Down / Brush / Load Bypass, Players &amp; NPC targets</sub><br><br>
      <img src="./image/overlay-tp-build.png" alt="Photon Teleport and Build tab" width="420" />
    </td>
    <td align="center" width="50%">
      <strong>Outfit — Browse clothes</strong><br>
      <sub>Sets / Hidden / By type catalog, Wear full set, piece-level toggle, ✓ worn markers</sub><br><br>
      <img src="./image/overlay-outfit-browser.png" alt="Photon Outfit browser tab" width="420" />
    </td>
  </tr>
</table>

<details>
<summary><strong>Xem thêm ảnh · More screenshots · 更多截图 (Dialogue, QoL, Outfit, Settings, Key activation)</strong></summary>
<br>
<table>
  <tr>
    <td align="center" width="50%">
      <strong>Dialogue &amp; Cutscene</strong><br>
      <sub>Auto Skip Dialogue, Fast-Forward + Speed, Auto Reply #1, Auto Skip Cutscene</sub><br><br>
      <img src="./image/overlay-dialog.png" alt="Photon Dialogue tab" width="420" />
    </td>
    <td align="center" width="50%">
      <strong>QoL Tools &amp; Collection Tracker</strong><br>
      <sub>Friend Crop Market scan, Server Unstuck, Island Lighting presets, Tracker HUD &amp; counter</sub><br><br>
      <img src="./image/overlay-qol.png" alt="Photon QoL tab" width="420" />
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>Outfit — Worn &amp; Slots</strong><br>
      <sub>Currently worn pieces, 5 saved outfit slots, Restore original outfit, keep on scene change</sub><br><br>
      <img src="./image/overlay-outfit.png" alt="Photon Outfit worn and slots view" width="420" />
    </td>
    <td align="center" width="50%">
      <strong>Settings &amp; System</strong><br>
      <sub>UID Mode, Unlock All Actions, Lua Telemetry Block, Watermark, Bridge / License / HWID / IPC info</sub><br><br>
      <img src="./image/overlay-settings.png" alt="Photon Settings tab" width="420" />
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>Key Activation (Key build)</strong><br>
      <sub>PHOTON-... key gate with Paste / Activate / Clear and HWID binding</sub><br><br>
      <img src="./image/overlay-key-lock.png" alt="Photon key activation screen" width="420" />
    </td>
    <td align="center" width="50%" valign="middle">
      <strong>HUD luôn hiển thị · Always-on HUD · 常驻 HUD</strong><br>
      <sub>Top-left watermark (Photon · version · connection · fish count) · Top-right Collection Tracker (total, rare, catch rate, last catch) · Bottom toast · Footer hotkey hints</sub>
    </td>
  </tr>
</table>
</details>

---

<a id="features"></a>
## 🧩 Danh sách tính năng chi tiết · Features · 功能列表

<details open>
<summary><strong>1. Movement, Camera &amp; World — Di chuyển, Camera &amp; Thế giới · 移动、相机与世界</strong></summary>

| Nhóm · Group | Tiếng Việt | English | 简体中文 |
| --- | --- | --- | --- |
| **Di chuyển · Movement** | Xuyên tường (Noclip) + tốc độ, nhảy cao &amp; nhảy trên không, camera tự do (FreeCam), <kbd>Alt</kbd> + Click dịch chuyển tới tâm ngắm, tốc độ game (TimeScale), gỡ kẹt (+2.5 m) | Noclip + speed, Free Jump &amp; Air Jumps, Free Camera, <kbd>Alt</kbd> + Click Aim Teleport, Game Speed (TimeScale), Unstuck (+2.5 m) | 穿墙及速度、跳跃与空中跳、自由镜头、<kbd>Alt</kbd>+点击准星传送、游戏速度（TimeScale）、脱困（+2.5 m） |
| **Camera** | FOV tùy chỉnh, góc nhìn thứ nhất (FPP), mở khóa FPS, giới hạn FPS, ẩn HUD game | Custom FOV, First-Person view (FPP), Unlock FPS, FPS Cap, Hide Game UI | 自定义 FOV、第一人称、解锁帧率、帧率上限、隐藏游戏 UI |
| **Thế giới · World** | Tắt mờ thế giới (DoF / Blur), ghi đè giờ trong ngày + giờ, chọn thời tiết (Weather ID) | Disable World Blur, Override Time of Day + Hour, Weather ID selector | 关闭世界模糊、覆盖昼夜时间与小时、天气 ID 选择 |
| **Trang phục · Outfit** | Đang mặc &amp; 5 slot đã lưu, chọn đồ theo Set / Set ẩn / Theo loại, mặc cả set, khôi phục đồ gốc, giữ outfit khi đổi cảnh | Worn &amp; 5 saved slots, Browse clothes by Set / Hidden / Type, Wear full set, Restore original outfit, keep outfit on scene change | 当前穿着与 5 个保存槽位、按套装/隐藏套装/类型选装、整套穿上、恢复原装、切场景保持 |
| **Cài đặt · Settings** | Chế độ UID (Gốc / Ẩn / Tùy chỉnh), mở túi khi đang pose, mở khóa mọi hành động, chặn telemetry/report của Lua, bật/tắt Watermark &amp; Tracker HUD | UID Mode (Original / Hidden / Custom), Allow Bag While Posing, Unlock All Actions, Lua Telemetry / Report Block, Watermark &amp; Tracker HUD toggles | UID 模式（原始/隐藏/自定义）、摆姿势时可开背包、解锁全部动作、屏蔽 Lua 遥测/上报、水印与统计 HUD 开关 |

</details>

<details open>
<summary><strong>2. World ESP — Hiển thị thế giới · 世界透视</strong></summary>

| Nhóm · Group | Tiếng Việt | English | 简体中文 |
| --- | --- | --- | --- |
| **Kiểu hiển thị · Styles** | **Iris Pill** (chấm + thẻ tên bo góc) hoặc **Khung 2D cổ điển**, phép chiếu hành tinh hình cầu, chống đè nhãn, tối đa 128 nhãn, tầm xa 10–300 m | **Iris Pill** (dot + rounded badge) or **Classic 2D Box**, Sphere Curvature Projection, Avoid Label Overlap, up to 128 labels, 10–300 m range | **Iris 胶囊**（圆点+圆角标签）或**经典 2D 方框**、球面曲率投影、防标签重叠、最多 128 个标签、10–300 m 范围 |
| **Đường kẻ · Snaplines** | Bật/tắt đường kẻ ESP nét đậm **2 px**, chọn gốc **Body / Feet / Bottom**, chấm gốc người chơi | Bold **2 px** ESP snaplines, Snap Origin **Body / Feet / Bottom**, player anchor dot | 加粗 **2 px** ESP 连线、起点可选**身体/脚部/屏幕底部**、玩家锚点 |
| **Hiếm · Rare tiers** | Đánh dấu **Tím** (Hiếm) / **Vàng** (Huyền thoại) / **Cầu vồng**, lọc chỉ sinh vật hiếm, hiển thị khoảng cách &amp; thẻ loại `[Fish]`, `[Ore]`, `[NPC]`… | **Purple** (Rare) / **Gold** (Legendary) / **Rainbow** highlights, Only Rare Creatures filter, distance &amp; category tags `[Fish]`, `[Ore]`, `[NPC]`… | **紫色**（稀有）/ **金色**（传说）/ **彩虹**高亮、仅稀有生物过滤、距离与分类标签 `[Fish]`、`[Ore]`、`[NPC]`… |
| **13 danh mục · Categories** | Cá, Côn trùng, Hải sản, Quặng, Cây, Nấm, Hoa, Cây trồng, NPC, Người chơi, Rương/Đồ rơi, Sương, Sao băng; tạm dừng quét khi vào chế độ xây | Fish, Insects, Seafood, Ore, Trees, Mushrooms, Flowers, Crops, NPCs, Players, Chest/Drop, Dew, Stars; Pause Scan While Building; Reset ESP Defaults | 鱼类、昆虫、海产、矿石、树木、蘑菇、花卉、作物、NPC、玩家、宝箱/掉落、露水、流星；建造时暂停扫描；重置默认 |

</details>

<details>
<summary><strong>3. Automation, Fishing, Cooking &amp; Dialogue — Tự động hóa, Câu cá, Nấu ăn &amp; Hội thoại · 自动化与辅助</strong></summary>

| Nhóm · Group | Tiếng Việt | English | 简体中文 |
| --- | --- | --- | --- |
| **Thu thập · Auto Gather** | Tự nhặt đồ gần đó + tầm nhặt, chặt cây, rung cây ăn quả, đào quặng, bắt hải sản, bắt côn trùng, bắt sao băng, gom sương, tự tưới nụ &amp; cây trồng, tự thu hoạch | Auto Loot Nearby + Collect Range, Chop Trees, Shake Fruit Trees, Mine Ore, Catch Seafood, Catch Insects, Catch Stars, Collect Dew, Auto Water Buds &amp; Crops, Auto Harvest Crops | 附近自动拾取与范围、砍树、摇果树、挖矿、捕海产、捕虫、抓流星、收集露水、自动浇花苞与作物、自动收获 |
| **Hành vi · Behavior** | Tự ăn khi hết thể lực, tự vứt túi tạm (multiplayer), xếp đồ rơi thành lưới gọn gàng + độ trễ, tạm dừng khi có người chơi gần, tự tìm &amp; farm đảo, bay Noclip tự động, chỉ bắt sinh vật Hiếm+, hành vi giống người thật | Auto Eat on 0 Stamina, Auto Drop Temp Bag (MP), Neat Organized Grid Drop + Delay, Pause When Player Nearby, Auto Seek &amp; Farm Island, Noclip Auto-Fly Farm, Only Catch Rare+ Biota, Human-Like Behavior | 体力为 0 自动进食、自动丢弃临时背包（多人）、整齐网格丢弃与延迟、附近有玩家暂停、自动寻岛刷取、穿墙自动飞行、仅捕稀有+、拟人化行为 |
| **Câu cá · Fishing** | Tự câu, tự quăng lại cần, Fast NetCast (thả lưới nhanh), chống giật dây ở đại dương | Auto Fish, Auto Recast Rod, Fast NetCast, Ocean Line Anti-Snap | 自动钓鱼、自动重新抛竿、快速撒网、远海防脱线 |
| **Nấu ăn · Cooking** | Chọn công thức đã học, làm mới danh sách, mục tiêu phần ăn, giữ phẩm chất (Vàng/3★, Tím+Vàng, dùng tất cả), nấu theo mẻ, tự nấu tới mục tiêu; hiển thị nấu được / tiến độ / trạng thái | Learned recipe picker, Refresh recipes, Target servings, Quality protection (Gold/3★, Purple+Gold, Use all), Batch cook, Auto cook to target; Can make / Progress / Status readout | 已学菜谱选择、刷新食谱、目标份数、品质保护（金/3★、紫+金、全部可用）、批量烹饪、自动烹饪至目标；可做/进度/状态显示 |
| **Hội thoại &amp; Cutscene** | Tự bỏ qua hội thoại, tua nhanh + tốc độ thoại, tự chọn đáp án 1, tự bỏ qua cutscene; nhận thưởng hằng ngày 1 chạm | Auto Skip Dialogue, Fast-Forward + Dialog Speed, Auto Reply Option #1, Auto Skip Cutscene; 1-click Daily Claim All | 自动跳过对话、快进与对话速度、自动选第 1 项、自动跳过过场；一键每日领取 |

</details>

<details>
<summary><strong>4. Teleport, Builder &amp; QoL — Dịch chuyển, Xây dựng &amp; Tiện ích · 传送、建造与便利</strong></summary>

| Nhóm · Group | Tiếng Việt | English | 简体中文 |
| --- | --- | --- | --- |
| **Dịch chuyển · Teleport** | TP tới Quest đang theo dõi, lưu Waypoint, TP tới **người chơi khác**, **NPC trên đảo**, waypoint đã lưu (bấm để TP, nút xoá) | TP to Quest, Save Waypoint, TP to **other players**, **island NPCs** and saved waypoints (click to TP, delete button) | 传送到追踪任务、保存路标、传送到**其他玩家**、**岛屿 NPC** 与已存路标（点击传送、可删除） |
| **Nhận thưởng · Daily** | Nhận thưởng hằng ngày 1 chạm (Daily Claim All) kèm trạng thái sẵn sàng | 1-click Daily Claim All with live ready status | 一键每日领取全部并显示就绪状态 |
| **Chế độ xây · Build Mode** | Builder Unlimited Zoom, camera từ trên xuống, tỉ lệ cọ địa hình, bỏ giới hạn tải + hệ số tải, đặt đồ mọi nơi | Builder Unlimited Zoom, Top-Down Camera, Terrain Brush Scale, Build Load Limit Bypass + Load Mult, Place Objects Anywhere | 建造无限缩放、俯视镜头、地形笔刷倍率、解除负载限制与负载倍数、任意放置 |
| **Tiện ích · QoL Tools** | Quét giá chợ nông sản bạn bè, Server Unstuck, ánh sáng đảo (Default / Dawn / Noon / Dusk / Night), bật/tắt Collection Tracker HUD, đặt lại bộ đếm | Scan Friend Crop Market, Server Unstuck, Island Lighting presets (Default / Dawn / Noon / Dusk / Night), Collection Tracker HUD toggle, Reset Counter | 扫描好友农作物市场、服务器脱困、岛屿光照预设（默认/黎明/正午/黄昏/夜晚）、收集统计 HUD 开关、重置计数 |
| **Thống kê · Tracker** | Tổng đã bắt, số sinh vật hiếm, tốc độ bắt mỗi phút, thời gian, lần bắt gần nhất | Total caught, rare count, catch rate per minute, elapsed time, last catch | 总捕获数、稀有数量、每分钟捕获速度、耗时、最近捕获 |

</details>

<details>
<summary><strong>5. HUD, PhotonPanel &amp; Diagnostics — HUD, Bảng điều khiển &amp; Chẩn đoán · HUD、控制面板与诊断</strong></summary>

- **Overlay HUD:** Watermark góc trên bên trái (`Photon · v2.0.0 · Connected · Fish: N`), **Collection Tracker** góc trên bên phải (tổng / hiếm / tốc độ / lần gần nhất), toast thông báo ở dưới và gợi ý phím tắt ở chân menu.
- **PhotonPanel.exe (C# .NET 10 WPF):** 10 tab — *Launcher &amp; Key, Movement &amp; Physics, ESP Display, Auto Gather, Auto Fishing, Teleport &amp; Daily, World, General &amp; Protection, Friend Crop Market, Collection*; kết nối DLL qua Named Pipe `\\.\pipe\PhotonV2Ipc`, xem log trực tiếp, sửa &amp; lưu config, kích hoạt / đăng xuất key, nút **PANIC STOP**, chuyển ngôn ngữ VI / EN / ZH.
- **Chẩn đoán · Diagnostics:** Nút **Reload photon_probe.lua**, trạng thái **Bridge** (`xLua ON · N slots`), pha **License**, hạn key, **HWID**, đường dẫn IPC, toạ độ người chơi.

</details>

---

<a id="safety"></a>
## 🛡️ An toàn &amp; Cấu trúc dự án · Safety &amp; Project Layout · 安全机制与项目结构

- **Không vá game, không hook render:** Photon v2 **không sửa `.text`** của `GameAssembly.dll`, **không dùng MinHook**, **không hook `IDXGISwapChain::Present`**. Lõi Rust mượn luồng chính của xLua bằng cách hoán đổi nguyên tử con trỏ `lua_pcall` / `lua_pcallk` trong `.data` để chạy `photon_core.lua` đã rút gọn, kết hợp cầu nối chỉ-đọc `il2cpp_get_api_table`.
- **Overlay độc lập:** Cửa sổ `WS_EX_LAYERED` alpha theo từng pixel + GDI+ DIB, tự vẽ menu &amp; ESP — không phụ thuộc DX11/DX12, không can thiệp vào vòng render của game.
- **Payload mã hóa (PHT2):** `Photon.pht2` là `Photon.dll` được mã hóa **AES-256-GCM** (nonce ngẫu nhiên, kiểm tra toàn vẹn); `Photon_Loader.exe` giải mã trong bộ nhớ (có thể qua `PhotonKernel.sys` hoặc fallback user-mode).
- **Bản quyền (bản Key):** Kích hoạt qua Cloudflare Worker + D1, phản hồi ký **ECDSA P-256** và gắn **HWID**; lưu cache offline tối đa 24 giờ, tự kiểm tra lại mỗi 15 phút. Chưa có key hợp lệ thì menu chỉ hiện màn hình kích hoạt. Bản **NoKey** mở sẵn không cần key.
- **Bảo vệ &amp; chống dịch ngược:** Tên biến/hàm Lua được rút gọn (77 hàm + 1.421 biến), `PhotonPanel.exe` được **Obfuscar** đổi tên lớp/phương thức/trường và **ẩn chuỗi**, chuỗi nhạy cảm trong DLL được XOR lúc biên dịch, kèm kiểm tra anti-debug và ẩn module (PEB / PE header / thread cloaking).
- **Panic Stop:** Nhấn <kbd>End</kbd> để tắt sạch mọi tính năng tức thời; cấu hình được chuẩn hóa &amp; clamp khi nạp.

```text
PetitPlanet-Photon/
├── photon_rs/                 # Lõi Rust (crate photon_rs → Photon.dll, cdylib)
│   ├── src/
│   │   ├── lib.rs             # DllMain, slot chữ ký LEAFSIG1, mutex hiện diện
│   │   ├── overlay.rs         # Cửa sổ overlay WS_EX_LAYERED + vòng lặp input
│   │   ├── ui/                # Menu + ESP GDI+ và i18n (VI / EN / ZH)
│   │   ├── xlua_bridge.rs     # Cầu nối xLua, hàng đợi LuaCommand, telemetry
│   │   ├── il2cpp_bridge.rs   # Cầu nối chỉ-đọc il2cpp_get_api_table
│   │   ├── pipe_server.rs     # Named Pipe NDJSON IPC (\\.\pipe\PhotonV2Ipc)
│   │   ├── license.rs         # Kích hoạt key + cache offline (feature license)
│   │   ├── crypto.rs          # PHT2 AES-256-GCM, SHA-256, HMAC
│   │   ├── config.rs          # CoreConfig JSON + clamp/sanitize
│   │   ├── outfit.rs          # Danh mục trang phục (Set / Ẩn / Theo loại)
│   │   └── antidebug.rs · stealth.rs · obf.rs · win_ffi.rs
│   ├── lua/                   # photon_core.lua + photon_core.min.lua + bảng map
│   ├── examples/ui_preview.rs # Render ảnh chụp README không cần game
│   ├── scripts/               # minify_lua.py, export_symbol_map.py
│   └── build_photon_rs.ps1    # Pipeline build 1 lệnh
├── photon_panel/              # Bảng điều khiển C# .NET 10 WPF (PhotonPanel.exe) + obfuscar.xml
├── loader/                    # Photon_Loader.exe (bộ nạp LEAFSIG1)
├── kernel/                    # PhotonKernel.sys (bộ nạp kernel-mode, tùy chọn)
├── license_server/            # Cloudflare Worker + D1 (máy chủ key, riêng tư)
├── discord_bot/               # Bot Discord đồng bộ trang quản trị key
├── assets/                    # Logo, icon, danh mục trang phục
├── docs/ui_preview/           # Ảnh chụp giao diện overlay
└── image/                     # Ảnh minh họa cho README
```

---

<a id="build"></a>
## 🛠️ Hướng dẫn Build · Building from Source · 从源码构建

### Yêu cầu · Prerequisites · 环境要求

- **Windows 10 / 11 (x64)**
- **Rust toolchain** (stable, target `x86_64-pc-windows-msvc`, `cargo`)
- **.NET 10 SDK** (build `PhotonPanel.exe`) + công cụ **Obfuscar** (`dotnet tool install -g Obfuscar.GlobalTool`)
- **Python 3** (rút gọn Lua &amp; xuất bảng ánh xạ symbol)
- **PowerShell 5.1+**

### Lệnh Build &amp; Chạy Unit Tests (PowerShell)

```powershell
cd photon_rs

# 1. Unit tests cho cả hai bộ tính năng (NoKey / Key)
cargo test --offline
cargo test --offline --no-default-features --features license

# 2. Pipeline đầy đủ: rút gọn Lua → test → build NoKey + Key → pack PHT2
#    → PhotonPanel + Obfuscar → xuất photon_symbol_map.txt
.\build_photon_rs.ps1
```

### Sản phẩm đầu ra · Output Binaries · 构建产物

| Tệp · Artifact | Mô tả · Description |
| :--- | :--- |
| `Photon.dll` (NoKey / Key) | Lõi Rust: cầu nối xLua, overlay GDI+, menu &amp; ESP, IPC, license (bản Key) |
| `Photon.pht2` | Payload `Photon.dll` mã hóa AES-256-GCM (`photon_pack.exe pack Photon.dll Photon.pht2`) |
| `Photon_Loader.exe` | Bộ nạp DLL vào tiến trình game (hỗ trợ `LEAFSIG1` + `PhotonKernel.sys`) |
| `PhotonKernel.sys` | Bộ nạp kernel-mode tùy chọn (tự ký / test signing) |
| `PhotonPanel.exe` | Bảng điều khiển WPF single-file đã obfuscate (Obfuscar + HideStrings) |
| `photon_symbol_map.txt` | Bảng ánh xạ tên Lua + C# đã rút gọn (chỉ cho dev, **không** đóng gói phát hành) |

> Tạo lại ảnh chụp README: `cargo run --example ui_preview --offline -- <out_dir> en` (thêm `--no-default-features --features license` để render màn hình kích hoạt key).

---

<a id="disclaimer"></a>
## ⚠️ Miễn trừ trách nhiệm · Disclaimer · 免责声明

<details open>
<summary><strong>Tiếng Việt · English · 简体中文 (Nhấn để thu gọn / mở rộng)</strong></summary>

### Tiếng Việt
- **Photon** là dự án mã nguồn mở cá nhân, **không liên quan** và **không được chấp thuận** bởi miHoYo / HoYoverse hay nhà phát hành *Petit Planet*.
- Sử dụng công cụ bên thứ ba có thể **vi phạm Điều khoản dịch vụ** của trò chơi và dẫn tới **cảnh cáo, khóa tạm thời hoặc khóa vĩnh viễn tài khoản**. Không có giải pháp nào đảm bảo an toàn 100%.
- Phần mềm được cung cấp **"nguyên trạng" (AS IS)**, không có bất kỳ bảo đảm nào. Tác giả và người đóng góp **không chịu trách nhiệm** đối với mọi rủi ro: mất tài khoản, mất dữ liệu, lỗi game hoặc các hệ quả khác.
- Chỉ sử dụng cho mục đích **học tập và nghiên cứu** trên tài khoản của chính bạn. **Không** dùng để quấy rối người chơi khác. **Không** thương mại hóa hay bán lại.

### English
- **Photon** is an independent personal project and is **not affiliated with or endorsed by** miHoYo / HoYoverse or the publisher of *Petit Planet*.
- Using third-party tools may **violate the game's Terms of Service** and result in **warnings, temporary suspensions, or permanent bans**. No method guarantees safety.
- This software is provided **"AS IS"**, without warranty of any kind. Authors and contributors assume **no liability** for lost accounts, corrupted data, client crashes, or any other damages.
- Intended strictly for **educational and research** use on your own account. **Do not** disrupt other players and **do not** resell.

### 简体中文
- **Photon** 为个人开源研究项目，与 miHoYo / HoYoverse 及《星布谷地》发行方**无任何关联**，亦**未获其任何认可**。
- 使用第三方工具可能**违反游戏服务条款**，并导致**警告、临时封禁或永久封号**。没有任何方式可以保证绝对安全。
- 本软件按**“原样”（AS IS）**提供，不附带任何明示或暗示担保。作者及贡献者对账号封禁、数据丢失、游戏异常或其他任何后果**概不负责**。
- 仅限用于个人账号的**学习与技术研究**，**请勿**影响其他玩家体验，**禁止**用于商业用途或转售。

</details>

---

<a id="credits"></a>
## 🙏 Ghi công · Credits · 致谢

| Thành viên · Contributor | Vai trò · Role · 角色 | Liên hệ · Contact · 联系 |
| :--- | :--- | :--- |
| **[TunAnh0711](https://github.com/TunAnh0711)** | Tác giả Photon · Author of Photon · Photon 作者 | GitHub [@TunAnh0711](https://github.com/TunAnh0711) · Email `tun228922@gmail.com` · Discord `@users_0711` |
| **[thunderpub](https://github.com/thunderpub)** | Tác giả gốc Iris · Original author of [PetitPlanet-Iris](https://github.com/thunderpub/PetitPlanet-Iris) · Iris 原作者 | GitHub [@thunderpub](https://github.com/thunderpub) |
| **[tsingten](https://github.com/tsingten)** | Đóng góp Iris (README song ngữ, ảnh chụp) · Iris contributor (bilingual README &amp; screenshots) · Iris 贡献者 | GitHub [@tsingten](https://github.com/tsingten) |

> Photon được phát triển dựa trên nền tảng nghiên cứu và tham khảo từ dự án **Iris** ([PetitPlanet-Iris](https://github.com/thunderpub/PetitPlanet-Iris)). Trân trọng cảm ơn **thunderpub** và **tsingten**.

**Thư viện mã nguồn mở · Open-Source Libraries · 第三方开源库:**
[Rust](https://www.rust-lang.org/) · [xLua](https://github.com/Tencent/xLua) · [serde / serde_json](https://github.com/serde-rs/serde) · [Obfuscar](https://github.com/obfuscar/obfuscar) · [.NET 10 / WPF](https://dotnet.microsoft.com/) · [Cloudflare Workers &amp; D1](https://workers.cloudflare.com/)
