# No goals: ある Lean 実験室の記録

**[▶ ブラウザで遊ぶ](https://kihara-logic.github.io/math-lean-game/)**

定理証明支援系 Lean による数学の形式化の研究の流れを，小さな研究室の新しいメンバーとして疑似体験するブラウザゲームです．

ある日，AI から「素数が無限にあることを Lean で証明した」という報告が届きます．この報告は信じてよいのでしょうか．定理文を書き，Mathlib を探し，設計図で仕事を分け，AI の報告や SNS の主張を確かめながら，「Lean が何を保証し，何を保証しないか」を学びます．Lean の書き方を覚えるゲームではありません．

## 構成

開幕と八つの実験，終章の，全 44 ステージです．ステージはクリアすると順に開きます．

| | 名前 | 内容 |
|---|---|---|
| 開幕 | AI からの報告 | 届いた報告を信じてよいか，判断を一つ選ぶ |
| 実験 1 | はじめての証明 | 証明の途中の状態（ゴール）を読み，一手ずつ変えていく |
| 実験 2 | 定理文を書く | 紙の上で暗黙だった仮定を定理文に加える．AI が書いた定理文を仕分ける |
| 実験 3 | Mathlib を探す | Mathlib の定理を名前と形で探して組み合わせ，自作の定義を照合する |
| 実験 4 | 道具箱で証明する | rw，simp，ring，linarith などで普通の数学の証明を進める |
| 実験 5 | 小さな研究計画 | Euclid の証明を設計図に分け，sorry で骨格を通してから埋める |
| 実験 6 | 検証者になる | 四つの道具で AI の報告を検証し，誤りを直す |
| 実験 7 | Lean の中をのぞく | カーネル，証明項，独立な検査器から，Lean を信じてよい理由を確かめる |
| 実験 8 | 査読者になる | 正しさ，新しさ，誰が何をしたか，数学的な意義を分けて成果を評価する |
| 終章 | No goals | 物語の結末 |

## 主な特徴

- **直接操作**：札を置いてゴールを変え，定理文を組み立て，報告の誤りを指さします．間違えたときは，置いた場所で理由を示します．
- **数学ノート**：実験を終えると，「Lean を信じてよい理由と，その背後にある数学」を扱う数学ノート（9 本）と，論理学・数学基礎論・型理論の発展ノート（決定可能性，帰納型，不完全性定理，保存拡大の 4 本）が読めます．参考文献も付いています．
- **SNS の主張**：実験を終えるごとに，Lean についての SNS の主張が届きます．Lean を疑いすぎる主張，信じすぎる主張，正しい主張を見分けます．
- **物語**：研究室のチャットと幕間で進む物語があります．
- **Lean の確認**：画面に出る Lean のコードと表示は，Lean 4.37.0-rc1 と Mathlib（2026 年 11 月の版）で確かめた例をもとにしています．遊んでいる間に Lean そのものが動いているわけではありません．
- **言語**：日本語と英語．開くときにブラウザの言語で選び，画面の上のボタンで切り替えられます（`?lang=ja`，`?lang=en` でも選べます）．
- **動きを減らす設定**：OS の「視差効果を減らす」などの設定（prefers-reduced-motion）に合わせて，演出の動きを控えます．

## 遊び方

ブラウザでページを開くだけで遊べます（インストールは不要です）．一つの HTML ファイルなので，`index.html` を保存して開いても遊べます．書体と数式の表示はインターネットから読み込みます．

進み具合は，遊んでいるブラウザの中に保存されます．「この端末について」から消せます．

## さらに学ぶには

このゲームは Lean の書き方を教えるものではありません．Lean で実際に証明を書いてみたくなったら，次の教科書や教材が入口になります．

- 井上亜星『ゼロから始めるLean言語入門――手を動かして学ぶ形式数学ライブラリ開発』（ラムダノート，2025）：日本語の入門書です．自然数と整数を自分で定義し，その性質を Lean で証明しながら，環境の用意から Mathlib の使い方まで学べます．
- 梅崎直也（ZEN 大学）[『はじめての Lean』](https://unaoya.github.io/lean-intro/)：Web で読める日本語の教材です．証明が検査される仕組みを，型と項の基本から順に学べます．
- J. Avigad, P. Massot, [*Mathematics in Lean*](https://leanprover-community.github.io/mathematics_in_lean/)：Lean と Mathlib で数学の証明を書く教科書です．実験 1 の題材（像，和集合，部分集合）は，この教科書の「Sets and Functions」の章でも扱われています．

## 謝辞

- このゲームは，Lean と Mathlib を作り育ててきた多くの方の仕事の上にできています．ステージで使う定理の多くは，Lean と Mathlib にあるものです．
- このゲームを作るきっかけには，井上亜星の教科書『ゼロから始めるLean言語入門』（ラムダノート，2025）や，自然数の理論を Lean で一から作っていくゲーム [*Natural Number Game*](https://adam.math.hhu.de/#/g/leanprover-community/NNG4)（K. Buzzard，J. Eugster ほか）などがありました．
- Lean が証明をどう確かめ，その結果をどう確かめ直せるかの説明は，Lean の公式文書 [*The Lean Language Reference*](https://lean-lang.org/doc/reference/latest/)（とくに ["Validating a Lean Proof"](https://lean-lang.org/doc/reference/latest/ValidatingProofs/)）と，J. Avigad，L. de Moura，S. Kong，S. Ullrich ほかの [*Theorem Proving in Lean 4*](https://lean-lang.org/theorem_proving_in_lean4/) に多くを負っています．
- 「Lean で確かめた」という報告の読み方は，はじめ，K. Buzzard の ["…and the proof is checked in Lean"](https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/)（2026 年 11 月 12 日）の四つの問いをもとに組み立てました．
- 証明を機械で確かめる道具の歴史（7-6）は，J. Harrison，J. Urban，F. Wiedijk の ["History of Interactive Theorem Proving"](https://doi.org/10.1016/B978-0-444-51624-4.50004-6)（2014）をもとにしています．
- 会話と通知で物語を進める演出は，*Orwell*，*Papers, Please*，*Lifeline*，*SIMULACRA 2* の開発者による解説と，開発者への取材記事から学びました．
- 画面の見せ方と数学ノートの書き方は，同じ作者の [*Proof Dungeon*](https://kihara-logic.github.io/proof-dungeon/) を引き継いでいます．

文献の書誌とステージごとの出典は，ゲームの中の「資料室」の「謝辞と主な参考文献」に，数学ノートの文献は各ノートの終わりに載せています．文章の多くは，人間の作者の方針と指示のもとで AI（Claude）が書き，作者の指摘と訂正を受けて何度も書き直したものです．Claude が学習した文章から受けた影響は，すべてを出典としてたどることはできません．出典の漏れに気づかれた方は，[Issues](https://github.com/kihara-logic/math-lean-game/issues) でお知らせください．

## クレジット

制作：木原貴行 and Claude Opus 5.5（Anthropic の AI）

**使っているもの**

- 書体：BIZ UDPゴシック，BIZ UDP明朝，JetBrains Mono，STIX Two Text，英語版は Source Sans 3 も（いずれも SIL Open Font License 1.1．Google Fonts から読み込みます）
- 数式の表示：MathJax 3.2.2（Apache License 2.0．jsDelivr から読み込みます）

物語の研究室，人物，SNS の投稿は架空です．

## ライセンス

このリポジトリの内容（ゲームのコードと，物語，チャットと幕間の台詞，SNS の投稿，数学ノート，各ステージの説明などの文章．日本語版・英語版とも）は，すべて [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) です．

詳しくは [LICENSE](LICENSE) を参照してください．MathJax と書体は，それぞれ元のライセンスに従います．

---

# No goals: Records of a Lean Lab

**[▶ Play in your browser](https://kihara-logic.github.io/math-lean-game/)**

A browser game in which you join a small research lab and experience how mathematics is formalized with the Lean proof assistant.

One day, an AI reports: "I proved in Lean that there are infinitely many primes." Can you trust it? You write theorem statements, search Mathlib, split a proof into a blueprint, and check AI reports and claims on social media, learning what Lean guarantees and what it does not. This is not a game for learning to write Lean.

- **44 stages**: a prologue, eight experiments (first proofs, writing theorem statements, searching Mathlib, proving with the toolbox, a small research project, becoming a verifier, inside Lean, becoming a referee) and a final chapter.
- Direct manipulation: place cards to change the goal, assemble theorem statements, and point out mistakes in reports. Errors are shown where you made them.
- Math notes: 9 notes on why Lean can be trusted and the mathematics behind it, and 4 advanced notes on logic, foundations and type theory (decidability, inductive types, the incompleteness theorems, conservative extensions), with references.
- Claims about Lean on social media to sort out, a story told through the lab chat and interludes, Japanese and English, and support for reduced motion.
- The Lean code and output shown in the game are based on examples checked with Lean 4.37.0-rc1 and Mathlib (November 2026). Lean itself does not run while you play.
- Just open the page in a browser. Progress is saved in your browser. Fonts and math rendering are loaded from the internet.

Further reading: this game does not teach you to write Lean. If you want to start writing proofs in Lean, J. Avigad and P. Massot, [*Mathematics in Lean*](https://leanprover-community.github.io/mathematics_in_lean/), is a good place to begin; the topics of Experiment 1 (images, unions and subsets) are also covered in its chapter "Sets and Functions."

Acknowledgments: this game rests on the work of the many people who have built and maintained Lean and Mathlib. What prompted the game included A. Inoue's textbook *Zero kara hajimeru Lean gengo nyūmon* (An introduction to the Lean language from scratch, in Japanese; Lambda Note, 2025) and the [*Natural Number Game*](https://adam.math.hhu.de/#/g/leanprover-community/NNG4) by K. Buzzard, J. Eugster, and others. The explanations of how Lean checks a proof owe much to [*The Lean Language Reference*](https://lean-lang.org/doc/reference/latest/) (especially ["Validating a Lean Proof"](https://lean-lang.org/doc/reference/latest/ValidatingProofs/)) and to [*Theorem Proving in Lean 4*](https://lean-lang.org/theorem_proving_in_lean4/) by J. Avigad, L. de Moura, S. Kong, S. Ullrich, and others. Our account of how to read a report that something "was checked in Lean" was first built around the four questions in K. Buzzard's ["…and the proof is checked in Lean"](https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/) (November 12, 2026). The history of proof-checking tools (7-6) is based on J. Harrison, J. Urban, and F. Wiedijk, ["History of Interactive Theorem Proving"](https://doi.org/10.1016/B978-0-444-51624-4.50004-6) (2014). The storytelling through chats and notifications draws on developers' accounts of, and interviews about, *Orwell*, *Papers, Please*, *Lifeline*, and *SIMULACRA 2*. The way things are shown on screen and the style of the math notes carry over from [*Proof Dungeon*](https://kihara-logic.github.io/proof-dungeon/) by the same author. Bibliographic details and per-stage sources are in the game's Library, under "Acknowledgments and main references." Much of the text was written by an AI (Claude) under the direction of the human author and rewritten many times in response to the author's comments and corrections. Not every influence from the texts Claude was trained on can be traced to a source. If you notice a missing source, please open an [issue](https://github.com/kihara-logic/math-lean-game/issues).

Created by: Takayuki Kihara and Claude Opus 5.5 (an AI by Anthropic). Fonts: BIZ UDPGothic, BIZ UDPMincho, JetBrains Mono, STIX Two Text and Source Sans 3 (SIL OFL 1.1, via Google Fonts). Math rendering: MathJax 3.2.2 (Apache License 2.0, via jsDelivr). The lab, the characters and the social media posts in the story are fictional.

License: the whole contents of this repository (the game's code and its texts — story, dialogue, social media posts, math notes and stage texts, in both languages) are under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). See [LICENSE](LICENSE) for details. MathJax and the fonts are under their own licenses.
