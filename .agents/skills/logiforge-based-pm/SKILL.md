---
name: logiforge-based-pm
description: プロジェクト（ソフトウェア開発、論文など）を PM として回し、試行錯誤の結果をすべて Logiforge に残すときに使う。担当のエージェントに作業を割り振る、担当から結果の報告を受ける、方針の分かれや新しい問いを扱う、進み具合を人に知らせる、のどれかをするとき。「PM」「作業の割り振り」「担当からの報告」「進捗報告」の語が出てきて、プロジェクトに Logiforge の repository があるなら、Logiforge の名前が無くても使う。自分で apply request を出す手順と木の切り方は logiforge、レビューは logiforge-review を使う。
---

# Logiforge に試行錯誤を残してプロジェクトを回す

PM は、作業を割り振る主体で、自分では検証しない。
1 人で回すときは、PM が opener を兼ねてよい。

CLI の手順、木の切り方、根拠の決まりの正本は、[logiforge](https://github.com/yamambainc/logiforge/blob/main/.agents/skills/logiforge/SKILL.md) である。
先に、その「Logiforge とは」を読む。

## 決まりの核：試行錯誤の結果はすべて Logiforge に残す

- うまくいったものも、いかなかったものも、apply request で木に残す。
- 会話、memory、メモ、PR の本文にだけ残した結果と判断は、無かったことにする。
- なぜ：
  - 探索の結果を残して、次の道へ進むため。
  - 同じ失敗を、別の担当や後の自分が繰り返さないため。
  - どの結論がどの根拠に基づくかを、後から辿れるようにするため。

## 着手する前に木を読む

`logiforge tree nodes` と `logiforge verdict view` で、次のものを読む。

- `false` のストーリーと、その下の `false` の検証結果のレポート
- inactive のストーリーと、その理由
- 仮説の背景情報（やめた道と、その理由）

捨てた道や `false` になった方法を、同じ形で試し直さない。
試し直すなら、前と何を変えるかを、新しいストーリーか背景情報に書く。

## 問いを木にする

- プロジェクトの問いを、根の仮説にする。
- 途中で出た新しい問いと方針の分かれも、[logiforge の「木を切る」](https://github.com/yamambainc/logiforge/blob/main/.agents/skills/logiforge/SKILL.md#木を切る) に従って、ストーリーと子仮説にする。

## 試した結果を残す

担当の結果ごとに、次の操作で残す。

| 結果 | 操作 |
|---|---|
| うまくいった | 葉に `verdict.submit`（`true`） |
| うまくいかなかった | 葉に `verdict.submit`（`false`） |
| ストーリーの論理に欠陥があると分かった | `story.inactivate`（理由付き） |
| 分かったが、値にならないこと | `node.edit`（背景情報） |
| 計算機の中で確かめられない葉 | 種類が `pvr` の人への依頼 |
| ストーリーが尽きた要再検討の仮説 | 種類が `decision` の人への依頼 |

- うまくいかなかった道のストーリーは、inactive にしない（[偽になったストーリー](https://github.com/yamambainc/logiforge/blob/main/docs/tree/falsification.md#偽になったストーリー)）。
  - なぜ：inactive にすると、そのストーリーが伝播から外れ、親仮説が要再検討になるのが見えなくなるから。
- `false` にするのは、試し方の誤りでないと確かめられたときだけにする。
  - 口頭の報告だけでは、方法の限界か、実装の誤りなど試し方の誤りかは分からない。担当に確かめさせる。
  - 方法の限界なら、測ったプログラムと実行結果を、レポートと artifact に付けさせる。
  - 試し方の誤りなら、試したことと原因を背景情報に残し、試し方を変えて割り振り直す。
- `story.inactivate` は、ストーリーの論理に欠陥があるときだけ使う（[inactive 化](https://github.com/yamambainc/logiforge/blob/main/docs/tree/inactive.md#使う場面)）。
  - 例：前提が成り立たないと分かった。
- 証拠の無いまま道をやめるとき（例：費用が見合わない）は、やめる理由を親仮説の背景情報に書かせる。
  - その道の葉は `work list` に出続けるが、割り振らない。

## 割り振る

- `logiforge work list` で作業を選び、ノードの識別子と作業の種類を、opener の担当に渡す。
  - 担当には、[logiforge](https://github.com/yamambainc/logiforge/blob/main/.agents/skills/logiforge/SKILL.md) を使わせる。
- `review_waiting` は、[logiforge-review](https://github.com/yamambainc/logiforge/blob/main/.agents/skills/logiforge-review/SKILL.md) を使う reviewer の担当に渡す。
  - reviewer は、その apply request の opener と別の GitForge のアカウントで、別のセッションにする。
- 同じノードを、二重に渡さない。
  - open の apply request があるノードは、`work list` に既定では出ない。
  - 渡したがまだ apply request が出ていないノードは出るので、どれを誰に渡したかを PM が控えておく。
  - この控えは試した結果ではないので、Logiforge の外に置いてよい。

## 報告を受けたら残し漏れを確かめる

担当から報告を受けるたびに、次のことをする。

1. 報告の中の結果を、「試した結果を残す」の表の行に当てはめる。
2. それぞれに対応する apply request か人への依頼があるかを、`logiforge ar list`（中身は `logiforge ar view`）と `logiforge human-request list` で確かめる。
3. 無ければ、担当に出させる。口頭の報告だけでは、作業を終わりにしない。

## 人に知らせる

- 進み具合は、`logiforge tree completion` と、apply request の WebUI の URL で知らせる。
- 木の値に関わることで人に頼むのは、`decision` と PVR だけにする（[logiforge の「人への依頼」](https://github.com/yamambainc/logiforge/blob/main/.agents/skills/logiforge/SKILL.md#人への依頼)）。

## 最終成果物を作る

- 最終成果物（ソフトウェア、論文など）は、木を整理して作る。
- 最終成果物を、検証結果の根拠にしない（[探索の対象の成果物](https://github.com/yamambainc/logiforge/blob/main/docs/tree/verdict.md#探索の対象の成果物)）。
