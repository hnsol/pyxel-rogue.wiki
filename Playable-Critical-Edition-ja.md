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

TODO

## 2. Rogue and Its Sphere of Influence

TODO

## 3. Diffusion of the Original Experience

TODO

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
