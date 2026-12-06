# リポジトリ名の付け方

新しくGitのリポジトリを作るとき、リポジトリ名（リポジトリのフォルダ名）をどの書き方にするかを定めます。
人や生成AIが、リポジトリを作るたびに違う書き方を選ばないようにするための規約です。

## 1. 位置付けと適用範囲

- 本書は、新しく作るリポジトリの名前を決めるときと、リポジトリを改名するかを決めるときに使います。
- リポジトリの中のファイル名・フォルダ名、Pythonのパッケージ名、設定のキー名は、本書の対象ではありません。
  それぞれの規約（[Python CLI開発基本方針](python-cli-development.md)、[CLIリポジトリREADME執筆規約](readme-writing.md)、[YAML記述規約](yaml-style.md)）に従います。
- 対象リポジトリの指示や個別の依頼が別の名前を求めるときは、そちらを優先します。
- 既存のリポジトリを、本書だけを理由に改名しません（5章）。

## 2. 書き方を選ぶ

リポジトリが配るもの（成果物）の種類で、書き方を決めます。

| リポジトリの種類 | 書き方 | 例（作者の公開リポジトリ） |
| --- | --- | --- |
| Windows系のスクリプト（PowerShell・AutoHotkey・WSH・BAT・CMD・VBA） | UpperCamelCase。先頭に種類を示す接頭辞を付ける（3章） | `PSFileOrganizer`、`AhkTucknHotkey`、`WshFileSystem` |
| Node.jsのパッケージ・ツール | kebab-case | `node-fs-hospitality`、`node-wsh-packager` |
| Pythonのパッケージ・CLI | snake_case | `tkn_excel_note` |
| それ以外 | そのつど決める。基本はkebab-case | `tkn-development-standards`、`tkn-codex-plugins` |

- 「それ以外」には、複数の言語を併用するリポジトリ、機器・サービスの管理や記録のリポジトリ、IaC、規約・文書、生成AIのSkillやプラグイン、スライドや動画の制作のリポジトリが入ります。
- 種類は、リポジトリの中にあるファイルの言語の数や量ではなく、成果物で決めます。
  管理や記録が役割のリポジトリに、補助のスクリプトがPythonで入っているだけでは、Pythonのリポジトリにしません。
  GitHubが表示する主な言語（Languages）でも決めません。
- 成果物が2つ以上の言語にまたがるときは、「それ以外」とします。
- 名前を決めるのは、リポジトリを作るときです。
  後から補助のスクリプトの言語が増えても、名前は変えません。

### 2.1. 書き方ごとの理由

- Windows系のUpperCamelCaseは、Windowsの名前の付け方（PowerShellのモジュール・コマンドレット、.NETの型）に合わせています。
- Node.jsのkebab-caseは、npmのパッケージ名に合わせています。
  npmのパッケージ名には、大文字を使えません。
- Pythonのsnake_caseは、`import` で使うパッケージ名に合わせています。
  `import` する名前には `-` を使えません。
  リポジトリ名とパッケージ名をそろえると、どのリポジトリのコードかを名前から探せます。
- 「それ以外」のkebab-caseは、URLやコマンドで入力しやすく、GitHubで広く使われている書き方です。

## 3. Windows系の接頭辞

Windows系のリポジトリ名は、種類を示す接頭辞で始めます。
エクスプローラーやGitHubの一覧で、同じ種類のリポジトリが並び、名前だけで実行環境が分かるようにするためです。

| 種類 | 接頭辞 | 例 |
| --- | --- | --- |
| PowerShell | `PS` | `PSFileOrganizer`、`PSMarkdownFrontmatter` |
| AutoHotkey | `Ahk` | `AhkTucknHotkey`、`AhkUtil` |
| WSH（JScript・VBScriptのモジュール） | `Wsh` | `WshFileSystem`、`WshUtil` |
| WSH（`.wsf` のアプリ） | `Wsf` | `Wsf<Name>` |
| BAT・CMD | `Cmd` | `Cmd<Name>` |

- 接頭辞の後ろは、何をするものかを表す英語の名前を、UpperCamelCaseで続けます。
- 表にない種類（VBAなど）は、既存のリポジトリの名前を見て決めます。
  接頭辞を付けなくてもかまいません（例：`ExcelHelperToolsWithVBA`）。
- WSHとBAT・CMDは、新しく作る場面が限られます（[スクリプトの言語の選び方](script-language-selection.md)の6章）。
  上の接頭辞は、既存のリポジトリを読むときと、起動口だけのリポジトリを作るときに使います。

## 4. Pythonのリポジトリ名とコマンド名

- リポジトリ名はsnake_caseにし、原則として `import` で使うパッケージ名とそろえます。
  パッケージ名を別にする理由があるときは、そろえなくてもかまいません（[Python CLI開発基本方針](python-cli-development.md)の4.2）。
- `uv tool install` などで入れて実行するコマンドの名前は、kebab-caseにします（[Python CLI開発基本方針](python-cli-development.md)の4.2）。
  例：リポジトリ `tkn_excel_note` のコマンドは `tkn-excel-note`。
- 所有者や製品群の共通の接頭辞を付けるときは、リポジトリ名では `<prefix>_`、コマンド名では `<prefix>-` にします。
  例：作者（Tuckn）は、リポジトリ名に `tkn_`、コマンド名に `tkn-` を使っています。
- 設定やデータのフォルダに使うapplication IDは、リポジトリ名から作ります（[Python CLI開発基本方針](python-cli-development.md)の6.2）。
  リポジトリ名を変えると、application IDも変わるため、名前は作るときに決めます。

## 5. 既存のリポジトリ

本書だけを理由に、既存のリポジトリを改名しません。
リポジトリ名は、cloneした先のパス、remoteのURL、ほかの文書からのリンク、Pythonではapplication IDに使われており、変えると直す所が多いためです。

次のときに、2章で名前を選び直します。

- リポジトリの役割が変わり、今の名前が中身とかけ離れた・誤解させるようになったとき。
- リポジトリを分ける・まとめるとき。

改名するときは、CHANGELOGに、前の名前・新しい名前・利用者が直す所を書きます（[CHANGELOG規約](changelog-writing.md)）。

## 6. 作業フォルダ名との関係

作業ファイルの置き場（`.local/data/<datetime_work-id>/` など）の作業名は、既定でkebab-caseにします（[Python CLI開発基本方針](python-cli-development.md)の4.5）。
Pythonのリポジトリ名やWindows系のフォルダ名を作業名にそのまま使うときだけ、その書き方（snake_case・UpperCamelCase）のままにします。
Pythonで作業するだけでは、作業名をsnake_caseにしません。

## 7. 根拠

- 2章の4つの区分は、2026-12-06に作者が定めました。
  それまでは、作者のリポジトリの名前に表れた慣例で、独立した規約としては書かれていませんでした。
- 例に挙げた名前は、2026-12-06に、作者のGitHubの公開リポジトリの一覧で確かめました。
- npmのパッケージ名に大文字を使えないことは、npmの `package.json` の説明（`name` の項）によります。
  <https://docs.npmjs.com/cli/configuring-npm/package-json#name>
- Pythonのモジュールの名前を小文字にし、読みやすくなるなら `_` で区切ることは、PEP 8（Package and Module Names）によります。
  <https://peps.python.org/pep-0008/#package-and-module-names>
