<div align="center">

<h1>⚡ Photon · Petit Planet</h1>

<p>
  <a href="https://discord.gg/MKUZWrzP8">
    <img src="https://img.shields.io/badge/JOIN%20MY%20SERVER-Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="JOIN MY SERVER - Discord" />
  </a>
  <br>
  <strong><a href="https://discord.gg/MKUZWrzP8">JOIN MY SERVER · https://discord.gg/MKUZWrzP8</a></strong>
</p>

<p><strong>Petit Planet · 星布谷地</strong> — In-Game Assistant Panel for Windows (PC, x64)</p>

<p>
  <img src="https://img.shields.io/badge/Platform-Windows%20x64-0078D6?style=flat-square" alt="Platform: Windows x64" />
  <img src="https://img.shields.io/badge/Standard-C%2B%2B20-00599C?style=flat-square" alt="Language: C++20" />
  <img src="https://img.shields.io/badge/Renderer-DX11%20%7C%20DX12-6C5CE7?style=flat-square" alt="Renderer: DX11 / DX12" />
  <img src="https://img.shields.io/badge/UI-VI%20%C2%B7%20EN%20%C2%B7%20ZH-00B894?style=flat-square" alt="Languages: VI / EN / ZH" />
  <img src="https://img.shields.io/badge/Build-CMake%20%2B%20MSVC-00B4D8?style=flat-square" alt="Build: CMake + MSVC" />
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
      <strong>🤖 Tự động hóa &amp; Câu cá thông minh</strong><br>
      <sub>Smart Automation, Fishing, Cooking &amp; Dialog</sub>
      <ul>
        <li>Thu hoạch theo khu vực (hoa, cây trồng, sương, khoáng, côn trùng, sinh vật biển) kèm bộ lọc <code>ConfigId</code> / từ khóa.</li>
        <li>Tưới nụ hoa theo lô, nhận thưởng hằng ngày 1 chạm, tự ăn khi hết thể lực &amp; tự bỏ túi tạm (chế độ nhiều người chơi).</li>
        <li>Câu cá <b>móc ngay (Instant Hook)</b>, tự kéo cần (Auto-Reel) kèm tự dọn âm thanh cuộn dây, <b>Auto-Cook</b> nhiều phần &amp; tua nhanh / tự bỏ qua hội thoại.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <strong>👁️ ESP chính xác &amp; Soi bài TuTu</strong><br>
      <sub>Precision World ESP &amp; TuTu Card ESP</sub>
      <ul>
        <li>Hai giao diện hiển thị: <b>Iris Pill</b> (chấm + thẻ nền tối gọn gàng) và <b>Khung 2D cổ điển</b>, hỗ trợ chống đè chữ và đường kẻ ngắm.</li>
        <li>Làm nổi bật &amp; lọc sinh vật <b>Hiếm (Tím)</b> / <b>Huyền Thoại (Vàng)</b>, phép chiếu hành tinh hình cầu.</li>
        <li><b>TuTu Card ESP</b>: bảng nổi bên phải theo dõi lá bài đã lộ của đối thủ trong bàn chơi bài TuTu.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>🧭 Di chuyển, Dịch chuyển &amp; Xây dựng</strong><br>
      <sub>Movement, Teleport &amp; Island Builder</sub>
      <ul>
        <li>Di chuyển tự do (giữ va chạm), xuyên tường (Noclip), bay theo hướng camera, nhảy mọi nơi &amp; nhảy thêm trên không.</li>
        <li><b>Alt + Click</b> dịch chuyển tới tâm ngắm, TP tới Quest đang theo dõi, TP tới NPC trên đảo &amp; lưu tọa độ đa cảnh.</li>
        <li>Xây đảo thoải mái: zoom không giới hạn (bỏ sương mù khi zoom xa), góc nhìn từ trên xuống, phóng to cọ, nới tải khu vực &amp; đặt đồ mọi nơi.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <strong>🛡️ Kiến trúc C++20 ưu tiên an toàn</strong><br>
      <sub>Safety-First Architecture &amp; Recovery</sub>
      <ul>
        <li><b>FaultGuard</b>: cô lập lỗi SEH / ngoại lệ theo từng module — lỗi một tính năng không làm sập cả game.</li>
        <li><b>Safe Mode</b>: tự kiểm tra dấu vân tay <code>GameAssembly.dll</code> khi game cập nhật để giữ an toàn cho các hook.</li>
        <li>Phím <kbd>End</kbd> <b>Tắt khẩn cấp (Panic Stop)</b> toàn bộ chức năng ngay lập tức; tự sao lưu cấu hình sang <code>.bak</code>.</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🚀 Hướng dẫn nhanh · Quick Start · 快速开始

<a id="vi"></a>
### Tiếng Việt

**Photon** là bảng hỗ trợ trong game dành cho **Petit Planet (星布谷地)** bản PC (Windows x64). Menu hỗ trợ **Tiếng Việt · English · 简体中文** (chuyển nhanh ở nút **VI / EN / ZH** góc trên bên phải).

1. **Mở game** *Petit Planet* và vào màn hình chính / trong đảo.
2. **Chạy `Photon_Loader.exe`** (đặt cùng thư mục với `Photon.dll`).
3. Trong cửa sổ game, bấm <kbd>`</kbd> (phím cạnh số `1`) để **bật / tắt Menu** (đổi được trong **Settings → Menu Hotkey**).
4. Bấm <kbd>End</kbd> để **Tắt khẩn cấp (Panic Stop)** toàn bộ tính năng; bấm lại lần nữa để khôi phục.

<a id="en"></a>
### English

**Photon** is an in-game assistant panel for the PC (Windows x64) version of **Petit Planet (星布谷地)** with full **Vietnamese / English / Simplified Chinese** UI switching (**VI / EN / ZH** in the top-right corner).

1. **Launch** *Petit Planet* first.
2. **Run `Photon_Loader.exe`** (keep it in the same folder as `Photon.dll`).
3. Press <kbd>`</kbd> (left of `1`) inside the game window to **toggle the menu** (customizable under **Settings → Menu Hotkey**).
4. Press <kbd>End</kbd> for an immediate **Emergency Panic Stop** across all active modules; press again to restore.

<a id="zh"></a>
### 简体中文

**Photon** 是为《星布谷地 (Petit Planet)》PC 版（Windows x64）打造的游戏内辅助面板，支持**越南语 / 英语 / 简体中文**即时切换（面板右上角 **VI / EN / ZH**）。

1. 先**启动游戏**并进入场景。
2. 将 `Photon_Loader.exe` 与 `Photon.dll` 放在同一目录后**运行 `Photon_Loader.exe`**。
3. 在游戏窗口内按 <kbd>`</kbd>（数字 `1` 左侧按键）**显示或隐藏菜单**（可在 **设置 → 菜单快捷键** 中修改）。
4. 按 <kbd>End</kbd> 键**紧急停止**所有功能，再按一次恢复。

#### Phím mặc định & Tệp cấu hình · Default Controls & Files · 默认按键与文件

| Mục · Item · 项目 | Giá trị · Value · 说明 |
| :--- | :--- |
| **Bật / tắt Menu · Toggle Menu · 菜单开关** | <kbd>`</kbd> (phím `~` / `VK_OEM_3`, đổi được trong Settings) |
| **Tắt khẩn cấp · Panic Stop · 紧急停止** | <kbd>End</kbd> |
| **Click dịch chuyển · Aim Teleport · 准星传送** | <kbd>Alt</kbd> + Click (khi bật Teleport) |
| **Cấu hình chính · Config · 主配置** | `photon_config.json` (bản dự phòng tự động: `photon_config.json.bak`) |
| **Nhật ký hoạt động · Runtime Log · 运行日志** | `photon.log` |

---

<a id="screenshots"></a>
## 📸 Hình ảnh thực tế · Screenshots · 界面预览

<table>
  <tr>
    <td align="center" width="50%">
      <strong>Player &amp; Movement</strong><br>
      <sub>Stamina, FPS/TimeScale, Edit Camera, Free Move / Noclip / Air Jump</sub><br><br>
      <img src="./image/movement-en.png" alt="Photon Player and Movement tab" width="420" />
    </td>
    <td align="center" width="50%">
      <strong>Teleport &amp; Navigation</strong><br>
      <sub>Alt+Click Aim TP, Tracked Quest TP, Island NPC TP &amp; Waypoints</sub><br><br>
      <img src="./image/teleport-en.png" alt="Photon Teleport tab" width="420" />
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>Automation, Fishing &amp; Auto-Cook</strong><br>
      <sub>Area Collector, Instant Fish, Auto-Cook, Daily Claim &amp; Dialog Assist</sub><br><br>
      <img src="./image/automation-en.png" alt="Photon Automation tab" width="420" />
    </td>
    <td align="center" width="50%">
      <strong>ESP &amp; TuTu Card ESP</strong><br>
      <sub>Iris Pill / Classic 2D markers, Rare Tier Filter &amp; TuTu Card Overlay</sub><br><br>
      <img src="./image/esp-en.png" alt="Photon ESP tab" width="420" />
    </td>
  </tr>
</table>

---

<a id="features"></a>
## 🧩 Danh sách tính năng chi tiết · Features · 功能列表

<details open>
<summary><strong>1. Player, Camera &amp; Island Builder — Nhân vật, Camera &amp; Xây đảo · 角色、相机与建造</strong></summary>

| Nhóm · Group | Tiếng Việt | English | 简体中文 |
| --- | --- | --- | --- |
| **Cơ bản · Core** | Vô hạn thể lực, gỡ kẹt 1 chạm (khôi phục cảnh) | Infinite stamina, 1-click Unstuck (scene recovery) | 无限体力、一键脱困（场景恢复） |
| **Hiệu năng &amp; Giờ** | Mở khóa FPS, tắt VSync, chỉnh tốc độ game (`TimeScale`), chỉnh giờ trong ngày (hiển thị) | FPS unlocker, VSync off, TimeScale control, visual Time of Day presets | 解锁帧率、关闭垂直同步、时间倍率、昼夜视觉时间 |
| **Góc nhìn · Camera** | Đổi FOV, góc nhìn thứ nhất, ẩn nhân vật, tắt sương mù &amp; mờ (DoF / Motion Blur) | Custom FOV, First-Person mode, Hide model, Disable world fog &amp; blur | 视野 FOV、第一人称、隐藏角色、关闭雾效与模糊 |
| **Xây đảo · Builder** | Bỏ giới hạn zoom xa &amp; bỏ sương khi zoom xa, chỉnh độ mượt/nhạy, góc nhìn từ trên xuống, phóng to cọ địa hình, nâng giới hạn tải &amp; đặt đồ mọi nơi | Unlimited edit zoom + no far fog, camera smoothing/sensitivity, top-down view, bigger brush, load-limit &amp; placement bypass | 无限建造缩放去雾、相机平滑/灵敏度、俯视视角、地形笔刷放大、提高负载上限与任意放置 |
| **Di chuyển · Move** | Di chuyển tự do (giữ va chạm), xuyên tường (Noclip), bay theo camera, nhảy mọi nơi &amp; nhảy trên không, mở túi đồ khi đang pose dáng | Free move (collision kept), Noclip, camera flight, Jump anywhere / mid-air jump, open bag while posing | 自由移动（保留碰撞）、穿墙、朝相机飞行、任意/二段跳、动作拍照时打开背包 |

</details>

<details open>
<summary><strong>2. Teleport &amp; Navigation — Dịch chuyển · 传送与导航</strong></summary>

| Tính năng · Feature | Tiếng Việt | English | 简体中文 |
| --- | --- | --- | --- |
| **Aim Teleport** | Giữ <kbd>Alt</kbd> + Click / ngắm để dịch chuyển tức thì | <kbd>Alt</kbd> + Click / aim-to-teleport | 按住 <kbd>Alt</kbd> + 点击 / 准星传送 |
| **Quest Teleport** | Dịch chuyển thẳng tới mục tiêu nhiệm vụ đang theo dõi | One-click teleport to active tracked quest target | 一键传送至当前追踪任务目标 |
| **NPC Teleport** | Danh sách NPC trên đảo, hỗ trợ tìm lọc theo tên / ID | Island NPC directory with live name / ID filter | 岛屿 NPC 列表，支持按名称 / ID 筛选传送 |
| **Waypoints** | Lưu, đặt tên &amp; nạp lại nhiều điểm tọa độ ở mọi cảnh | Multi-scene saved waypoints &amp; coordinate manager | 支持跨场景的多点位坐标保存与快速传送 |

</details>

<details>
<summary><strong>3. Automation, Fishing, Cooking &amp; Dialog — Tự động hóa, Câu cá, Nấu ăn &amp; Hội thoại · 自动化与辅助</strong></summary>

| Nhóm · Group | Tiếng Việt | English | 简体中文 |
| --- | --- | --- | --- |
| **Thu thập · Collector** | Hái hoa, thu hoạch cây trồng, **tưới nụ hoa theo lô**, rung cây ăn quả, sương sớm, tài nguyên &amp; đồ rơi, chặt cây / đào quặng | Flowers, crops, **batch Flower Bud watering**, fruit trees, dew, drops/resources, chop trees &amp; mine ore | 采花、收菜、**批量浇花苞**、摇果树、露水、掉落物与砍树挖矿 |
| **Sinh vật &amp; Câu cá** | Bắt côn trùng, kẹp sinh vật biển, câu cá; **Instant Fish Hook (câu ngay)** + **Auto-Reel** + tự dọn âm thanh cuộn dây | Insects, beach creatures, fish; **Instant Fish Hook**, **Auto-Reel**, and automatic reel audio cleanup | 捕虫、夹海滩生物、钓鱼；**即时上钩** + **自动收线** + 自动清理收线音效 |
| **Tiện ích đi kèm** | Tự đổi dụng cụ phù hợp, tự ăn khi hết thể lực, tự vứt túi tạm gọn gàng (multiplayer), lọc nhặt whitelist / blacklist theo `ConfigId` hoặc từ khóa | Auto tool switch, auto eat on low stamina, organized multiplayer temp-bag auto-drop, `ConfigId` / keyword filters | 自动切换工具、低体力自动进食、多人模式自动整齐丢弃临时背包、配置 ID / 关键词过滤 |
| **Nấu ăn · Auto-Cook** | Tự nấu theo công thức đã học tới số lượng mục tiêu, tự xử lý gia vị / `minSize`, hỗ trợ nấu lô (Batch) &amp; tự chuyển đúng nồi/chảo | Auto-cook learned recipes to target count with condiment/minSize handling, cookware auto-switch &amp; batch mode | 按已解锁菜谱自动烹饪至目标份数，支持调味料处理、自动切换厨具与批量烹饪 |
| **Nhận thưởng &amp; Thoại** | Nhận thưởng hằng ngày 1 chạm (điểm danh, sổ tay, chợ, cấp đầu bếp, kiến trúc, vòng quay, bách khoa); tự thoại, bỏ qua cutscene, tự chọn đáp án 1 &amp; tua nhanh | 1-click Daily Claim (sign-in, handbooks, market, chef/architect rank, wheel, codex); Auto Dialogue, Cutscene Skip, Auto Reply #1 &amp; Fast-Forward | 每日奖励一键领取（签到/手册/市集/职业等级/转盘/图鉴）；自动对话、跳过过场、自动选第1项与快进 |

</details>

<details>
<summary><strong>4. ESP, TuTu Card ESP, Stats &amp; Outfit — Hiển thị, Soi bài, Thống kê &amp; Trang phục · 透视、统计与换装</strong></summary>

| Nhóm · Group | Tiếng Việt | English | 简体中文 |
| --- | --- | --- | --- |
| **World ESP** | Kiểu **Iris Pill** hoặc **2D Box**, lọc theo danh mục, khoảng cách, thẻ loại, ConfigId, đường kẻ &amp; chống đè chữ | **Iris Pill** &amp; **2D Box** styles, per-category colors, distance, tags, ConfigId, snaplines &amp; anti-overlap | **Iris 胶囊**与 **2D 方框**样式、分类配色、距离、标签、ConfigId、射线与防重叠 |
| **Lọc Hiếm · Rare Tier** | Đánh dấu riêng &amp; lọc sinh vật **Hiếm (Tím)** / **Huyền Thoại (Vàng)** | Dedicated highlight &amp; filter for **Purple (Rare)** &amp; **Gold (Legendary)** creatures | 单独高亮与过滤**紫色（稀有）**和**金色（传说）**生物 |
| **TuTu Card ESP** | Overlay góc phải tự theo dõi &amp; giải mã bài đối thủ đã bốc/đánh trong minigame bài TuTu | Real-time right-side overlay decoding known opponent hands in the TuTu tabletop minigame | 图图桌面卡牌透视，实时追踪并解码对手已知手牌 |
| **Stats &amp; Outfit** | Bảng đếm overlay, tốc độ nhặt &amp; ước tính đạt mục tiêu; đổi trang phục cục bộ với danh mục đồng bộ trực tiếp trong game + 4 slot lưu nhanh | Stats counter with catch-rate &amp; ETA; local Outfit Changer synced with live in-game catalog + quick presets | 悬浮计数面板、捕获速度与目标预估；本地换装（支持游戏内实时同步目录与快捷方案） |

</details>

<details>
<summary><strong>5. Keybinds, Settings &amp; Debug — Phím tắt, Cài đặt &amp; Chẩn đoán · 快捷键、设置与诊断</strong></summary>

- **Keybinds:** Gán phím nóng riêng cho từng tính năng di chuyển, tự động hóa, dịch chuyển và dựng đảo.
- **Settings &amp; UI:** Giao diện **Tiếng Việt / English / 简体中文** với chuẩn hóa **Unicode NFC** hiển thị dấu tiếng Việt &amp; CJK chuẩn xác, tùy chỉnh màu nhấn, độ trong suốt, tỉ lệ HUD và chế độ hiển thị / ẩn / đổi UID.
- **Debug Diagnostics:** Kiểm tra trạng thái nạp symbol IL2CPP trực tiếp và soi thông tin Entity thời gian thực.

</details>

---

<a id="safety"></a>
## 🛡️ An toàn &amp; Cấu trúc dự án · Safety &amp; Project Layout · 安全机制与项目结构

- **`FaultGuard` (SEH Isolation):** Mỗi module chạy trong khung bảo vệ `/EHa` riêng; nếu một hook hoặc lời gọi IL2CPP gặp sự cố, hệ thống tự cách ly đúng module đó thay vì văng game.
- **`Safe Mode` on Game Update:** Khi khởi chạy, Photon so dấu vân tay `GameAssembly.dll` với `knownGameBuild`; nếu game vừa cập nhật phiên bản mới, toàn bộ hook tính năng được tạm giữ chờ bạn xác nhận trong Menu.
- **Panic Stop &amp; Backup:** Nhấn <kbd>End</kbd> để tắt sạch mọi tính năng tức thời; cấu hình hỏng được tự động khôi phục từ `photon_config.json.bak`.

```text
PetitPlanet-Photon/
├── CMakeLists.txt           # Cấu hình build CMake (photon_core, Photon.dll, Photon_Loader.exe, Photon_Tests.exe)
├── loader/                  # Bộ nạp Photon_Loader.exe (Windows GUI / injector)
├── image/                   # Ảnh minh họa giao diện cho README
├── src/
│   ├── core/                # Config JSON + .bak, Logger, Math, Obfuscation, FaultGuard Safety, Unicode NFC
│   ├── il2cpp/              # Lớp giao tiếp & tra cứu metadata IL2CPP runtime
│   ├── game/                # GameBridge snapshot & offsets đồng bộ trên Unity Main Thread
│   ├── hooks/               # Hook DirectX 11 / DirectX 12 DXGI Present & WndProc
│   ├── ui/                  # Theme & Menu Dear ImGui đa ngôn ngữ (VI / EN / ZH)
│   └── features/            # ESP, TuTu Card ESP, Automation, Fishing, Auto-Cook, BuildLimits, Outfit, Teleport...
└── tests/                   # Photon_Tests.exe — unit test cho các module logic thuần & cấu hình
```

---

<a id="build"></a>
## 🛠️ Hướng dẫn Build · Building from Source · 从源码构建

### Yêu cầu · Prerequisites · 环境要求

- **Windows 10 / 11 (x64)**
- **Visual Studio 2022** (*Desktop development with C++* / MSVC toolset)
- **CMake ≥ 3.20**
- Kết nối Internet ở lần configure đầu tiên để CMake `FetchContent` tự tải:
  - `MinHook v1.3.3` · `Dear ImGui v1.91.8` · `nlohmann/json v3.11.3`

### Lệnh Build &amp; Chạy Unit Tests (PowerShell)

```powershell
# 1. Configure CMake (x64)
cmake -S . -B build -A x64

# 2. Build Release binaries
cmake --build build --config Release --parallel

# 3. Run isolated core logic unit tests
.\build\Release\Photon_Tests.exe
```

### Sản phẩm đầu ra · Output Binaries · 构建产物

| Tệp · Artifact | Mô tả · Description |
| :--- | :--- |
| `build/Release/Photon.dll` | Thư viện nội bộ chứa hook DX11/DX12, IL2CPP bridge, menu ImGui và toàn bộ tính năng |
| `build/Release/Photon_Loader.exe` | Trình nạp DLL gọn nhẹ vào tiến trình game |
| `build/Release/Photon_Tests.exe` | Bộ kiểm thử độc lập cho cấu hình, toán học, Unicode NFC, Card ESP, Fishing logic, Auto-Cook, Dialog &amp; Automation |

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
[MinHook](https://github.com/TsudaKageyu/minhook) (BSD-2-Clause) · [Dear ImGui](https://github.com/ocornut/imgui) (MIT) · [nlohmann/json](https://github.com/nlohmann/json) (MIT)
