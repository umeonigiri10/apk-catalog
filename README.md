# apk-catalog

`APK Manager`（`io.github.umeonigiri10.apkmanager`）の「クラウド」タブが読む公開カタログです。
アプリ名・パッケージ名・版・サイズ・ダウンロード先 URL だけで、ソースコードや個人情報は置きません。

- アプリが読む URL: `https://raw.githubusercontent.com/umeonigiri10/apk-catalog/main/catalog.json`
- APK の実体: Google ドライブの `APK/<アプリ名>/` に置き、リンク共有（`anyone` / `reader`）にする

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
      "latestVersionName": "1.1.0",
      "latestVersionCode": 4,
      "fileName": "ApkManager-v1.1.0.apk",
      "sizeBytes": 18312857,
      "updatedAt": "2026-11-29T22:05:00+09:00",
      "releaseNotes": "今回の変更点（1〜3文）",
      "downloadUrl": "https://drive.usercontent.google.com/download?id=<FILE_ID>&export=download&confirm=t",
      "driveViewUrl": "https://drive.google.com/file/d/<FILE_ID>/view?usp=drivesdk"
    }
  ]
}
```

- `latestVersionCode` は APK の versionCode（アプリの `AppInfo.VERSION_CODE` / `build.gradle.kts`）と同じ数字にする。
  アプリは「端末にある APK の versionCode がこれ以上なら ダウンロード済み」と判定する。
- `fileName` は `Download/ApkManager/` に保存する名前。`<アプリ名>-v<版>.apk` にそろえる。
- `sizeBytes` はダウンロードの全体サイズ表示に使う（合っていなくても動く）。
- `updatedAt` は ISO8601。`+09:00` を付ける。

## 新しい版を出すときの手順

1. 各アプリのリポジトリで `./gradlew :app:assembleRelease` して署名済み APK を作る。
2. Google ドライブの `APK/<アプリ名>/` へアップロードする（`gog drive upload <path> --parent <folderId>`）。
3. そのファイルをリンク共有にする（`gog drive share <FILE_ID> --to anyone --role reader --discoverable --force`）。
4. `catalog.json` の該当アプリの `latestVersionName` / `latestVersionCode` / `fileName` / `sizeBytes` /
   `updatedAt` / `releaseNotes` / `downloadUrl` / `driveViewUrl` を差し替える。
5. ルートの `updatedAt` も更新して commit & push する。

## 確認

```bash
# JSON がそのまま読めるか
curl -s https://raw.githubusercontent.com/umeonigiri10/apk-catalog/main/catalog.json | python3 -m json.tool > /dev/null && echo ok

# APK が誰でも落とせるか（200 / octet-stream / 正しいサイズ、先頭が PK なら OK）
curl -sI "https://drive.usercontent.google.com/download?id=<FILE_ID>&export=download&confirm=t" | head
curl -s -r 0-3 "https://drive.usercontent.google.com/download?id=<FILE_ID>&export=download&confirm=t" | od -c
```
