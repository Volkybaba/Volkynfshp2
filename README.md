**Discord:** https://discord.gg/5xEezr7ku | **Destek / Support:** [Ko-fi](https://ko-fi.com/volkytolky) · [Buy Me a Coffee](https://buymeacoffee.com/volkybaba) · [Patreon](https://patreon.com/volkytolky) · [YouTube](https://youtube.com/@Volkybaba)

# Need for Speed: Hot Pursuit 2 for R36S & Volkyport Handhelds

![Screenshot](screenshot.png)

An unofficial native port of the PlayStation 2 version of **Need for Speed: Hot Pursuit 2** (2002) to Linux handhelds (R36S, Anbernic RG35XX/RG34XX, Powkiddy, RK3326, Allwinner H700, and other Volkyport-compatible devices), with continued support for the New Nintendo 3DS.

It is the PS2 game itself, not an emulator or a remake: the code was reverse-engineered function-by-function from the retail PAL disc (`SLES-50731`) and reimplemented in C. It runs from your own disc's assets, which you install on the device. Every PS2 release is supported: USA SLUS-20362, Europe SLES-50731 (v1.00 or v2.00), Asia SLPM-65181 or Korea SLPM-67527 (see [docs/releases.md](docs/releases.md)). **No proprietary game data is distributed with this repository.**

## What's New in This Fork (Volkynfshp2)

**Note:** This repository contains v63.

This fork is maintained by Volkybaba for the Anbernic **RG353V** (dArkOS) and Volkyport. It is based on the upstream NFSHP2-R36S port, with the following changes from the original:

### RG353V & Volkyport
- Runs on the Anbernic RG353V with dArkOS (Debian-based ArkOS).
- Distributed as the **Volkynfshp2** port for Volkyport (Volkan's own program).
- Launcher and port files adapted for Volkyport (`Volkynfshp2.sh`, `nfshp2.gptk`).

### Turkish
- Full Turkish translation (menus, HUD, dialogs) in ASCII Turkish, no diacritics. Turkish is the first language.
- Player name can be changed by editing the config file (`PlayerName=...`); no in-game keyboard needed.
- 7 languages: Turkish (added), English, French, German, Italian, Spanish, Swedish.

### Fixes & Improvements (up to v63)
- Save/load fixed (saves now load reliably).
- Music and sound-effect delay fixed.
- Race-exit and demo crash fixed.
- Cobra car crash fixed.
- Replay checksum fixed; replay header and Pause → Options now show the player's name correctly.
- Total audio loss on dArkOS fixed.
- In-game grid names and Options player names widened to 12 characters.
- Installer now finds the correct HP2 disc when several ISOs are present.
- Custom jukebox (23 songs: Pop, Rock, Techno) — private, for Volkan only; NOT included in the public release.
- Brightness setting in config.
- Full unlocked profile included (all events, cars, tracks).
- Analog steering (left stick) and triggers for gas/brake via SDL_GameController, plus RG353V gamepad mapping.

## Bu Fork'ta Neler Yeni (Volkynfshp2)

**Not:** Bu depoda v63 var.
Bu fork, Volkybaba tarafından Anbernic **RG353V** (dArkOS) ve Volkyport için hazırlanmıştır. Upstream NFSHP2-R36S portunu temel alır, orijinalinden farkları şunlardır:

### RG353V & Volkyport
- Anbernic RG353V'de dArkOS (Debian tabanlı ArkOS) ile çalışır.
- **Volkynfshp2** portu olarak Volkyport için dağıtılır (Volkan'ın kendi programı).
- Başlatıcı ve port dosyaları Volkyport için uyarlandı (`Volkynfshp2.sh`, `nfshp2.gptk`).

### Türkçe
- Tam Türkçe çeviri (menüler, HUD, diyaloglar), ASCII Türkçe, aksansız. Türkçe birinci dildir.
- Oyuncu adı config dosyasından değiştirilebilir (`PlayerName=...`); oyun içi klavye gerekmez.
- 7 dil: Türkçe (eklendi), İngilizce, Fransızca, Almanca, İtalyanca, İspanyolca, İsveççe.

### Düzeltmeler & İyileştirmeler (v63'e kadar)
- Kayıt/yükleme düzeltildi (kayıtlar artık güvenle yükleniyor).
- Müzik ve ses efekti gecikmesi düzeltildi.
- Yarış çıkışı ve demo çökmesi düzeltildi.
- Cobra arabası çökmesi düzeltildi.
- Replay checksum düzeltildi; replay başlığı ve Duraklat → Seçenekler artık oyuncu adını doğru gösteriyor.
- dArkOS'ta toplam ses kaybı düzeltildi.
- Oyun içi grid isimleri ve Seçenekler oyuncu adları 12 karaktere genişletildi.
- Kurulum artık birkaç ISO varken doğru HP2 diskini buluyor.
- Özel jukebox (23 şarkı: Pop, Rock, Techno) — sadece Volkan'a özel; public sürümde YOK.
- Config'de parlaklık ayarı.
- Tam açık profil dahil (tüm etkinlikler, arabalar, pistler).
- Analog direksiyon (sol stick) ve gaz/fren için tetikler (SDL_GameController), artı RG353V gamepad eşlemesi.

## Novedades de este fork (Volkynfshp2)

**Nota:** Este repositorio contiene la v63.

Este fork es mantenido por Volkybaba para la Anbernic **RG353V** (dArkOS) y Volkyport. Se basa en el port upstream NFSHP2-R36S, con los siguientes cambios respecto al original:

### RG353V & Volkyport
- Funciona en la Anbernic RG353V con dArkOS (ArkOS basado en Debian).
- Se distribuye como el port **Volkynfshp2** para Volkyport (el programa propio de Volkan).
- Lanzador y archivos del port adaptados para Volkyport (`Volkynfshp2.sh`, `nfshp2.gptk`).

### Turco
- Traducción completa al turco (menús, HUD, diálogos) en turco ASCII, sin diacríticos. El turco es el primer idioma.
- El nombre del jugador se puede cambiar editando el archivo de configuración (`PlayerName=...`); no se necesita teclado en el juego.
- 7 idiomas: turco (añadido), inglés, francés, alemán, italiano, español, sueco.

### Correcciones y mejoras (hasta v63)
- Guardado/carga corregidos (las partidas ahora cargan de forma fiable).
- Retraso de música y efectos de sonido corregido.
- Cuelgue al salir de carrera y de demo corregido.
- Cuelgue del coche Cobra corregido.
- Checksum de repetición corregido; el encabezado de repetición y Pausa → Opciones ahora muestran el nombre del jugador correctamente.
- Pérdida total de audio en dArkOS corregida.
- Nombres de parrilla y de jugador en Opciones ampliados a 12 caracteres.
- El instalador ahora encuentra el disco HP2 correcto cuando hay varias ISO.
- Jukebox personalizado (23 canciones: Pop, Rock, Techno) — privado, solo para Volkan; NO incluido en la versión pública.
- Ajuste de brillo en la configuración.
- Perfil totalmente desbloqueado incluido (todos los eventos, coches, pistas).
- Dirección analógica (stick izquierdo) y gatillos para acelerar/frenar con SDL_GameController, más mapeo de mando RG353V.

## Novidades deste fork (Volkynfshp2)

**Nota:** Este repositório contém a v63.

Este fork é mantido por Volkybaba para o Anbernic **RG353V** (dArkOS) e o Volkyport. É baseado no port upstream NFSHP2-R36S, com as seguintes mudanças em relação ao original:

### RG353V & Volkyport
- Funciona no Anbernic RG353V com dArkOS (ArkOS baseado em Debian).
- Distribuído como o port **Volkynfshp2** para o Volkyport (programa próprio do Volkan).
- Lançador e arquivos do port adaptados para o Volkyport (`Volkynfshp2.sh`, `nfshp2.gptk`).

### Turco
- Tradução completa para turco (menus, HUD, diálogos) em turco ASCII, sem diacríticos. O turco é o primeiro idioma.
- O nome do jogador pode ser alterado editando o arquivo de configuração (`PlayerName=...`); não é necessário teclado no jogo.
- 7 idiomas: turco (adicionado), inglês, francês, alemão, italiano, espanhol, sueco.

### Correções e melhorias (até a v63)
- Salvar/carregar corrigido (os saves agora carregam de forma confiável).
- Atraso de música e efeitos sonoros corrigido.
- Travamento ao sair da corrida e da demo corrigido.
- Travamento do carro Cobra corrigido.
- Checksum do replay corrigido; o cabeçalho do replay e Pausa → Opções agora mostram o nome do jogador corretamente.
- Perda total de áudio no dArkOS corrigida.
- Nomes da grade no jogo e nomes de jogador nas Opções ampliados para 12 caracteres.
- O instalador agora encontra o disco HP2 correto quando há várias ISOs.
- Jukebox personalizado (23 músicas: Pop, Rock, Techno) — privado, só para o Volkan; NÃO incluído na versão pública.
- Ajuste de brilho na configuração.
- Perfil totalmente desbloqueado incluído (todos os eventos, carros, pistas).
- Direção analógica (analógico esquerdo) e gatilhos para acelerar/frear via SDL_GameController, além do mapeamento do controle do RG353V.

## 此分支的新内容 (Volkynfshp2)

**注意：** 此仓库包含 v63。

此分支由 Volkybaba 为 Anbernic **RG353V**（dArkOS）和 Volkyport 维护。它基于上游的 NFSHP2-R36S 移植版，与原版相比有以下改动：

### RG353V & Volkyport
- 可在 Anbernic RG353V 上通过 dArkOS（基于 Debian 的 ArkOS）运行。
- 作为 **Volkynfshp2** 移植版为 Volkyport 分发（Volkan 自己的程序）。
- 启动器和移植版文件已为 Volkyport 适配（`Volkynfshp2.sh`、`nfshp2.gptk`）。

### 土耳其语
- 完整的土耳其语翻译（菜单、HUD、对话），使用 ASCII 土耳其语，无变音符号。土耳其语是第一语言。
- 玩家名称可通过编辑配置文件（`PlayerName=...`）更改；不需要游戏内键盘。
- 7 种语言：土耳其语（新增）、英语、法语、德语、意大利语、西班牙语、瑞典语。

### 修复与改进（截至 v63）
- 存档/读档已修复（存档现在可以可靠加载）。
- 音乐和音效延迟已修复。
- 退出比赛和演示时的崩溃已修复。
- Cobra 汽车崩溃已修复。
- 回放校验和已修复；回放标题和暂停 → 选项现在能正确显示玩家名称。
- dArkOS 上的完全无声问题已修复。
- 游戏内发车格名称和选项中的玩家名称已加宽到 12 个字符。
- 当存在多个 ISO 时，安装程序现在能找到正确的 HP2 光盘。
- 自定义点唱机（23 首歌曲：Pop、Rock、Techno）—— 私人使用，仅供 Volkan；不包含在公开版本中。
- 配置中的亮度设置。
- 包含完全解锁的存档（所有赛事、汽车、赛道）。
- 通过 SDL_GameController 实现模拟转向（左摇杆）和油门/刹车扳机，以及 RG353V 手柄映射。

## このフォークの新着情報 (Volkynfshp2)

**注：** このリポジトリには v63 が含まれています。

このフォークは Volkybaba が Anbernic **RG353V**（dArkOS）と Volkyport 向けにメンテナンスしています。アップストリームの NFSHP2-R36S ポートを基にしており、オリジナルからの変更点は以下のとおりです：

### RG353V & Volkyport
- Anbernic RG353V で dArkOS（Debian ベースの ArkOS）を使って動作します。
- Volkyport 向けの **Volkynfshp2** ポートとして配布されます（Volkan 自身のプログラム）。
- ランチャーとポートファイルは Volkyport 向けに適応されています（`Volkynfshp2.sh`、`nfshp2.gptk`）。

### トルコ語
- 完全なトルコ語翻訳（メニュー、HUD、ダイアログ）、ASCII トルコ語で発音区別符号なし。トルコ語が第一言語です。
- プレイヤー名は設定ファイル（`PlayerName=...`）を編集して変更できます。ゲーム内キーボードは不要です。
- 7 言語：トルコ語（追加）、英語、フランス語、ドイツ語、イタリア語、スペイン語、スウェーデン語。

### 修正と改善（v63 まで）
- セーブ/ロードを修正（セーブが確実に読み込まれるようになりました）。
- 音楽と効果音の遅延を修正。
- レース終了時とデモのクラッシュを修正。
- Cobra 車のクラッシュを修正。
- リプレイのチェックサムを修正。リプレイのヘッダーとポーズ → オプションにプレイヤー名が正しく表示されるようになりました。
- dArkOS での音声完全喪失を修正。
- ゲーム内のグリッド名とオプションのプレイヤー名を 12 文字に拡大。
- 複数の ISO がある場合でも、インストーラーが正しい HP2 ディスクを見つけられるようになりました。
- カスタムジュークボックス（23 曲：Pop、Rock、Techno）— プライベートで Volkan 専用。公開版には含まれていません。
- 設定に明るさ調整を追加。
- 完全にアンロックされたプロフィールを含みます（すべてのイベント、車、トラック）。
- SDL_GameController によるアナログステアリング（左スティック）とアクセル/ブレーキ用トリガー、さらに RG353V ゲームパッドマッピング。

## 이 포크의 새로운 점 (Volkynfshp2)

**참고:** 이 저장소에는 v63이 들어 있습니다.

이 포크는 Volkybaba가 Anbernic **RG353V**(dArkOS)와 Volkyport를 위해 유지 관리합니다. 업스트림 NFSHP2-R36S 포트를 기반으로 하며, 원본과의 차이점은 다음과 같습니다:

### RG353V & Volkyport
- Anbernic RG353V에서 dArkOS(Debian 기반 ArkOS)로 실행됩니다.
- Volkyport용 **Volkynfshp2** 포트로 배포됩니다(Volkan의 자체 프로그램).
- 런처와 포트 파일이 Volkyport에 맞게 조정되었습니다(`Volkynfshp2.sh`, `nfshp2.gptk`).

### 터키어
- 완전한 터키어 번역(메뉴, HUD, 대화), 발음 구별 기호 없는 ASCII 터키어. 터키어가 첫 번째 언어입니다.
- 플레이어 이름은 설정 파일(`PlayerName=...`)을 편집해 바꿀 수 있습니다. 게임 내 키보드가 필요 없습니다.
- 7개 언어: 터키어(추가됨), 영어, 프랑스어, 독일어, 이탈리아어, 스페인어, 스웨덴어.

### 수정 및 개선(v63까지)
- 저장/불러오기 수정(저장 데이터가 이제 안정적으로 불러와집니다).
- 음악 및 효과음 지연 수정.
- 레이스 종료 및 데모 충돌 수정.
- Cobra 자동차 충돌 수정.
- 리플레이 체크섬 수정. 리플레이 헤더와 일시정지 → 옵션에 플레이어 이름이 올바르게 표시됩니다.
- dArkOS에서 소리가 완전히 사라지는 문제 수정.
- 게임 내 그리드 이름과 옵션의 플레이어 이름을 12자로 확장.
- ISO가 여러 개 있을 때 설치 프로그램이 올바른 HP2 디스크를 찾습니다.
- 맞춤 주크박스(23곡: Pop, Rock, Techno) — 비공개, Volkan 전용. 공개 버전에는 포함되지 않았습니다.
- 설정에 밝기 조정 추가.
- 완전히 잠금 해제된 프로필 포함(모든 이벤트, 자동차, 트랙).
- SDL_GameController를 통한 아날로그 조향(왼쪽 스틱)과 가속/제동 트리거, 그리고 RG353V 게임패드 매핑.

---

## Features

- **Full PS2 Experience:** Hot Pursuit and World Racing modes, Quick Race, You're The Cop, Championship, Ultimate Racer, the career events, police chases with helicopter pursuit, replays, the complete EA TRAX jukebox, every licensed car and track, and the original PS2 cheat codes.
- **Native Single-Screen 640x480 Framing:** Replaces the dual-screen 3DS presentation with native PS2 single-screen rendering, complete with original PS2 camera field of view, HUD layouts, and dynamic minimap and tachometer anchoring across 4:3, 3:2, and 16:9 displays.
- **High-Performance GLES Renderer:** Citro3D/Citro2D graphics commands are translated to an optimized OpenGL ES 2.0 / 3.0 backend. Features an independent GL worker thread (`glthread`), persistent GPU vertex/index buffer caching (VBOs), opaque instancing, and persistent shader program caching (`nfshp2_programs.bin`).
- **On-Device Disc Installer:** Drop your PS2 `.iso` file directly into `ports/nfshp2/gamedata/` and launch the game. The port automatically unpacks `ZDIR.BIN` and `ZZDATA.BIN`, decompresses all 30 track archives, and packs audio banks on the device.
- **Handheld Quality-of-Life:**
  - **FPS & Performance Overlay:** Live frame rate, frame times, draw calls, and CPU/GPU metrics (`Select + L1`, or `L3` / `R3`).
  - **Stick / D-Pad Swap:** Instant toggle between Left Analog Stick and D-Pad steering (`Select + R1`) for stickless handhelds.
  - **Live Quality Presets:** Real-time cycling between graphics presets (`Select + R2`: Full, Fast, Fastest).
  - **Safe Exit:** Clean shutdown on `Select + Start` (held for 1 second).

---

## Supported Devices & Systems

- **Rockchip RK3326:** R36S, R35S, Powkiddy RGB20S, RG351P/M/V/MP running ArkOS, dArkOS, AmberELEC.
- **Allwinner H700:** Anbernic RG35XX (2024), RG35XX Plus, RG35XX H, RG34XX, RG40XX running Knulli or Batocera.
- **General Linux Handhelds:** Any 32-bit `armhf` Linux distribution equipped with SDL2 and OpenGL ES 2.0/3.0.
- **New Nintendo 3DS:** New 3DS, New 3DS XL, and New 2DS XL running Luma3DS custom firmware (supports Local Wireless multiplayer up to 8 consoles).

---

## Installation (Volkyport / Linux Handhelds)

### Method A: Automated On-Device Installation from ISO (Recommended)

1. Copy the Volkyport package (`NFSHP2.sh` and the `nfshp2/` directory) to your SD card's `ports/` directory (e.g. `roms/ports/` or `ports/`).
2. Copy your PS2 disc ISO image (USA `SLUS-20362`, Europe `SLES-50731` v1.00 or v2.00, Asia `SLPM-65181` or Korea `SLPM-67527`) to:
   ```
   ports/nfshp2/gamedata/your_disc.iso
   ```
   *(Ensure you have at least 3 GB of free space on your SD card beside the ISO).*
3. Launch **Need for Speed: Hot Pursuit 2** from your Ports menu.
4. The first launch automatically extracts the game assets, expands track files, and builds sound banks (progress is displayed on screen and logged to `ports/nfshp2/patchlog.txt`). The process takes about 8 to 10 minutes on an RK3326.
5. Once the game boots to the language select screen, the installation is complete. You can safely delete the `.iso` file from `ports/nfshp2/gamedata/`.

### Method B: Manual Extraction on PC (Faster / No Python on Device)

If your device firmware does not have `python3`, or you prefer faster extraction:

1. Copy `ZDIR.BIN` and `ZZDATA.BIN` from your disc's `NFSHP2/` folder into `PS2 Files/Full Game/`. The extraction keeps `PAL.TAG`, which only the European discs have, and `make_card.py` writes `RELEASE.TXT` with PAL or NTSC from it.
2. From the repository root on your computer (requires Python 3.8+):
   ```bash
   python tools/zdir_extract.py --retail --decompress
   python tools/audio_pack.py extracted-retail/SOUND extracted-retail/SOUND
   python tools/make_card.py card
   ```
3. Copy the resulting `card/NFSHP2` folder to your handheld SD card at:
   ```
   ports/nfshp2/gamedata/NFSHP2
   ```

---

## Controls

### In a Race

| Handheld Button | Racer Action | You're The Cop Action |
| --- | --- | --- |
| Left Analog Stick / D-Pad Left & Right | Steer | Steer |
| B (Bottom button) | Accelerate | Accelerate |
| Y (Left button) | Brake & Reverse | Brake & Reverse |
| A (Right button) | Horn | Change Target |
| X (Top button) | Change Camera | Change Camera |
| L1 | Look Back | Call Roadblock |
| R1 | Handbrake | Call Helicopter |
| L2 | Shift Down (Manual) / Zone Freeze (Auto) | Nitro |
| R2 | Shift Up (Manual) / Zone Preview (Auto) | Shift Up |
| Right Analog Stick Up / Down | Accelerate / Brake | Accelerate / Brake |
| D-Pad Up | Change HUD Mode | Change HUD Mode |
| Start | Pause | Pause |

### In-Game Shortcuts

| Combination | Action |
| --- | --- |
| **Select + Start** *(hold 1 sec)* | Clean exit to frontend / Volkyport |
| **Select + L1** *(or L3 / R3)* | Toggle FPS & Performance Monitor Overlay |
| **Select + R1** | Toggle D-Pad and Left Analog Stick Swap |
| **Select + R2** | Cycle Graphics Preset (0 = Full, 1 = Fast, 2 = Fastest) |

### In the Menus

- **D-Pad / Left Stick:** Navigate options
- **B (Bottom):** Select / Confirm
- **Y (Left):** Back / Cancel (or **A / Right** depending on device mapping)
- **X (Top):** View Help / Controller diagram

---

## Settings (`nfshp2.cfg`)

You can customize the port by creating or editing `ports/nfshp2/nfshp2.cfg` with one `KEY=value` per line:

| Option | Values | Default | Description |
| --- | --- | --- | --- |
| `NFSHP2_SHOW_FPS` | `0` or `1` | `0` | Enable FPS & hardware performance overlay at launch |
| `NFSHP2_QUALITY` | `0`, `1`, `2` | `0` | Graphics preset (`0` = Full, `1` = Fast, `2` = Fastest with 75% render scale) |
| `NFSHP2_ASPECT` | `0` or `1` | `1` | `1` stretches view to screen edges; `0` forces pillarboxed 4:3 PS2 ratio |
| `NFSHP2_DPAD_STICK` | `0` or `1` | `0` | Launch with D-Pad and Left Analog Stick steering swapped |
| `NFSHP2_GLYPHS` | `ps2`, `xbox`, `nintendo` | `nintendo` | Button prompt glyph style on screen |
| `NFSHP2_REGION` | `PAL` or `NTSC` | the disc's | Overrides the disc's video mode: `PAL` gives the language choice at every start and the Languages item in Options; `NTSC` plays in English without them |
| `NFSHP2_RENDER_SCALE` | `0.25` to `1.0` | `1.0` | Render target scale factor (e.g. `0.75` for 75% internal resolution) |

---

## Cheat Codes

Enter these 8-button sequences on the Main Menu to unlock bonus cars, tracks, and picture modes:

### Picture Modes & Bonus Events

| Unlock | Key Sequence (Nintendo Handheld Layout) |
| --- | --- |
| Motion Blur Mode | L2, L1, R1, Y, R1, R1, R1, L1 |
| Black & White Mode | R1, L1, D-Pad Left, B, D-Pad Left, D-Pad Left, D-Pad Left, L1 |
| Heavy Fog Mode | B, Y, D-Pad Right, R2, D-Pad Right, D-Pad Right, D-Pad Right, Y |
| R/C Car Mode | D-Pad Right, B, L1, R1, L1, L1, L1, B |
| Video Mode | L1, R1, D-Pad Right, Y, D-Pad Right, D-Pad Right, D-Pad Right, R1 |
| Chrome Cars | L2, R2, D-Pad Left, Y, D-Pad Left, D-Pad Left, D-Pad Left, R2 |
| Championship Bonus Event | L1, Y, R2, R2, R2, R1, L1, Y |
| Ultimate Racer Bonus Event | D-Pad Right, Y, D-Pad Left, D-Pad Left, D-Pad Left, R2, D-Pad Right, Y |

### Cars

| Unlock | Key Sequence |
| --- | --- |
| McLaren F1 | B, L1, B, L1, R1, D-Pad Left, R1, D-Pad Left |
| McLaren F1 LM | Y, L1, Y, L1, B, D-Pad Right, B, D-Pad Right |
| Mercedes CLK-GTR | R2, R1, R2, R1, D-Pad Left, B, D-Pad Left, B |
| Chevrolet Corvette Z06 | D-Pad Left, R2, D-Pad Left, R2, L1, R1, L1, R1 |
| Ferrari F50 | L1, B, L1, B, D-Pad Right, L2, D-Pad Right, L2 |
| Lamborghini Diablo 6.0 VT | D-Pad Right, R2, D-Pad Right, R2, R1, L1, R1, L1 |
| Lamborghini Murcielago | R1, L2, R1, L2, L1, D-Pad Right, L1, D-Pad Right |
| Porsche Carrera GT | D-Pad Left, D-Pad Right, D-Pad Left, D-Pad Right, R1, R2, R1, R2 |
| Aston Martin V12 Vanquish | R2, D-Pad Right, R2, D-Pad Right, B, D-Pad Left, B, D-Pad Left |
| BMW Z8 | Y, D-Pad Right, Y, D-Pad Right, R2, B, R2, B |
| Ferrari 360 Spider | R2, Y, R2, Y, B, L2, B, L2 |
| Ferrari 550 Barchetta | L1, Y, L1, Y, D-Pad Right, R1, D-Pad Right, R1 |
| HSV Coupe GTS | L1, L2, L1, L2, R1, B, R1, B |
| Ford TS50 | D-Pad Right, D-Pad Left, D-Pad Right, D-Pad Left, R2, Y, R2, Y |
| Lotus Elise | B, R2, B, R2, D-Pad Left, Y, D-Pad Left, Y |
| Mercedes CL55 AMG | L1, D-Pad Right, L1, D-Pad Right, L2, Y, L2, Y |

---

## Building from Source

### R36S & Linux Handhelds (`armhf` / `aarch64`)

The build is automated inside Docker:

```bash
# 32-bit ARM build (recommended for R36S / Volkyport)
sh r36s/build.sh

# 64-bit ARM build
ARCH=aarch64 sh r36s/build.sh

# Package into Volkyport zip and folder layout
sh r36s/package.sh
```

The resulting package is output to `r36s/build/volkyport/nfshp2.zip`.

### New Nintendo 3DS

Requires devkitPro with `DEVKITARM`:

```powershell
& .\tools\build_cia.ps1
```

Generates `3DS Files/NFSHP2-3DS.3dsx` and `NFSHP2-3DS.cia`.

---

## Project Structure

- `r36s/` -- R36S / Linux handheld compatibility layer (`r36s/compat`), GL worker thread, Volkyport launcher (`NFSHP2.sh`), ISO installer, and Dockerfiles.
- `3DS Files/` -- Source code of the reverse-engineered game engine in C.
- `tools/` -- Extraction and conversion tools (`zdir_extract.py`, `audio_pack.py`, `make_card.py`).
- `docs/` -- Architecture documentation, R36S optimization backlog, and reverse-engineered file format specs.
- `HANDOFF.md` -- Detailed session-by-session engineering changelog.

---

## Credits & Acknowledgements

- **Electronic Arts & EA Black Box:** Original creators of Need for Speed: Hot Pursuit 2.
- **Octoblimp & Contributors:** Complete PS2 game decompilation and New Nintendo 3DS port.
- **Manuel Peña Llull ([@manuelpllull](https://github.com/manuelpllull)):** R36S / Linux handheld port, GLES rendering layer, GL threading, single-screen framing, Volkyport integration, and engine audio fixes.
- **AI Pairing:** Developed in collaboration with Claude Opus 5.5 and Antigravity (Google DeepMind).

---

## License

This project is licensed under the **GNU General Public License v3.0** (`LICENSE`).  
*Need for Speed* and *Need for Speed: Hot Pursuit 2* are registered trademarks of Electronic Arts Inc. This fan-made open-source port is not affiliated with, authorized, or endorsed by Electronic Arts. No copyrighted assets or proprietary binaries are included...
