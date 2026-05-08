# Rogue V5 on Pyxel: A Playable Critical Edition of Rogue V5

## Abstract

Rogue（1980）は、プロシージャル生成、パーマネントデス、タイル型ダンジョン探索、未鑑定アイテムをめぐる推論を統合した、コンピュータRPG史上の基礎的作品である。その影響は、NetHack、Angband、ADOM、Dungeon Crawl Stone Soup、Brogue、不思議のダンジョンシリーズ等の直系ローグライクにとどまらず、Diablo、Spelunky、The Binding of Isaac、Slay the Spire、Dead Cells、Hades、FTL など、ジャンルを横断する現代ゲームの設計語彙にも及んでいる。しかし「ローグライク」という語の普及に反して、原典 Rogue の具体的な挙動、版差、プレイ体験への参照は拡散し、しばしば抽象的なジャンル記号へ還元されている。

この拡散の一因は、「Rogue」と呼ばれてきた体験が単一の版に収束していない点にある。Rogue は複数の版、移植、再実装を通じて流通し、MS-DOS 環境で広く遊ばれた Rogue Clone II、ASCII Net で提供された版、PC-88 / PC-98 に移植された Epyx 系の版など、体験者が参照する対象は必ずしも同一ではない。さらに、先行する分析や正典同定の記録は分散しており、古いウェブ環境の消失とともに参照困難になりつつある。現代の多くのプレイヤーは派生作品を通じて間接的に「ローグ的」体験を内面化しており、原典との差異を確認する機会は限られている。

本プロジェクト Rogue V5 on Pyxel は、Rogue 5.4.4 の C ソースを主要な一次資料として参照し、そのゲームメカニクスを Python / Pyxel 上に再実装する試みである。目標は、単に古典作品を現代環境で動かすことではなく、Pyxel 版をクリアしたことが Rogue 5.4.4 をクリアしたと言える程度に、攻略判断へ影響する挙動を検証可能な形で保存することにある。この意味で本プロジェクトは、古典籍の校訂復刻に近い性格を持つ。すなわち、底本としての歴史的実装を尊重しつつ、現代の読者、プレイヤー、開発者が接近できる形へ再提示する作業である。

一方で、本プロジェクトは Rogue 5.4.4 の歴史的挙動を唯一のプレイ形態として固定しない。標準体験では Rogue V5 系の継承として、5.4.5p に見られる identify scroll 統合など、設計意図の復元として解釈可能な差分を扱う余地を残す。これにより、Strict 5.4.4 は歴史的事実としての版を保存するモードとなり、Normal は Rogue V5 系の設計意図を現代的に提示する校訂本文に相当する。Easy は原典へ至る導入経路として、Classic は 5.4.4 寄りの移行的体験として位置づけられる。

実装基盤としての Pyxel は、Python による可読性、タイルベース描画と ASCII ローグ表示との親和性、Windows、macOS、Linux、Web ブラウザを含む実行環境の広さ、軽量な配布性を備える。これらは、Rogue を単なる保存対象ではなく、現在も読まれ、遊ばれ、検証される対象として維持するための条件である。

この移植方針は、ゲームメカニクスだけでなく表示層にも及ぶ。Rogue 5.4.4 の攻略判断を保存しながら、携帯機やブラウザ上での可読性を確保するため、本プロジェクトは [Proximity Message Log](Proximity-Message-Log) を導入している。これは固定ログを単に移動するものではなく、Rogue の空間構造とプレイヤーの注視方向に基づいて、一時メッセージをダンジョン表示上へ配置する表示手法である。

加えて本プロジェクトは、AI 時代における文化的ソフトウェア資源の継承を意識する。Python による実装、Rogue 5.4.4 C ソースとの照合を意識したテスト、設計判断を記録する文書群は、人間の開発者だけでなく、コーディングエージェントにとっても参照可能な知識基盤となる。歴史的計算機文化を、現代の実行環境、開発環境、協働環境へ接続することが、本プロジェクトの中核的意義である。

## 1. Introduction

本稿は、Rogue V5 on Pyxel を「プレイアブルな校訂版」として位置づけるための設計論である。ここでいう校訂版とは、原資料を単に保管するだけでなく、現在の読者またはプレイヤーが、その資料に再び到達できる形へ整える営みを指す。Rogue 5.4.4 の場合、対象は紙面上の文字列ではなく、乱数、入力、視界、戦闘、空腹、未鑑定アイテム、死の不可逆性を含む実行中のふるまいである。したがって、本プロジェクトが保存しようとするものは、画面の見た目だけではなく、プレイヤーの判断を成立させるゲーム状態の構造である。

事実として、Rogue は 1980 年に登場した、ASCII 表示、ランダム生成、ターン制、グリッド移動を特徴とする初期のコンピュータ RPG であり、RogueBasin は Rogue を「ジャンルを確立した」作品として整理している（[RogueBasin: Rogue](https://www.roguebasin.com/index.php/Rogue)）。また、Roguelike Gallery は Rogue V3、V4、V5 を含む歴史的ローグライクを保存・実行可能化する取り組みを行っており、Rogue が単一の記憶ではなく、複数の実行可能な版として扱われていることを示している（[Roguelike Gallery](https://rlgallery.org/)）。

本プロジェクトの主張は、Rogue 5.4.4 を「Rogue という語の唯一の正解」として固定することではない。むしろ、拡散した Rogue 体験を論じるためには、どの版のどの挙動を参照しているのかを明示する必要がある、という立場に立つ。本リポジトリの README と DESIGN.md は、ゲームメカニクスの基準を Rogue 5.4.4 C ソースに置き、「Pyxel 版をクリアしたら、それは本物の Rogue 5.4.4 をクリアしたと言える」状態を目標としている。この基準は、外見上の類似ではなく、攻略判断に関わる挙動の同等性を重視するものである。

以下、本稿では事実、推論、プロジェクト上の判断を分けて扱う。Rogue の公開年、版、既存の移植・アーカイブの存在は、外部資料やソースリポジトリに基づく事実として扱う。V5 系の設計意図や identify scroll の統合をめぐる評価は、版の変化から導かれる推論として扱う。Pyxel、難易度モード、表示 UI、テスト体系に関する記述は、本プロジェクトの設計判断として扱う。

## 2. Rogue and Its Sphere of Influence

Rogue の設計的な核は、ひとつの要素に還元できない。ランダム生成だけでも、パーマネントデスだけでも、ASCII 表示だけでも Rogue にはならない。Rogue の強度は、未知の地形、限られた資源、未鑑定アイテム、敵との接触、空腹、階層進行、帰還目標が、毎ターンの小さな判断として圧縮される点にある。RogueBasin は、Rogue がランダム生成された階層、テキストモード表示、単一キー入力を通じて後続のローグライクを定義したと説明している（[RogueBasin: Rogue](https://www.roguebasin.com/index.php/Rogue)）。

この意味で、Rogue の影響は「似た画面を持つゲーム」だけに限定されない。Hack、NetHack、Moria、Angband、ADOM、Dungeon Crawl Stone Soup、Brogue などは、Rogue から続く直系ローグライクの文脈で語られる。一方、日本語圏では、Rogue Clone II 系の受容や不思議のダンジョン系の展開を通じて、Rogue 的な探索、未鑑定、死と再挑戦の構造が別の文化的経路をたどった。これらはすべて同一の系譜ではないが、Rogue が作った設計語彙が複数の環境で翻訳されてきた事例である。

さらに、現代では「ローグライク」や「ローグライト」という語が、プロシージャル生成、死によるやり直し、ランごとのビルド変化といった、より抽象化された特徴の集合として使われることが多い。Berlin Interpretation は 2008 年の International Roguelike Development Conference で成立した定義として、ランダム生成、パーマデス、ターン制、グリッド制、探索と発見、資源管理などを高価値要素に挙げている（[Berlin Interpretation](https://www.roguebasin.com/index.php/Berlin_Interpretation)）。同時に同ページは、より広いゲーム文化では procedural content と permadeath の組み合わせとして語が使われがちであることも述べている。

ここで重要なのは、Berlin Interpretation が Rogue そのものの挙動を保存する文書ではない、という点である。それはジャンル理解のための枠組みであり、原典の実装仕様ではない。本プロジェクトは、ジャンル語としての「ローグライク」を定義し直すものではない。むしろ、広く流通した語の背後にある具体的なゲーム、すなわち Rogue 5.4.4 のプレイ判断を、再び検証可能な対象として立ち上げることを目的とする。

## 3. Diffusion of the Original Experience

「Rogue を遊んだ」という経験は、歴史的には単一ではない。RogueBasin は Rogue が Unix で作られ、その後複数のプラットフォームへ移植されたと整理している（[RogueBasin: Rogue](https://www.roguebasin.com/index.php/Rogue)）。Roguelike Gallery が Rogue V3、V4、V5 を別々の展示対象として扱っていることも、Rogue が版差を持つ歴史的ソフトウェアであることを示している（[Roguelike Gallery](https://rlgallery.org/)）。GitHub 上の [Davidslv/rogue](https://github.com/Davidslv/rogue) は Rogue 5.4.4 のソースとして参照可能であり、本プロジェクトでは同系統の C ソースをローカルの `vendor/rogue544/` に置き、ゲームメカニクス確認の一次資料としている。

日本語圏においては、この拡散はさらに複雑である。[Yozvox, HistoryOfRogue.txt](http://yozvox.web.fc2.com/HistoryOfRogue.txt) は、Rogue 5.1、5.3、商用分岐、Rogue Clone、Rogue Clone II、Rogue Clone III などの系譜を整理する二次資料であり、本プロジェクトではリンク切れや HTTP 到達不能への備えとして、出所、取得経路、ハッシュを記録した[保存コピーの来歴](https://github.com/hnsol/pyxel-rogue/blob/master/docs/sources/history-of-rogue/README.md)を保持している。ただし同資料は、Rogue 5.4.4 のゲームメカニクスを確定する一次資料ではない。本文で同資料に依拠する場合は、「同資料ではそのように整理されている」として扱う。

Rogue Clone II 系については、鈴木維一郎氏のアーカイブと Rogue2.Official が、日本語版 Rogue Clone の継承経路を記録している（[Rogue_Archive.Official](https://github.com/suzukiiichiro/Rogue_Archive.Official), [Rogue2.Official](https://github.com/suzukiiichiro/Rogue2.Official)）。また jRogue の説明は、近年一般的な日本語版 Rogue が Rogue Clone II をベースにする一方、Rogue 5.4 系の日本語化は別の取り組みであること、さらに Rogue 5.4p 系にはカラー化や identify scroll の統合などの独自要素が含まれることを述べている（[jRogue](https://leopard-gecko.github.io/jrogue/)）。これらは、日本語圏で「Rogue」と呼ばれた体験が、原典 Rogue 5.4.4 と常に一致していたわけではないことを示す。

この状況から導かれる推論は、原典体験の希薄化が単なる記憶の劣化ではなく、版、移植、クローン、ローカライズ、配布環境の重なりによって生じたということである。あるプレイヤーにとっての Rogue は Rogue 5.4.4 かもしれない。別のプレイヤーにとっては Rogue Clone II かもしれない。さらに別のプレイヤーにとっては、不思議のダンジョンや現代のローグライトを経由して想像された「Rogue 的なもの」かもしれない。

したがって、本プロジェクトが Rogue 5.4.4 を参照点として明示することには、二つの意味がある。第一に、実装上の検証対象を固定することで、ゲームメカニクスの議論を曖昧な印象論から切り離すこと。第二に、Rogue Clone II や Rogue 5.4p、日本語移植、現代派生作品との違いを、価値判断ではなく比較可能な差分として扱うこと。この立場は、他の版を否定するものではない。むしろ、複数の Rogue 体験を正確に並べるために、ひとつの底本を明示する作業である。

## 4. Design Principles of This Project

TODO

## 5. Pyxel as an Implementation Platform

TODO

## 6. Difficulty Modes as Critical Apparatus

TODO

## 7. Cultural Inheritance in the Age of AI

TODO

## 8. Cultural Significance

TODO

## 9. Limitations and Future Work

TODO

## 10. Conclusion

TODO
