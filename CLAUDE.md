# CLAUDE.md — パリィ・ハンター

このリポジトリは2人（keitadeguchi2525 と 大平君）で作っているブラウザゲーム。どちらの Claude Code もこのファイルに従って作業する。

## 基本
- ユーザーへの返答・コメント・コミットメッセージはすべて日本語。
- 相手は開発初心者のこともある。専門用語は短く言い換えて説明する。
- 変更する前に「何をどう変えるか」を一言伝えてから作業する。

## コードの構成
- ゲームは `index.html` の1ファイル（HTML/CSS/JavaScript）。ビルド不要、ブラウザで直接開いて動く。
- 外部ライブラリは使わない（Google Fonts のみ。例外は共闘レイドの通信で読む `hakkyu/peerjs.min.js`）。Canvas 2D で描画している。
- 数値・データは `<script>` の前半にまとまっている。バランス調整はまずここを直す。
  - `MATS`（素材）、`ENEMIES`（ボス。`makeBoss()` で既存ボスの体を借りた新ボスも作れる）、`MINIONS`（雑魚。`variant()` でボスの色違いを作る）
  - `ENEMY_HP` / `ENEMY_DMG` / `PART_RATIO`（敵の体力・攻撃力・部位体力の割合）
  - `DUNGEONS`（★1〜★5の階層構成。並び順＝解放順、idはセーブに使うので変えない）、`WEAPONS`、`ARMOR_SETS`（防具は頭・胴・手・足の4部位に自動展開）
  - ビルド：装備の `build`（balance/parry/crit/dodge）と `perk`（武器）・`setPerk`/`perk`（防具）。効果の合計は `perk('キー')`。体勢ポイントは `PT`・`parryGain()`・`dodgeGain()`
  - `WEAPON_CLEARS` / `ARMOR_SET_CLEARS` / `SLACK`（素材の必要量はドロップ期待値から自動計算）
  - `SPD` / `IDLE` / `LATE` / `PERFECT` / `DODGEWIN` / `BREATH_WINDUP` など（攻撃スピード・受付時間）
- パリィ判定：`needDir()` が「はじくべき方向」を返す。攻撃が来た方向（`OPP[a.dir]`）へスワイプで成功。呪い中は逆。
- 戦闘の流れ：`beginAttack()` → `update()` の windup → `tryParry()` / `resolveHit()` → `afterResolve()`。
- タイトル画面は `Title`、ガチャの演出は `Gfx`、共闘レイドは `Raid`（`index.html` の後ろのほう。それぞれ別の全画面で動く。レイドの数値は `Raid` の中の「数値」にまとまっている）。
- ガチャ：`rollGacha()`、排出率は `GACHA_ODDS`、討伐の証の出る確率は `PROOF_RATE`（証は `MATS` の `proof_ボスid`）。ボス武器は `WEAPONS` の `gacha:` つき、追加効果は `G_POISON_*` / `G_BOLT_*` / `G_BEAM_*` / `G_FREEZE_SEC` / `cutMul()` と `specialHit()`。
- ボスのギミックは `gimmicks()`、`enterBroken()`、`guardPhase()` あたり。鱗粉の玉は `spawnOrbs()`/`updateOrbs()`（毒は `POISON_*`）、ダンジョンごとの落下物は `HAZARDS` と `spawnHazard()`/`updateHazards()`、★4の寒さ（3秒ごとの自分へのダメージ）は `COLD_*`/`BLIZZARD_DMG` と `gimmicks()` の中。回避は左右（`doDodge('L'|'R')`、ブレスは `safeSide()` の側へ）。
- 音は `sfx('名前')`（効果音）と `bgm('曲名')`（BGM）。音の中身は `SFX` と `SONGS` にまとまっている。新しい場面を足したら、合う効果音も鳴らす。
- ボス5体の見た目は `BOSS_ART`（絵のコード）と `ART_CFG`（絵の置き方と部位の当たり判定の位置）。絵は「奥／画面左の腕・翼／画面右の腕・翼／手前」の4枚に分けて作り（`prepArt()`、ダンジョンに入ったときに先に作る）、`drawArtEnemy()` で重ねて描く。腕・翼の部位は `partOff()` で振りかぶる。1枚の完成図は `BOSS_ART.draw(id,ctx,null)` で描ける。雑魚は今までどおり `drawPart()` で描く。`ART_USE` からボスのidを消すと、そのボスは前の見た目に戻る。腕・翼は `ART_CFG` の `piv`（肩）を軸に回して振りかぶる（`swing()`）。絵の枚数と重ねる順番はボスごとに `ART_CFG` の `layers` で変えられる（ヴォルガは `wingS`/`wingE` の翼→体→`limbS`/`limbE` の手の順で、手が振りかぶる）
- ボスラッシュ（★5踏破で解放）は `RUN.rush`（巡目 `lap`・何体目 `idx`）。`startRush()` で始め、`rushFloor()` が `RUN.D`／`RUN.floor` をそのボスのダンジョンの最奥の階に切り替える（背景・BGM・落下物・ギミックはそのまま使える）。強さは `floorEnemy()` で `RUSH_HP`／`rushDmgMul()`（巡目は `scaleLap()`）、ボスを倒したあとは `rushCleared()`。裏ダンジョン（ボスラッシュ k巡目クリアで「裏k」の★1〜★5）は `startDungeon(i,k)` で `RUN.ura={tier:k,lap:k+1}`（解放は `uraTierOpen()`/`uraOpen()`）。素材・レア確率は裏kで (1+0.5k)倍（`uraMul()`／半端は `uraQty()`）
- マルチ（通信でダンジョン攻略）は `Coop`。攻略中の状態は `CO`（ソロは null）。戦闘のコードには `if(CO)` の小さな分かれ道だけを置き、人数の倍率は `CO_HP`、崩しに入る判断は `canBreak()`、倒れたときは `fallen()`。共闘レイドの装備の反映は `raidGear()` と `RAID_REF`、称号は `TITLES`／`addKill()`
- フレンドは `Friend`（セーブの `fid`・`friends`。サーバーなしで端末どうしがやりとりする）。相手から届いた文字は、画面に出す前に `esc()` を通す
- 背景は `drawBG()`（ダンジョンごとに `bgCave` / `bgForest` / `bgCanyon` / `bgIce` / `bgUnder`、動く部分は `drawBGAnim()`）。

## 守ること
- セーブデータ（localStorage のキー `parryHunter_v1`）の互換性を壊さない。形式を変えるときは `migrate()` に変換処理を足す。
- 変更後はブラウザで開いてエラーが出ないか確認する（`node --check` で script 部分の構文チェックもできる）。
- 仕様（数値・ルール・ギミック）を変えたら `docs/仕様メモ.md` も同じ変更で更新する。
- 大きな更新で仕様メモの番号（v16 など）を上げたら、`index.html` の `VERSION`（画面左下の表記）も同じ番号にする。後ろの「.123」（更新の回数）と更新日は GitHub の main から自動で取るので、手で変えなくてよい。
- コミットは小さく、メッセージは「何をしたか」を日本語で一言。例：`ゴルムの攻撃を少し遅くした`
- 動かない状態で main にプッシュしない。大きな変更はブランチ＋プルリクエストで。
