# Editorial Notes

## 基本方針

この wiki は、Rogue V5 on Pyxel の設計意図を読む場所として使う。

## Language Structure

- Top-level topic pages without suffix are language selectors
- Japanese pages use `-ja`
- English pages use `-en`
- Japanese is the source text unless a page says otherwise
- English pages should track the same structure, but do not need to be literal translations

## A Playable Critical Edition

- 文体は学術寄りにする
- 冗談を本文に混ぜない
- 断定する場合は、できるだけ根拠を後から追える形にする
- 中心命題は「Pyxel 版をクリアしたら、Rogue V5 をクリアしたと言える」であり、「Rogue 5.4.4 をクリアしたと言える」に狭めず、「Rogue 全体をクリアした」とも広げすぎない
- Rogue 5.4.4 は、唯一の Rogue V5 ではなく、Rogue V5 の攻略判断を検証可能にするための底本として扱う
- 論理展開は「Rogue 全体では広すぎる」「Rogue 5.4.4 単体では狭すぎる」「検証可能な底本として 5.4.4 を使い、達成単位を Rogue V5 に置く」の順に組む
- Rogue 5.4.4 の挙動は C ソース、プロジェクト方針は DESIGN.md を参照する
- 実装状況は README.md / TODO.md と矛盾させない

## Critical Edition Writing Guidelines

- ユーザーから本文修正の指摘を受けた場合は、単発の置換だけで終わらせず、再発防止できる粒度へ抽象化してこの Editorial Notes に追記する。
- 日本語ページのタイトルは、本文の主題が推察できる日本語タイトルにする。概念名だけで弱い場合は、Rogue V5、Pyxel、移植、設計意図など、読者が内容を判断できる語を入れる。Rogue 5.4.4 を主題に見せすぎない。
- 日本語ページでは、英語タイトルをそのまま主見出しにしない。英語タイトルが必要な場合は副題や対応ページ側で扱う。
- 「事実として」「推論として」などの執筆上の管理ラベルは、原則として本文に出さない。事実、推論、プロジェクト判断の区別は、根拠の置き方、助動詞、文末、出典提示で自然に読めるようにする。
- 明確な事実は、余計な前置きなしに書く。例: 「Rogue は 1980 年に登場した」。
- 推論は、断定を避けつつ、何から導いた推論なのかが本文上で追えるように書く。
- プロジェクト判断は、歴史的事実のように書かず、「本プロジェクトでは」「この実装では」などで主体を明示する。
- 信頼性は、注意書きの宣言ではなく、本文全体で当然のように遂行される調査、出典、言い分けによって成立させる。
- 版や移植の列挙では、重要な直系・商用・受容経路を落とさない。特に Rogue 受容史では、Unix V系、IBM-PC 向け A.I. Design / Epyx 系、ASCII Net、日本語PC向け ASCII / Epyx 系、Rogue Clone 系を混同せず、必要に応じて出典に戻って確認する。

## Proximity Message Log

- 仕様の正本は `DESIGN.md` と実装に置く
- wiki では思想、目的、先行事例との距離を説明する
- 「世界初」は主張しない
- 先行事例が見つかった場合は追記する

## Descend Again

- A Playable Critical Edition と混ぜない
- キャッチーなコピーを許可する
- ただしプロジェクトの実態と矛盾する宣伝はしない

## 更新時の確認

- 難易度名は `Easy / Normal / Classic / Strict 5.4.4`
- 詳細版表記は `Rogue 5.4.4`
- 系統表記は `Rogue V5`
- 「テスト数」など変動する数字は、確認できる場合だけ書く
