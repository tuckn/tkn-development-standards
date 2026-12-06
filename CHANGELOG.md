# Changelog

## Unreleased

- Python CLI開発、README・関連文書の執筆、YAML記述の3規約を独立した正本として収録。
- READMEとYAMLの規約をPythonから独立して適用できるように適用範囲を明確化。
- 作者のCLI prefix（`tkn-`）・設定namespace（`tkn`）・application IDの例・公開済みの参考リポジトリと参考READMEを、各規約の適用例として収録。
- 実環境パス・Vault固有schemaと旧日時移行規則は共通規約から分離。
- YAML記述規約で、`type` に限っていた引用符なしの規則を日付・日時・パス以外の文字列全般へ広げ、5章として独立。UUID・ハッシュなどの識別子の表記と、キー名・未設定値の表記など用途ごとに定める項目を追加。
- README執筆規約に、タイトル（H1）を `<表示名> — <副題>` の形式で書く規則を3.4として追加。表示名はリポジトリ名から作り、リポジトリ名・コマンド名は併記しない。従来の3.4は3.5へ繰り下げ。
- README・CHANGELOG・docsの役割、docs直下への配置、正本と時点を持つ記録の区別を継承。
- README執筆規約4.1で、公開リポジトリの利用者向けのインストール・更新を、clone不要の `uv tool install git+https://…` と `uv tool install --reinstall git+https://…` を基本とする形に変更。cloneからの `uv tool install .` は未公開時の基本手順か開発の説明に置く。
- Python CLI開発基本方針5.1を同じ方針に変更し、公開repositoryの通常のinstallation・更新をGitHub URLの形式にした。14章の受入条件に、公開後のGitHub URLからのinstallationを追加。
- Python CLI開発基本方針6.2で、application IDを「repository名を変更しても安易に変更しない」とした規則を改めた。application IDはGitHubのoriginのrepository名から作り、repository名を変更したときと、名前や役割とかけ離れた・誤解させるときは変更する。変更時はCHANGELOGに旧いdirectory・新しいdirectory・移し方を記載する。例の3行目を `tkn_genai_chat_note` に更新。
- Python CLI開発基本方針7章に、data・state・cacheの区分がXDG Base Directory Specification（0.8）に倣うことと、stateの基準（dataに置くほど重要でないもの）を追加。4.5・13.2とREADME執筆規約3.1で、評価・調査のレポートや実機検証結果を `.local/state` から `.local/data` へ移し、`.local/state` は実行log・run report・進捗やcheckpointなど、失っても作業の成果が残るものに限った。
- Python CLI開発基本方針4.5とREADME執筆規約3.1で、変更前バックアップの置き場を `.local/data` から `.local/backups/<datetime_work-id>/` に分けた。後で必要な資料と、変更を確認した後に削除できる控えを区別するため。data・backups・stateには同じ作業名を使う。
- 改行コード・文字コード規約（`docs/line-endings-and-encoding.md`）を追加。テキストファイルはLF・BOMなしのUTF-8を基本とし、BAT・CMD（`.bat`・`.cmd`）、PowerShell（`.ps1`・`.psm1`・`.psd1`）、AutoHotkey（`.ahk`）、WSH（`.vbs`・`.wsf`・WSH用の `.js`）、VBAのエクスポート（`.bas`・`.cls`・`.frm`）はCRLFとした。各形式の文字コード（BOM付きUTF-8・CP932など）、`.gitattributes` の例、編集時の確認、実機で確かめた環境を収録。PowerShellは版を問わずCRLFとし、Linux・macOSでshebangから起動するスクリプトだけLFとする。`.js` は既定でLFとし、WSH用だけをパスで指定する。
- Python CLI開発基本方針の3.3・4.2・14章とYAML記述規約の6章から、改行コード・文字コード規約を参照するようにした。標準リポジトリ構成に `.gitattributes` を追加。
- コードで描くモーショングラフィックス動画の制作ガイドライン（`docs/motion-graphics-video-production.md`）を追加。1分の紹介動画を3版作った経験から、品質を決めたもの、関門と採点、確かめる道具、時刻だけで描く作り方と決定性の落とし穴、場面のつなぎ・製品の画面・文字の見た目、読む時間の目安、書き出し（別のブラウザーで並べて撮る、動きのぶれ、BT.709の色の印）、音、参照の動画の渡し方、動画用の枠組みを入れるかの判断をまとめた。規約ではなく、実例1本で確かめた目安とした。
- 動画の制作のガイドラインに、生成AIの推論が走るところを3.5として追加。推論するのはシナリオ・計画・コードを書くとき、画像と測った値で採点するとき、別の生成AIがコードをレビューするときで、書き出し・音の組み立て・確かめる道具では推論しないことを、表とシーケンス図で示した。
- Markdown記述規約（`docs/markdown-style.md`）を追加。見出しとリストはどちらも文書の階層を示してエディターで畳めること、見出しはさらにアウトラインとリンクの先になることを整理した。見出しにするかは「そこへリンクしたいか」「アウトラインから飛びたいか」を目安にし、数個の項目をまとめる分類の印は、リストの項目にして中身を入れ子にする。太字の1行や、太字のラベルの直後に置くリストを、見出しの代わりに使わない。markdownlint（MD036・MD032）、pandoc 3.9.0.2、Obsidianで確かめた根拠を収録。README執筆規約の5.3から参照するようにした。
- スクリプトの言語の選び方（`docs/script-language-selection.md`）を草案として追加。処理の種類より先に、動く場所（Obsidian・ブラウザーならJavaScript、Officeの中ならVBAなど）と既存の共通処理で言語を決め、それ以外はPython（uv）を基本にする順番を定めた。PowerShellは、Windowsの機能を呼ぶ短い処理と、uvやPythonを前提にできないPCで動かすものに使い、厚くなったらPythonに移す。Node.jsは、2つの条件のほかは、npmのライブラリをプログラムから呼ぶ必要があるときに使い、HTML・Webが絡むことや参考資料の言語だけでは選ばない。外部パッケージが要ることだけではPythonをやめない（uvのinline script metadata）。BAT・CMD・AutoHotkey・VBA・bash・WSHを使う場面、複数の言語をつなぐ形、既存のスクリプトを書き直すとき、まだ決まっていない点を収録。Node.jsのモジュールの拡張子とuvのinline script metadataは、実機で確かめた。
- スクリプトの言語の選び方を、草案から正式な指針にした。PowerShellは、インストールなしで動くことを理由に選ぶときだけWindows PowerShell 5.1で動くように書き、それ以外はPowerShell 7を前提にしてよいとした。そのときは、スクリプトの先頭の `#Requires -Version 7` とREADMEに要る版を書く。9章「まだ決まっていない点」からこの点を外した。
- CHANGELOG規約（`docs/changelog-writing.md`）を追加。CLIに限らず、Gitで管理するすべてのリポジトリ（スライドや動画の制作フォルダ、文書・ノートのリポジトリを含む）の直下に `CHANGELOG.md` を置く。Gitで管理するのは履歴を残すつもりがあるため。新しいリポジトリでは管理を始めるときに作り、まだないリポジトリでは確かめられる履歴から作る。版の番号がないリポジトリは、変更した日ごとの節にする。README執筆規約3.1とPython CLI開発基本方針11.7は、共通の決まりをこの規約に任せた。
- 文書の中の「道具」という言い方を、日本語の説明文で普通使う「ツール」に改めた（動画の制作のガイドライン、Markdown記述規約、スクリプトの言語の選び方、README執筆規約、CHANGELOG規約）。動画の制作のガイドラインの3.4は「確かめるツール」、10章は「ツールの選び方」になった。決まりの中身は変わらない。前の項目の「確かめる道具」は、「確かめるツール」と読む。
- 日本語の用語の使い分け（`docs/japanese-terms.md`）を追加。日本語の文書で、ソフトの種類を呼ぶ「サービス」「アプリ」「ツール」「スクリプト」の、指すもの・指さないもの・例文と、隣の言葉（AIエージェント、CLI・コマンド、パッケージ・ライブラリ、コネクタ、Skill・Bot）、境目の例を定めた。ツールは、AIエージェントの機能と、PCに入れて名前で呼ぶものの両方を指し、紛れるときは持ち主をつける。アプリは画面のあるソフトだけで、CLIは含めない。Claude Code・Codex・GitHub Copilotは「AIエージェント」と呼び、ツールともアプリとも呼ばない。自作のCLIも、入れて名前で呼ぶならツール（CLI）で、スクリプトとは呼ばない。Python CLI開発基本方針の「アプリケーション」は、設計の言葉として残す。作業の大きな区切りを「工程」、データを流す中の1つずつを「処理」と呼ぶことと、英語の直訳（「道具」「段」）を避けることも収録した。ほかの文書の言い方は、まだこの規約に合わせていない。
- 改行コード・文字コード規約の4章の「生成AIのツール」（2か所）を、日本語の用語の使い分けに合わせて「AIエージェント」に改めた。決まりの中身は変わらない。
- Markdown記述規約に、リストの入れ子のインデントを5章として追加。入れ子にする行は、親の項目の本文が始まる桁に揃える（箇条書きの下はスペース2つ、番号付きの下は3つ。CommonMarkの規則と同じ）。マーカーの後ろのスペースは1つにし、タブは使わない。番号付きの項目の下をスペース2つで字下げすると、CommonMarkでは子の項目にならない。幅を4つに固定しない理由と、CommonMark 0.31.2・markdownlintのMD007・Google Markdown style guide・Obsidian 1.15.1で確かめた根拠を収録。ObsidianはTabキーでスペース4つを入れるため、合わせる手段が決まるまでは手で直す。従来の5章「根拠」は6章へ繰り下げ。READMEとREADME執筆規約の5.3の案内も合わせた。既存の文書のインデントは、まだ直していない。
- Python CLI開発基本方針の4.5・13.2とREADME執筆規約3.1で、評価・調査のレポートの置き場を `.local/data` から `.local/reviews/<datetime_work-id>/` に分けた。対象を読んで・調べて、評価・指摘・推奨を述べた、人が読む文書を置き、どんな評価・指摘があったかを、後から作業をまたいで探せるようにする。自分の作業の実施結果・検証の記録と、scriptやtoolが出した結果は、今までどおりstate（後で必要なものはdata）に置く。同じ名前を使う区分は、data・reviews・backups・stateになる。
- 動画の制作のガイドラインの2章と5.4で、画面の背景を指す「地」（暗い地・明るい地・白い地・地の明暗）を、日本語の技術文書で普通使う「背景」に改めた。決まりの中身は変わらない。
- リポジトリ名の付け方（`docs/repository-naming.md`）を追加。リポジトリが配るもの（成果物）の種類で書き方を決める。Windows系のスクリプト（PowerShell・AutoHotkey・WSH・BAT・CMD・VBA）はUpperCamelCaseにして種類の接頭辞（`PS`・`Ahk`・`Wsh`・`Wsf`・`Cmd`）で始め、Node.jsはkebab-case、Pythonはsnake_case（コマンド名はkebab-case）、それ以外（複数の言語の併用、管理・記録、IaC、規約・文書、Skillなど）は基本kebab-caseにする。補助のスクリプトの言語やGitHubが表示する主な言語では決めない。既存のリポジトリは、この規約だけを理由に改名しない。それまでは作者のリポジトリの名前に表れた慣例で、作業フォルダ名の説明の中にしか書かれていなかった。Python CLI開発基本方針の4.2とREADMEから参照するようにした。
- ローカル作業ファイルの置き場（`docs/local-work-files.md`）を追加。Gitにcommitしない作業ファイルの置き場（`.local/data`・`.local/reviews`・`.local/backups`・`.local/state`、cache、scratch）、フォルダ名 `<datetime_work-id>`、控えと `.local/` を消すときの扱い、説明資料のHTMLの置き場、前の置き場の読み替え（2026-11-08・2026-11-24）を、実装言語を問わない1つの文書にまとめた。Python CLI開発基本方針の4.5と、作者の生成AIのグローバルの指示書にあった決まりを移したもので、決まりの中身は変えていない。4.5は、この文書への参照と、Pythonに固有の `.tmp/` などの規則だけにした。README執筆規約3.1とリポジトリ名の付け方の6章の参照先も、この文書に変えた。影響：4.5の節番号を指していた参照は、この文書を読む。
