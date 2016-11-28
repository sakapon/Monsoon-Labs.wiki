### 各フレームの通知
イベントハンドラーを登録したときのスレッドで、そのイベントハンドラーが呼び出されます。

### Kinect v1
Kinect v1 向けサンプル:
- [KinectArchWpf](https://github.com/sakapon/Samples-2015/tree/master/KinectSample/KinectArchWpf)

なお、サンプルの中にある
- AsyncKinectManager 
- KinectHelper 

は部品の位置付けです。

### Kinect v2
Kinect v2 は、1台のPCに1台しか接続できないため、KinectSensor インスタンスはつねに 1 つです。

### 参照
- [Kinect アプリで画面のフリーズを防ぐ](https://sakapon.wordpress.com/2014/12/28/kinect-ui-thread/)
- [KinectArchWpf](https://github.com/sakapon/Samples-2015/tree/master/KinectSample/KinectArchWpf)
- [DepthMonitor2](https://github.com/sakapon/Samples-2015/tree/master/KinectSample/DepthMonitor2)
- [DepthMeasure](https://github.com/sakapon/Tools-2015/tree/master/DepthMeasure/DepthMeasure)
