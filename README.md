# shared-workflows

`iba-yusuke-lab` の複数のリポジトリで使う GitHub Actions の仕組みを置く。

| 置いてあるもの | 中身 |
| --- | --- |
| [GitHub Actions CI](#github-actions-ci)（`gha-lint.yaml`） | ワークフローを arbitre・ghalint と独自の規約で検査する reusable workflow |
| [Gitleaks](#gitleaks)（`gitleaks.yaml`） | PR で積んだコミットのクレデンシャルを gitleaks で検査する reusable workflow |
| [Runner Switch](#runner-switch)（`runner-switch.yaml`） | Blacksmith の使用量を見て、org のリポジトリのランナーを切り替える bot |

## public のリポジトリに置くための決まり

このリポジトリは public で、コード・履歴・PR・Issue・Actions のログが外から見える。

- **private のリポジトリの名前と、CI の使用量をここに書かない**
  - コード・README・コミット・PR の本文・Issue・Actions のログのどこにも出さない
  - 名前が必要な設定は、このリポジトリの Repository variables に置く（variables の値は外から見えない）
  - Runner Switch は、使用量と結果をログではなく変数に書き、private のリポジトリの名前をログで伏せる
- **ワークフローは GitHub のランナーで走らせる**
  - public のリポジトリでは標準のランナーが無料で、org の無料枠も減らない
  - fork からの PR が `runs-on` を書き換えても、org の Blacksmith で走らないようにする
- **fork からの PR のワークフローは承認してから走らせる**
  - Settings → Actions → General → Fork pull request workflows を「Require approval for all external contributors」にしてある

## reusable workflow の呼び方

呼ぶ側は起動の条件（`on:` と `paths`）だけを持ち、検査の中身はこのリポジトリを SHA で固定して呼ぶ。

```yaml
jobs:
  lint:
    name: GitHub Actions CI
    permissions:
      contents: read # checkout と arbitre の online の検査
    uses: iba-yusuke-lab/shared-workflows/.github/workflows/gha-lint.yaml@<SHA> # v1.0.0
    with:
      runner: ${{ vars.RUNNER || 'blacksmith-2vcpu-ubuntu-2404' }}
```

- `runner` を呼ぶ側から渡すのは、`vars.RUNNER` を呼ぶ側のリポジトリの変数で決めるため
- 同じ org の reusable workflow は「Allow OWNER」で通るが、その中の action は呼ぶ側のリポジトリの「使える action」の設定で判定される
  - arbitre と ghalint は action を使わずに GitHub Releases から落とすので、呼ぶ側で許可する action は `actions/checkout` だけ
- 中身を変えたら、タグを打って呼ぶ側の SHA を上げる

## GitHub Actions CI

呼ぶ側の `.github/workflows/` と `.github/actions/` を、arbitre・ghalint と独自の規約（`defaults.run.shell: bash` と全ステップの `name`）で検査する。

arbitre は actionlint の fork で、actionlint の検査と、zizmor の監査に対応するルールを 1 つで持つ。

- lint のバージョンは、呼ぶ側の `mise.toml` に `github:jdx/arbitre` などがあればそれを、なければ `gha-lint.yaml` の既定値を使う
- shellcheck の規則は、呼ぶ側の `mise.toml` の `env.SHELLCHECK_OPTS`、`.shellcheckrc` の順に探す
- shellcheck の配布物は、呼ぶ側の `mise.lock` に shellcheck があればその URL とチェックサムで、なければ `gha-lint.yaml` に固定した URL とチェックサムで確かめる
  - ランナーの CPU に合わせて、`mise.lock` の `linux-x64` か `linux-arm64` を使うので、`runner` には x64 か Arm の Linux ランナーを渡す
- arbitre・ghalint の設定（`.github/arbitre.yaml`・`.github/ghalint.yaml`）は、それぞれの道具が呼ぶ側のリポジトリから読む
  - arbitre は `.github/arbitre.yaml` がなければ `.github/actionlint.yaml` を読み、どちらにも `profile` がなければ `default` の profile で検査する
  - arbitre は `.github/zizmor.yml` を読まないので、zizmor の設定は `.github/arbitre.yaml` に移す

## Gitleaks

PR のベースブランチから HEAD までのコミットを gitleaks で検査する。

- 呼ぶ側の `mise.lock` に gitleaks があれば、その URL とチェックサムで配布物を確かめる
  - なければ `gitleaks.yaml` に固定した URL とチェックサムを使う
  - gitleaks の配布物には attestation がないので、ハッシュを固定して確かめる
  - ランナーの CPU に合わせて、`mise.lock` の `linux-x64` か `linux-arm64` を使うので、`runner` には x64 か Arm の Linux ランナーを渡す
- `pull_request` 以外から呼ぶと、検査する範囲が決まらないので落ちる

## Runner Switch

Linux のジョブを Blacksmith と GitHub のランナーのどちらで走らせるかを、Blacksmith の使用量を見て bot が切り替える（`.github/workflows/runner-switch.yaml`、本体は `.github/scripts/runner_switch.py`）。

### なぜ bot に任せるか

Blacksmith は無料枠（月 3,000 分、毎月 1 日に戻る）を超えても止まらず、超えた分を課金し続ける。

GitHub のランナーは、org に支払い方法がないので、無料枠（月 2,000 分）が尽きた時点で止まり、課金は起きない。

そこで、月の前半は Blacksmith で走らせ、使用量がしきい値を超えたら GitHub のランナーに替える。

切り替えを人がメールを見て行うと、見落としたときに課金が続くので、bot に任せる。

しきい値と確認の頻度を決めた経緯は、利用側のリポジトリの ADR にある。

### 仕組み

見張るリポジトリの Linux のジョブは、`runs-on: ${{ vars.RUNNER || 'blacksmith-2vcpu-ubuntu-2404' }}` と書く。

bot は 6 時間ごとに次を行う。

1. 見張るリポジトリの run から、今月 Blacksmith のラベルで始まったジョブを集め、ジョブごとに分未満を切り上げて足す
   - Arm と 2 vCPU より大きいランナーは、ラベルから読んだ重みで無料枠の x64 の 2 vCPU の分に直す
2. 1,800 分（無料枠の 60%）以上なら、見張るリポジトリの変数 `RUNNER` を GitHub のランナーにし、Issue を立てる
   - 切り替え先は、そのリポジトリの直近の Blacksmith のジョブのラベルと同じ CPU の `ubuntu-24.04` か `ubuntu-24.04-arm` にする
   - CPU を合わせるのは、`mise.lock` が片方の CPU の配布物しか持たないリポジトリがあり、違う CPU では CI が落ちるため
3. 1,800 分未満なら `RUNNER` を消して Blacksmith に戻し、Issue を閉じる
4. 見張るリポジトリに、確認した時刻 `RUNNER_CHECKED_AT` と今月の分数 `RUNNER_BLACKSMITH_MINUTES` を書く

- 月が替わると 3 に当たって Blacksmith に戻る
  - ただし月初から 12 時間は `RUNNER` を消さずに待つ
  - Blacksmith の月の切り替わりが UTC の 0 時かどうかを確かめておらず、先に戻すと前月の枠を超えた分として課金されうるため
- 人が手で `RUNNER` を変えても、次の確認で bot があるべき値に戻す
  - bot を止めて手で切り替えたいときは、Actions の画面でこのワークフローを Disable にする
- 48 時間より前に作られた run は数え終えたものとして、分数を変数 `RUNNER_SWITCH_STATE`（このリポジトリ）に足し、次からは数え直さない
  - 毎回月初から数え直すと、月末には 1 回で数千回 API を呼び、GitHub App のトークンの上限（1 時間 5,000 回）に届くため
  - 中身を消すと、次の回が月初から数え直す（数分かかる）
  - `MANAGED_REPOS` を変えたときも、次の回が月初から数え直す
- bot は GitHub のランナーで走る
  - このリポジトリは public なので、org の GitHub の無料枠を使い切っていても止まらず、月が替わったときに確実に戻せる
- 結果はログに出さない
  - 今月の分数は、見張るリポジトリの変数 `RUNNER_BLACKSMITH_MINUTES` で見る
  - 手で起こした dry-run の結果は、このリポジトリの変数 `RUNNER_SWITCH_DRY_RUN` に書く
  - Issue は、変数 `RUNNER_SWITCH_ISSUE_REPO` が指す private のリポジトリに立てる

### 数えない分

- 48 時間より前に作られた run を再実行したときのジョブ
  - run の作られた時刻で数える区間を決めていて、締めた区間には戻らないため
- `blacksmith-` で始まらないラベルの Blacksmith のランナー
  - そうしたランナーを使い始めたら、`BLACKSMITH_LABEL_PREFIX` を見直す

### bot が止まったときの警報

| 警報 | いつ鳴るか |
| --- | --- |
| ワークフローの失敗の通知 | bot が落ちたとき |
| 見張るリポジトリの CI の警告（`RUNNER_CHECKED_AT` が 1 日より古い） | bot が落ちた翌日から。<br>PR の画面で見える |
| Blacksmith の 80% のメール | bot が遅れて 2,400 分を超えたとき |
| Blacksmith の Total spend alert（$1） | 課金が始まったとき |

警報が鳴ったら、このワークフローの実行履歴を見て、落ちていれば直す。

直すまでの間は、見張るリポジトリで `gh variable set RUNNER --body ubuntu-24.04-arm` を実行し、手で GitHub のランナーに替える。
Blacksmith で x64 のラベルを使っていたリポジトリは、`ubuntu-24.04-arm` でなく `ubuntu-24.04` にする。

### 見張るリポジトリを足すとき

Blacksmith を使うリポジトリは、すべて見張るリポジトリに足す。
Blacksmith の無料枠は org 全体で数えるので、1 つでも抜けると bot が少なく数え、しきい値を超えても切り替わらないため。

1. このリポジトリの変数 `MANAGED_REPOS` に、リポジトリ名をカンマ区切りで足す
2. GitHub App `iba-lab-bot` の install 先に足す
3. Blacksmith の install 先と、org の Settings → Actions → Runner groups に足す
4. そのリポジトリの Linux のジョブの `runs-on` を上の形にし、`RUNNER_CHECKED_AT` の警告を CI に足す

### 必要な設定

すべてこのリポジトリの Settings → Secrets and variables → Actions に置く。

| 名前 | 種類 | 中身 |
| --- | --- | --- |
| `MANAGED_REPOS` | variable | 見張るリポジトリの名前のカンマ区切り（org 名は付けない） |
| `RUNNER_SWITCH_ISSUE_REPO` | variable | 切り替えたときの Issue を立てるリポジトリの名前（private のもの。`MANAGED_REPOS` のどれか） |
| `IBA_LAB_BOT_CLIENT_ID` | variable | GitHub App `iba-lab-bot` の Client ID |

- GitHub App `iba-lab-bot` には、Actions の read と、Variables と Issues の read and write が必要
- 秘密鍵は置かず、bot は GitHub App の workload federation で、このジョブの OIDC トークンを GitHub App のトークンに交換する
  - このリポジトリは public なので、秘密鍵を置くと、漏えいしたときに GitHub App の全権限で install 先のすべてに届く
- GitHub App `iba-lab-bot` の Credentials → Workload federation に、次のポリシーを置く
  - Repository は `iba-yusuke-lab/shared-workflows`
  - Workflow は `.github/workflows/runner-switch.yaml`
  - Branch は `main`
  - Trigger events は Selected events で、`schedule` と `workflow_dispatch`
- ポリシーに合わない run は `401 Federated credential authentication failed` で落ち、ログに OIDC トークンの claim が出る
  - Branch / Workflow / Trigger events のどれが claim と違うかを、ログの claim と見比べる
- org の Free プランでは、private のリポジトリから org の variables と secrets を読めないので、リポジトリ単位で置く
