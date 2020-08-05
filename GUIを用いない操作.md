

## 複数台PCでのROS通信
複数台PCでROS通信をする場合、roscoreが起動しているPCのIPアドレス（ROS_MASTER_URI)と
自身のPCのIPアドレス（ROS_IP）の設定が必要になります。
設定方法としてはいくつかありますが、下記では、roscoreが起動しているPCをロボットPC（IP:192.168.0.50）とし、
roscoreが起動していないPCを遠隔操作用PC(IP:192.168.0.200)としたうえで、2パターンの設定方法例を記載します。
* 環境変数を直接入力する    
1. ロボットPCでROS_IPを設定する : ``$ export ROS_IP=192.168.0.50``
2. ロボットPCでroscoreを起動する : ``$ roscore``
3. 遠隔操作用PCでROS_IPを設定する : ``$ export ROS_IP=192.168.0.200``
4. 遠隔操作用PCでROS_MASTER_URIを設定する : ``$ export ROS_MASTER_URI=http://192.168.0.50:11311``

* アプリケーション([jsk_common](https://jsk-common.readthedocs.io/en/latest/jsk_tools/cltools/setup_env_for_ros.html?highlight=rossetip)を使う)
1. ロボットPCでROS_IPを設定する : ``$ rossetip 182.168.0.50``
2. ロボットPCでroscoreを起動する : ``$ roscore``
3. 遠隔操作用PCでROS_IPを設定する : ``$ rossetip 182.168.0.200``
4. 遠隔操作用PCでROS_MASTER_URIを設定する : ``$ rossetmaster 182.168.0.50``

[操作手順](#操作手順)では、後者を用いた設定について記載します。

また、SEED-Moverにはディスプレイが接続されていないため、SSH接続する必要があります。   
SSH接続をするとターミナル毎に上記設定をする必要があり、かつターミナルを落とすとプログラムも停止するため、仮想ターミナルを用いると便利です。[操作手順](#操作手順)では仮想ターミナルとして[byobu](https://www.byobu.org/)を用いた起動手順について記載します。

## IPアドレスの設定
ロボットPCのIPアドレスは出荷時``192.168.0.50``に設定されています。必要に応じて変更してください。
また、出荷時のユーザー名とパスワードはともに``seed``です。

遠隔操作用PCのIPアドレスは任意の方法で設定して大丈夫です。設定方法例を下記に示します。    
1. 画面右上の"ネットワーク設定アイコン"をクリックし、"Wi-Fi設定"からWiFiルーターのSSIDを選択する
2. WiFiルーターのパスワードを入力する
3. 再度1.の手順を行い、WiFiルーター横の歯車マークを選択する
4. "IPv4"タブから手動を選択し、任意のアドレス(ネットマスクは24)を入力し、"適用"を押す
5. SSID横の電波マークをクリックし、再接続する

## 操作手順
下記では、ロボットPCのIPアドレスを``IP:192.168.0.20``、遠隔操作用PCのIPアドレスを``IP:192.168.0.200``と仮定して説明します。

### コントローラの起動
1. 遠隔操作用PCにて新規ターミナルを開き(``Ctrl + Alt + t``)、ロボットPCに対してSSH接続する    
    ```
    $ ssh seed@182.168.0.50
    ```
    本ターミナルを以降ではロボットターミナルと呼びます。

2. ロボットターミナル上でROS_IPを設定し、byobuを開く    
    ```
    $ rossetip 182.168.0.50
    $ byobu
    ```

3. ロボットターミナル上で下記コマンドを実行する
    ```
    $ roslaunch task_programmer robot_bringup.launch
    ```

4. 新規ターミナルを開き(``Ctrl + Alt + t``)、下記コマンドを実行してRvizを開く
    ```
    $ rossetip 182.168.0.200
    $ rossetmaster 182.168.0.50
    $ roslaunch task_programmer view.launch
    ```
    このときロボットモデルは表示されませんが、[地図の作成と保存](#地図の作成と保存)もしくは[waypointの作成と確認](#waypointの作成と確認)をすることで表示されます。

### 地図の作成と保存
1. ロボットターミナルのbyobu上で``F2``を押し(byobu内で新規ターミナルを開き)、下記コマンドを実行する    
    ```
    $ roslaunch task_programmer make_map.launch
    ```

2. ゲームパッドを用いてSEED-Moverを操作し、地図が完成するまで走り回る
    <img src="https://user-images.githubusercontent.com/12426780/75102914-ef3a0080-5636-11ea-8ecf-549d1c20d217.png" width="50%">

3. ロボットターミナルのbyobu上で新規ターミナルを開き(``F2``)、下記コマンドを実行して地図を保存する
    ```
    $ roslaunch task_programmer map_saver.launch
    ```
    この時、地図は``/task_programmer/config/maps``ディレクトリに保存されます。

4. 全てのプログラムを終了(``Ctrl + c``)する

### waypointの作成と確認
1. [コントローラの起動](#コントローラの起動)を実行する    

2. ロボットターミナルのbyobu上で新規ターミナルを開き（``F2``）、下記コマンドを実行する    
    ```
    $ roslaunch task_programmer static_map.launch
    ```
3. Rviz画面にて、初期位置合わせをする    
RViz上の“2D Pose Estimate”を選択し、画面上をクリック＆ドラッグ＆ドロップして現在位置を設定します。    
この時、保存した地図とLiDARの点がおおよそ重なるまで繰り返してください。  
    <img src="https://user-images.githubusercontent.com/12426780/75102966-8901ad80-5637-11ea-9a66-cefb3ef4d624.png" width="50%"> 

4. ゲームパッドを用いてwaypointを登録する 

5. ロボットターミナルのbyobu上で新規ターミナルを開き（``F2``）、下記コマンドでポイント0へ移動する事を確認する    
    ```
    $ rosrun task_programmer go.py 0
    ``` 
    0はポイント番号です。その他のポイントへ移動したい場合は、対応する数字を入力してください。    

### シナリオの作成と実行    
0. [waypointの作成と確認](#waypointの作成と確認)を行った状態で、プログラムを終了していないものとする
1. 下記コマンドを実行する
    ```
    $ rosrun task_programmer start.py
    ```
    この時、``/config/scenario.yaml``が実行されます。他のYAMLを読み込みたい場合は、引数に加えてください。    
    たとえば``/config/test.yaml``を実行したい場合は下記のようになります。
    ```
    $ rosrun task_programmer start.py test.yaml
    ```