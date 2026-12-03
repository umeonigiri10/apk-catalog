# apk-catalog

`APK Manager`（`io.github.umeonigiri10.apkmanager`）の「クラウド」タブが読む公開カタログです。
アプリ名・パッケージ名・版・サイズ・ダウンロード先 URL・アイコン画像だけで、ソースコードや個人情報は置きません。

- アプリが読む URL: `https://raw.githubusercontent.com/umeonigiri10/apk-catalog/main/catalog.json`
- APK の実体: Google ドライブの `APK/<アプリ名>/` に置き、リンク共有（`anyone` / `reader`）にする
- アイコン: `icons/<id>.png`（512×512・各アプリの `ic_launcher` を描画したもの）。カタログの `iconUrl` で参照する

## catalog.json の形

```json
{
  "updatedAt": "2026-11-29T22:10:00+09:00",
  "apps": [
    {
      "id": "apkmanager",
      "name": "APK Manager",
      "packageName": "io.github.umeonigiri10.apkmanager",
      "description": "一覧に出す短い説明",
      "latestVersionName": "1.2.0",
      "latestVersionCode": 6,
      "fileName": "ApkManager-v1.2.0.apk",
      "sizeBytes": 18411186,
      "sha256": "<APK の SHA-256（任意）>",
      "updatedAt": "2026-11-30T07:26:00+09:00",
      "releaseNotes": "今回の変更点（1〜3文）",
      "downloadUrl": "https://drive.usercontent.google.com/download?id=<FILE_ID>&export=download&confirm=t",
      "driveViewUrl": "https://drive.google.com/file/d/<FILE_ID>/view?usp=drivesdk",
      "iconUrl": "https://raw.githubusercontent.com/umeonigiri10/apk-catalog/main/icons/apkmanager.png",
      "versions": [
        {
          "versionName": "1.2.0",
          "versionCode": 6,
          "fileName": "ApkManager-v1.2.0.apk",
          "sizeBytes": 18411186,
          "updatedAt": "2026-11-30T07:26:00+09:00",
          "releaseNotes": "この版の変更点",
          "downloadUrl": "https://drive.usercontent.google.com/download?id=<FILE_ID>&export=download&confirm=t",
          "driveViewUrl": "https://drive.google.com/file/d/<FILE_ID>/view?usp=drivesdk",
          "fileId": "<FILE_ID>"
        },
        {
          "versionName": "1.1.1",
          "versionCode": 5,
          "fileName": "ApkManager-v1.1.1.apk",
          "sizeBytes": 18329265,
          "updatedAt": "2026-11-30T06:31:00+09:00",
          "releaseNotes": "旧版の変更点",
          "downloadUrl": "https://drive.usercontent.google.com/download?id=<FILE_ID>&export=download&confirm=t",
          "driveViewUrl": "https://drive.google.com/file/d/<FILE_ID>/view?usp=drivesdk",
          "fileId": "<FILE_ID>"
        }
      ]
    }
  ]
}
```

- `latestVersionCode` は APK の versionCode（アプリの `AppInfo.VERSION_CODE` / `build.gradle.kts`）と同じ数字にする。
  アプリは「端末にある APK の versionCode がこれ以上なら ダウンロード済み」と判定する。
- `fileName` は `Download/ApkManager/` に保存する名前。`<アプリ名>-v<版>.apk` にそろえる。
- `sizeBytes` はダウンロードの全体サイズ表示に使う（合っていなくても動く）。
- `sha256` は APK の SHA-256（小文字 16 進）。任意の項目で、アプリはまだ読まない。
- `updatedAt` は ISO8601。`+09:00` を付ける。
- `versions` は新しい順の全バージョン（最新版を含む）。`versionCode` と `downloadUrl` が揃っている要素だけを
  アプリが拾い、`versionCode` の降順に並べ直す。`versions` が無いカタログでも最新版 1 件だけは表示できる。
- `iconUrl` は `icons/<id>.png` を指す。アプリは https の URL だけを取得し、`files/catalog-icons/<id>.png` に残す。
- トップレベルの `latestVersionName` / `latestVersionCode` などは互換性のために残す（`versions` の先頭と同じ内容）。

## 新しい版を出すときの手順

1. 各アプリのリポジトリで `./gradlew :app:assembleRelease` して署名済み APK を作る。
2. Google ドライブの `APK/<アプリ名>/` へアップロードする（`gog drive upload <path> --parent <folderId>`）。
3. そのファイルをリンク共有にする（`gog drive share <FILE_ID> --to anyone --role reader --discoverable --force`）。
4. `catalog.json` の該当アプリの `latestVersionName` / `latestVersionCode` / `fileName` / `sizeBytes` /
   `updatedAt` / `releaseNotes` / `downloadUrl` / `driveViewUrl` を差し替え、`versions` の先頭にも同じ版を足す
   （古い版もそのまま残すと、アプリの詳細シートからインストールできる）。
5. ルートの `updatedAt` も更新して commit & push する。
6. 旧版も配るので、アップロードした APK はすべて `gog drive share <FILE_ID> --to anyone --role reader --force` にする。

## アイコンの作り方

各アプリのリポジトリの `ic_launcher`（`drawable/ic_launcher_foreground.xml` など）を 512×512 の PNG にして
`icons/<id>.png` に置く。`icons/` の 5 枚は次の対応。

| id | アプリ | 元のベクター |
| --- | --- | --- |
| `apkmanager` | APK Manager | `apk-manager-m3e` の `ic_launcher_foreground.xml`＋背景色 `#4C5FD7` |
| `chargeclock` | ChargeClock | `charge-screensaver` の `ic_launcher_foreground.xml`（黒背景＋白い稲妻） |
| `raildia` | RailDia Mobile | `raildia-mobile` の `drawable/ic_launcher.xml` |
| `englishmaster` | 英語マスター | `english-master-m3e` の `ic_launcher_background.xml`＋`ic_launcher_foreground.xml` |
| `tapshare` | TapShare | `tapshare-m3e` の `ic_launcher_foreground.xml`＋背景色 `#4C5FD7` |

## 確認

```bash
# JSON がそのまま読めるか
curl -s https://raw.githubusercontent.com/umeonigiri10/apk-catalog/main/catalog.json | python3 -m json.tool > /dev/null && echo ok

# アイコンが取れるか
curl -sI https://raw.githubusercontent.com/umeonigiri10/apk-catalog/main/icons/apkmanager.png | head -3

# APK が誰でも落とせるか（200 / octet-stream / 正しいサイズ、先頭が PK なら OK）
curl -sI "https://drive.usercontent.google.com/download?id=<FILE_ID>&export=download&confirm=t" | head
curl -s -r 0-3 "https://drive.usercontent.google.com/download?id=<FILE_ID>&export=download&confirm=t" | od -c
```
