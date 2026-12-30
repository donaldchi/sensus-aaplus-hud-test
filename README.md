# Android Auto+ HUD test

A **test build** of [Android Auto+](https://github.com/aaayd/SensusAndroidAutoPlus) by aaayd and contributors, for a Volvo Sensus **IHU 3.2** with a head-up display. It is 3.8.3 with changes to the head-up display. This is not an official release; for normal use take the one in [SPAppstore-Repo](https://github.com/aaayd/SPAppstore-Repo).

> [!CAUTION]
> **3.8.3-hud5 has not been tried in a car** (hud3 has, in one IHU 3.2 car, parked and on a short drive; hud4 parked, where it showed the arrow, but never our own). It gives the turn to the car's `DIMManager.exe`, which also draws the driver display, over the queue that the car's own HMI uses. With *Arrow* at *Ours* or *Test* it also **writes into the memory of that running program**: it puts our picture in the place of the arrow that the car has drawn. That is off as it comes. If the driver display hangs, restart the unit. Only try it parked, with the car's own navigation not guiding. Unofficial software can permanently damage the head unit; you use it at your own risk.

**Why another way:** 3.8.3-hud1 and hud2 showed nothing in a car. hud2 found out why: `DIMManager.exe` loaded the app's library and never called its entry. hud3 does without the library on an IHU 3.2. The queue, its messages and the way to change an arrow without a flash are the work of Elliot Nash, who drove with them in another IHU 3.2 car: [sensus-hud-research](https://github.com/elliotnash/sensus-hud-research).

New in hud5: the settings of the head-up display have a page of their own (in hud4 two of them were hidden behind the bar), our own arrow is no longer refused because of a part of `DIMManager.exe` that the unit does not keep in memory, and the arrival time is there before setting off too.

Changed against 3.8.3 (with the changes of beta up to 2026-12-30):
- The turn goes over DIMManager's queue: arrow, distance, road and lanes. It stays when the phone stops guiding for a moment.
- New in hud4: an arrow up to the end of the route too, and a new arrow as soon as the car has drawn it.
- New in hud4: when the end is reached and the minutes left, for 5 of 20 seconds while the turn is more than 300 m away (*Arrival time*, on).
- New in hud4: the song, now and then (*Song*, off).
- New in hud4, off: our own arrow in the place of the car's (*Arrow*: *Ours*, or *Test* for a test picture). Its colour is a rough guess at the traffic, from the distance and the time that the phone names.

**日本語:** Android Auto+ 3.8.3 の HUD 表示を変更したテスト版です。hud3 は実車1台で動きましたが、**hud5 は実車では未確認です。** 必ず停車中に、純正ナビの案内を止めて試してください。hud4 では、目的地までの矢印の常時表示、到着時刻と残り時間、曲名（初期値オフ）、自前の矢印（初期値オフ）を加えました。自前の矢印は、運転席の表示も描いている車のプログラムのメモリーを書き換えます。運転席の表示が固まったら、車を再起動してください。hud5 では、HUD の設定を「Head-up display」という専用ページに分け、hud4 で自前の矢印が出なかった原因と見られる照合方法を直し、出発前でも到着時刻が出るようにしました。

Homebrew: *Repositories*, *Add repository*, `donaldchi/sensus-aaplus-hud-test`. It has the same app number as Android Auto+ and replaces it. To go back, install the official version again.

Source: [sources](sources). License: [GPL 3.0](LICENSE); parts by others: [THIRD-PARTY.md](THIRD-PARTY.md). Not affiliated with Volvo or Google.
