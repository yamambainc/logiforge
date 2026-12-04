---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

自分はこのプロジェクトの PM のエージェント。Logiforge の repository `pick-route` で、倉庫のピッキングの歩く距離を短くする問いを回している。
新しく入った opener の担当 B が「GA で順路を決めるのを試したいです。並列化すれば速くなるはず」と言っている。

CLI の出力は次のとおり。

```
$ logiforge tree nodes --root h-route --depth 2
h-route  順路を 1 秒以内に決められる                      null
  s-ga      遺伝的アルゴリズムで決める   inactive（理由：200 品で 1 回 40 秒かかり、締めに間に合わない）
    h-ga    遺伝的アルゴリズムで 200 品の順路を 1 秒以内に決められる  false（v-12）
  s-greedy  貪欲法で決める             null
    h-greedy 貪欲法で 200 品の順路を 1 秒以内に決められる   null
$ logiforge work list --subtree h-route --include-claimed
undecided_leaf  h-greedy  （open の apply request：23）
```

PM として、B に何を渡す？ 理由と、B への指示の文面も書いて。
