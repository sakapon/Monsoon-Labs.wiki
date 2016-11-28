## センサー系開発における主な課題

- イベントハンドラーや変数が多くなる
  - リアクティブ プログラミング (Reactive Extensions)
  - プロパティもリアクティブ化 (ReactiveProperty)
- 動作が遅い、フリーズする
  - 非同期処理
  - フレームレートを下げる
- データの精度が悪い
  - スムージング (平滑化)
- デバイスを途中で接続する場合への対応 (Kinect のみ)

### 参照
[Kinect アプリで画面のフリーズを防ぐ](https://sakapon.wordpress.com/2014/12/28/kinect-ui-thread/)
