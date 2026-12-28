# 他作品の調査（技・魔法・銃・守り・ルーン文字）

戦技・魔法・銃の差別化、守り、ルーン文字を決めるときに調べた、他作品の仕組みの記録。**この資料は調査だけで、決定は書かない**。決まったことは [03](03_controls_and_game_feel.md)・[04](04_combat.md)・[06](06_items_inventory_loot.md) にある。当時の検討案（技ゲージ案など、採らなかったものを含む）は [archive/25_old_waza_proposals.md](archive/25_old_waza_proposals.md) に移した。

## 1. 各ゲームの調査

### 1-1. 一覧

| ゲーム | 技の名前 | 何に紐づくか | 発動条件 | 資源 | 差別化の要点 |
|---|---|---|---|---|---|
| ELDEN RING | 戦技 / 魔法・祈祷 | 戦技＝武器（戦灰で付け替え）/ 魔法＝覚えて記憶スロット | 戦技はその武器を持つ / 魔法は触媒＋能力値 | どちらもFP | 戦技は武器の動きの延長、魔法は触媒と能力値への投資が必要 |
| 仁王2 | 武技 / 忍術・陰陽術 | 武技＝**武器種**のスキルツリー / 術＝別の枠 | 武技はその武器種を持つ / 術は容量内で準備 | 武技は気力 / 術は回数制で社で補充 | 武技は動きを増やす、術は消耗品のように使う補助と攻撃 |
| ウォーロン | 武技 / 五行術 | 武技＝**武器個体**（レア度で1〜2個）/ 術＝武器と無関係 | — | **気勢ゲージ1本**（スタミナと魔法を兼ねる） | 資源が1本なので、守り・武技・術が同じ財布を取り合う |
| ドラゴンズドグマ2 | 武器スキル / コアスキル | **職業と武器種** | その武器種を持つ | スタミナ（コアスキルは消費なし） | 弓は「矢の撃ち方を変える」、魔法職は「詠唱して現象を起こす」。装備できる武器スキルの数が少ない |
| モンハンライズ | 入れ替え技（鉄蟲糸技） | **武器種** | その武器種を持つ | 鉄蟲糸ゲージ | 魔法なし。武器種ごとの動き自体が差別化 |
| Lies of P | フェイブルアーツ / リージョンアーム | アーツ＝武器の刃と柄 / アーム＝左腕の別枠 | アーツはその武器 / アームは装着中 | アーツ＝**攻撃で溜まる**枠 / アーム＝専用の弾 | 武器の技と、腕の道具で資源を分ける |
| Remnant 2 | 武器Mod / アーキタイプスキル | Mod＝銃に付く / スキル＝職業 | Modはその銃 / スキルは装備中の職 | Mod＝**ダメージを与えて溜まる**（武器を替えると空になる）/ スキル＝クールダウン | 撃てば溜まる資源と、時間で戻る資源を分ける |
| Tiny Tina's Wonderlands | 呪文 / アクションスキル | 呪文＝装備品（銃と並ぶ枠）/ スキル＝職業 | 呪文を装備 | 呪文＝**短いクールダウン**（複数回使えるものもある） | 呪文は「単発・溜め・連射・自分中心」の撃ち方で分ける。銃のクリティカルで呪文のクールダウンが戻る職もある（銃と魔法を往復させる） |
| Outriders | スキル | 職業 | — | クールダウン | **威力の計算元を分ける**：銃は火力、スキルと近接は異常パワー |
| Path of Exile 2 | スキルジェム | ジェムは自由に付け替え、ただし**多くは武器種が必要**（弓スキルは弓、槍スキルは槍） | その武器種を持つ | マナ、持続系はスピリット | アタック（武器の性能で伸びる）とスペル（スキル自体の値で伸びる）。クロスボウは特殊弾で撃ち方を変える |
| Hades II | Ω技 | 通常攻撃・特殊攻撃・キャストそれぞれの**長押し版** | 同じボタンを長押し | 共通のマジック | 通常版は無料、強化版だけ共通資源を使う。押し分けだけで技が出る |
| Bloodborne | 銃・秘儀 | 銃＝左手 / 秘儀＝道具 | — | **水銀弾を共有** | 銃と魔法が同じ資源を取り合う |
| BioShock / Dishonored | プラスミド / 能力 | **片手が能力、もう片手が武器** | — | EVE / マナ | 手そのもので役割を分ける |
| テイルズ | 術技（技と術） | キャラクター | — | **TP共通** | 物理の技と魔法の術を1つの呼び名でまとめる |

### 1-2. 出典（Web で確認した範囲）

- Tiny Tina's Wonderlands の呪文（クールダウン、撃ち方の種類）：[公式ゲームガイド：Spellcasting](https://playwonderlands.2k.com/game-guide/about/spellcasting/)、[公式：Spells](https://playwonderlands.2k.com/game-guide/gear-loot/spells/)、[mentalmars](https://mentalmars.com/tiny-tinas-wonderlands/loot/spells/)
- Outriders の火力と異常パワー：[Fextralife：Firepower](https://outriders.wiki.fextralife.com/Firepower)、[GameSkinny](https://www.gameskinny.com/clc1w/outriders-anomaly-power-explained)
- Path of Exile 2 の武器種とスキル：[Maxroll](https://maxroll.gg/poe2/resources/skills-in-path-of-exile-2)、[Mobalytics](https://mobalytics.gg/poe-2/guides/weapons-and-skills-overview)
- Hades II のΩ技とマジック：[Hades Wiki](https://hades.fandom.com/wiki/Gameplay_mechanics/Hades_II)、[Gameleap](https://gameleap.com/articles/hades-2-what-are-omega-moves)
- ウォーロンの気勢と武技：[Windows Central](https://www.windowscentral.com/gaming/wo-long-fallen-dynasty-beginners-combat-guide-spirit-morale-fortitude-and-more)、[GINX](https://ginx.tv/en/wo-long-fallen-dynasty/martial-arts-explained)
- ドラゴンズドグマ2のスキル：[Fextralife：Weapon Skills](https://dragonsdogma2.wiki.fextralife.com/Weapon+Skills)、[Fextralife：Core Skills](https://dragonsdogma2.wiki.fextralife.com/Core+Skills)。装備できる武器スキルの数は資料によって4と6で食い違うため、未確認。
- 仁王2のスキルツリーと陰陽術：[Fextralife：Skills](https://nioh2.wiki.fextralife.com/Skills)、[Fextralife：Onmyo Magic](https://nioh2.wiki.fextralife.com/Onmyo+Magic)
- Lies of P：[Fextralife：Fable Arts](https://liesofp.wiki.fextralife.com/Fable+Arts)、[Samurai Gamers：Legion Arms](https://samurai-gamers.com/lies-of-p/how-to-use-and-modify-legion-arms/)
- Remnant 2 のMod：[Destructoid](https://www.destructoid.com/how-to-get-weapon-mods-in-remnant-2/)、[Fextralife：Skills](https://remnant2.wiki.fextralife.com/Skills)
- ELDEN RING、モンハンライズ、Bloodborne、BioShock、Dishonored、テイルズは一般的な知識による整理で、出典は付けていない。

## 2. 技の設計の軸

調査から、技の設計は次の6つの軸で整理できる（当時の分析。本作の決定は 04 を見る）。

| 軸 | 選択肢 | 例 |
|---|---|---|
| ① 何に紐づくか | 武器個体 / 武器に付け替える部品 / **武器種** / 武器と無関係 | ウォーロン / ELDEN RING / 仁王・PoE2 / Outriders |
| ② どう手に入るか | 武器と一緒に手に入る / 部品として拾う / **覚える（知識）** | ウォーロン / ELDEN RING / 仁王 |
| ③ 資源 | 魔法と共通 / 種類ごとに別 / **攻撃で溜まる** / クールダウン | テイルズ・ウォーロン / 仁王 / Lies of P・Remnant / Wonderlands |
| ④ 威力の計算元 | **武器の性能**から / 技自体の値から | PoE2 のアタック / スペル |
| ⑤ 中身 | 武器の動き・撃ち方を変える / 何もないところから現象を起こす | ドラゴンズドグマ2 の弓 / 魔法 |
| ⑥ 入力 | 専用ボタン / **既存ボタンの長押しや組み合わせ** | ELDEN RING の L2 / Hades II |

## 3. 銃と魔法（超自然の力）が共存するゲームの差別化（2026-12-16 追加調査）

### 3-1. 調査したゲーム

| ゲーム | 種類 | 銃 | 魔法・超常の力 | 差別化の要点 |
|---|---|---|---|---|
| Witchfire | 一人用、ローグライト＋脱出要素 | 弾は有限で、弾切れがよく起きる（レビューの不満点） | 軽い呪文（何度も撃てる、継続火力）と重い呪文（強い・群れの制御、溜まるのが遅い）。クールダウン制。キルで呪文が溜まる効果もある | 魔法は主に**制御と補助**、銃が主な火力。死ぬと出撃中に稼いだ通貨を失う（遺体で回収可） |
| Marathon | PvP 脱出シューター | 拾う・失う | シェル（職）ごとの能力。戦術能力（短いクールダウン）と主能力（長いクールダウン） | 能力は**職に付き、失わない**。武器は拾って失う |
| Tiny Tina's Wonderlands | ルーターシューター | ランダムな銃 | 呪文は装備品の枠で、短いクールダウン | 銃のクリティカルで呪文が戻る職があり、**銃と魔法を往復させる** |
| Outriders | ルーターシューター | 火力（Firepower）で伸びる | スキルは異常パワーで伸びる。クールダウン | **威力の計算元を分ける**。職の効果で「火力が異常パワーの15%上がる」のように橋渡しもする |
| Deadlock | ヒーローシューター | 武器ダメージ | 能力はスピリットダメージ（スピリットパワーで伸びる） | 強化アイテムを**武器・体力・スピリットの3系統**に分ける。「弾の一部がスピリットダメージになる」アイテムで両者を橋渡し |
| Once Human | サバイバル・ルーターシューター | 武器ダメージ | 銃に付く「燃焼」「電撃」などのキーワード効果は、防具の Psi 強度で伸びる | 銃の中に**超常の効果を混ぜ、別の能力値で伸ばす** |
| The First Descendant | ルーターシューター | 武器モジュールで強化 | スキルは **MP とクールダウンの両方**を使う。スキル威力で伸びる | 本作と同じく MP を使う例。ボス戦では銃が主、スキル主体のキャラもいる |
| Destiny 2 | ルーターシューター | 武器を使うと能力のエネルギーが溜まる | グレネード・近接・職能力・スーパー。クールダウン | 開発は「能力が戦闘の中心」と明言。2025年には「武器がビルドで能力を溜める道具になり、存在感が薄い」という批判がある |
| Warframe | ルーターシューター | 武器Modで掛け算的に伸びる | 能力はエネルギーを使い、能力強度で伸びる | 「武器の伸びが能力より大きく、能力の火力が見劣りする」という批判が長く続いている |
| Anthem | ルーターシューター | 通常の射撃はコンボに関わらない | 能力が「準備（凍結・帯電など）」と「起爆」に分かれる | **魔法どうしの組み合わせ**で大ダメージ。銃とは役割が別 |
| Wizard with a Gun | ローグライト、脱出要素あり | 銃そのもの | **魔法が弾になる**（属性の呪文と、効果を加える粉を組み合わせて弾を作る） | 銃と魔法を一体にする極端な例 |
| BioShock / Dishonored | 一人用 | 片手に銃 | もう片手に超能力（EVE／マナ） | **手**で役割を分ける |

### 3-2. 差別化の型

| 型 | 中身 | 例 |
|---|---|---|
| ① 資源を分ける | 銃は有限の弾、魔法はクールダウン（ジャンルの主流）。MP を使う例は少ない | Witchfire、Marathon、Wonderlands、Destiny 2 / The First Descendant（MP＋クールダウン） |
| ② 威力の計算元を分ける | 銃は武器の性能、魔法は別の能力値。ビルドが「銃型」「魔法型」に分かれる | Outriders、Deadlock、Once Human、Warframe |
| ③ 役割を分ける | 魔法は制御・補助・準備、銃は継続火力 | Witchfire、Anthem |
| ④ 往復させる | 銃で戦うと魔法が溜まる | Wonderlands、Destiny 2、Witchfire |
| ⑤ 橋渡しを用意する | 型②で分けたうえで、両方に効く装備や効果を少し作る | Deadlock の「弾の一部がスピリットダメージ」、Outriders の職の効果 |
| ⑥ 一体にする | 魔法を弾として撃つ | Wizard with a Gun、Once Human |
| ⑦ 手で分ける | 片手が銃、片手が魔法 | BioShock、Dishonored、本作の杖 |

### 3-3. 失敗例から言えること

- **片方の伸びが大きいと、もう片方が飾りになる**。Destiny 2 は能力が強すぎて武器が薄くなった、Warframe は武器が強すぎて能力の火力が見劣りした、という批判がある。計算元を分けるなら、**両方の伸び方の上限をそろえ、データで調整できる**ようにする（本作の「数値はデータで調整」と一致）。
- **弾が足りないときの予備として魔法が働く**（Witchfire）。逆に、魔法が弾の完全な代わりになると、弾の管理という脱出シューターの緊張が薄れる。

## 4. 脱出シューターの守り（ガード・回避・盾）の調査（2026-12-17）

| ゲーム | 回避 | ガード・盾 | 要点 |
|---|---|---|---|
| ARC Raiders | 回避ロールあり。スタミナを使い、無敵は一瞬だけ。ダッシュ中のロールは速く遠いが、スタミナを多く使う | 一般的なガードはない。「シールド」は手に持つ盾ではなく、体力の手前でダメージを減らす防御の層（回復はバッテリー） | 守りは回避・遮蔽・防御の層。近接は弱めで、弱った敵へのとどめ向き |
| Dark and Darker | — | **盾を持てる職だけ**がガードできる。押している間構え、向きを自分で合わせる。正面でも完全には防げない。パリィは一部の武器だけ | ガードは「盾という装備」の機能 |
| Marathon | — | 職（Destroyer）の能力で前方にバリケードを張る。張っている間と、攻撃を受けるたびにエネルギーが減る | ガードは「能力」で、資源を消費する |
| Escape from Tarkov | — | 一般的なガードはない。守りは防具（部位ごとの防護） | 守りは装備の層 |

出典：[ARC Raiders Wiki：Dodge Roll](https://arcraiders.wiki/wiki/Dodge_Roll)、[All Things How：ARC Raiders の回避](https://allthings.how/arc-raiders-pc-dodge-roll-controls-keybinds-and-timing-tips)、[Pro Game Guides：Dark and Darker の防御](https://progameguides.com/dark-and-darker/how-to-block-in-dark-and-darker/)、[Insider Gaming：Marathon の全シェル](https://insider-gaming.com/every-runner-shell-in-marathon-all-abilities-explained/)、[Mobalytics：Destroyer](https://mobalytics.gg/marathon/runners/destroyer)。Hunt: Showdown 1896 と Zero Sievert は今回の検索では確認できなかった。

**傾向**：脱出シューターでは、**誰でも使える一般的なガードはほぼない**。守りは「回避（スタミナを使い、無敵は一瞬）」「遮蔽」「防具やシールドのような防御の層」が基本。ガードがある場合は、**盾という装備**か、**資源を使う能力**に限られる。

## 5. ウィッチャー3のルーン文字の調査（2026-12-19）

本作のルーン文字のモデル。

### 5-1. 仕組み

| 項目 | 内容 |
|---|---|
| 付ける場所 | 武器には**ルーンストーン**、防具には**グリフ**を、装備のソケットに付ける |
| ソケットの数 | 装備ごとに0〜3つ（装備によって決まっている） |
| 入手 | 怪物の巣などで拾う、商人から買う、鍛冶屋で作る（設計図と素材） |
| 外す・戻す | 古い装備を売らずに**解体すると取り戻せる** |
| 段階 | 各ルーンストーンに弱・中・強の3段階（効果は 2%・3%・5% のように伸びる） |
| ルーンワード（拡張 Hearts of Stone） | ルーン職人に**決まった組み合わせのルーンとお金**を払って武器に付与する、より強い特別な効果。**ソケットをすべて埋め**、すでに付いていたルーンは消える。ソケットの数で付けられるルーンワードの段階が決まる |

### 5-2. 武器のルーンストーンの効果

| 名前 | 効果 |
|---|---|
| Dazhbog | 当てると燃やす確率 |
| Devana | 出血させる確率 |
| Morana | 毒にする確率 |
| Zoria | 凍らせる確率 |
| Triglav | 気絶させる確率 |
| Stribog | よろめかせる確率 |
| Svarog | 鎧貫通（固定値 +10・+20・+30） |
| Chernobog | 攻撃力（資料によってはダメージ反射） |
| Perun | アドレナリンの溜まり方 |
| Veles | 印（魔法）の強さ |

### 5-3. 傾向

- 効果は**ほとんどが小さな数値の上乗せ**（状態異常の確率、攻撃力、貫通）。武器の動きは変えない。
- 種類は少なく（武器用10種）、**同じ種類を重ねて強める**のが基本の遊び方。
- 「**魔法の強さ**」「**資源の溜まり方**」のように、武器の外の仕組みを伸ばすルーンもある。武器と魔法をつなぐ役。
- 変わった効果は**ルーンワード**（組み合わせ・高コスト・ソケット全部）に寄せている。

出典：[Fextralife：Runestones](https://thewitcher3.wiki.fextralife.com/Runestones)、[Fextralife：Upgrades](https://thewitcher3.wiki.fextralife.com/Upgrades)、[Gamestegy：Runes & Glyphs](https://gamestegy.com/witcher-3/wiki/runes-and-glyphs)、[GameSkinny：ルーンストーンの手引き](https://www.gameskinny.com/sj16v/the-witcher-3-wild-hunt-guide-to-runestones-runestone-diagrams-and-crafting)、[Gosunoob：ルーンワードとグリフワード](https://www.gosunoob.com/witcher-3/runeword-glyphword-enchantments-guide/)、[Gamepressure：ルーン職人](https://www.gamepressure.com/thewitcher3/runewright/z17d2d)。Chernobog の効果は資料によって食い違う。

## 6. ELDEN RING NIGHTREIGN の遺物の色（2026-12-19）

- 遺物は赤・青・黄・緑の4色。効果は拾ったときにランダムで決まる。
- 遺物を付ける「器」は、色付きの枠を3つ持ち、同じ色の遺物だけが付く。
- **器はキャラクター（クラス）ごとに違う**。最初の器はクラスごとに色の並びが決まっていて（例：ワイルダーは赤・赤・青）、ほかの器は買って入れ替えられる。
- 色の仕組みの狙いについて、開発者の公式な説明は見つからなかった。攻略サイトでは「ビルドを組むときに戦略の要素を足すための制限」「器の枠の並びが、すべての遺物選びを形作る」と説明されている。
- 見えること：色は効果の分類とは対応していない。**クラスごとの器の違い**と、**ランダムな遺物を何度も周回して集める**ことを前提にした制限になっている。

出典：[Maxroll：Relics & Vessels](https://maxroll.gg/elden-ring-nightreign/guides/relics-vessels-guide)、[ELDEN RING Wiki（wiki.gg）：Relics](https://eldenring.wiki.gg/wiki/Nightreign:Relics)、[ItemLevel：What are relics](https://itemlevel.net/what-are-relics-in-elden-ring-nightreign/)、[The Escapist：Relics explained](https://www.escapistmagazine.com/elden-ring-nightreign-relics-explained/)
