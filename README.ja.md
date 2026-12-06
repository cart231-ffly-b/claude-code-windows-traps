# claude-code-windows-traps（プラグイン名: cc-win-traps）

Windows で Claude Code を自動で回すとき、**エラーを出さずに結果だけ壊れる**落とし穴を16か所、あなたの PC でわざと踏んで、起きるかどうかを表で出すスクリプトです。読むだけで、`tmp\traps` の外には何も書きません。

English / Claude Code プラグインとしての使い方: [README.md](README.md)

![作者の PC での結果: 13件すべて REPRODUCED（日本語の Windows 11、PowerShell 5.1、Python 3.13）](images/result.png)

*作者の PC（日本語の Windows 11、コードページ 932）での結果です。PC によって変わります（英語版の Windows では T09 は起きませんでした）。*

## 使い方

Windows PowerShell 5.1 と Python が要ります（T14〜T16 は `claude` も使います）。

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\repro-traps.ps1
```

- `-SkipSlow` … 書き込み中のファイルのサイズを見る T13（数秒かかる）を飛ばす
- `-SkipClaude` … `claude` を呼ぶ T14〜T16 を飛ばす

`REPRODUCED` は、その穴があなたの PC で起きたということです。**判定は -File で呼んだときの結果で見てください**（`-Command` で呼ぶと、それ自体が T01 の穴を踏みます）。

## 16か所

| Id | 何が壊れるか | 作者の PC での結果 |
| --- | --- | --- |
| T01 | `-Command` で呼ぶと、終了コード 2 が 1 になる | `-File=2 -Command=1` |
| T02 | `-File` で `-Path a b` と渡すと、b が黙って捨てられる | `count=1`、終了コード 0 |
| T03 | `-File` で `-Path a,b` と渡すと、1つの文字列になる | `first=a,b` |
| T04 | パイプで渡した日本語が `?` になる | バイト `3f3f` |
| T05 | UTF-8 の出力を既定のコードページで読むと文字化け | 2文字が別の4文字に |
| T06 | リダイレクトしたときだけ Python が落ちる | UnicodeEncodeError、終了コード 1 |
| T07 | `python -I` は `PYTHONIOENCODING` を読まない | `-I` で 1、外すと 0 |
| T08 | BOM のない日本語入りの `.ps1` | 出力が元と違う |
| T09 | 改行が LF の `.cmd` がコメントを実行する | `cp932=broken cp65001=ok` |
| T10 | 一行で渡すと、呼ぶ側が `$i` を先に展開する | 構文エラー、終了コード 1 |
| T11 | `-LiteralPath` と `-Include` を組むと絞り込みが効かない | `.md` も返った |
| T12 | `"..."` の中のバッククォートが改行やタブになる | 改行が入った |
| T13 | 書き込み中のファイルが 0 バイトに見える（AppData の下） | 一覧 0、実際 5,000,000 |
| T14 | `--allowedTools` の後ろのプロンプトが飲み込まれる | `Input must be provided ...`（2.1.333 では `... was read as a value of --allowedTools`） |
| T15 | 全部拒否する Python のフックが、日本語の名前のフォルダへの書き込みだけを通す | `hook called=True written=True`（2026-10-24、Claude Code 2.1.310） |
| T16 | フックの `command` を、囲まない `\` 区切りのパス（`C:\...\deny.cmd`）で書くと、Git Bash が `\` を消してフックが起動せず（終了コード 127）、書き込みが通る | `"C:/..."` は止まり、`C:\...` は `written=True`（2026-11-24、Claude Code 2.1.330）。直し方: `/` 区切りにして `"` で囲み、`"onFailure": "block"` を付ける |

作者の PC: Windows 11 / Windows PowerShell 5.1.26100 / Python 3.13.7 / Claude Code 2.1.304、日本語の Windows（コードページ 932）。2026-10-20〜21 に確認。

**英語版の Windows（1252 / 437）では結果が変わります。** T09 は起きませんでした。T05・T06・T09 は、その PC の既定のコードページで試すように作ってあります。

**Python 3.15（2026-10-09 公開）は UTF-8 が既定です（PEP 686）。** 3.15 以降では T06・T07 は NOT REPRODUCED になる見込みです。作者の PC は 3.13 で、3.15 の既定と同じ `-X utf8` を付けて流すと落ちませんでした。

## 直し方

症状と確かめ方、直し方は無料の記事にまとめています。

- 14か所の原因と直し方（Zenn の本、0〜4章は無料）: https://zenn.dev/kamijo_aoto/books/windows-claude-code-traps

14か所を最初から踏まないようにした部品（書き込み先を絞る安全装置、夜の無人実行、健康診断、CLAUDE.md の型、試験一式）は「cc-win-kit」として有料で出しています（Payhip、$19。説明は英語、README は日本語と英語）。このスクリプトは、キットが無くても単独で使えます。

- https://payhip.com/b/bRnDJ

Claude Code が動かす前に、取り返しのつかない削除と git の命令を止めるフック「Airbag」も、有料で出しています。対象は、家のフォルダ・ドライブの根・作業中のフォルダの削除と、main への強制 push です。危ない命令は、動かす前に聞きます（Payhip、$27。説明は英語、メッセージと手順書は日本語と英語）。このスクリプトには要りません。

- https://payhip.com/b/gmRG9

## プライバシー

- 個人データを集めない・保存しない・送らない。通信も利用状況の送信もしません。
- スキルが動かすのは同梱の `repro-traps.ps1` だけで、`-SkipSlow -SkipClaude` 付きです。このとき書き込むのはスクリプトの隣の `tmp\traps` の試験用ファイルだけ（毎回消して作り直す）。1つの試験の間だけ自分のプロセスの `PYTHONIOENCODING` を変えて元に戻します。システムの設定・レジストリ・あなたのファイルは変えません。
- 手で `-SkipSlow` を付けずに動かすと、`%LOCALAPPDATA%\cc-win-kit-trap` に 5 MB の試験用ファイルを作り、最後に消します。`-SkipClaude` を付けないと、あなたの Claude Code を4回動かします。`claude -p "say hi"`（T14）、試験用のフックを付けて `tmp\traps` の中にファイルを1つ書かせる回（T15）、同じフックをパスの書き方2通りで付けて、それぞれ `tmp\traps` の中にファイルを1つ書かせる回（T16）です。
- 結果は画面に出すだけです。

## ライセンス

MIT（[LICENSE](LICENSE)）。
