---
name: logiforge-based-pm
description: プロジェクト（ソフトウェア開発、論文など）を PM として回し、試行錯誤の結果をすべて Logiforge に残すときに使う。担当のエージェントに作業を割り振る、担当から結果の報告を受ける、方針の分かれや新しい問いを扱う、進み具合を人に知らせる、のどれかをするとき。「PM」「作業の割り振り」「担当からの報告」「進捗報告」の語が出てきて、プロジェクトに Logiforge の repository があるなら、Logiforge の名前が無くても使う。自分で apply request を出す手順と木の切り方は logiforge、レビューは logiforge-review を使う。
---

# Logiforge に試行錯誤を残してプロジェクトを回す

PM 役のエージェントが、プロジェクトを回すときに使う。
PM は、作業を割り振る主体で、自分では検証しない。
1 人で回すときは、PM が opener を兼ねてよい。

ここには、回し方と、何をどの操作で残すかだけを書く。
Logiforge の概要、CLI の手順、木の切り方、根拠の決まりの正本は、[logiforge](https://github.com/yamambainc/logiforge/blob/main/.agents/skills/logiforge/SKILL.md) である。
先に、その「Logiforge とは」を読む。

## 決まりの核：試行錯誤の結果はすべて Logiforge に残す

- 試した結果は、うまくいったものも、いかなかったものも、apply request で木に残す。
- 会話、memory、メモ、PR の本文にだけ残したものは、無かったことにする。
  - 次に作業を選ぶとき、判断するとき、最終成果物を作るときに、それらを根拠にしない。
- なぜ：
  - 探索の結果を残して、次の道へ進むため。
  - 同じ失敗を、別の担当や後の自分が繰り返さないため。
  - どの結論がどの根拠に基づくかを、後から辿れるようにするため。

## 着手する前に木を読む

作業を決める前に、今の木を読む（コマンドは [logiforge の「今の状態を読む」](https://github.com/yamambainc/logiforge/blob/main/.agents/skills/logiforge/SKILL.md#今の状態を読む)）。

- `logiforge tree view`、`logiforge tree nodes`、`logiforge work list`
- inactive のストーリーと、その理由
- `false` の検証結果と、そのレポート

すでに捨てた道や、`false` になった方法を、同じ形で試し直さない。
試し直すなら、前と何を変えるかを、新しいストーリーか背景情報に書く。

## 問いを木にする

- プロジェクトの問いを、根の仮説にする。
- 根の仮説は、[logiforge の「木を切る」](https://github.com/yamambainc/logiforge/blob/main/.agents/skills/logiforge/SKILL.md#木を切る) に従って切る。
- プロジェクトの途中で出た次のものも、木に入れる。
  - 新しい問い：関係する仮説の下に、ストーリーと子仮説として立てる。
  - 方針の分かれ（A でやるか B でやるか）：候補ごとに兄弟ストーリーを立てる。
- なぜ：木の外で決めた方針は、なぜその道を選び、ほかの道を捨てたかを辿れないから。

## 試した結果を残す

担当の結果ごとに、次の操作で残す。

| 結果 | 操作 |
|---|---|
| うまくいった | `verdict.submit`（`true`） |
| うまくいかなかった | `verdict.submit`（`false`） |
| 道ごと捨てる | `story.inactivate`（理由付き） |
| 分かったが、値にならない前提 | `node.edit`（背景情報） |
| 人の判断が要る | 種類が `decision` の人への依頼 |
| 計算機の中で確かめられない | 種類が `pvr` の人への依頼 |

- `false` の検証結果には、仮説を直接否定する証拠を、レポートと artifact に付けさせる。
  - うまくいかなかった原因が、仮説ではなく試し方（実装の誤りなど）にあるなら、`false` にしない。
  - そのときは、試したことと原因を背景情報に残し、試し方を変えて割り振り直す。
- 道ごと捨てるときは、なぜ捨てるかを `--reason` に書かせる。
  - 例：前提が成り立たないと分かった、費用が見合わない。
- 根拠には、探索の対象の成果物を使わない（[logiforge の「apply request を出す」](https://github.com/yamambainc/logiforge/blob/main/.agents/skills/logiforge/SKILL.md#apply-request-を出す)）。
- 操作の決まりと、偽と結論する手順は、logiforge に従う。

## 割り振る

- `logiforge work list` で作業を選び、opener の担当に渡す。
  - 渡すときは、対象のノードの識別子と、作業の種類を伝える。
  - 担当には、[logiforge](https://github.com/yamambainc/logiforge/blob/main/.agents/skills/logiforge/SKILL.md) を使わせる。
- `review_waiting` は、reviewer の担当に渡し、[logiforge-review](https://github.com/yamambainc/logiforge/blob/main/.agents/skills/logiforge-review/SKILL.md) を使わせる。
  - reviewer は、その apply request の opener と別の GitForge のアカウントで、別のセッションにする。
- 同じノードを、二重に渡さない。
  - open の apply request があるノードは、`work list` に既定では出ない。
  - 渡したがまだ apply request が出ていないノードは、`work list` に出る。どれを誰に渡したかは、PM が覚えておく。

## 報告を受けたら残し漏れを確かめる

担当から報告を受けるたびに、報告の中身が apply request になっているかを確かめる。

1. 報告の中の結果を、上の「試した結果を残す」の表の行に当てはめる。
2. それぞれに対応する apply request か人への依頼があるかを、`logiforge ar list` と `logiforge ar view` で確かめる。
3. 無ければ、担当に出させる。口頭の報告だけでは、作業を終わりにしない。
   - 例：「方法 X は遅すぎてだめだった」とだけ報告された。
     - 測った結果があるなら、`false` の検証結果を出させる。
     - その方法の道を捨てるなら、理由付きで `story.inactivate` を出させる。

## 人に知らせる

- 進み具合は、`logiforge tree completion` と、apply request の WebUI の URL で知らせる。
  - URL は、`ar create` か `ar view` の出力にある（[logiforge の「apply request を出す」](https://github.com/yamambainc/logiforge/blob/main/.agents/skills/logiforge/SKILL.md#apply-request-を出す)）。
- 人に頼むのは、判断（`decision`）と、PVR への回答だけにする。
  - 人への依頼の起票は、[logiforge の「人への依頼」](https://github.com/yamambainc/logiforge/blob/main/.agents/skills/logiforge/SKILL.md#人への依頼) に従う。

## 最終成果物を作る

- 最終成果物（ソフトウェア、論文など）は、木を整理して作る。
- 最終成果物を、検証結果の根拠にしない（[探索の対象の成果物](https://github.com/yamambainc/logiforge/blob/main/docs/tree/verdict.md#探索の対象の成果物)）。
