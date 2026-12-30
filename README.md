# Android Auto+ HUD test

A **test build** of [Android Auto+](https://github.com/aaayd/SensusAndroidAutoPlus) by aaayd and contributors, for a Volvo Sensus **IHU 3.2** with a head-up display. It is 3.8.3 with changes to the head-up display. This is not an official release; for normal use take the one in [SPAppstore-Repo](https://github.com/aaayd/SPAppstore-Repo).

> [!CAUTION]
> **3.8.3-hud2 has not been tried in a car.** 3.8.3-hud1 was, in one: Android Auto went on, but nothing came on the head-up display. It loads a small library into the car's `DIMManager.exe`, which also draws the driver display. Only try it parked. Unofficial software can permanently damage the head unit; you use it at your own risk.

**3.8.3-hud2 is for finding out why, not a repair.** In that car `DIMManager.exe` was said to have loaded the library, and nothing was heard of it. Now the app then writes into its log whether the library is there, whether its entry was called, and how far it came. It only reads for that.

Changed against 3.8.3:
- The turn stays on the head-up display when the phone stops guiding for a moment.
- The last turn stays whole until the car has drawn the next arrow.
- `hud_picture = 1` in `settings.txt`: a test picture in the place of the car's arrow. **It shows no turn: only for a parked car.** Off as it comes.

**日本語:** Android Auto+ 3.8.3 の HUD 表示を変更したテスト版です。hud1 は実車で HUD に何も出ませんでした。hud2 はその原因を記録するための版で、直した版ではありません。hud2 は実車では未確認です。必ず停車中に試してください。

Homebrew: *Repositories*, *Add repository*, `donaldchi/sensus-aaplus-hud-test`. It has the same app number as Android Auto+ and replaces it. To go back, install the official version again.

Source: [sources](sources). License: [GPL 3.0](LICENSE); parts by others: [THIRD-PARTY.md](THIRD-PARTY.md). Not affiliated with Volvo or Google.
