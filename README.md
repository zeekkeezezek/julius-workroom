# JULIUS WORKROOM v1.7.0
WORK FOCUS / schema 13

「作業を始める」「作業した事実を残す」「後から振り返る」ための作業専用WORKROOM。
運動記録の正本は別管理へ移行済みのため、運動画面・入力・履歴・目標・統計・設定・専用反応を本家アプリから撤去した。空いた場所に新機能や未達警告は追加しない。

## 維持する機能
- WORK ITEM、ARCHIVE、FOCUS TIMER（開始／一時停止／再開／記録・終了／取消）。
- その他作業（__other_work__）。正式workItemsへ保存せず、メモ不要の既存仕様を維持。
- 日時・整数分・任意メモの手動WORK記録、WORK LOGの編集／削除。
- 小さな一歩、INBOXから作業項目への変換、HOME、WORK CALENDAR、DAILY SUMMARY、DETAIL STATS。
- 6表情の立ち絵、WORK反応、UI Sound／終了SEとその端末設定。
- Google認証、UID制限、Cloud Sync、競合保護、SYNC RESUME、JSON、900KB安全上限、PWA。

## 更新前に必ず行うこと
1. PCで現在のJSONを書き出して保管する。
2. iPhone側でも現在のJSONを書き出して保管する。
3. 両端末の件数・内容を確認する。未同期WORKがあれば両側JSONを保存し、差分を解決してから更新する。日時だけで片側採用しない。
4. PCとiPhoneをなるべく同じタイミングで更新する。旧版のまま長期間使い続けない。
ブラウザデータ・localStorageを消したり、PWAを削除して解決しない。更新前JSONは更新後も保管する。

## schema13への安全な移行
- fresh()はversion13。exerciseLogs、settings.weeklyExerciseTarget、settings.dailyExerciseTargetsを持たない。
- schema1～12の旧JSONはWORK側を正規化して移行する。ID、ログ本文、時刻、作業時間、activity、microActions、INBOX、タイマー等の既存WORK処理を維持する。
- 旧exerciseLogsの型が壊れていても、その廃止済み領域だけを無視する。WORK部分が不正なら初期化せず読み込みを停止する。
- 初めて旧ローカルを書き換える前に、変換前payload全体をjulius_workroom_before_schema13へ保存する。運動ログ・旧設定もこのコピーには残る。
- before_schema13が既にある場合は上書きしない。異なる旧データは同じ接頭辞の別キーへ保存する。ハッシュ衝突時も既存コピーを上書きしない。
- julius_workroom_before_schema12とその派生コピーは削除・上書きしない。
- 旧JSONの取り込みと旧クラウドpayloadの採用・上書き前にも、schema13以前の全payloadを退避する。退避に失敗したらその移行／同期を止める。
- 設定の「更新前のJSONを保存」からschema13移行前の原本を別ファイルへ書き出せる。
- v1.7.0の通常JSONはversion13、appVersion1.7.0で、運動フィールドを含まない。移行前コピーの書き出しは旧schemaと旧運動データを含む復旧用ファイルだ。

## Cloud Syncの互換性
保存先はusers/{uid}/workroom/stateのまま。revision、writerId、トランザクション、安全コピー、保留、未送信再送、900KB停止を維持する。サービスアカウント鍵は使用しない。

- 比較はschema13正規化後のWORK payloadに統一。運動だけの旧更新で変わるupdatedAtは比較から除き、表示用時刻としては保持する。
- 前回同期のWORKが不変ならクラウド更新を受信。クラウドが前回の内容・世代のままなら未送信WORKを再送。双方が変更されていれば止める。日時だけの優先採用や自動マージはしない。
- 旧同期hashは、保持した原本か同じクラウド世代の原本との一致が証明できる場合だけschema13用へ変換する。証明できなければ確認画面を残す。
- 旧schema12クラウドをWORKが同じだと確認した段階では無用な送信をしない。次の通常保存でschemaVersion13／payload.version13を送る。旧クラウド全体は上書き前に退避する。
- v1.6.1はschema13を読み込めない場合に安全停止し、端末データを初期化しない。停止した端末もv1.7.0へ更新する。
- iPhoneが終了時の通信を止めても次の起動で安全条件を確認して再開する。終了直前の送信完了や実機OSの動作は保証しない。

## 画面・PWA
PCナビはHOME／WORK／CALENDAR／LOG。DETAIL STATSはWORK内、設定・同期・JSONも維持する。
スマホ下部はHOME／WORK／CALENDAR／MOREの4項目で均等配置。MOREからLOG、DETAIL STATS、設定、同期、JSON等へ進める。
CALENDARは既存の色・マーク・日付選択を保ったWORK専用。旧?view=exerciseはWORKへ安全に戻す。
manifestはproductivityのみ。「作業一覧」shortcutを維持し、運動shortcutを削除。PWAキャッシュはjulius-workroom-v1-7-0-work-focus。

## GitHub Pagesへの更新
1. 上記のPC・iPhone両方の更新前JSON保存と未同期WORKの確認を終える。
2. ZIPを別フォルダに展開し、中身を既存index.htmlと同じ階層へ上書きする。ZIPそのものをアップロードしない。
3. index.html、schema.js、work-ui.js、cloud-sync.js、manifest.json、service-worker.jsを揃える。Firebase configと既存assetsは維持する。
4. GitHub Desktopで変更を確認し、commit／pushを1回実行する。
5. PagesのActions成功を確認する。同じエラーで再実行を繰り返さない。
6. PCとiPhoneで再読み込みし、両方v1.7.0を確認する。localStorageやバックアップを削除しない。
公開先：https://zeekkeezezek.github.io/julius-workroom/

## 公開後のユーザー確認
1. PCとiPhoneでWORK ITEM、過去ログ、今日／週／月／累計、最終作業日、CALENDAR、LOGを確認する。
2. 新しいテストWORKを1件作り、手動で数分を記録し、相手端末へ届くか確認する。
3. テスト記録を削除し、削除も相手へ届くか確認する。必要ならテスト項目をARCHIVEへ移す。
4. 同期済みの直後に何も変更せずPWAを閉じて開き直し、不要な確認が繰り返されないか確認する。
5. 通常JSONを書き出し、version13・運動フィールドなしを確認する。更新前JSONと移行前コピーは保持する。
6. ホーム画面長押しのshortcut更新など、実機PWAの見え方も確認する。

## 検証
VERIFICATION_v1.7.0.mdを参照。ローカルテストは隔離プロファイル・合成データ・模擬Firebaseを使用し、本番Firestoreやユーザー実データに書き込まない。
実機iPhoneのGoogle認証・PWA終了復帰・PC⇔iPhone本番同期・OS shortcut表示は公開後に確認する。
過去のEXERCISE開発履歴はCHANGELOGと過去の検証記録に残す。現行アプリからは撤去済み。
