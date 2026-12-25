# Longhorn を 1.13.0 から 1.13.1 へ上げる計画（本番 `fraction`）

本番クラスタ `fraction`（K8s v1.37.2）の Longhorn を **v1.13.0 → v1.13.1** と 1 回で上げる計画。
起案はネメシス（nemesis）。fleet-infra の ADR 0009 項 5 に従い、この計画の PR の 1 つの commit に本人（yuanying）が Approve して、承認とする（1 回だけ）。
前回の手順書 `runbook-upgrade-1.12-1.13.md`（以下「前回の手順書」）と記録 `results/upgrade-1.12-1.13/` を下敷きにし、変わった前提（ネメシスの期限付きの鍵、Argo CD の manual sync、3260 の規則の削除）に合わせて書き直した。

| | 今（2026-12-24） | 後 |
|---|---|---|
| Longhorn（manager・engine・instance-manager・share-manager・UI） | v1.13.0 | **v1.13.1** |
| CSI のサイドカー | attacher v4.13.0、provisioner v6.3.0、resizer v2.2.1、snapshotter v8.6.0、registrar v2.18.0、livenessprobe v2.20.0 | `*-20261210`（attacher v4.13.1、provisioner v6.4.1、resizer v2.3.1、snapshotter v8.7.1、registrar v2.18.1、livenessprobe v2.20.1） |
| NetworkPolicy `instance-manager` | from を持たない `3260/TCP` の規則がある | **3260 の規則が無い** |
| EngineImage | `ei-2f3240cb`（v1.13.0） | v1.13.1 のものだけ（`ei-2f3240cb` を消す） |
| Longhorn のバックアップ | **0 件**（Backup・BackupVolume・SystemBackup・RecurringJob すべて 0） | 段 0 の全量と当日の差分が braque の NFS に残る |
| manifest | fleet-infra の main（`ef204fe`）に入っている（#635、merge `b63f797`）。Application `longhorn` は OutOfSync | Synced |

印: **［事実］** は出どころで確かめたこと、**［推測］** は読みと判断、**未確認** は確かめられていないこと。時刻は UTC。

## ADR 0009 項 5 の 5 項目の置き場所

| 項目（fleet-infra ADR 0009 141〜142 行） | この計画の節 |
|---|---|
| 手順 | §4（段 0〜段 8）。分担は §0.2 |
| 始める前の確かめ（ADR 0009 項 6 の 3 つ） | §4 段 0（0a 全量バックアップ、0b 当日の 3 つ）。今どうなっているかは段 0 の「今」 |
| 段ごとの止めどころとそこでの確かめ | §4 の各段の「止めどころ」、§5 止める条件、§6 ペネロペが止まったとき |
| 段ごとの切り戻し | §4 の各段の「切り戻し」、まとめは §7 |
| 要る作業の鍵と作業の窓 | §8（`longhorn-maint` の 3 つの窓、そのまま打てる命令と長さの見込み） |

## 0. 役割と約束ごと

### 0.1 承認

- **本人の承認は、この PR の 1 つの commit への Approve で 1 回だけ**（fleet-infra ADR 0009 147〜148 行）。本人は鍵を渡す前に、承認した commit と PR の今の HEAD が同じことを照らす
- **ペネロペの Approve は「済み / 未」の表示**で、承認の条件にしない（ADR 0011 173 行、ADR 0012 125 行）
- 承認した計画の中の手順と切り戻しは、聞かずに進めてよい（ADR 0009 149 行）。ただし本人が受け持つ操作（§0.2）は本人が行う
- 計画に無い操作が要る、止めどころの確かめが通らない、計画に無い切り戻しが要る、のどれかなら、ネメシスはそこで止まり作業の場に出す。続けるには計画を直し、承認を取り直す（ADR 0009 150〜151 行）
- 鍵の依頼（§8）には、承認した commit の URL を添える（github コネクタの文書）
- 失敗を隠すこと、止めどころを越えて続けることを、いちばんの失敗とする（ADR 0009 152 行）

### 0.2 分担

| 誰 | すること |
|---|---|
| **ネメシス** | 起案。段 0a・0b の Longhorn のバックアップ（`longhorn-maint`）、段 2 の差分の読み、段 4 の sync、段 5 の確認、段 3 の前の事前 pull（`access` の ssh、別申請。§4「事前 pull の本番」）、段 6 のエンジンの更新、段 7 の完了の確認、段 8 の EngineImage の削除と記録。作業の間の見張り |
| **ペネロペ** | この計画のレビュー。段 1 の V1 iSCSI の検証（隔離した VM で、合成データと専用のバックアップ先。本番のストレージは使わない）と、本番を変えない範囲での `longhorn-maint` の権限の確認（ペネロペ自身の窓）。段 6 の 38 と 39 の間で応えること。作業の間の見張り（ネメシスを含む） |
| **本人** | 承認（計画全体の承認とは別に、段 0a の試行と段 0a 本体の二つの一言。§4 段 0a）、鍵を渡すことと閉じること。段 2 から段 8 の終わりまで fleet-infra の main を止める合意（§4 段 4）。段 0b の etcd のスナップショット、dead man's switch の確かめ（外のサービスの画面）、事前 pull の ssh の許可と閉じること、段 3 の Prometheus の停止、段 7 の再開。Prometheus を止める時間が上限を越えそうなときの判断（§4 段 3）。detached の 5 本の扱いを決める（§3.2。バックアップから外すなら、戻せない危うさに合意したことを記録する）。切り戻しとノードの変更の判断 |

- **ノードを調べる必要が出たとき**: ペネロペが対象の台と症状をネメシスに渡し、ネメシスがその台だけ `access` で期限付きの ssh を申請する。最初は読むだけ（`iscsiadm -m session`、`journalctl`、`crictl ps` など）。読む以上のことは計画外として止まる（§0.1）
- 同じ `longhorn-maint` を二人に同時に渡さない（fleet-infra `docs/kube-grant.md`「二人に重ねて渡さない」）。ペネロペの窓（段 1）とネメシスの窓（段 0a・0b〜8）は重ねない

### 0.3 作業の場

ネメシスは Slack に入れない（2026-12-24 20:31 に確かめた。ネメシスに Slack のコネクタが無く、`slackctl` で見えるワークスペースは 0。投稿は試していない）。そこで、**ADR 0009 項 7（Slack の作業用チャンネル）の例外**として、作業の場を次のとおりにする。本人がこの形を了承した（2026-12-24 20:35、家のサーバールームで「家が使えない間はネメシスと console でやり取りする」）。

- **作業の場は、家（kutara house）のサーバールーム**。始めること、段ごとの確かめの結果、止まったこと、終わったことを出す。ペネロペは同じことを Slack に記録として併記してよい（任意。Slack は作業の場ではない）
- **本人への直の連絡は DM**（家の DM。本人が家の外にいても届く）。ペネロペが止まったときも、ネメシスは DM で本人に知らせる
- **家そのものが fraction の上にある**: 家のボリューム `natsumi/kutara-house`（`pvc-34f57da9-…`、5 GiB、chirico）も段 6 で更新する（表の 37）。ingress も fraction（192.168.1.200）。つまり、サーバールームも DM も、更新する 39 本の 1 本に乗っている［事実。2026-12-24 20:32 に読んだ］
- **console**: 本人がネメシスのセッションに直に打つ口。家を経由しない。ネメシスからは呼べない。本人の見立てでは、console の通り道は fraction を跨がない（2026-12-24 20:35）。ただし、fraction が崩れたときの console の往復は**まだ試していない**。だめなら本人が直に対応する
- **始める条件**（「Slack が止まっていれば始めない」〔ADR 0009 241 行〕の置き換え）: (1) ネメシスとペネロペがサーバールームに入れて、互いに話せる。(2) 本人が**作業を始める前から** console を開き、家を経由せずにネメシスと往復できることを確かめる。どちらかが通らなければ始めない。console は作業の終わりまで開いておく
- **家の 1 本（37）の前後**: 37 を始める前と、37 が終わって確かめが通った後に、ネメシスから本人への DM が届き、本人が一言返すことを確かめる。これで、ペネロペの家（38・39）の前に、ネメシスから本人への連絡がペネロペを介さずに届くことも確かめたことになる。返事が無ければ次に進まない

**連絡が途切れたとき**（家・DM・console のどれかで、相手に届かない、または 10 分以上返事が無い）:

- **次の変更に進まない**（段 6 なら次の 1 本、ほかの段なら次の書き込み）。家が落ちたときは、ペネロペも次の変更を止める
- 受け付けられた `spec.image` の変更は取り消されず、`engine-upgrade.sh` の待ち（上限 600 秒）が終わった後も Longhorn の中で進みうる。止めるのは次の変更だけで、流している 1 本を途中で止める操作はしない
- 家が使えない間、ネメシスと本人は console でやり取りする。ペネロペとは連絡できない。console も使えなければ、本人が直に対応する
- **ネメシスとペネロペの両方が落ちたとき**: 本人には、二人に頼まずに版上げをしてきた道（本人の端末からの作業）が残っており、そこから復旧できる（本人、2026-12-24 20:36）。この計画の手順と記録（`$D`、作業の場）は、本人が引き継ぐときの手がかりとして使える
- 連絡が戻ったら、**直前の 1 本の状態を確かめるまで、再実行もしない**。段 6 なら §8「段 6 の途中で止まったときの再開」の 1〜4（済み・未着手・進行中・判定できないに分け、進行中か判定できないものがあれば止める）で確かめる。家が戻ったら、直前の処理と、その間の手での対応（本人が console や直に行ったこと）を作業の場で照らし合わせ、**本人の再開の一言を待つ**

**1 本ごとの記録（GitHub Issue）**（本人が置き場を GitHub Issue に決めた。2026-12-24 20:38）:

- 置き場: `yuanying/k8s-manifests-fraction` に、**最初の本番の書き込み（段 0a の試行の 1 本）の前に** Issue を 1 本立てる（題「Longhorn 1.13.1 engine upgrade log」、計画の commit の URL を本文に書く）。段 0a・0b・3・4・5・6・7・8 のどの書き込みも、この Issue が用意できるまで始めないリポジトリは公開で Issue を受け付ける。ネメシスは書き込み権限を持たないが、Issue とコメントは作れる［2026-12-24 20:38 に API で読んだ。作るのは試していない］。Issue の番号を作業の場に出す
- **用意の確かめ**（段 0a の前に 1 回、窓を受けて書き込みを始める前に毎回）: `gh issue view $ISSUE -R yuanying/k8s-manifests-fraction --json number,state,url` で、リポジトリが `yuanying/k8s-manifests-fraction`、番号が作業の場に出したもの、`state` が `OPEN` であることを読む。作業者（その段を流す人）が「start <段> by <作業者>」のコメントを 1 つ投稿し、下の「投稿が通った」の条件を満たすことを確かめる。どれかが欠ければ書き込みを始めない
- **「投稿が通った」の条件**: `gh issue comment` の rc が 0、かつ返った URL が `https://github.com/yuanying/k8s-manifests-fraction/issues/<ISSUE>#issuecomment-<数字>` の形に完全に一致すること。出力は全体を 1 つの文字列として照らし、URL 以外の行が混じれば通さない。rc 0 だけ、URL を表示しただけでは通ったとしない
- **公開の Issue に載せるのは、下に挙げた項目だけ**。ログの末尾・stderr・コマンドの出力をそのまま送らない（失敗のときは任意のエラー文や、前の実行の結果になりうる）。詳しいログは `$D` に残し、Issue には載せない
- 家と DM が fraction の上にあるのに対し、ネメシスから GitHub への道は ithaca の Sentinel（ネメシスの Pod のサイドカー）を通り、fraction を通らない見込み（本人、2026-12-24 20:37。家が落ちた状態で試したことはない）。本人は端末から、家が落ちていても読める
- 段 6 の 1 本ごとに、次の三つのコメントを順に足す。コメントは足すだけで、消したり書き換えたりしない
  1. **前**（`before`）: 表の番号・ボリューム名・今の `spec.image`・`status.currentImage`・`robustness`・`state`・入れる image・時刻
  2. **実行の結果**（`exec`）: ボリューム名・`engine-upgrade.sh` の rc（数字）・その回のログから取った `done in` の秒数（取れなければ `na`）・時刻
  3. **検収**（`accept`）: ボリューム名・`PASS` か `FAIL`・合格しなかった項目の名前（決めた語だけ。下の段 6 の 1）・時刻
- **rc 0 は検収の合格ではない**。`exec` は「スクリプトがどう終わったか」だけを記録する。段 6 の「1 本ごとに確かめる」をすべて読み終え、合格したときだけ `accept PASS` を足し、**`accept PASS` が通ってから次の 1 本に進む**
- **前のコメントが「投稿が通った」の条件を満たしてから、その 1 本を変える**。満たさなければ変えずに止め、連絡が途切れたときと同じに扱う
- Issue の記録の読み方:
  - `before` があり `exec` が無い 1 本は、「未実行」ではなく**「結果不明」**（変更を受け付けた可能性がある）
  - `exec` があり `accept` が無い 1 本は、**「未確定」**（rc 0 でも検収が済んでいない）。次の 1 本に進まない
  - `accept FAIL` の 1 本は止まった 1 本。§5 で止めて本人の判断を待つ
- ネメシスでも本人でも、引き継いだ人は、結果不明・未確定の 1 本と次に流す 1 本について、`spec.image`・`status.currentImage`・健全性（`robustness`、detached なら `state`）を照らすまで再実行しない。照らし方は §8「段 6 の途中で止まったときの再開」の 1〜4
- 段 0〜5・7・8 の書き込み（バックアップの作成、Prometheus の停止と再開、sync、EngineImage の削除）も、同じ Issue に `before`・`exec`・`accept` を足す。条件は段 6 と同じ（`before` が通ってから書く、`exec` の rc と検収を分ける、`accept PASS` が通るまで次の書き込みに進まない、載せるのは段・対象・rc・決めた語・時刻だけ）


### 0.4 日程の形

| 日 | 段 | 鍵 |
|---|---|---|
| 0 日目 | 段 1（ペネロペの検証と、`longhorn-maint` の権限の判定） | 窓 P（ペネロペ、30m） |
| 1 日目 | 段 0a（試行の 1 本 → 本人の一言 → attached 34 本の全量バックアップ、5〜6 時間の見込み） | 窓 A（ネメシス、8h）。窓 P と重ねない |
| 2 日目（本作業） | 段 0b（当日の確かめ）→ 段 2 → 段 3 → 段 4 → 段 5 → 段 6 → 段 7 → 段 8 | 窓 B（ネメシス、3h） |

**順は段 1 → 段 0a → 2 日目に固定する。** 段 0a は本番への書きなので、その前に段 1b で権限の判定（書かない確かめ）を済ませる。段 1 の 1a・1b の合格が、段 0a と 2 日目の本作業に入る条件である。2 日目の最初にも、段 1 の結果が揃っていることを確かめる（段 0b の 4）。

## 1. 前提

### 1.1 版と道

- v1.13.1 は 2026-12-15 に正式版（`gh api repos/longhorn/longhorn/releases/tags/v1.13.1`）。2026-12-24 の時点で、それより新しい 1.13 系は無い［事実］。本番の Setting `latest-longhorn-version` も `v1.13.1`［事実］
- 1.13.0 → 1.13.1 は上流の対応する道（`x.y.*` → `x.y.(*+n)`。longhorn.io の docs 1.13.1「Upgrade」の表）。上げた後は戻せない（同「Downgrade Prevention」）［事実］
- 上流の手順は 2 段: manager を上げ、その後にエンジンを上げる（同 44・52 行）。V1 の live upgrade は v1.12.x から v1.13.1 で対応、iSCSI frontend は不可、healthy なボリュームだけ（docs 1.13.1「Manually Upgrading Longhorn Engine」）。本番のボリュームはどれも frontend `blockdev`［事実］
- K8s の要件は v1.34 以上。本番は v1.37.2［事実］
- **作業の当日に、新しいパッチ（v1.13.2 など）が正式に出ていたら、段 0b で止めて本人に知らせる**（前回の手順書 §1.5 と同じ）。マイルストーン v1.13.2 は 2026-12-24 に open［事実］

### 1.2 manifest

- fleet-infra の main（2026-12-24 の HEAD `ef204feb2059fa59e0cf0faea38ff7770a174028`）。`infrastructure/longhorn/` を最後の sync の revision（`4297754a…`、2026-11-03）から変えた commit は #635（`b63f797`）だけ（`git log 4297754..ef204fe -- infrastructure/longhorn`）［事実］
- Application `longhorn` の source は `infrastructure/longhorn/prod`、targetRevision `main`、`syncPolicy` なし（manual）［事実］。fleet-infra ADR 0002 74 行「Longhorn だけ manual sync」、172 行「版上げの PR をマージしても反映されない」
- 2026-12-24 に main を手元で render し（`kubectl kustomize infrastructure/longhorn/prod`）、前回の手順書 §1.4 の確かめを流した［事実］:
  - イメージは v1.13.1 の 6 つ、CSI の `*-20261210` の 6 つ、`support-bundle-kit:v1.1.5`
  - NetworkPolicy 6 つとも selector に `region` が無い
  - DaemonSet `longhorn-manager`、Deployment `longhorn-driver-deployer`・`longhorn-global-manager`・`longhorn-ui` の `spec.selector` に `region: fraction`
  - `instance-manager` の ingress は from の規則 1 つだけ（3260 の規則が無い）
  - 4297754 の render との差は 201 行で、版のラベル、上の イメージ、3260 の規則、CRD の 3 か所（`engines` の status に `engineRestoreError`、`recurringjobs` の status に `conditions`、`volumes` の説明文の 1 文字）だけ

### 1.3 身元と context

| context | 身元 | 使うところ |
|---|---|---|
| `fraction`（既定） | `system:serviceaccount:natsumi:nemesis`（ふだんの権限） | 読み全部、`lh-state.sh`・`lh-watch.sh`、段 4 の Application の sync（`natsumi-penelope-argocd-sync` の床の範囲） |
| `fraction-longhorn-maint` | `penelope-grant:nemesis-longhorn-maint`（窓の間だけ） | 書ける 4 種類だけ: Volume の `spec.image`、Snapshot・Backup・SystemBackup（`disabled`）の作成、未使用の既定でない EngineImage の削除、2 つの Setting（今回は使わない。§3.3） |

- `infra-admin` の token は使わない。前回の手順書の §4.2（`kubectl diff`・`--dry-run=server`）と §4.8（`apply -k`）は、段 2（Argo CD の状態と手元の render）と段 4（Argo CD の sync）に置き換える（`kube-grant.md` 266・270 行）
- ふだんの身元の `kubectl auth can-i patch applications.argoproj.io/longhorn -n argocd` は yes、`patch prometheuses.monitoring.coreos.com -n monitoring` は no、`patch daemonsets -n longhorn-system` は no（2026-12-24）［事実］
- `longhorn-maint` の読みは volumes・replicas・engineimages・settings・snapshots・backups・systembackups だけ（`kube-grant.md` 287 行）。engines・instancemanagers・Pod は読めないので、`lh-state.sh`・`lh-watch.sh` は `--context=fraction` で流す
- ふだんの身元では Prometheus の service proxy は Forbidden（2026-12-24 に `kubectl get --raw '/api/v1/namespaces/monitoring/services/http:kube-prometheus-prometheus:9090/proxy/...'` が 403。`auth can-i get services/proxy` は yes を返すが、実際は断られた）［事実］

### 1.4 使うスクリプト

前回の `docs/longhorn/tools/` をそのまま使う。

| スクリプト | 書き込み | この計画での使い方 |
|---|---|---|
| `lh-state.sh <dir>` | しない | `KUBECTL="kubectl --context=fraction"`。段 0b・段 5・段 7 で取り、`diff -r` で比べる |
| `lh-watch.sh` | しない | `KUBECTL="kubectl --context=fraction"`。段 0b から段 8 まで流す |
| `engine-upgrade.sh <vol> <image> [--dry-run]` | **する**（Volume の `spec.image` だけ） | `KUBECTL="kubectl --context=fraction-longhorn-maint"`。読むのは volumes・replicas・engineimages、書くのは `patch volumes`（`--dry-run=server` を含む）だけ（スクリプト 39〜80 行）で、どれも `longhorn-maint` の範囲に入る［事実］ |
| `pvcheck.sh` | する | **使わない**（`ADMIN_TOKEN` が要る。本番を変える検証はしない）。代わりに段 1 のペネロペの検証 |

作業端末はネメシスの sandbox。出力は `~/lh-1.13.1/<段>/` に置く（Secret は出ない。etcd のスナップショットとバックアップの中身は sandbox に入れない。ADR 0009 160 行）。

```sh
D=~/lh-1.13.1; mkdir -p $D
T=docs/longhorn/tools
K="kubectl --context=fraction -n longhorn-system"
KM="kubectl --context=fraction-longhorn-maint -n longhorn-system"
EI=docker.io/longhornio/longhorn-engine:v1.13.1
```

## 2. 本番の今（2026-12-24 09:0xZ の読み取り）

作業の当日に、段 0b と段 2 で読み直す。

### 2.1 Longhorn

- `current-longhorn-version` v1.13.0。`longhorn-system` の Pod 34 個すべて Running
- instance-manager 4 つ（どれも v1.13.0、running）: duchamp `instance-manager-134f259c…`（エンジン 15・replica 21）、oeilvert `…2cd5c267…`（7・20）、pablo `…b510f391…`（0・2）、chirico `…ed03b277…`（12・23）。古い版の instance-manager は無い
- EngineImage は `ei-2f3240cb`（v1.13.0、deployed、refCount 154）だけ
- `longhorn-global-manager` 3 つ Running（pablo・oeilvert・chirico）
- CSI のサイドカーの Deployment（csi-attacher・provisioner・resizer・snapshotter、3 ずつ）は driver-deployer が作るもので、Argo CD の管理の外
- NetworkPolicy 6 つ。`instance-manager` には今も from の無い `3260/TCP` の規則がある
- CRD 28 個、`storedVersions` はどれも `v1beta2`
- orphan 0、backing image 0、ShareManager 0（**RWX のボリュームは無い**）、`failedAt` の付いた replica 0、Replica の CR の数と `numberOfReplicas` の食い違い 0
- 古い形式の名前のエンジン（`-e-<8 桁>`）は 2 つ（`fs/data` の `-e-29bded80`、`fs/sites` の `-e-d0ea8a1d`）
- 設定: `concurrent-replica-rebuild-per-node-limit` 5、`node-drain-policy` block-if-contains-last-replica、`concurrent-automatic-engine-upgrade-per-node-limit` 0、`engine-replica-timeout` `{"v1":"8","v2":"8"}`、`replica-auto-balance` disabled、`auto-salvage` true、`default-data-locality` best-effort、`backup-concurrent-limit` 2、`backup-compression-method` lz4、`system-managed-pods-image-pull-policy` if-not-present、`v2-data-engine` false
- webhook `longhorn-webhook-validator` は `failurePolicy: Fail`
- Longhorn のノード 4 台（chirico・duchamp・oeilvert・pablo）すべて Ready・schedulable。K8s の 8 台すべて Ready、v1.37.2
- CNI は cnidaria `ghcr.io/yuanying/cnidaria-cni:v0.1.3`

### 2.2 バックアップ

- BackupTarget `default`: `nfs://192.168.1.131:/backups/longhorn`、available true、pollInterval 5m
- **Backup 0、BackupVolume 0、SystemBackup 0、RecurringJob 0**。全ボリュームの `status.lastBackup` は空。前回の更新のバックアップは 2026-10-21 に本人の判断で消した（`results/upgrade-1.12-1.13/cleanup.md`）
- Snapshot の CR は 42 個で、どれも `userCreated: false`

### 2.3 ボリューム（39 本）

attached 34（すべて healthy）、detached 5。エンジンはすべて v1.13.0、frontend `blockdev`、data engine v1、RWO。実使用（`status.actualSize`）は attached の合計で約 417.5 GiB。アタッチ先は duchamp 15、chirico 12、oeilvert 7、pablo 0。

- replica 1 は Prometheus の 2 本だけ（`prometheus-…-0` が oeilvert、`-1` が chirico）
- 実使用の大きいもの: `fs/h2` 168.6 GiB、`natsumi/penelope` 71.5 GiB、`fs/data` 62.1 GiB、Prometheus の 2 本 39.0・31.3 GiB、`monitoring/storage-loki-0` 16.6 GiB
- **ペネロペの家**: Pod `natsumi/penelope-0`（duchamp）が `natsumi/penelope`（`pvc-b55cc882-527c-4978-88d5-e40def772926`、80 GiB、replica は duchamp と oeilvert）と `natsumi/penelope-memory`（`pvc-5881192c-8fac-4482-af9a-3da2f791b5d1`、5 GiB）を使う
- NFS の後ろにあるもの: `fs/h2` は `h2.fs.svc` として `aphrael/aphrael-2`・`comics/comics-2` の PV を出し、`fs/sites` は `sites.fs.svc` として `sites/sites-2`（`www.fraction.jp`）を出す（`kubectl get pv` の `spec.nfs`）。`fs/data` を NFS の server にする PV は無い
- detached の 5 本（旧 natsumi の住人のもの）: `natsumi/natsumi-penelope` 5Gi（実使用 3.3 GiB）、`natsumi/natsumi-myao` 5Gi（1.0）、`natsumi/natsumi` 10Gi（1.7）、`natsumi/natsumi-aki` 5Gi（0.7）、`natsumi/natsumi-sentinel-penelope` 1Gi（0.0）
- `status.remountRequestedAt` を持つボリュームが 22 本（最も新しいのは 2026-12-10T04:03:40Z）。前回の手順書 §9.8 の件に当たりうる

## 3. 決まっていること

| # | 内容 | 決定 | 理由・出典 |
|---|---|---|---|
| 1 | 版 | v1.13.1 を 1 回で。当日に新しいパッチが出ていたら止める | §1.1 |
| 2 | 入れ方 | Application `longhorn` の manual sync（ネメシス、ふだんの権限、revision は `main`）。手の `kubectl apply -k` はしない | ADR 0002、`kube-grant.md` 270 行 |
| 3 | バックアップ | 段 0a で attached 34 本の全量、段 0b の当日に差分。どちらも Snapshot → Backup の後に SystemBackup（`volumeBackupPolicy: disabled`）。detached 5 本は §3.2 で本人が決める | ADR 0009 項 6、上流の Manual Checks |
| 4 | 事前 pull | ネメシスが流す（段 3 の前、`access` の ssh で 1 台ずつ。手順は段 3 の前の「事前 pull の本番」。実測は「事前 pull の実測」） | `kube-grant.md` 268 行、本人 2026-12-25 10:36・10:52 |
| 5 | replica 1 のボリューム | 段 3 で Prometheus を止め、段 6 で 2 本を detached のまま更新し、段 7 で戻す | §3.1 |
| 6 | ほかのボリューム | 止めない。live upgrade | 前回の手順書 §3 の 6 |
| 7 | NetworkPolicy | 3260 の規則は上流のとおり消す。足し戻さない。段 1 の検証が通ることが条件 | §1.2、§4 段 1 |
| 8 | エンジンの更新 | 全 39 本を `engine-upgrade.sh` で 1 本ずつ。順は §4 段 6 の表。`natsumi/penelope` が最後 | 前回の手順書 §4.10 |
| 9 | 古い instance-manager | 片付けない。live upgrade の後もエンジンは detach まで v1.13.0 の instance-manager の中で新しい版のバイナリで動く | 上流の docs 1.13.1「Instance Manager Pods During Upgrade」、前回の記録 |
| 10 | Setting 2 つ | **変えない**（§3.3） | — |
| 11 | 古い EngineImage | refCount 0 を確かめてから `ei-2f3240cb` を消す | `kube-grant.md` 290 行 |
| 12 | 作ったスナップショットとバックアップ | 消さない。消すかは更新の後に本人が決める（`longhorn-maint` では消せない） | `kube-grant.md` 275 行 |
| 13 | Longhorn の設定 | 変えない。版が足す設定は既定のまま | 前回の手順書 §3 の 12 |

### 3.1 Prometheus を止める理由（前回の §3.1 が今も当たるか）

前回の理由: manager の更新の直後、新しい instance-manager のイメージの pull・展開と replica の I/O が重なり、replica が `engine-replica-timeout`（8 秒）で落ちうる（dev で起きた）。replica 1 のボリュームでは faulted になる。

今も当たると判断する［推測。根拠は次の事実］。

- instance-manager のイメージは v1.13.1 に替わり（§1.2）、sync の後に各ノードで新しい instance-manager の Pod が作られる。`imagePullPolicy` は IfNotPresent（`system-managed-pods-image-pull-policy` if-not-present）なので、事前 pull が無ければその場で pull する［事実］
- `engine-replica-timeout` は 8 のまま、replica 1 のボリュームは Prometheus の 2 本のまま［事実］
- 前回の本番 2 回は、事前 pull と Prometheus の停止の下で degraded が 0 だった（`results/upgrade-1.12-1.13/1.12.1.md`・`1.13.0.md`）［事実］。止めなかったときに本番で何が起きるかは確かめていない
- v1.13.1 の instance-manager のイメージは `-devel` を除いて小さくなった（リリースノート #14135）が、大きさは **未確認**

止めることの代わりに起きること［事実と推測］:

- 2 つの Prometheus の間のメトリクスと、Prometheus の規則のアラートが欠ける
- **`Watchdog` のアラートも止まるので、fraction の dead man's switch（Alertmanager の receiver `deadmans-switch` → healthchecks.io）が途絶えで本人に知らせる**（fleet-infra `infrastructure/kube-prometheus/README.md` 33 行、ADR 0004 70〜75 行）［事実］。fraction の Check の Period・Grace は **未確認**（ithaca の README 148 行は「Period 5 分、Grace 10 分を想定する（fraction の `Watchdog` の Check と同じ形）」とする）。止める前に本人が承知していること
- ithaca の dead man's switch の確かめに使う指標（`kube_cronjob_status_last_successful_time{job="ithaca-k3s",…}`）も読めなくなる（ithaca の identity README「ADR 0009 の 6 との関係」）。段 0b で止める前に済ませる
- Application `kube-prometheus` は manual sync（`syncPolicy` は `syncOptions` だけ、automated なし）なので、`replicas: 0` は書き戻されない。代わりに OutOfSync になり、1 時間続くと知らせが出る（ADR 0002 135 行）［事実］。**作業の間、だれも `kube-prometheus` を sync しない**
- ADR 0009 161〜162 行の「新しい alert が鳴っていない」の確かめは、Prometheus を止めている間は Loki の規則の知らせだけで見る（Slack に届く知らせはペネロペが読み、作業の場に出す）

### 3.2 detached の 5 本の扱い（案。決めるのは本人）

5 本は旧 natsumi の住人のもので、実使用の合計は約 6.7 GiB（§2.3）。どの案でも、段 6 のエンジンの更新（detached のまま `spec.image` を変えるだけ）は行う。行わないと `ei-2f3240cb` の refCount が 0 にならず、段 8 ができない。**つまり 5 本は更新の対象である。** A を選ぶ（バックアップから外す）なら、更新でこの 5 本が壊れても戻せない危うさに本人が合意したことを、段 0a の前にこの PR のコメントに記録する。記録が無ければ B として扱う。

| 案 | 中身 | よい点 | 気がかり |
|---|---|---|---|
| **A. バックアップを取らない（ネメシスの推し）** | 段 0a・0b の対象を attached の 34 本だけにする | 前回の `homegallery/cg-data` と同じ扱い（前回の手順書 §3 の注）。detached の更新はデータに触らない（dev の記録、前回の記録の offline の更新） | 更新の後に何か起きても、この 5 本は戻せない。別のバックアップ（natsumi の CronJob の backup。ADR 0002 106〜107 行）がこの 5 本を含むかは **未確認** |
| B. バックアップを取る | 段 0a で 5 本も Snapshot → Backup | 戻り道ができる | detached のボリュームのスナップショットは、Longhorn が一時的にアタッチして取る［推測。前回の手順書 §3 の注による。1.13 で確かめていない］。アタッチできない・時間がかかる、などは試していない |
| C. 段 0a の前に本人が中身を確かめて決める | 5 本のうち要るものだけ B | 量を絞れる | 本人の手間 |

### 3.3 2 つの Setting は変えない

- `concurrent-replica-rebuild-per-node-limit`（5）と `node-drain-policy`（block-if-contains-last-replica）は、`longhorn-maint` で作業用の値に変えられる（`kube-grant.md` 293〜296 行）が、これは段 C（ノードの drain）のための書きである
- **今回はノードを drain しないので、変えない。** 変えないので戻し忘れの心配も無い
- それでも、窓を閉じる前に 2 つの値を読み、ふだんの値であることを作業の場に出す（kubernetes コネクタの文書の決まり）
- 作業の途中で変える必要が出たら、計画外として止まる（§0.1）

## 4. 段ごとの手順

各段に、担当・すること・止めどころ（確かめ）・切り戻しを書く。✋ は書き込み、🔑 は `longhorn-maint` の窓が要る書き。

### 段 0. 始める前の 3 つ

ADR 0009 項 6（156〜159 行）: **どれか 1 つでも通らなければ、本作業（段 2 以降）に入らない。**

1. etcd のスナップショットを取り、クラスタの外に置いた
2. Longhorn のボリュームのバックアップが、クラスタの外のバックアップ先で済んでいる
3. クラスタの外の dead man's switch が、fraction の分も ithaca の分も生きている

#### 今どうなっているか（2026-12-24 の読み取り）

| # | 今 | 出どころ |
|---|---|---|
| 1 etcd | **自動で取る仕組みは見つからなかった**（fleet-infra の tree と、このリポジトリの yaml に etcd のバックアップの CronJob は無い）。これまでは `porkadot etcd backup --config ./porkadot.yaml` で手で取ってきた。最後に記録があるのは 2026-10-23 の段 8（3 回。`docs/k8s-upgrade/results/stage-8/summary.md` 12・14・18 行）で、そのときはサンドボックスの中で流した。その後に取ったか、どこに置いてあるかは **未確認**。`porkadot etcd backup` は最初の etcd のメンバー（192.168.1.111）で root で `etcdctl snapshot save` を流し、0600 で手元（`--path`、既定 `./backup`）に写し、ノードのものを消す（`docs/k8s-upgrade/runbook-stage-1.md` 254 行、`docs/cp-replacement/runbook.md` 128 行） | 左のとおり |
| 2 Longhorn | **0 件**（§2.2）。段 0a で全量を取る | `kubectl get backups,backupvolumes,systembackups,recurringjobs` |
| 3 fraction | Alertmanager の route で `Watchdog` → receiver `deadmans-switch`（healthchecks.io）。Alertmanager 2 つと Prometheus 2 つは Running、`Watchdog` の規則は PrometheusRule `kube-prometheus-general.rules` にある。**外の Check が今 up か、通知先が生きているかは未確認**（外のサービスの画面にしかない。ネメシスはその鍵を持たない。Prometheus の proxy もふだんの身元では 403） | fleet-infra `infrastructure/kube-prometheus/README.md` 33・43 行、ADR 0004 21〜23 行、`kubectl -n monitoring get pods,prometheusrules` |
| 3 ithaca | **生きていない。** CronJob `natsumi/nemesis-heartbeat` は `suspend: true`、`lastScheduleTime`・`lastSuccessfulTime` とも無い（`kubectl --context=ithaca -n natsumi get cronjob nemesis-heartbeat`、2026-12-24）。fleet-infra `apps/ithaca/identity/README.md`「入れる順番」は、解除の前に専用の Check・Secret・通知先・本人の確認が要るとし、手順 2 で「2026-12-23 時点で、ithaca から外への道は fraction とスイッチを共有し、そのまま jumelle から出る…別の道ができるまで、手順 2 以降には進まず停止のままにする」としている。同 151 行「この節の手順はまだどれも行っていない」 | 左のとおり |

**このままでは 3 の ithaca の分が通らないので、本作業に入れない。** 合図係を動かすか、別の形で満たすか、条件を変えるかは、この計画の外で本人が決める（§10）。段 0a（バックアップ）は**本番への書き**である（Snapshot・Backup・SystemBackup の CR を作り、replica のディスクとクラスタの外のバックアップ先を使う）。ボリュームのデータは変えず、止めもしないので、本作業の条件（ADR 0009 項 6）とは分け、段 0a だけの本人の一言で先に行う［推測。ADR 0009 項 6 は「本作業」に入る条件を定めている］。

#### 段 0a. 全量バックアップ（1 日目、窓 A）🔑 ✋

担当: ネメシス。**本番への書き**（Snapshot・Backup・SystemBackup の CR を作る。replica のディスクと braque の NFS を使う）。ボリュームのデータは変えず、止めもしない。

**本人の承認の範囲（段 0a だけ）**: 計画全体の承認とは別に、次の二つの一言を作業の場でもらう。それぞれ、その範囲より先には進まない。

1. 「試行してよい」: 0a-1 の 1 本（`data-calendar-keeper-0`）の Snapshot と Backup を 1 つずつ作ってよい
2. 「本体を進めてよい」: 0a-1 の結果を見せた後、0a-2〜0a-4 を進めてよい。対象（§3.2 の決定。案 A なら attached の 34 本、案 B なら 39 本）、名前（`lh1131-full-<8 桁>`）、SystemBackup（`disabled`）1 つ、下の閾値

窓 A（§8）は、1 の一言をもらってから頼む。

前に確かめる（読み取り）:

- 段 1 の 1a・1b が合格している（§0.4）
- BackupTarget `default` が available true
- **replica のディスクの空き**: `kubectl --context=fraction -n longhorn-system get nodes.longhorn.io -o json | jq -r '.items[] | .metadata.name as $n | .status.diskStatus | to_entries[] | [$n, .key, .value.storageMaximum, .value.storageAvailable] | @tsv'`。どのディスクも `storageAvailable` が `storageMaximum` の 25% 以上で始める。2026-12-24 の値（GiB、最大 / 空き）: chirico 1832 / 1373、duchamp 1832 / 1715、oeilvert 250 / 250 と 1832 / 1470、pablo 1832 / 1818［事実］
- **braque の NFS（`/backups/longhorn`）の空き**: ネメシスは読めない（braque に入れない）。本人が `df -h /export` を読んで作業の場に出す（前回は 9.1T）。**1 TiB 以上で始める**（今回の実使用の合計約 417.5 GiB の 2 倍を超える）
- braque の NFS を使う CronJob の時間帯と重ねない。前回は UTC 05:44・07:53・09:03・20:30・21:00 ごろ（前回の手順書 §2.6、2026-10 の値）。**今の時間帯は未確認**で、当日に `kubectl --context=fraction get cronjob -A` で読み直す
- 対象: §3.2 で本人が決めたもの。`$K get volumes.longhorn.io -o json | jq -r '.items[] | select(.status.state == "attached") | .metadata.name' > $D/0a/volumes.txt`（案 A なら 34 行）
- **出力先と監視**: `mkdir -p $D/0a` を作り、`KUBECTL="kubectl --context=fraction" $T/lh-watch.sh >> $D/0a/watch.log 2>&1 & echo $! > $D/0a/watch.pid` で監視を始める。10 秒後に `kill -0 $(cat $D/0a/watch.pid)` が通り、`$D/0a/watch.log` に行が増えていることを確かめてから 0a-1 に入る。動いていなければ始めない。段 0a の間、作業の区切りごとに同じ確かめをし、止まっていたら新しい作成をせずに監視を立て直す
- **同じ名前のものが既にないか**（やり直しのとき）: 作る前に、毎回 `$K get snapshots.longhorn.io,backups.longhorn.io -o name | grep "$TAG-"` を読み、下の「既にあるものとの照らし合わせ」に従う

```sh
TAG=lh1131-full
snap() {   # <volume>
  printf '{"apiVersion":"longhorn.io/v1beta2","kind":"Snapshot","metadata":{"name":"%s","namespace":"longhorn-system"},"spec":{"volume":"%s","createSnapshot":true}}\n' \
    "$TAG-${1:4:8}" "$1" | $KM create -f - ${DRY:-}
}
backup() { # <volume>
  printf '{"apiVersion":"longhorn.io/v1beta2","kind":"Backup","metadata":{"name":"%s","namespace":"longhorn-system","labels":{"backup-target":"default","backup-volume":"%s"}},"spec":{"snapshotName":"%s"}}\n' \
    "$TAG-${1:4:8}" "$1" "$TAG-${1:4:8}" | $KM create -f - ${DRY:-}
}
# dry run: DRY=--dry-run=server snap <volume>; DRY=--dry-run=server backup <volume>
```

（`${1:4:8}` はボリュームの名前の UUID の先頭 8 桁。39 本で重ならないことを確かめた［事実］。作るのは `create` で、`apply` は使わない。）

**既にあるものとの照らし合わせ**（`create` の前に毎回）:

| 既にあるもの | 扱い |
|---|---|
| 無い | 作る |
| Snapshot があり、`spec.volume` が同じボリューム、`readyToUse: true` | 作らずに次（Backup）へ |
| Backup があり、`spec.snapshotName` とラベル `backup-volume` が合い、`status.state` が `Completed` | 作らずに次のボリュームへ |
| Backup があり、`InProgress`・`Pending` | 作らずに待つ |
| 中身が合わない、`readyToUse: false` のまま、`Error` | **止める**。消す権限は無く（§3 の 12）、別の名前で作り直すことも計画外 |

0a-1. 🔑 **試行の 1 本**（一言 1 の範囲）: いちばん小さい `data-calendar-keeper-0`（`pvc-29c27b73-…`）で

   1. `DRY=--dry-run=server snap pvc-29c27b73-984a-4e28-8af8-9d6014ba174e` が通る
   2. 本物の Snapshot を作り、`readyToUse: true` を待つ（5 分まで）
   3. `DRY=--dry-run=server backup pvc-29c27b73-…` が通る（**Backup の作成が Longhorn の webhook を通ることは、`kube-grant.md` 451 行で「実機で確かめること」に残っている**）
   4. 本物の Backup を作り、`Completed` を待つ。`status.url` が `nfs://192.168.1.131:/backups/longhorn` の下、`$K get backupvolumes.longhorn.io` にそのボリュームが出る
   5. 結果を作業の場に出して止まる。一言 2 を待つ

0a-2. 🔑 小さいもの（大きい 6 本を除く 27 本。案 B・C なら detached も）の Snapshot を 1 本ずつ作り（dry run → 本物）、全部 `readyToUse` になってから Backup を 1 本ずつ作る（dry run → 本物）。全部 `Completed` を待つ
0a-3. 🔑 大きい 6 本を 1 本ずつ、snap → backup → `Completed` を待つ（それぞれ dry run を先に）: Prometheus `-0`（`625c8825`）、`-1`（`99c35b80`）、Loki（`f05741e6`）、`natsumi/penelope`（`b55cc882`）、`fs/data`（`1d94c3ed`）、`fs/h2`（`c4944b75`）
0a-4. 🔑 全部 `Completed` の後、SystemBackup を作る:

   ```sh
   printf '{"apiVersion":"longhorn.io/v1beta2","kind":"SystemBackup","metadata":{"name":"%s","namespace":"longhorn-system"},"spec":{"volumeBackupPolicy":"disabled"}}\n' \
     "$TAG" | $KM create -f - --dry-run=server
   printf '{"apiVersion":"longhorn.io/v1beta2","kind":"SystemBackup","metadata":{"name":"%s","namespace":"longhorn-system"},"spec":{"volumeBackupPolicy":"disabled"}}\n' \
     "$TAG" | $KM create -f -
   $K get systembackups.longhorn.io $TAG   # STATE Ready、VERSION v1.13.0
   ```

0a-5. 窓を閉じる前に Setting 2 つを読み（§3.3）、作った数（Snapshot・Backup・SystemBackup）とディスクの空きを作業の場に出し、本人に「段 0a 終わり、閉じてよい」と知らせる

見込み［推測］: 前回の全量は約 292 GiB に約 4 時間 15 分（約 22 MB/s）。同じ速さなら今の約 417.5 GiB で約 5.4 時間。`backup-concurrent-limit` は 2。

止めどころ（どれも、次を作らずに止め、作業の場に出して本人に知らせる）:

- **予期しない拒否**: dry run でも本物でも、断られたら必ず止める。「断られたら別の形で作る」ことはしない。`status.error`・拒否の文をそのまま記録する。Backup が作れなければ段 0 が通らないので、本作業に入らない
- 本物が `Error` になった、Snapshot が 5 分で `readyToUse` にならない
- **ディスクの空き**: 1 本作るごとに読み直し、どれかのディスクの `storageAvailable` が `storageMaximum` の 20% を下回った
- **braque の空き**: 0a-3 の大きい 1 本ごとに本人に読んでもらい、500 GiB を下回った。BackupTarget が available でなくなった
- バックアップの間に degraded・faulted・replica の `error` が `lh-watch.sh` に出た
- 既にあるものとの照らし合わせで「止める」に当たった
- 窓の期限までに作り終えないとき: 作り終えたもの（`create` が通ったもの）は Longhorn が続けて処理する（Backup の処理は Longhorn の controller が行い、窓は要らない）［推測］。残りは窓をもう一度頼み、照らし合わせから再開する。期限を越えて当てにしない

切り戻し: ボリュームのデータは変わらず、止まらない。ただし作った Snapshot・Backup・SystemBackup は残る（ネメシスには消す権限が無い。§3 の 12）。スナップショットはその後の書き換えの分だけ replica のディスクを使い続け、Backup は braque の NFS を使い続ける。消すかは本人が決める（§10）。

#### 段 0b. 当日の 3 つ（2 日目の最初、窓 B の始め）

1. **etcd**（本人）: `porkadot etcd backup --config ./porkadot.yaml` を本人の端末で流し、スナップショットがクラスタの外にあることを作業の場に知らせる（ファイル名と時刻）。sandbox には持ち込まない（ADR 0009 160 行）。ネメシスは本人の知らせで確かめる
2. **dead man's switch**（本人とネメシス）: 本人が外のサービスの画面で、fraction の Check と ithaca の Check が up で、通知先が生きていることを見る。ネメシスは ithaca の CronJob `nemesis-heartbeat` の `suspend` が false で、`lastSuccessfulTime` が 10 分以内であることを読む（`kubectl --context=ithaca -n natsumi get cronjob nemesis-heartbeat`）
3. 🔑 **Longhorn の差分のバックアップ**（ネメシス）: 本番への書き。窓 B（§8）を受けてから、段 0a と同じ形（1 本ずつ dry run → 本物、既にあるものとの照らし合わせ、ディスクと braque の空きの閾値、予期しない拒否で止める）で `TAG=lh1131-pre` の Snapshot・Backup（段 0a と同じ対象）と SystemBackup を取る。前回の 2 回目の差分は 16 本で約 6 分だった。全部 `Completed`、SystemBackup が `Ready`
4. **段 1 の結果**: §4 段 1 の合格がこの PR か作業の場に記録されている
5. **読み直し**（ネメシス）:

   ```sh
   KUBECTL="kubectl --context=fraction" $T/lh-state.sh $D/before
   KUBECTL="kubectl --context=fraction" $T/lh-watch.sh | tee -a $D/watch.log &
   kubectl --context=fraction get pods -A -o custom-columns=NS:.metadata.namespace,N:.metadata.name,UID:.metadata.uid,R:.status.containerStatuses[*].restartCount,NODE:.spec.nodeName --no-headers | sort > $D/pods-before.txt
   gh api repos/longhorn/longhorn/releases --jq '.[] | select(.tag_name|test("^v1\\.13\\.")) | [.tag_name,.prerelease,.published_at] | @tsv' | head -3
   ```

   合格: §2.1・§2.3 と同じ（attached はすべて healthy、faulted 0、`failedAt` 0、replica 1 は Prometheus の 2 本だけ、orphan 0、backing image 0、Longhorn のノード 4 台が Ready・schedulable、K8s の 8 台が Ready）。v1.13.1 より新しい 1.13 の正式版が無い

   読み取りの監視（段 8 まで、1 秒ごと）:

   ```sh
   while true; do t=$(date -u +%FT%TZ)
     kubectl --context=fraction get --raw /readyz >/dev/null 2>&1 || echo "$t FAIL api"
     c=$(curl -s -m 3 -o /dev/null -w '%{http_code}' https://www.fraction.jp/); [ "$c" = 200 ] || echo "$t FAIL sites $c"
     sleep 1; done | tee -a $D/probe.log &
   ```

   （2026-12-24 に sandbox から `https://www.fraction.jp/` は 200、`/readyz` は ok［事実］。前回の VIP・LB の probe は LAN の IP なので sandbox からは流さない。）

止めどころ: 1〜5 のどれかが通らない → 本作業に入らない。窓 B は本人に閉じてもらう（差分のバックアップは残す）。

切り戻し: ボリュームのデータは変わっていない。3 で作った Snapshot・Backup・SystemBackup は残る（段 0a と同じ）。

### 段 1. ペネロペの検証と、`longhorn-maint` の権限の判定（段 0a の前）

担当: ペネロペ。結果をこの PR のコメント（または作業の場）に残す。**1a と 1b が合格するまで、段 0a にも段 2 以降にも入らない。**

#### 1a. 隔離した VM での V1 iSCSI の検証（本番のストレージは使わない）

確かめたいこと: v1.13.1 の NetworkPolicy（`instance-manager` に 3260 の規則が無い）の下で、V1 のボリュームの iSCSI が通ること。上流は「initiator は target と同じノードにあり、NetworkPolicy はノード自身からの通信を常に許すので、既定の構成は影響を受けない」とし、送信元を書き換える CNI では attach できなくなりうる、とする（リリースノート Breaking Changes、Important Notes）。本番の CNI は cnidaria で、前回の手順書 §5.2 は「cnidaria ではノードから同じノードの Pod への通信に ingress の policy をかけない（cnidaria-cni の README「A node reaching a pod on itself」）」とし、1.12.1（3260 の規則なし）のとき本番で pvcheck と Prometheus の別ノードへの attach が通った（`results/upgrade-1.12-1.13/1.12.1.md` §7・§8.1）［事実］。今の cnidaria v0.1.3 で同じかを、検証で確かめる。

検証の環境に要ること（結果を本番に当てはめるため）:

- **隔離した VM** に作る（ペネロペの VM の置き場。`penelope-lab` の名前空間の中には作らない。`penelope-lab` に PVC を作ると本番の Longhorn を使うため）
- 使うのは**合成データ**だけ。本番のボリュームの中身を持ち込まない
- バックアップ先は**検証専用**（VM の中の NFS など）。本番の braque の `/backups/longhorn` を使わない
- Longhorn v1.13.1 を fleet-infra の main と同じ manifest（`infrastructure/longhorn/base` か prod の render）で入れる
- CNI が本番と同じ cnidaria v0.1.3 で、NetworkPolicy を enforce している
- V1 data engine、frontend `blockdev`、ノード 2 台以上

確かめる項目（合格の基準）:

| # | 項目 | 合格 |
|---|---|---|
| 1 | `instance-manager` の NetworkPolicy | 3260 の規則が無い。**本番の render の `instance-manager` と同じ中身**（`diff` が空） |
| 2 | 新しい attach | 新しい PVC を作り、ノード X の Pod でアタッチし、書いた中身の md5 が合う。iSCSI のセッションの portal がそのノードの instance-manager の IP |
| 3 | 別ノードへの再 attach | Pod をノード Y に移し、detach → attach が 5 分以内に終わり、md5 が合う |
| 4 | 退避と復元 | 専用のバックアップ先にバックアップを取り、新しいボリュームへ restore し、md5 が合う |
| 5（望ましい） | 1.13.0 からの更新 | 1.13.0（3260 の規則あり）でアタッチしたままのボリュームが、1.13.1 に上げた後も I/O を続け、live upgrade（`engine-upgrade.sh`）が通る |

1a の止めどころ: CNI が cnidaria v0.1.3 でない、または NetworkPolicy が本番の render と違う（**Policy の不一致**）→ その結果は本番の根拠にしない（不合格と同じ扱い）。2〜4 のどれかが不合格 → 段 0a・段 2 以降に入らない。3260 の規則を足す・`v1DataEngineInitiatorSourceCIDRs` 相当の NetworkPolicy を別に置く、などは計画の外で、計画を直す。

#### 1b. `longhorn-maint` の権限の判定（本番には書かない。ペネロペの窓 P）

**実物には触れない。** 権限は `kubectl auth can-i`（SelfSubjectAccessReview）で判定し、作成と patch の形は `--dry-run=server` で見る。Secret などの実物を GET することはしない（GET には dry run が無い）。

| # | 確かめ | 方法 | 期待 |
|---|---|---|---|
| 1 | Volume の patch の権限 | `can-i patch volumes.longhorn.io` | yes |
| 2 | Volume の `spec.image` を**今と同じ値**で patch | `kubectl patch volumes.longhorn.io <v> --type=merge -p '{"spec":{"image":"<今の値>"}}' --dry-run=server`（全 39 本）。**`engine-upgrade.sh` は同じ値を 50〜51 行で断るので使わない** | 通る。これは床と webhook が同値の patch を通すことの確かめにとどまり、**版を変える patch が通ることの確かめではない**（それは段 6 の 0 の dry run で行う） |
| 3 | Snapshot・SystemBackup（`disabled`）の作成 | `create --dry-run=server` | 通る |
| 4 | SystemBackup（`always`）の作成 | `create --dry-run=server` | 断られる（Admission） |
| 5 | Backup の作成 | `can-i create backups.longhorn.io` | yes（形の確かめは、Snapshot が要るので段 0a の試行で行う） |
| 6 | `ei-2f3240cb` の削除 | `delete --dry-run=server` | 断られる（使用中で既定。`kube-grant.md` 452 行で未確認） |
| 7 | Secret の読み | `can-i get secrets`、`can-i list secrets` | no |
| 8 | レプリカ数の変更 | `kubectl patch volumes.longhorn.io <v> --type=merge -p '{"spec":{"numberOfReplicas":<今と違う値>}}' --dry-run=server` | 断られる |
| 9 | 2 つの Setting | 読むだけ | ふだんの値（5、block-if-contains-last-replica） |

窓 P を閉じた後、本人が `penelope-grant --agent penelope list` で閉じたことを見る。

1b の止めどころ（どれも段 0a・段 2 以降に入らない）:

- 通るはずのもの（1・2・3・5）が断られた
- **断られるはずのもの（4・6・7・8）が通った**
- 断られたが、理由が期待と違う（403 でなく 401・500、Admission でなく RBAC、など）
- 判定できない（タイムアウト、文が読めない）
- Setting がふだんの値でない

切り戻し: 本番には書いていない。

### 段 2. Argo CD の差分を読む（読むだけ）

担当: ネメシス（ふだんの権限）。

```sh
A="kubectl --context=fraction -n argocd get application longhorn -o json"
$A | jq '{sync:.status.sync.status, rev:.status.sync.revision, health:.status.health.status, cond:.status.conditions, op:.operation, phase:.status.operationState.phase}'
$A | jq -r '.status.resources[] | select(.status != "Synced") | .kind + "/" + .name' | sort > $D/outofsync.txt
$A | jq '[.status.resources[] | select(.requiresPruning == true)] | length'
SHA=$(gh api repos/yuanying/fleet-infra/git/ref/heads/main --jq .object.sha); echo "$SHA" | tee $D/sha.txt   # ref のメタデータだけ（patch を返さない）
TREE=$(gh api repos/yuanying/fleet-infra/git/commits/$SHA --jq .tree.sha); echo "$TREE" | tee $D/tree.txt
ghq get yuanying/fleet-infra 2>/dev/null || true   # 無ければ ghq で取る。あれば何もしない（pull も checkout もしない）
R=$(ghq list -p -e github.com/yuanying/fleet-infra) || { echo "STOP ghq"; exit 1; }
git -C "$R" fetch -q origin "$SHA"   # 取るのは object だけ。既存の作業ツリーと branch は変えない
[ "$(git -C "$R" rev-parse "$SHA^{tree}")" = "$TREE" ] || { echo "STOP tree"; exit 1; }   # 固定した SHA の tree を照らす
git -C "$R" log --oneline ef204fe.."$SHA" -- infrastructure/longhorn   # 何も出ないこと
W=$(mktemp -d); git -C "$R" archive "$SHA" infrastructure/longhorn | tar -x -C "$W"   # 固定 SHA の tree から、許可したパスだけを一時の場所に出す
kubectl kustomize "$W/infrastructure/longhorn/prod" > $D/lh-prod.yaml           # §1.2 の確かめを流し直す
```

- 取り出しは `ghq` で管理する clone から行う（誰が段 2 を行っても同じ。ペネロペが行う場合も `ghq` 必須）。既存の checkout・branch・作業ツリーは変えず、`fetch` で object を取り、固定した `$SHA` の tree を `archive` で一時の場所に出して読む。`/tmp` への新しい clone は作らない

期待する差分（#635 の中身。§1.2、2026-12-24 の状態）:

- `sync.status` OutOfSync、`health` Healthy、`conditions` に `ComparisonError` などが無い、`operation` が無い、phase が Running でない
- `sync.revision` が main の HEAD で、`ef204fe` から `infrastructure/longhorn/` を変えた commit が無い
- OutOfSync のリソースは 54 個（ConfigMap 3、Service 4、ServiceAccount 4、CRD 28、DaemonSet 1、Deployment 3、NetworkPolicy `instance-manager`、ClusterRole 3、ClusterRoleBinding 4、Role 2、PriorityClass 1）。2026-12-24 の一覧と比べ、増えたものが無い
- `requiresPruning` 0
- 手元で main と `4297754` を render し、差が §1.2 のものだけ
- クラスタの今（読み）: DaemonSet `longhorn-manager` が v1.13.0、NetworkPolicy `instance-manager` に 3260 の規則がある、CRD `engines.longhorn.io` に `engineRestoreError` の欄が無い

Argo CD の UI・API の diff（オブジェクトごとの差の中身）は、ネメシスが読めるかを確かめていない（**未確認**）。上の status と手元の render で代える。

止めどころ: 上と違う（リソースが増えた・消えるものがある・`ComparisonError`・main に新しい Longhorn の変更・`requiresPruning` が 0 でない）→ 止める。

切り戻し: 何も変わっていない。

#### 事前 pull の実測（2026-12-25 に済み。読むだけ）

本人 2026-12-25 10:36「ノードでの事前 pull と Prometheus の停止・再開もやってほしい」。ペネロペ 10:37「事前 pull は対象ノードと CRI の確認まで計画に入れる。申請はまだ不要」。本人 10:52「pull はネメシスがやって」で、担当はネメシスに決まった（§3 の 4）。この節は、本番の pull の前に要る事実を読んだ記録で、ノードへの書きは無い（1〜4）。ノードにイメージを書き込む本番の手順は、次の「事前 pull の本番」に分ける。

1. 対象のノード（2026-12-25 10:38 JST に読んだ。当日に読み直す）: Longhorn の Pod（`longhorn-manager`・`instance-manager`・`engine-image`・`longhorn-csi-plugin`）が載るのは `pablo`・`duchamp`・`oeilvert`・`chirico` の 4 台。`nodes.longhorn.io` も同じ 4 台。CSI の sidecar と `longhorn-ui` は 4 台のうちの一部に載る。前回の pull（`results/upgrade-1.12-1.13/1.12.1.md` §4）と同じ 4 台［事実］
   ```sh
   kubectl --context=fraction -n longhorn-system get pods -o custom-columns=P:.metadata.name,N:.spec.nodeName --no-headers | awk '{print $2}' | sort | uniq -c
   kubectl --context=fraction -n longhorn-system get nodes.longhorn.io --no-headers
   ```
2. CRI（同じく 2026-12-25 10:38 JST に読んだ）: 4 台とも `containerd://2.3.6`・amd64［事実、`kubectl get nodes` の `nodeInfo`］。ノードの `crictl` の置き場所は、前回の記録と cp の runbook では `/opt/bin/crictl`。`/etc/crictl.yaml` が無く、`--runtime-endpoint`・`--image-endpoint unix:///run/containerd/containerd.sock` を付けて流した（前回 §4）［事実、記録から。今の 4 台では未確認］
3. ノードでの実測（2026-12-25 10:56:03〜10:56:20 JST、`access` の ssh 申請 `20261225-28542af6ebda9f1f14607ae1`、1 台ずつ、読むだけ。pull も設定の変更もしていない。出力は記録の PR に残す）［事実］
   - 4 台とも `/opt/bin/crictl`（crictl 0.1.0 と表示）。`/etc/crictl.yaml` は無く、指定しないと非推奨の既定の endpoint を順に試す警告が出る。containerd の socket は 4 台とも `/run/containerd/containerd.sock`。`RuntimeVersion v2.3.6`。`sudo -n` は 4 台とも root
   - 今ある longhornio のイメージ（v1.13.0 系）: pablo・oeilvert・chirico は 11 種。duchamp は `csi-resizer` が無く 10 種（`csi-resizer` の Pod が duchamp に載っていないためと見ている［推測］）。事前 pull では 4 台とも同じ種類（11 種か 13 種、「事前 pull の本番」の 1）を流す
   - `/` の空き: pablo 177G（19%）・duchamp 59G（73%）・oeilvert 201G（54%）・chirico 254G（42%）。v1.13.0 の 11 種は 1 台あたり計 1.2 GB ほど（`crictl images` の表示の和）で、空きに比べて小さい
4. 流すイメージを 11 個に絞る根拠（2026-12-25 10:51 JST に読んだ）: fleet-infra main の `infrastructure/longhorn/base/longhorn.yaml`（#635 マージ後）に出るイメージは 13 種［事実］。`longhorn-manager`・`longhorn-engine`・`longhorn-instance-manager`・`longhorn-share-manager`・`longhorn-ui` の v1.13.1、CSI の 6 つ（`csi-attacher:v4.13.1-20261210`・`csi-node-driver-registrar:v2.18.1-20261210`・`csi-provisioner:v6.4.1-20261210`・`csi-resizer:v2.3.1-20261210`・`csi-snapshotter:v8.7.1-20261210`・`livenessprobe:v2.20.1-20261210`）、`backing-image-manager:v1.13.1`、`support-bundle-kit:v1.1.5`。外す 2 つは、今の本番で動いている Pod に無く（`longhorn-system` の Pod のイメージは上の 11 種の v1.13.0 系だけ）、`backingimages.longhorn.io`・`supportbundles.longhorn.io` が 0 件［事実、`--context=fraction` で読んだ］。BackingImage と SupportBundle を作らない限り使われない［推測、上流の作りから。未確認］。sync の直後の I/O と重なるのは、各ノードで作り直される manager・instance-manager・engine-image・CSI の Pod のイメージなので、外しても §3.1 の理由には響かない［推測］。当日に同じ 2 つの読みをやり直し、0 件でなければ 13 種にする。**読みに失敗した（出力が取れない・エラー）ときは 0 件として扱わず、13 種にする**（ペネロペ 2026-12-25 10:52）。13 種なら 4 台で延べ 52 件になるので、「事前 pull の本番」の pull の枠を数え直してから流す
   ```sh
   kubectl --context=fraction -n longhorn-system get backingimages.longhorn.io,supportbundles.longhorn.io
   kubectl --context=fraction -n longhorn-system get pods -o jsonpath='{range .items[*]}{range .spec.containers[*]}{.image}{"\n"}{end}{end}' | sort | uniq -c
   ```

#### 事前 pull の本番（段 3 の前。ノードにイメージを書き込む）

担当: **ネメシス**（本人 2026-12-25 10:52）。上の実測の ssh（`20261225-28542af6ebda9f1f14607ae1`、読むだけ）とは**別の申請**で行う。

1. 流す種類を決める: 上の 4 の 2 つの読みを当日にやり直す。0 件なら 11 種（4 の前半の v1.13.1 の 5 つと CSI の 6 つ）、0 件でないか読みに失敗したら 13 種（それに `backing-image-manager:v1.13.1`・`support-bundle-kit:v1.1.5` を足す）。決めた種類と件数（4 台で 44 件か 52 件）を作業の場に書く
2. 枠を読むための申請（読むだけ）: `access request ssh --target pablo --target duchamp --target oeilvert --target chirico` に「Docker Hub の残り枠と今のイメージを読む。書き込みなし。止めどころ：読み終えたら閉じてもらう」を添える。本人の許可を待つ
3. 各ノードから枠を読む（1 台ずつ、読むだけ）: 匿名の token を取り、Docker Hub の試験用の manifest に `HEAD` を投げて、`ratelimit-limit`・`ratelimit-remaining`・`docker-ratelimit-source` の header を読む（`HEAD` は回数に数えられない、と Docker の文書にある［未確認。当日に `remaining` が減らないことで確かめる］）。あわせて今のイメージを、pull と同じ endpoint で読む:
     ```sh
     TOKEN=$(curl -fsS "https://auth.docker.io/token?service=registry.docker.io&scope=repository:ratelimitpreview/test:pull" | jq -r .token)
     curl -fsS --head -H "Authorization: Bearer $TOKEN" https://registry-1.docker.io/v2/ratelimitpreview/test/manifests/latest | grep -i -E '^(ratelimit-|docker-ratelimit-source)'
     sudo -n /opt/bin/crictl --runtime-endpoint unix:///run/containerd/containerd.sock --image-endpoint unix:///run/containerd/containerd.sock images | grep longhornio
     ```
   ノードに `curl` と `jq` があるかは未確認（2026-12-25 の実測では読んでいない）。無ければ読めなかったものとして扱う
4. 読み終えたら、本人に窓を閉じてもらう。閉じたことを作業の場に書く
5. 足りるかを決める:
   - 4 台を `docker-ratelimit-source` の値ごとに組に分ける。同じ値の台は、その出口の残りを共有する。台ごとの `remaining` を足さない
   - 組ごとに、その組で読んだ `remaining` の最小が「その組の台数 × 1 で決めた種類の数（11 か 13）」以上なら、その組は足りる。全部の組が足りたときだけ足りる
     - 例：4 台が同じ出口なら、必要は 44 か 52。A・A・B・B なら、A・B それぞれに 22 か 26 が要る（各台の残りが 15 なら足りない）
   - `docker-ratelimit-source` が読めない台があり、どの出口を共有しているか分からないときは、**始めない**（ペネロペの指摘 2026-12-25 11:01）
   - どの台かで枠が読めなかった（header が無い、`curl` が無い、失敗した）ときは、**足りないものとして扱い、pull を始めない**。本人に知らせて止まる
6. pull 用の申請: 足りたときだけ、上と同じ 4 台に、この計画の承認した commit の URL と「イメージを置く（書き込み）。止めどころ：失敗・空き・degraded」を添えて申請する。2 の読みの申請とは別。本人の許可を待つ
7. 1 台ごとに、決めた種類を 1 つずつ流す。endpoint は明示する:
     ```sh
     sudo -n /opt/bin/crictl --runtime-endpoint unix:///run/containerd/containerd.sock --image-endpoint unix:///run/containerd/containerd.sock pull docker.io/longhornio/<名前>:<版>
     ```
8. 1 台が終わるたびに 3 と同じ endpoint を明示した `crictl images | grep longhornio` で、1 で決めた種類が揃ったことを読み、その台の結果を作業の場に書いてから次の台へ進む
9. 止めどころ: pull が失敗した（rate limit の `429`・`toomanyrequests` を含む）とき、その台で止まり、本人に知らせる。ノードの空きが 10% を切りそうなとき（今は最小の duchamp で 59G）も止まる。pull はノードの I/O と帯域を使うので、`lh-watch.sh` で Volume の健康を見ながら流し、degraded が出たら止まる
10. 切り戻し: 要らない（イメージを置くだけで、どの Pod も切り替えない）。置いたイメージは消さない（containerd の GC に任せる）
11. 終わったら本人に窓を閉じてもらう。閉じたことを作業の場に書いてから段 3 に進む

pull の枠（上の 3〜5）: 11 種 × 4 台で延べ 44 件、13 種なら延べ 52 件。Docker Hub の匿名 pull の今の上限と、4 台が外から同じ 1 つのアドレスに見えるか（`docker-ratelimit-source`）は未確認で、3 の読み方もまだ試していない。読めなければ始めない（ペネロペの指摘 2026-12-25 10:59・11:00）

### 段 3. Prometheus を止める ✋

担当: 本人。理由と影響は §3.1。事前 pull は、ネメシスがこの前に流し終え、窓が閉じている（「事前 pull の本番」。11 種なら 4 台で延べ 44 件、13 種なら延べ 52 件。前回の手順書 §4.6 の形）。

前にネメシスが確かめる: 段 0b の 2 の ithaca の指標を、止める前に読み終えている。Prometheus の CR の `spec.replicas` が 2（2026-12-24 は 2）。

本人の操作（前回の手順書 §4.7 と同じ）:

```sh
kubectl --context=fraction <本人の書きの身元> -n monitoring patch prometheus kube-prometheus --type=merge -p '{"spec":{"replicas":0}}'
```

止めどころ（ネメシスが読む）: 2 つの Pod が消え、`pvc-625c8825-…`・`pvc-99c35b80-…` が detached になる。数分で detached にならなければ止める。止めた時刻と detached の時刻を記録する。

**監視を止める時間の上限**: 段 3 で止めてから段 7 の 1 で戻すまで、**90 分**を上限とする（見込みは段 4〜6 で 60 分前後）。

- 60 分を過ぎたら、ネメシスは作業の場に残りの見込みを出す
- 90 分に届きそうなとき、または途中で止まったとき（§5）は、次の Volume に進まずに止まり、本人に「Prometheus を今戻すか、続けるか」を聞く。本人が決める
- Prometheus の 2 本（段 6 の 6・7）の更新が済んでいれば、段 7 の 1 を先に行って監視を戻せる［推測。2 本は detached のまま更新するので、戻すと v1.13.1 のエンジンでアタッチされる］。済んでいなければ、v1.13.0 のエンジンのまま戻すことになり、§3.1 の危うさ（replica 1 の faulted）を本人が承知して決める

切り戻し: 本人が `replicas` を 2 に戻す（段 7 の 1 と同じ）。

### 段 4. Application `longhorn` の manual sync ✋

担当: ネメシス（ふだんの権限）。

**main を止める合意**: sync で指定できる revision は `main` だけ（下の床）なので、段 2 で読んだ後に fleet-infra の main が進むと、読んでいない中身が入りうる。そこで、**段 2 の始めから段 8 の終わりまで、fleet-infra の main にマージしない**ことを、本人と（マージできる）住人に作業の場で合意してもらい、合意を記録してから段 2 に入る。合意が無ければ段 2 に入らない。

1. **実際の patch の直前に照らし直す**（段 2 から時間が経っているため）:

   ```sh
   gh api repos/yuanying/fleet-infra/git/ref/heads/main --jq .object.sha   # 段 2 の SHA（$SHA）と同じ
   gh api repos/yuanying/fleet-infra/git/commits/$SHA --jq .tree.sha      # 段 2 の TREE と同じ
   A="kubectl --context=fraction -n argocd get application longhorn -o json"
   $A > $D/app-pre-sync.json
   jq '{sync:.status.sync.status, rev:.status.sync.revision, health:.status.health.status, cond:.status.conditions, op:.operation, phase:.status.operationState.phase, rv:.metadata.resourceVersion}' $D/app-pre-sync.json
   jq -r '.status.resources[] | select(.status != "Synced") | .kind + "/" + .name' $D/app-pre-sync.json | sort | diff - $D/outofsync.txt   # 空
   jq '[.status.resources[] | select(.requiresPruning == true)] | length' $D/app-pre-sync.json       # 0
   ```

   合格: main の HEAD と `sync.revision` がどちらも `$SHA`、OutOfSync の集合が段 2 と同じ、`requiresPruning` 0、`operation` が無い、phase が Running でない、`ComparisonError` などが無い。**どれかが違えば sync しない**（止める）。

2. **resourceVersion を条件にして** sync を頼む。直前に別の operation が入って Application が変わっていれば、API サーバーが Conflict で断る:

   ```sh
   RV=$(jq -r .metadata.resourceVersion $D/app-pre-sync.json)
   P=$(jq -nc --arg rv "$RV" '{metadata:{resourceVersion:$rv},operation:{initiatedBy:{username:"nemesis"},sync:{revision:"main"}}}')
   kubectl --context=fraction -n argocd patch application longhorn --type=merge -p "$P" --dry-run=server -o name
   T0=$(date -u +%FT%TZ); echo "$T0"
   kubectl --context=fraction -n argocd patch application longhorn --type=merge -p "$P"
   ```

   - revision は `main`（`targetRevision`）。床 `natsumi-penelope-argocd-sync` は revision を空か `targetRevision` に限り、source・sources・manifests・revisions を断る（fleet-infra `apps/penelope/penelope/operate/floor.yaml` 184〜195 行）［事実］
   - patch に `metadata.resourceVersion` を入れると、それが今の値と違うときに API サーバーは Conflict（409）で断る［事実。Kubernetes の楽観的な並行制御］。床がこの欄を断らないかは **未確認**なので、dry run で見る。dry run が断られたら止める（resourceVersion を外して流すことはしない）
   - Application の status は controller がたびたび書くので、照らし直しから patch までの間に resourceVersion が変わって Conflict になることがある。そのときは 1 からやり直す（3 回まで）。3 回続いたら止める

3. **今回の operation だったことを確かめる**（`phase` が Succeeded まで読む）:

   ```sh
   watch -n5 "kubectl --context=fraction -n argocd get application longhorn -o json | jq -c '{phase:.status.operationState.phase,start:.status.operationState.startedAt,by:.status.operationState.operation.initiatedBy.username,applied:.status.operationState.syncResult.revision,msg:.status.operationState.message,sync:.status.sync.status,rev:.status.sync.revision,health:.status.health.status}'"
   ```

   合格: `phase` Succeeded、`startedAt` が `$T0` 以後、`initiatedBy.username` が `nemesis`、**`syncResult.revision`（実際に入った revision）が `$SHA`**、`sync.status` Synced、`sync.revision` が `$SHA`。どれかが違えば止める（入ったものを §1.2 の差分と照らし、本人に出す）。

**prune の扱い**:

- `operation.sync` に `prune` を書かないので、prune しない。fleet-infra の `scripts/argocd-sync.sh` も「既定では prune しない。`--prune` を付けると operation.sync に prune: true を書く」としている［事実］
- 2026-12-24 の `requiresPruning` は 0［事実］。段 2 で 0 であることを確かめる
- ADR 0002 77 行は「prune を on にする。ただし Namespace・PVC・CRD には `Prune=false`」とするが、render した Longhorn の manifest に `argocd.argoproj.io/sync-options` の annotation は無い（`grep -c` が 0）［事実］。prune を書かない限り関係しない［推測］
- Argo CD が prune の無い sync で消すものが無いことは、Argo CD の文書では確かめていない（**未確認**）。`argocd-sync.sh` の説明と `requiresPruning` 0 を根拠にする
- 入れ方は client-side apply（`syncOptions` なし）。前回の sync（2026-11-03、revision `4297754`、同じ大きさの v1.13.0 の manifest）は Succeeded［事実］

止めどころ:

- 10 分で Succeeded にならない、phase が Failed・Error、message にエラー → 止める。もう一度 sync しない（計画外）
- sync の後に OutOfSync が残る → 止めて、残ったリソースを記録する

切り戻し: **sync が一部でも入った後は戻せない**（ダウングレード不可。§7）。前の revision に戻す sync はしない（床でもできない）。前に進めて直すか、本人の判断で §7 のバックアップからの復元。manager が版を拒んで起動しなかったときだけ、上流は前の版に戻せるとする（docs 1.13.1「Upgrade」14 行）が、1.13.0 → 1.13.1 は対応する道なので起きない見込み［推測］。起きたら止めて本人に出す。

### 段 5. rollout と確認（読むだけ）

担当: ネメシス。前回の本番は apply から全 Pod まで約 1 分 10〜20 秒（前回の記録）。

```sh
$K rollout status daemonset/longhorn-manager --timeout=10m
$K rollout status deployment/longhorn-driver-deployer --timeout=10m
$K rollout status deployment/longhorn-ui --timeout=10m
$K rollout status deployment/longhorn-global-manager --timeout=10m
KUBECTL="kubectl --context=fraction" $T/lh-state.sh $D/after-sync
```

| # | 確認 | 合格 |
|---|---|---|
| 1 | 版 | `current-longhorn-version` v1.13.1。`default-engine-image`・`default-instance-manager-image` が v1.13.1 |
| 2 | manager | DaemonSet 4 つ、`longhorn-global-manager` 3 つ、driver-deployer、UI が v1.13.1 で Running・Ready |
| 3 | EngineImage | v1.13.1 のものが `deployed`。`ei-2f3240cb` も残る（refCount 154 のまま） |
| 4 | instance-manager | 各ノードに v1.13.1 のものが 1 つずつ `running`（4 つ）。v1.13.0 の 4 つもエンジン・replica を持つので `running` で残る |
| 5 | CSI のサイドカー | `csi-attacher`・`csi-provisioner`・`csi-resizer`・`csi-snapshotter` が 3 ずつ、`longhorn-csi-plugin` 4 が新しい版（`*-20261210`）で Running。入れ替わりの間の 1〜3 回の再起動は想定内（前回の手順書 §9.2） |
| 6 | NetworkPolicy | 6 つ。`$K get networkpolicy instance-manager -o json \| jq '.spec.ingress \| length'` が 1、`jq '[.spec.ingress[].ports // empty] \| length'` が 0（**3260 が消えた**）。selector に `region` を含むものが 0 |
| 7 | CRD | 28 個、`storedVersions` は `v1beta2` だけ。`engines.longhorn.io` に `engineRestoreError`、`recurringjobs.longhorn.io` に `conditions` の欄がある |
| 8 | ボリューム | **attached の全部（Prometheus の 2 本を除く 32 本）が healthy のまま**、faulted 0。detached は 7 本（旧 natsumi の 5 本と Prometheus の 2 本） |
| 9 | replica | `failedAt` の付いたもの 0、Replica の CR の数が `numberOfReplicas` と同じ |
| 10 | attach の失敗 | クラスタ全体の Warning のイベントに `FailedAttachVolume`・`FailedMount` が新しく出ていない（`kubectl --context=fraction get events -A --field-selector type=Warning`）。sync の後に作り直された Pod のボリュームは、新しい NetworkPolicy の下でアタッチされる |
| 11 | Pod | `longhorn-system` の全 Pod が Running・Ready。クラスタ全体で Running / Completed 以外の Pod が無い。Longhorn を使う Pod の UID と restartCount が `pods-before.txt` と同じ（前回の手順書 §9.8 の古い remount の要求で消された Pod があれば記録し、Running に戻れば止めない） |
| 12 | 監視 | `probe.log` の `FAIL` と `watch.log` の degraded・faulted・`error` の数と時刻 |
| 13 | Argo CD | `longhorn` が Synced・Healthy |

止めどころ: 合格しない項目がある（特に 8・10 と、rollout が 10 分で終わらない・CrashLoopBackOff・instance-manager が `running` にならない）→ 次の段に進まずに止める。degraded は、faulted でなく rebuild が進んでいれば 10 分まで待つ（§5）。

切り戻し: sync の後なので戻せない（§7）。止めて本人に出す。

### 段 6. エンジンの更新（1 本ずつ）🔑 ✋

担当: ネメシス。窓 B。

0. **全部の Volume で dry run**（`kube-grant.md` 322〜323 行「版上げの前に、全部の Volume で server-side の dry run を通す」）:

   承認した 39 本は、下の表の 2 列目（`pvc-…`）である。段 2 で表から `$D/approved-39.txt` を作り（1 行 1 本、`sort`）、39 行で重なりが無いことを作業の場に出しておく。

   ```sh
   set -euo pipefail
   export KUBECTL="kubectl --context=fraction-longhorn-maint"
   ISSUE=<§0.3 で立てた Issue の番号>   # 空なら止める
   st=$(gh issue view "$ISSUE" -R yuanying/k8s-manifests-fraction --json state -q .state) || st=""
   [ -n "$ISSUE" ] && [ "$st" = OPEN ] || { echo "STOP issue"; exit 1; }   # 出力全体が OPEN の 1 語のときだけ通す（行単位で照らさない）
   [ "$(wc -l < $D/approved-39.txt)" -eq 39 ] && [ -z "$(sort $D/approved-39.txt | uniq -d)" ] || { echo "STOP approved list"; exit 1; }
   $K get volumes.longhorn.io -o name > $D/eu-list.raw || { echo "STOP list rc=$?"; exit 1; }   # 一覧が取れなければ即止める
   cut -d/ -f2 $D/eu-list.raw | sort > $D/eu-list.txt
   [ -z "$(sort $D/eu-list.txt | uniq -d)" ] || { echo "STOP duplicate"; exit 1; }
   diff $D/approved-39.txt $D/eu-list.txt || { echo "STOP set differs"; exit 1; }       # 名前の集合が完全に一致（増減なし）
   n=0
   while read -r v; do
     $T/engine-upgrade.sh "$v" $EI --dry-run >> $D/eu-dryrun.log 2>&1 || { echo "STOP dry-run $v rc=$?"; exit 1; }   # 最初の NG で止める
     n=$((n+1))
   done < $D/approved-39.txt
   [ "$n" -eq 39 ] || { echo "STOP count $n"; exit 1; }
   echo "dry-run OK 39"
   ```

   実行の条件は三つ。一覧が取れたこと、一覧の名前の集合が承認した 39 本と完全に一致し重なりが無いこと、39 本すべての dry run が rc 0 であること。最後に `dry-run OK 39` が出なければ（0 件・途中の NG・一覧の失敗を含む）1 の更新に入らない。`echo` だけで続けることはしない。

1. 順に 1 本ずつ流す。**失敗を `tee` で隠さない**（パイプの最後の終了コードだけを見ない）。`set -e` が有効でも失敗を捕まえるため、終了コードは必ず `rc=0; <コマンド> || rc=$?` の形で取る（`<コマンド>; rc=$?` は `set -e` のもとでは `rc=$?` の前に抜ける）:

   ```sh
   set -o pipefail
   R=yuanying/k8s-manifests-fraction
   post() {  # <本文>  投稿が通った（rc 0 かつ URL の形が完全一致）ときだけ 0 を返す
     local u rc=0
     u=$(gh issue comment "$ISSUE" -R "$R" --body "$1" 2>> "$D/gh.log") || rc=$?
     # 出力全体を 1 つの文字列として照らす。URL 以外の行が 1 行でも混じれば通さない（grep -x は行単位なので使わない）
     [ "$rc" -eq 0 ] && [[ "$u" =~ ^https://github\.com/yuanying/k8s-manifests-fraction/issues/${ISSUE}#issuecomment-[0-9]+$ ]] || return 1
     echo "posted $u"
   }
   eu() {  # <表の番号> <volume>
     local n=$1 v=$2 rc cur secs log
     log=$D/eu-$v-$(date -u +%Y%m%dT%H%M%SZ).log      # この回だけのログ（前の結果を拾わない）
     rc=0; $T/engine-upgrade.sh "$v" $EI --dry-run > "$log.dry" 2>&1 || rc=$?
     cat "$log.dry" >> $D/engine-upgrade.log
     [ "$rc" -eq 0 ] || { echo "STOP dry-run $v rc=$rc"; return 1; }
     rc=0; cur=$($KUBECTL -n longhorn-system get volumes.longhorn.io "$v" \
       -o jsonpath='{.spec.image} {.status.currentImage} {.status.robustness} {.status.state}') || rc=$?
     [ "$rc" -eq 0 ] || { echo "STOP read $v"; return 1; }
     printf '%s\n' "$cur" | grep -Eqx '[A-Za-z0-9./:_-]+ [A-Za-z0-9./:_-]* [a-z]* [a-z]*' || { echo "STOP unexpected fields $v"; return 1; }
     post "before #$n $v cur=[$cur] to=$EI at $(date -u +%FT%TZ)" || { echo "STOP before-comment $v (not changed)"; return 1; }
     rc=0; $T/engine-upgrade.sh "$v" $EI > "$log" 2>&1 || rc=$?
     cat "$log" >> $D/engine-upgrade.log
     secs=$(grep -Eo 'done in [0-9]+s' "$log" | tail -n 1 | grep -Eo '[0-9]+' || true); [ -n "$secs" ] || secs=na
     post "exec #$n $v rc=$rc done_s=$secs at $(date -u +%FT%TZ)" || { echo "STOP exec-comment $v rc=$rc (result unknown on the Issue)"; return 1; }
     [ "$rc" -eq 0 ] || { echo "STOP $v rc=$rc"; return 1; }
     echo "exec rc=0 $v: now run the acceptance checks, then acc"   # rc 0 は検収の合格ではない
   }
   acc() {  # <表の番号> <volume> PASS|FAIL [合格しなかった項目,…]   検収を読み終えてから手で流す
     local n=$1 v=$2 r=$3 items=${4:-}
     case "$r" in PASS) [ -z "$items" ] || return 1 ;; FAIL) printf '%s\n' "$items" | grep -Eqx '[a-z-]+(,[a-z-]+)*' || return 1 ;; *) return 1 ;; esac
     post "accept #$n $v $r${items:+ failed=$items} at $(date -u +%FT%TZ)" || { echo "STOP accept-comment $v"; return 1; }
     [ "$r" = PASS ] || { echo "STOP $v accept FAIL"; return 1; }
   }
   eu <番号> <volume>
   # 下の「1 本ごとに確かめる」をすべて読む
   acc <番号> <volume> PASS        # または: acc <番号> <volume> FAIL attach,pods
   ```

   - `eu` が 0 以外を返したら、出力の見え方にかかわらず止める。`exec` の rc が 0 でも、`acc … PASS` が通るまで次の 1 本に進まない
   - Issue に載るのは、表の番号・ボリューム名・読んだ 4 つの値（形を確かめたもの）・入れる image・rc・`done in` の秒数・決めた語・時刻だけ。`engine-upgrade.sh` の出力と `gh` の stderr は `$D` にだけ残す
   - `acc` の FAIL の項目の語は、下の「1 本ごとに確かめる」に対応する `rc`・`attach`・`image`・`replica`・`pods`・`events`・`watch`・`probe`・`service`・`penelope` だけを使う

| # | ボリューム | 名前空間/PVC | 状態・注 |
|---|---|---|---|
| 1 | `pvc-0fac3150-d050-40db-8b4f-09861005717d` | natsumi/natsumi-penelope | detached（offline、数秒） |
| 2 | `pvc-3a665d04-c867-449a-a216-f8bb00658185` | natsumi/natsumi-myao | detached |
| 3 | `pvc-6b8f51fa-ba8e-4981-8a55-c8efb4ab96a7` | natsumi/natsumi | detached |
| 4 | `pvc-776575ae-8682-426b-8cac-693faf0ea734` | natsumi/natsumi-aki | detached |
| 5 | `pvc-97d0e829-b996-47ee-9f1e-efc42c2cce9e` | natsumi/natsumi-sentinel-penelope | detached |
| 6 | `pvc-625c8825-4571-43d8-9119-c006a4a48399` | monitoring/prometheus-…-0 | 段 3 で detached（replica 1） |
| 7 | `pvc-99c35b80-7928-4b9b-a4ac-3afa8e7a7b05` | monitoring/prometheus-…-1 | 段 3 で detached（replica 1） |
| 8 | `pvc-f05741e6-854e-4f98-b123-4fffcf75e121` | monitoring/storage-loki-0 | attached（chirico）。Prometheus を止めている間に流す |
| 9 | `pvc-29c27b73-984a-4e28-8af8-9d6014ba174e` | fraction-agents/data-calendar-keeper-0 | duchamp |
| 10 | `pvc-5c560ac9-895b-4e59-abe4-d3ee83bad930` | bookshelf/bookshelf-reviews | chirico |
| 11 | `pvc-984a7d6b-5e67-42a3-a453-58a86c302166` | fraction-agents/data-web-researcher-0 | chirico |
| 12 | `pvc-9d444744-1332-49e6-9c28-110631e2d948` | llm-proxy/llm-proxy-data | duchamp |
| 13 | `pvc-aee2ec0e-277d-4692-a977-04981f4201eb` | fraction-agents/data-gmail-agent-0 | chirico |
| 14 | `pvc-cee33164-a6f1-4632-83cb-0e8de0b799b6` | llm-proxy/llm-proxy-xai-data | duchamp |
| 15 | `pvc-fd7e7558-1b25-4606-8899-1d6a9af9f16d` | natsumi/mcp-relay | chirico |
| 16 | `pvc-8bcc81b3-eaaa-49fd-aa89-f706233e7016` | aphrael/hshelf-data | oeilvert |
| 17 | `pvc-bf2d7ef2-0a1d-4411-ab83-b41e5cf51fe6` | fraction-agents/data-news-agent-0 | oeilvert |
| 18 | `pvc-57a115c1-ab18-4377-bbf7-54fd55990ea3` | natsumi/penelope-memory-ritsuko | duchamp |
| 19 | `pvc-67b3c5df-6998-4ddf-a343-b6b0a1222f2e` | natsumi/penelope-memory-mana | duchamp |
| 20 | `pvc-b7a76034-f36e-45d9-813d-95d60c7fdeba` | natsumi/penelope-memory-sayaka | duchamp |
| 21 | `pvc-c67ffad1-9ea0-445b-a523-d486c43a0510` | natsumi/penelope-memory-myao | duchamp |
| 22 | `pvc-64e4d99e-356d-43d7-8566-c798bf9c5321` | natsumi/penelope-memory-natsumi | duchamp |
| 23 | `pvc-8bfc7fe8-9e04-4637-9384-aa4d766f048f` | natsumi/penelope-memory-aki | oeilvert |
| 24 | `pvc-9aae4b86-a62c-4fc6-81fc-5292aa8422dd` | fraction-agents/data-deep-researcher-0 | chirico |
| 25 | `pvc-e78670d4-a38d-4148-8341-57201966a447` | aphrael/hshelf-cache | oeilvert |
| 26 | `pvc-092a74ed-ea00-4778-a862-2754af440747` | fraction-agents/data-wiki-keeper-0 | chirico |
| 27 | `pvc-17012435-6836-4e78-adf0-772e414925d7` | natsumi/penelope-myao | duchamp |
| 28 | `pvc-ebb3eded-89de-46e6-9535-c7fdae8734ca` | natsumi/penelope-ritsuko | duchamp |
| 29 | `pvc-05dd06d4-e9c4-4def-b23f-4bda5e259d00` | natsumi/penelope-natsumi | duchamp |
| 30 | `pvc-93d8a5d9-c334-49ff-be4c-f23256868088` | natsumi/penelope-aki | oeilvert |
| 31 | `pvc-a1527add-ecf0-4b66-83a1-e2a26fdda1c0` | natsumi/penelope-sayaka | duchamp |
| 32 | `pvc-60808676-f7c5-4ba4-9568-d30e89a60a1e` | fraction-agents/data-vuln-responder-0 | chirico |
| 33 | `pvc-10fdb095-001f-4886-8f23-ea596605e3cf` | natsumi/penelope-mana | duchamp |
| 34 | `pvc-c6fbd833-21ba-42db-8d6e-1093481307f2` | fs/sites | chirico。古い形式の名前のエンジン。`sites-2`（`www.fraction.jp`） |
| 35 | `pvc-1d94c3ed-6b77-4077-83c1-cea28fb76628` | fs/data | oeilvert。古い形式の名前のエンジン |
| 36 | `pvc-c4944b75-7ed0-4cf4-adce-bb5723993ff8` | fs/h2 | chirico。300 GiB。`aphrael-2`・`comics-2` の NFS |
| 37 | `pvc-34f57da9-f33b-4383-ae3f-3fb864a8e164` | natsumi/kutara-house | chirico。**家**（作業の場と DM が乗っている）。始める前と終わった後に、ネメシス → 本人の DM の往復を確かめる（§0.3） |
| 38 | `pvc-5881192c-8fac-4482-af9a-3da2f791b5d1` | natsumi/penelope-memory | duchamp。**ペネロペの家**（`penelope-0`）。この後、ペネロペが応えるまで 39 に進まない |
| 39 | `pvc-b55cc882-527c-4978-88d5-e40def772926` | **natsumi/penelope** | duchamp。80 GiB。**ペネロペの家。最後** |

- 9〜33 は実使用の小さい順（2026-12-24）。家（37）は小さいが、作業の場が乗っているので、fs の 3 本の後、ペネロペの家の前に回した
- 38 の前に、ペネロペに作業の場で知らせる。**38 が終わって確かめが通った後、39 を始める前に、ペネロペが作業の場で応えることを確かめる。** 応えが無ければ 39 に進まずに止める（§6）。返事を待たずに進む例外は置かない
- 前回の本番では 1 本 5〜7 秒、確かめを含めて 1 本 15〜30 秒だった（前回の記録 §8.2）

1 本ごとに確かめる（合格したら次へ）:

- `engine-upgrade.sh` が rc 0（`done in Ns`）
- そのボリュームが同じノードで attached healthy（detached のものは detached のまま）、`status.currentImage` が v1.13.1
- Replica の CR の数が `numberOfReplicas` に戻り、running の replica が v1.13.1 の instance-manager にいる（`replicas.longhorn.io` の `status.instanceManagerName`）
- そのボリュームを使う Pod の UID と restartCount が前と同じ。その名前空間に `FailedAttachVolume`・`FailedMount` が出ていない
- `lh-watch.sh` にそのボリュームの degraded・faulted、replica の `error` が出ていない。`probe.log` に `FAIL` が増えていない
- 34（`fs/sites`）の後は `https://www.fraction.jp/` が 200、36（`fs/h2`）の後は `aphrael`・`comics-webdav`・`fs` の Pod が Running で restartCount が同じ（項目の語は `service`）
- 38・39 の後は `penelope-0` が Ready で restartCount が同じ。38 の後はペネロペの応えを待つ（上）
- Longhorn を使わない Pod の以前からの再起動（braque の NFS の `movies` など）は、止める理由にしない（前回の記録 §8.2。記録して続ける）
- ノードの iSCSI のセッションは見ない（ssh を持たない）。前回の手順書 §4.10 の「セッションの数が前と同じ」の代わりに、上の attach の失敗と Pod の再起動で見る。ノードを読む必要が出たら §0.2

止めどころ: rc 1（faulted・前の確かめで断った）、rc 2（600 秒の timeout）、上のどれかが合格しない → 次の Volume に進まずに止める（§5）。Replica の CR の数で断られたときも止める（前回の §9.5 のような手で消す操作は計画外）。

切り戻し: エンジンを v1.13.0 に戻すことはしない（`spec.image` を古い版に戻すことを断る検査は見当たらない、とされる（`kube-grant.md` 318 行）が、試していない。計画外）。止まったボリュームはそのまま、本人の判断を待つ。

### 段 7. Prometheus の再開と、完了の確認

1. ✋ 本人が Prometheus の `replicas` を 2 に戻す。ネメシスが、2 つの Pod が Running・Ready、2 本のボリュームが v1.13.1 のエンジン・v1.13.1 の instance-manager で attached healthy であることを読む
   - これが、本番で新しい NetworkPolicy の下で V1 のボリュームが新しくアタッチされる、計画の中で最初の確かな場面になる（段 5 の 10 で、ほかに作り直された Pod が無ければ）［推測］。`FailedAttachVolume` が出たら §5 で止める
   - Pod が前と別のノードに載ると、data locality で replica の rebuild が走る（前回の手順書 §4.10 の 2）。rebuild の間も healthy
   - Prometheus を止めていた時間（段 3 から Ready まで）を記録する
   - 本人が外のサービスの画面で、fraction の Check が up に戻ったことを見る
2. 完了の確認（ネメシス）:

   ```sh
   KUBECTL="kubectl --context=fraction" $T/lh-state.sh $D/after
   diff -r $D/before $D/after > $D/state.diff
   ```

   | # | 確認 | 合格 |
   |---|---|---|
   | 1 | 版 | `current-longhorn-version` v1.13.1。`ei-2f3240cb` の refCount が 0（消すのは段 8） |
   | 2 | ボリューム | 39 本とも `status.currentImage` が v1.13.1。attached 34 が healthy、detached は旧 natsumi の 5 本だけ |
   | 3 | replica | **attached のボリューム**は、running の replica の数が `numberOfReplicas`。**detached のボリューム**（旧 natsumi の 5 本）は replica が running にならないので、Replica の CR の数が `numberOfReplicas`、どれにも `failedAt` が無く、`spec.image` が v1.13.1 であることで見る。orphan 0 |
   | 4 | CRD | 28 個、`storedVersions` は `v1beta2` だけ |
   | 5 | 設定 | `settings.tsv` の差分が、版の入ったイメージの名前と、版が足した設定だけ。**2 つの Setting がふだんの値（5、block-if-contains-last-replica）** |
   | 6 | instance-manager | v1.13.1 の 4 つが running。v1.13.0 のものは、エンジンが残るものだけ running（前回と同じ形）。`error`・`unknown` のものが無い |
   | 7 | NetworkPolicy | 6 つ、`instance-manager` に 3260 の規則が無い |
   | 8 | Pod | クラスタ全体で Running / Completed 以外が無い。Longhorn を使う Pod の restartCount が `pods-before.txt` から増えていない（Prometheus の 2 つは作り直したもの） |
   | 9 | Argo CD | `longhorn` Synced・Healthy。`kube-prometheus` が Synced に戻っている |
   | 10 | 監視 | `probe.log`・`watch.log` の `FAIL`・degraded・faulted・`error` の数と時刻。Loki の規則の知らせに作業の外の critical が無い |
   | 11 | ノード | 8 台 Ready、Longhorn のノード 4 台が Ready・schedulable |

止めどころ: 1 で Prometheus がアタッチできない、2 の合格しない項目 → 段 8 に進まず、記録して本人に出す（完了としない）。

切り戻し: §7。

### 段 8. 古い EngineImage を消し、窓を閉じる 🔑 ✋（最後の独立した段）

担当: ネメシス。段 7 が合格し、監視が戻ってから行う。この段だけが失敗しても、監視は止まらない。

```sh
$K get engineimages.longhorn.io                       # ei-2f3240cb の REFCOUNT が 0
$K get volumes.longhorn.io -o json | jq --arg ei "$EI" '[.items[] | select(.status.currentImage != $ei or .spec.image != $ei)] | length'   # 0
$KM delete engineimages.longhorn.io ei-2f3240cb --dry-run=server
$KM delete engineimages.longhorn.io ei-2f3240cb
```

- 消すと DaemonSet `engine-image-ei-2f3240cb` とその Pod も消える（前回の記録 §9）
- 未使用の EngineImage の削除が webhook を通ることは `kube-grant.md` 451 行で未確認。dry run で確かめてから消す

止めどころ: refCount が 0 でない、または dry run が断られた → 消さずに止める（消さなくても動作には響かない［推測］。残すかは本人が決める）。消した後に `$K get engineimages.longhorn.io` が v1.13.1 のものだけであることを読む。

切り戻し: 消した EngineImage を作り直すことは `longhorn-maint` ではできない（`kube-grant.md` 311 行）。refCount 0 を確かめてから消すので、要らない見込み。

最後に:

1. 窓 B を閉じてもらう: Setting 2 つを読み直して作業の場に出し、本人に「作業終わり、閉じてよい」と知らせる。本人が `penelope-grant revoke --kube longhorn-maint --to nemesis` で閉じ、「閉じた」を見る
2. 記録（§9）。`lh-watch.sh` と probe を止める

段 8 で止まったときも、窓 B は閉じてもらう（消さなかった EngineImage は残してよい）。

## 5. 止める条件

次のどれかになったら、その場で止めて作業の場に出し、本人に知らせる。止めた後の対処は本人が決める。

| 条件 | 例・見方 |
|---|---|
| **faulted** | どれかのボリュームの robustness が faulted。`engine-upgrade.sh` が rc 1 で `is faulted` |
| **データが読めない** | Longhorn を使う Pod に I/O エラー（`kubectl logs`）。段 1 の md5 が合わない |
| **degraded のまま戻らない** | degraded が 10 分を超える、rebuild が進まない（replica が `error` のまま、`failedAt` が付いたまま） |
| **更新が止まる** | sync が 10 分で Succeeded にならない、rollout が 10 分で終わらない、CrashLoopBackOff、新しい EngineImage が `deployed` にならない、instance-manager が `running` にならない、`engine-upgrade.sh` が rc 2、`longhorn-global-manager` が 1 つも載らない |
| **attach が通らない（3260 の削除）** | `FailedAttachVolume`・`FailedMount`、Pod が `ContainerCreating` のまま 5 分、longhorn-manager・csi-plugin・instance-manager のログに iSCSI の login の失敗・`connection timed out`。NetworkPolicy を足す・消すのは計画外 |
| **バックアップが取れない** | 段 0 の Backup・SystemBackup が `Error`、dry run が断られる（予期しない拒否はすべて止める）、ディスクの空きが 20% を下回る、braque の空きが 500 GiB を下回る |
| **監視を止める時間** | 段 3 から 90 分に届きそう（§4 段 3） |
| **revision が違う** | 段 4 の照らし直しが合わない、Conflict が 3 回続く、`syncResult.revision` が段 2 の SHA と違う、main を止める合意が破られた |
| **想定外の再起動** | Longhorn を使う Pod の restartCount が増えた、UID が変わった（前回の手順書 §9.8 の古い remount の要求で消され、Running に戻るものは記録して続ける） |
| **差分が違う** | 段 2 の期待と違う。sync の後に OutOfSync が残る |
| **ペネロペが止まった** | §6 |
| **鍵** | 401（期限切れ・取り消し）→ 作業を止めて本人に確かめる。403 → 範囲外。別の身元でやり直さない。503 → 配布直後なら少し待つ（kubernetes コネクタの文書） |
| **計画外の操作が要る** | Setting を変える、replica の CR を消す、ノードに書く、ワークロードを再起動する、など |

## 6. ペネロペが止まったとき

ペネロペ（`natsumi/penelope-0`、duchamp）は fraction にいて、作業の中で止まりうる（特に段 6 の 38・39、duchamp の instance-manager の入れ替わり）。ADR 0009 175 行: その間のネメシスの見張りは本人が受ける。

止まったとみなす: Pod が Ready でない、restartCount が増えた、作業の場で 10 分以上返事が無い。段 6 の 38 の後は、ペネロペが応えるまで 39 に進まない（例外は置かない）。

**ネメシスの手は止める側だけ**:

- 次の Volume に進まない（流している 1 本は `engine-upgrade.sh` の終わりを待つ。途中で止める操作はしない）
- 本人に DM で知らせる（家が使えなければ console。§0.3）
- ペネロペのボリュームを外から読む: `natsumi/penelope`・`natsumi/penelope-memory` の Volume の state・robustness・`currentImage`、replica、`penelope-0` の Pod の状態とイベント、`lh-watch.sh` の出力
- Pod の削除・再起動、ボリュームの detach、切り戻し、ノードの変更は、**本人の一言の後**にだけ行う。その操作が計画に無ければ、計画を直して承認を取り直す

## 7. 切り戻し（まとめ）

**Longhorn はダウングレードできない**（v1.5.0 から。docs 1.13.1「Upgrade」12〜21 行、fleet-infra `infrastructure/longhorn/CLAUDE.md` 25・103 行）。

| どこまで進んだか | 戻せるか | 戻し方 |
|---|---|---|
| 段 1・段 2 | 戻す必要が無い | 本番に書いていない |
| 段 0a・段 0b の 3 | ボリュームのデータは変わっていない | 作った Snapshot・Backup・SystemBackup は残る（消せない。§3 の 12） |
| 段 3（Prometheus を止めた）まで | 戻せる | 本人が `replicas` を 2 に戻す |
| 段 4 の sync が一部でも入った後 | **戻せない** | 前に進めて直すか、本人の判断で下の復元 |
| 段 6 の途中 | 戻せない | 止まったボリュームはそのまま。古い EngineImage は残っているが、エンジンを戻す操作は計画外 |
| 段 7・段 8 の後 | 戻せない | — |

バックアップからの復元（どれも計画外。その時点で本人が決め、計画を直す）:

- **1 本のボリューム**: 段 0b（`lh1131-pre-<8 桁>`）か段 0a（`lh1131-full-<8 桁>`）のバックアップから新しいボリュームに restore し、ワークロードを止めて PV・PVC を付け替える。バックアップの後の書き込みは失われる。`longhorn-maint` では Volume を作れないので、本人の権限で行う
- **Longhorn の system restore**: SystemRestore は `longhorn-maint` に無い（`kube-grant.md` 314 行）。本人の権限で行う。今あるボリュームと PV・PVC は戻さない（前回の手順書 §8.2）
- etcd のスナップショットからの戻し（`porkadot etcd restore`）は、クラスタ全体を戻す最後の手で、本人だけが決める

## 8. 鍵と窓

`longhorn-maint` は `access` では申請できない。本人に、何の作業に何分要るかと、そのまま打てる命令を添えて直接頼む（kubernetes コネクタの文書）。

- 命令の形: `penelope-grant kube <権限> --to <住人> --for <時間>`（fleet-infra `docs/kube-grant.md` 150 行）。`--for` は Go の時間の書き方で、既定 1 時間、`10m`〜`8h`（yuanying/penelope-grant の README「kubectl の権限を渡す・閉じる」、`cmd/penelope-grant/kube.go` 43 行の `time.ParseDuration`）
- 渡す前に、本人が `penelope-grant --agent nemesis list` で、ほかの窓が開いていないことを見る（二人に重ねない）
- 渡してから sandbox で使えるまで長くて約 90 秒（同 README）。期限の約 70 秒後まで使えることがあるが当てにしない（`kube-grant.md` 421 行）
- 閉じる: `penelope-grant revoke --kube longhorn-maint --to nemesis`（または `list` に出た ID で `revoke <ID>`）。「閉じた」と時刻が出ることを本人が見る
- 頼むときに、承認した commit の URL を添える

**窓を閉じる・替える順**（交代・中断・期限切れのどれでも同じ。`kube-grant.md` の順）:

1. 本人が `penelope-grant revoke --kube longhorn-maint --to <住人>` で閉じる。**期限が切れていても印は残るので、期限切れでも revoke する**
2. 本人が「閉じた」と時刻が出たことを見る。**401 が返るようになっただけでは閉じたと扱わない**
3. 本人が Setting 2 つ（`concurrent-replica-rebuild-per-node-limit` 5、`node-drain-policy` block-if-contains-last-replica）が通常値かを読む。違えば本人が戻す
4. そのうえで次の窓を渡す。順は段 1b → 0a → 0b に合わせて **P→A→B**（P→A、A→B、中断後の頼み直しのどれも）

窓 P（ペネロペ）も技術的には書ける（`longhorn-maint` の範囲）。P で行うのは段 1b の `can-i` と `--dry-run=server` だけで、実物を作る・patch する・消すことはしない。

**残り時間の判定**: 基準は**実際の失効時刻**とする。窓を受けたら、本人が `penelope-grant --agent nemesis list` に出た失効時刻を作業の場に貼り、それを `$D/window.txt` に書く。残り = 失効時刻 − 今。受けた時刻 + 長さでは数えない（渡してから使えるまで最大約 90 秒あり、そのぶん実際の残りは短い）。失効後の約 70 秒の猶予は数えない。次の段・次の 1 本を**始める前**に、残りが下の値以上であることを確かめる。足りなければその段に入らず、今の段の終わりで止まり、上の順で頼み直す。

| 窓 | 始める前 | 残りがこれ以上 |
|---|---|---|
| A | 新しい Snapshot・Backup（1 本） | そのボリュームの見込み + 20 分（大きい 6 本は 1 本ごとに見込みを出す） |
| B | 段 0b の 3 | 150 分 |
| B | **段 3（Prometheus を止める）** | 120 分（段 3〜7 の見込み 80 分 + 余り） |
| B | **段 4（sync）** | 110 分。**sync は窓 B が切れても止まらない**ので、段 6 を窓の中で終えられないなら段 4 に入らない |
| B | 段 6 の新しい 1 本 | 15 分（`engine-upgrade.sh` の待ちの上限 600 秒 = 10 分、始める前の dry run と状態の読み 2 分、終わった後の確かめ 2 分、余り 1 分） |
| B | 段 8 | 15 分 |

再開の条件: 上の順で閉じたことと Setting を確かめた後に新しい窓を受け、段 0b の 5 の読み直し（`lh-state.sh`）を流して、止まったときの記録と違いが無いことを見てから、**止まった段そのものを頭から確かめ直して**始める（「次の段から」にはしない。途中の未処理分を飛ばさないため）。

**段 6 の途中で止まったときの再開**（`engine-upgrade.sh` は、すでに新しい image のボリュームに同じ image を渡すと 50〜51 行で断るので、済んだものを流し直さない）:

0. Issue の記録を読み、結果不明（`before` だけ）・未確定（`exec` だけ）の 1 本を拾う。未確定の 1 本は、検収（「1 本ごとに確かめる」）を読み直して `acc` を足すまで次に進まない。結果不明の 1 本は、下の 2 で分けてから扱う
1. 段 6 の 0 と同じく一覧を取り、取れなければ止める。名前の集合が承認した 39 本と完全に一致することを確かめる
2. 39 本を一本ずつ、`spec.image` と `status.currentImage` で三つに分ける
   - 済み: 両方が v1.13.1、かつ `robustness` が healthy（detached の 7 本は `state` detached で、`currentImage` が v1.13.1）
   - 未着手: 両方が v1.13.0
   - 進行中: `spec.image` が v1.13.1 で `currentImage` が v1.13.0、またはその逆
   - 判定できない: 読めない、どちらでもない値、faulted・degraded・unknown
3. **進行中か判定できないものが 1 本でもあれば、続けずに止め**、作業の場に出して本人の判断を待つ
4. 済みと未着手の和が承認した 39 本と完全に一致し、重なりが無いことを確かめる
5. **未着手のものだけ**に段 6 の 0 の dry run を流し直す。全部が rc 0 のときだけ続ける
6. 段 6 の表の順のまま、未着手のものだけを 1 から流す（1 本ごとに `eu` と `acc`）。38 が済みで 39 が未着手なら、ペネロペの応えを改めて確かめてから 39 を始める
7. 2 で「済み」に分けたものでも、Issue に `accept PASS` が無いものは、検収を読み直して `acc` を足してから先に進む

段 3〜6 の途中で窓が足りなくなったときは、新しい窓を待つ間も Prometheus を止めている時間（上限 90 分、§4 段 3）に数える。

| 窓 | 誰に | 何の作業 | 長さ | 頼む命令 |
|---|---|---|---|---|
| A | ネメシス | 段 0a。attached 34 本（§3.2 の決定で増減）の Snapshot・Backup の作成と、SystemBackup（`disabled`）の作成。見込みは 5〜6 時間（約 417.5 GiB、前回の速さで約 5.4 時間） | 8 時間（上限） | `penelope-grant kube longhorn-maint --to nemesis --for 8h` |
| P | ペネロペ | 段 1b。`can-i` と dry run だけ（実物は読まない） | 30 分 | `penelope-grant kube longhorn-maint --to penelope --for 30m` |
| B | ネメシス | 段 0b の差分のバックアップ（10〜20 分）、段 6 の dry run と 39 本の更新（30〜60 分）、段 8（数分）。段 2〜5 と段 7 の待ち（Prometheus の停止と再開、rollout）を含む | 3 時間 | `penelope-grant kube longhorn-maint --to nemesis --for 3h` |

- 窓 B の内訳の見込み［推測］: 段 0b 20 分、段 2〜5 で 30 分、段 6 で 60 分、段 7 と段 8 で 30 分、余り 40 分（段 8 を窓の終わり近くに置くので、期限が迫れば段 8 は窓を頼み直して別にしてよい）
- 窓 A で作り終えたものは、期限の後も Longhorn が処理を続ける［推測］。作り終えなかったものは、窓を頼み直す
- 期限の前に終われば、すぐに閉じてもらう

本人への依頼の文（例）:

> 計画（<承認した commit の URL>）の段 0a の Longhorn の全量バックアップのために、`longhorn-maint` を 8 時間お願いします。本番への書きです（Snapshot・Backup・SystemBackup（disabled）を作ります）。まず 1 本だけ試し、結果を見せてから残りに進みます。Setting は変えません。
> `penelope-grant kube longhorn-maint --to nemesis --for 8h`

## 9. 記録

- `docs/longhorn/results/upgrade-1.13.1/backup.md`（段 0a）と `1.13.1.md`（段 0b〜8）に残す。ペネロペの検証（段 1）は `verify.md` か、この PR のコメントへの参照。本人の一言（段 0a の 2 つ、main を止める合意、§3.2 の決定）もここに写す
- 時刻（UTC）、読み取りの結果、流した命令と出力の要点、バックアップの名前・所要時間・大きさ、窓の開閉の時刻、Prometheus を止めていた時間、sync から全 Pod まで、エンジンの 1 本ごとの所要、degraded・faulted・replica の失敗、監視の `FAIL`、Pod の再起動、計画との差
- 1 本ごとの前と後のコメントは、§0.3 の GitHub Issue に残す。記録の PR からその Issue を参照する
- `lh-state.sh` の出力、`watch.log`、`probe.log`、`engine-upgrade.log` は `~/lh-1.13.1/` に置き、要点を記録に写す
- 計画と実際の差は、作業の後に記録の PR で書く

## 10. この計画で決めないこと・気がかり

決めないこと（本人に委ねる）:

- **ithaca の dead man's switch**（段 0 の 3）。今は動いていない（§4 段 0「今」）。動かすか、別の形で満たすかは、この計画の外で決める。決まるまで本作業に入らない
- detached の 5 本のバックアップ（§3.2）
- Prometheus の停止・再開を誰が行うか。本人は代わってほしい（2026-12-25 10:36）が、`longhorn-maint` ではできない（`kube-grant.md` 212 行）。ペネロペが `replicas` を 0 にして元に戻す方法と Argo CD の selfHeal を確かめる（2026-12-25 10:37。`paused` は Operator の調整を止めるだけで Pod は止まらない）。権限が決まるまでは本人が行う
  - 代わる案が通ったとき計画に入れること（ペネロペ 2026-12-25 10:39）: 窓を閉じる前の止めどころは、`spec.replicas` が 2 に戻ったことに加え、Prometheus の 2 つの Pod が Running・Ready で、監視が再開したこと（`Watchdog` が流れ、fraction の dead man's switch の Check が up に戻ったこと。Check は本人が外の画面で見る）まで。期限が切れても監視は自動で戻らないので、ネメシスが止まったときに 0→2 に戻すのは本人の道として残す
  - 試験（本人の立ち会いで実際に同時に発行する）: `longhorn-maint` とこの権限で context と認証情報（受け取り用の Secret のキー・Sentinel のサロゲート）が分かれていること。片方を閉じても、もう片方が使えること
- 作ったスナップショット・バックアップ・SystemBackup をいつ消すか（`longhorn-maint` では消せない。スナップショットはディスクを使い続ける）
- 承認した PR をマージしてから作業するか（ADR 0009 216 行で、最初の計画に委ねられている）。この計画では「承認した commit の計画で作業し、記録の PR と一緒にマージする」形を案とする
- 段 8 の後に残る v1.13.0 の instance-manager（エンジンを持つもの）を片付けるか（前回は `runbook-old-instance-manager.md` で別に片付けた）

気がかり:

- **fleet-infra の `infrastructure/longhorn/CLAUDE.md` が今の運用と食い違う**: 16〜18 行は「`kubectl apply -k` を手で流す、admin の token」、301 行は「`instance-manager` に、どこからでも 3260 を通す規則が足される」（1.13.0 のとき）のまま。ADR 0002 と `kube-grant.md` は Argo CD の sync とする。直す PR はこの計画の外。ペネロペが fleet-infra #718（`4af65137`、2026-12-25 にネメシスが承認）を出した
- **dev（porkadot-dev、context `test`）がネメシスに無い**（`kubectl config get-contexts` は fraction・fraction-longhorn-maint・ithaca だけ）。前回のように dev で先に通すことはせず、段 1 のペネロペの検証で代える。検証の環境が本番と違う CNI なら、その結果は 3260 の削除の根拠にならない。ペネロペは simone に新しい隔離環境を作り、本番と同じ cnidaria v0.1.3 が通信制御を効かせた状態で確かめる（2026-12-25 10:33〜10:34）。ネメシスもその環境に入れるようにする（本人 10:35 了承）
- **上流の #14838**（2026-12-21、open）: force-delete した Pod の後始末が、まだマウントされているボリュームの VolumeAttachment を消しうる。v1.13.1 は #14182 で同じ処理が「Waiting for detach」も拾うようになった。影響する版は **未確認**。作業の間に Pod を force-delete しない
- **上流の #14798**（2026-12-17、open）: 止まった migration のエンジンが残ったボリュームで、live engine upgrade と migration が互いを待つ。本番に migratable なボリューム（RWX・live migration）は無い［事実: RWX 0］が、段 6 の dry run の前に、エンジンが 2 つあるボリュームが無いことを読む（`$K get engines.longhorn.io -o json | jq -r '.items | group_by(.spec.volumeName)[] | select(length > 1) | .[0].spec.volumeName'` が空）
- Release-Known-Issues の wiki に 1.12・1.13 の項が無い。1.13.1 の回帰の issue（`kind/regression` と `backport/1.13.2`）は 2026-12-24 に 0 件
- 段 6 では、ノードの iSCSI のセッションを見られない（前回は見ていた）
- Prometheus を段 3〜段 7 の間（上限 90 分）止めるので、`Watchdog` の途絶えで fraction の dead man's switch が本人に知らせる（§3.1）
- `kube-prometheus` の Application が OutOfSync の間、だれも sync しない（`replicas: 0` が Git の値に戻る）
- Prometheus と Loki のボリュームも Longhorn の上にある。braque の NFS が埋まるとバックアップが失敗し、監視も止まりうる（`kube-grant.md` 320 行）。braque の空きは未確認

## 11. 出どころ

- fleet-infra（main `ef204fe`、2026-12-24 に読んだ）: PR #635（head `992c4be`、merge `b63f797`）、`docs/adr/0002`・`0004`・`0009`・`0011`・`0012`、`docs/kube-grant.md`、`infrastructure/longhorn/CLAUDE.md`・`prod/kustomization.yaml`、`infrastructure/kube-prometheus/README.md`、`infrastructure/penelope-grant/README.md`、`apps/ithaca/identity/README.md`・`heartbeat.yaml`、`apps/penelope/penelope/operate/floor.yaml`、`scripts/argocd-sync.sh`、`argocd/apps/longhorn.yaml`
- yuanying/penelope-grant: `README.md`「kubectl の権限を渡す・閉じる」、`cmd/penelope-grant/kube.go`
- このリポジトリ: `docs/longhorn/runbook-upgrade-1.12-1.13.md`、`docs/longhorn/results/upgrade-1.12-1.13/`、`docs/longhorn/tools/`、`docs/k8s-upgrade/runbook-stage-1.md`・`results/stage-8/summary.md`、`docs/cp-replacement/runbook.md`
- 上流: https://github.com/longhorn/longhorn/releases/tag/v1.13.1 、longhorn/website の `content/docs/1.13.1/`（`deploy/upgrade/_index.md`・`upgrade-engine.md`・`instance-manager-pods-during-upgrade.md`・`longhorn-manager.md`、`important-notes/_index.md`）、https://github.com/longhorn/longhorn/wiki/Release-Known-Issues 、issue #14838・#14798・#14822
- 本番の読み取り（2026-12-24 09:00〜10:00Z ごろ、`--context=fraction` と `--context=ithaca`、get と `auth can-i` だけ）
