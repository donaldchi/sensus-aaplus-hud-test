# Android Auto+ HUD test

A **test build** of [Android Auto+](https://github.com/aaayd/SensusAndroidAutoPlus) by aaayd and contributors, for a Volvo Sensus **IHU 3.2** with a head-up display. It is 3.8.12 with changes to the head-up display (up to hud11 it was 3.8.3). This is not an official release; for normal use take the one in [SPAppstore-Repo](https://github.com/aaayd/SPAppstore-Repo).

> [!CAUTION]
> **3.8.12-hud16 has not been tried in a car, and with these builds the head unit restarts by itself now and then**, also on the road: in the one IHU 3.2 car they are tried in, at least eleven times from 30 December 2026 to 2 January 2027, with hud6, with hud11 or hud12, four times in one evening with hud13, once with hud14 and twice with hud15. Each time it started twice within about half a minute. **The cause is not proven and none of hud14, hud15 and hud16 is a repair of it.** The live map, the head-up display and the music are all possible: most of the restarts came with all three in use, but one came without the head-up display and without music. If you do not want to help to find it, use the official version. It gives the turn to the car's `DIMManager.exe`, which also draws the driver display, over the queue that the car's own HMI uses. With *Arrow* at *Ours* or *Test*, or *Song* at *At arrow*, it also **writes into the memory of that running program**: it puts our picture in the place of the arrow that the car has drawn. That is off as it comes. If the driver display hangs, restart the unit. Only try it parked, with the car's own navigation not guiding. Unofficial software can permanently damage the head unit; you use it at your own risk.

**Why another way:** 3.8.3-hud1 and hud2 showed nothing in a car. hud2 found out why: `DIMManager.exe` loaded the app's library and never called its entry. hud3 does without the library on an IHU 3.2. The queue, its messages and the way to change an arrow without a flash are the work of Elliot Nash, who drove with them in another IHU 3.2 car: [sensus-hud-research](https://github.com/elliotnash/sensus-hud-research).

New in hud16:
- **The sound comes back from another app or the radio**, or so it should: when the phone wants to play and the car's sound is another's, the car is asked to make this app its source, as the official version does from 3.8.21 on. Up to hud15 the app only asked whose the sound was, and in a car the music stayed silent after Podcast had been used. What hud15 tried for that did not help, and is gone. Once you have chosen another source, the phone gets the sound back only when you ask for it: a finger on its picture, a key, the voice button, or *play* on the phone. `sound_take = 0` in `settings.txt` turns this off.
- A cover that the phone sends again with every new title is read and written once. A player that shows the words of a song as its title sent one 214 times in 40 minutes.
- It passes its tests on a PC.

New in hud15:
- Head-up display: **a turn that is farther away than 400 m is an arrow straight on**; how far it is and the street are told as before. Coming nearer, the arrow of the turn takes its place. The distance is `hud_far` in `settings.txt`, 0 for the turn's arrow all the time.
- Driver display with the live map: while the phone draws no map, it shows the next turn with the end of the route, or without a route the song, on dark, and not the car's own map. With neither a route nor a song the car's map is there as before. `map_empty = 0` in `settings.txt` turns this off.
- When the car refuses its sound, it is told that the app has stopped playing and is asked once more. It is not known yet whether that helps; closing the app and opening it again did, once. (It did not help in a car.)
- It passes its tests on a PC.

New in hud14, about those restarts:
- When `DIMManager.exe` does not take a call, it is told once more that the last one is over, as it may be waiting for that. If it still takes none, the head-up display is left alone until the next start of the app. Before, it took three such calls, and *Next turn* then had to be chosen anew.
- The last lines of the log are also written to a second file, so that a sudden restart does not take them away. The log of a run that ended without a word is kept as `cut-NNNN.log` beside `view.log`, where Remote Logger finds it. The app keeps its own logs of 30 runs, not 12.
- It passes its tests on a PC. They cannot make a unit restart.

New in hud13, hud12 and only this:
- **Over Wi-Fi a phone that has worked for more than a minute is asked again by itself** when it does not answer: after 3, 10, 20 and 40 seconds and then once a minute. Until now one connection that was taken and not answered, or two failures in a row, was enough to wait for *Try again*, also on the road. A phone that has ended Android Auto itself is left alone, as is one that has not worked yet. Nothing has changed on the cable or on the head-up display. It passes its tests on a PC, in which the Wi-Fi goes away and comes back.

New in hud12, most of it from what [samazak](https://github.com/samazak) and [Dennisd80](https://github.com/Dennisd80) found in the [pull request](https://github.com/aaayd/SensusAndroidAutoPlus/pull/50):
- It is made from beta 3.8.12, with all that is new there.
- Roundabouts: the arrow points to the real way out; before, an exit to the left was shown as straight on. Lanes: their picture and place are those of the kind of head-up display. Both were seen in a V60 by Dennisd80, with a build of their own.
- **Nothing is sent unless `DIMManager.exe` is the version that is known** (code `6b0dacab` in the log). With another one nothing is shown on the head-up display.
- If the app ends in the middle of a call to `DIMManager.exe`, the next start ends that call. Without it the driver display could stand still.
- If the app or the unit ends in the first minute with something on the display, twice in a row (or once in the first 8 seconds), the display is left alone until *Next turn* is chosen anew.
- *At arrow* and *Test* wait until the car has said that it stands. After a start of the app that may take until it has driven and stopped once; until then it is as with *Lyrics*, and *Test* goes back to *Ours*.

New in hud11:
- *At arrow*: the pictures of the words are made two ahead, as many songs have a new one every two seconds; with hud10 some lines came in the line for words instead. A row ends behind a hyphen too, and not in the middle of the word after it.

New in hud10:
- **An experiment, only while the car stands:** *Song* has a fourth choice, *At arrow* (off as it comes): without a route the words of the song in the place of the arrow, two rows at a time, and the title and who plays it in the line for words. The words are a picture that is written into `DIMManager.exe`'s memory, **once for every one or two lines of the song, a lot more often than for turns**. As the car drives off, it is as with *Lyrics*. If the unit restarts within eight seconds of such a picture, the next run goes back to *Lyrics*. It asks lrclib.net just as *Lyrics* does.
- When a route begins, its turn is there at once, and not the title for some seconds more.

New in hud9:
- *Song* has a third choice, *Lyrics* (off as it comes): without a route the line that is sung. The words come from [lrclib.net](https://lrclib.net). **With *Lyrics* the app sends that service the title, the artist and the length of each song that plays without a route**, and nothing else; with *Off* and *Title* nothing is sent. The head unit needs a way to the internet of its own.
- The live map of the driver display: with *Next turn* on, the phone is told of the rows that the car's own "Next:" covers, so that the car on the map should stay above it.
- The card with the turn: the time of arrival is large, with how far and how long below it. A long street is cut short for it.

New in hud8:
- How far it is to the turn, for the last 400 m, no longer looks like a road of the junction: white steps, one for each 50 m, well away from the arrow.

New in hud7:
- Long words come in parts, 2.5 seconds each, as the car cuts off what is longer than its place.
- The bar for the last 400 m stands at the right of our arrow, so that a junction is drawn larger; there is no empty bar before setting off.
- If the unit restarts within three seconds of a picture of ours, the next run goes back to the car's arrow. The log says every five seconds how `DIMManager.exe` takes the calls.

New in hud6:
- *Arrow*, *Test*: for a minute every picture of ours, one after the other, for a parked car, also without a route. Then, or when the car drives off, it is *Ours*.
- *Arrow*, *Ours*: where the phone tells the lanes, the roads that they lead into are drawn in grey under our arrow. The phone tells of no other roads.
- *Arrival time*: also how far it still is. *Time and breaks* (off): the time of day, and after two hours how long you have driven.
- The live map of the driver display, with *Turn by turn* at *Ours*: the minutes left, how far it is and when you arrive, small, in the card with the turn.

New in hud5: the settings of the head-up display have a page of their own (in hud4 two of them were hidden behind the bar), our own arrow is no longer refused because of a part of `DIMManager.exe` that the unit does not keep in memory, and the arrival time is there before setting off too.

Changed against the official version:
- The turn goes over DIMManager's queue: arrow, distance, road and lanes. It stays when the phone stops guiding for a moment.
- New in hud4: an arrow up to the end of the route too, and a new arrow as soon as the car has drawn it.
- New in hud4: when the end is reached and the minutes left, for 5 of 20 seconds while the turn is more than 300 m away (*Arrival time*, on).
- New in hud4: the song, now and then (*Song*, off).
- New in hud4, off: our own arrow in the place of the car's (*Arrow*: *Ours*, or *Test* for a test picture). Its colour is a rough guess at the traffic, from the distance and the time that the phone names.

**日本語:** Android Auto+ 3.8.12（hud11 までは 3.8.3）の HUD 表示を変更したテスト版です。hud3 は実車1台で動きましたが、**hud16 は実車では未確認です。このテスト版では、実車1台でセンター画面が、走行中も含めてひとりでに再起動することがあります（2026年12月30日〜2027年1月2日に少なくとも11回。原因は未確定で、hud16 でも直っていません。HUD も音楽も使っていないときにも1回起きています）。** 必ず停車中に、純正ナビの案内を止めて試してください。hud4 では、目的地までの矢印の常時表示、到着時刻と残り時間、曲名（初期値オフ）、自前の矢印（初期値オフ）を加えました。自前の矢印は、運転席の表示も描いている車のプログラムのメモリーを書き換えます。運転席の表示が固まったら、車を再起動してください。hud5 では、HUD の設定を「Head-up display」という専用ページに分け、hud4 で自前の矢印が出なかった原因と見られる照合方法を直し、出発前でも到着時刻が出るようにしました。hud6 では、「Test」で自前の絵を約1分で順番に表示（停車中専用）、車線情報で分かる道を灰色で描く交差点の絵、残り距離、現在時刻と運転時間（初期値オフ）、運転席の地図の案内カード（Ours）への残り時間・残り距離・到着時刻の表示を加えました。hud7 では、長い文字を2.5秒ごとに分けて表示し、残り距離の棒を矢印の右横へ移し、自前の絵を書き込んだ直後に再起動した場合は次から車の矢印に戻すようにしました。hud8 では、残り距離の棒が交差点の道に見えないよう、矢印から離した白い目盛り（50 m ごとに1つ）に変えました。hud9 では、案内がないときに歌詞を1行ずつ出す「Lyrics」（初期値オフ。選んだときだけ、曲名・アーティスト名・曲の長さを lrclib.net へ送ります）を加え、運転席の地図の車が「Next:」の枠に隠れにくいようにし、到着時刻を大きく、残り距離と残り時間をその下に表示するようにしました。hud10 では、案内がないときに歌詞を矢印の位置へ2行ずつ、曲名と歌手を文字欄へ出す実験用の「At arrow」（初期値オフ、停車中だけ）を加えました。歌詞の1〜2行ごとに車のプログラムのメモリーを書き換えるため、書き換えの回数は曲がり角の矢印よりずっと多くなります。hud11 では、その歌詞の絵を2枚先まで用意して遅れにくくし、「-」の後ろでも行を分けるようにしました。hud12 では、土台を 3.8.12 に更新し、環状交差点の矢印の向き（左へ出るときに直進と出ていた誤り）と車線の表示位置を直しました。知っている版の車のプログラムにだけ送り、呼び出しの途中でアプリが終わった場合は次の起動時に後始末をします。表示を始めて1分以内の異常終了が2回続く（最初の8秒なら1回）と、「Next turn」を選び直すまで HUD を止めます。「At arrow」と「Test」は、車が停車を知らせてから動きます（起動後に一度走って止まるまで使えないことがあります）。 hud13 は、hud12 に Wi-Fi の再接続だけを加えたものです。一度1分以上つながった相手なら、Wi-Fi が切れても「Try again」を押さずに、自動でつなぎ直しを続けます。 hud14 では、車のプログラムが命令を受け取らないときに一度だけ回復を試み、だめなら次の起動まで HUD を止めるようにしました。また、突然の再起動でも直前の記録が残るようにしました。 hud15 では、曲がる場所まで 400 m を超える間は HUD の矢印を直進にし、スマホ側の地図が出ていない間は運転席に純正地図ではなく次の案内か曲名を出し、車に音を断られたときに一度だけ頼み直すようにしました（効くかどうかは未確認）。 hud16 では、Podcast やラジオのあとに音楽の音が戻るように、音の出力先をこのアプリへ切り替えるよう車に頼む方式（公式版 3.8.21 以降と同じ）にしました。hud15 の頼み直しは実車で効かなかったので外しました。また、同じジャケット画像を何度も読み書きしないようにしました。

Homebrew: *Repositories*, *Add repository*, `donaldchi/sensus-aaplus-hud-test`. It has the same app number as Android Auto+ and replaces it. To go back, install the official version again.

Source: [sources](sources). License: [GPL 3.0](LICENSE); parts by others: [THIRD-PARTY.md](THIRD-PARTY.md). Not affiliated with Volvo or Google.
