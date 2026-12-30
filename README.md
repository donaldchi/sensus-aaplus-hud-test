# Android Auto+ HUD test

A **test build** of [Android Auto+](https://github.com/aaayd/SensusAndroidAutoPlus) by aaayd and contributors, for a Volvo Sensus **IHU 3.2** with a head-up display. It is 3.8.3 with changes to the head-up display. This is not an official release; for normal use take the one in [SPAppstore-Repo](https://github.com/aaayd/SPAppstore-Repo).

> [!CAUTION]
> **3.8.3-hud3 has not been tried in a car.** It gives the turn to the car's `DIMManager.exe`, which also draws the driver display, over the queue that the car's own HMI uses. If the driver display hangs, restart the unit. Only try it parked, with the car's own navigation not guiding. Unofficial software can permanently damage the head unit; you use it at your own risk.

**Why another way:** 3.8.3-hud1 and hud2 showed nothing in a car. hud2 found out why: `DIMManager.exe` loaded the app's library and never called its entry. hud3 does without the library on an IHU 3.2. The queue, its messages and the way to change an arrow without a flash are the work of Elliot Nash, who drove with them in another IHU 3.2 car: [sensus-hud-research](https://github.com/elliotnash/sensus-hud-research).

Changed against 3.8.3:
- The turn stays on the head-up display when the phone stops guiding for a moment.
- The last turn stays whole until the car has drawn the next arrow.
- The turn goes over DIMManager's queue: arrow, distance, road and lanes. A new arrow appears about 3.5 seconds after the phone names it.

**日本語:** Android Auto+ 3.8.3 の HUD 表示を変更したテスト版です。hud1 と hud2 は実車で HUD に何も出ませんでした。hud3 は方式を変え、車の純正の窓口へ矢印・距離・道路名・車線を送ります。実車では未確認です。必ず停車中に、純正ナビの案内を止めて試してください。運転席の表示が固まったら、車を再起動してください。

Homebrew: *Repositories*, *Add repository*, `donaldchi/sensus-aaplus-hud-test`. It has the same app number as Android Auto+ and replaces it. To go back, install the official version again.

Source: [sources](sources). License: [GPL 3.0](LICENSE); parts by others: [THIRD-PARTY.md](THIRD-PARTY.md). Not affiliated with Volvo or Google.
