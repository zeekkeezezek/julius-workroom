# JULIUS WORKROOM v1.7.0 検証記録

検証日：2026-12-04。対象：v1.6.1から作成した確認用v1.7.0 / WORK FOCUS / schema13。
この記録の時点ではGitHub Pagesへ未公開。本番Firestore・ユーザーのブラウザ保存領域には書き込んでいない。

## 検証環境

- Windows上の隔離Chromeプロファイル。PC幅1440px、スマホ相当320 / 390 / 768px。
- 実際のHTML・JavaScriptと合成schema12データを使用。Firebaseは隔離した模擬SDK／トランザクションで検証。
- 旧v1.6.1の画面も隔離起動し、同じ合成データの集計・履歴と比較。
- 全検証：構文／DOM／移行、同期、ブラウザ同期、画面／PWA、手動記録、その他作業の6組が成功。

## データ移行・安全コピー

- schema1～12をschema13へ読み込み可能。schema14等の非対応形式は安全停止。
- schema12のWORK ITEM、ID、ログ、時刻、時間、最終作業日、ARCHIVE、activity、小さな一歩、INBOX、設定、タイマーを比較して維持を確認。
- exerciseLogs、weeklyExerciseTarget、dailyExerciseTargetsは正式payload・通常JSONから除去。
- 変換前payload全体をbefore_schema13へ保存。旧運動ログと旧設定はこの原本に残る。
- 再起動・別の旧JSON読み込み・旧クラウドデータの扱いでも、既存before_schema13は上書きしない。異なる原本は派生キーへ退避。
- before_schema12の既存コピーを保持。
- 安全コピー保存の容量不足時は移行・クラウド上書きを止め、元データを保持。
- 廃止済み運動フィールドだけが壊れたJSONはWORKを読み込み、WORK自体が不正な形式は初期化せず停止。
- 通常JSONのversion13／appVersion1.7.0、旧JSON取り込み、移行前JSON書き出しを確認。

## WORKの回帰確認

- 更新前と今日・今週・今月・累計・最終作業日が一致。
- 手動記録：今日／昨日／過去日時、整数分、メモ、編集／削除、集計、連打抑止、保存失敗時の復元。
- その他作業：仮想カードを末尾に固定し、正式workItemsへ保存しない。タイマー・手動記録・集計・JSON往復を維持。
- タイマー：開始、一時停止、再開、再読み込み、記録、取消、手動記録と併用。
- CALENDARの過去日・時間・日付選択、LOGの編集／削除、WORKのDAILY SUMMARYを確認。
- 旧データで運動だけがあった日は、DAILY SUMMARYに運動を出さない。
- WORK用Julius反応の内容・順序・表情を旧版と比較。運動を前提にする2文の調整以外は維持。
- 立ち絵6枚、Firebase設定、その他の画像・音素材が旧版と同一であることを確認。
- 音OFF／ON、音量設定、設定画面、INBOXと既存管理機能への入口を維持。

## Cloud Sync / SYNC RESUME

指示書29の制御方式を維持し、31に必要なschema13比較・旧hashの互換処理・原本退避・保存schema番号だけを対応させた。revision、writerId、競合停止、保留、トランザクション、未送信再送、900KB制限を別方式に置き換えていない。

- schema12の運動ログ・運動設定・それに伴うupdatedAtだけが異なり、WORK内容が等しい場合、不要な選択やクラウド書き込みを起こさない。
- 旧hashは原本との一致を証明した場合のみ変換。証明できない初回状態は選択を残す。
- 未送信WORKを次回起動で再送し、同期直後の再起動では不要な選択を出さない。
- PC相当→スマホ相当→PC相当のWORK・タイマー往復を模擬同期で確認。
- 実際の画面を使い、小さな一歩、終了時送信、オフライン変更後の再起動／再送をPC幅・スマホ幅で確認。
- 双方のWORK変更、同世代のpayload変更、保存直前の世代更新は競合で停止。
- 同期保留を尊重し、オンライン復帰や終了時送信で勝手に再開しない。
- 保存中の追加変更を次の送信に回す。容量不足、端末保存失敗、900KB超過では安全停止。
- 旧クラウドpayloadは上書き前に原本退避。旧v1.6.1がschema13を受けた場合は読み込みを拒否し、端末を初期化しない。

## 画面・構文・PWA

- JavaScript構文、主要DOM参照、ID重複、manifest、Service Workerの参照先を確認。
- EXERCISE画面・運動入力／履歴／目標／統計／設定／専用反応／専用CSSを撤去。
- PCナビはHOME／WORK／CALENDAR／LOG。スマホ下部はHOME／WORK／CALENDAR／MOREの4等分。
- 320 / 390 / 768pxで横方向のはみ出しなし。既存操作・MORE・設定への導線を確認。
- 旧?view=exerciseはWORKへ遷移し、空白画面・JavaScriptエラーなし。
- manifestはproductivityのみ、WORK shortcutを維持し、運動shortcutを除去。
- v1.7.0のqueryとキャッシュ名を揃え、運動アイコンをキャッシュ参照から除外。
- ChromeのService Workerによるオフライン起動を確認。

## 検証の限界と公開後の確認

- iPhone実機のSafari／ホーム画面PWA、実Google認証、OSのホーム画面長押しshortcut更新、本番PC⇔iPhone同期は未確認。公開後に両端末で確認する。
- 隔離環境ではChromeのダウンロードがキャンセルされたため、JSONは生成Blobの内容・ファイル名・書き出し呼び出しと、その内容の再取り込みで検証。実端末でのファイル保存も公開前バックアップ時に確認する。
- 公開前にPCとiPhone双方の更新前JSONを保存し、未同期WORKの差分を解決する。両端末を近い時期に更新する。
- localStorageの消去、PWA削除、本番Firestoreへのテスト書き込みを解決策にしない。
- 公開後のテストWORK作成→数分の記録→相手へ同期→記録削除→削除同期→通常JSON確認の手順はREADMEに記載。
