## 動作環境

* Ubuntu
  * Ubuntu 18.04 LTS (Bionic Beaver)
* ROS
  * ROS Melodic Morenia
* Gazebo
  * Gazebo 9.x

## インストール

このROSパッケージをダウンロードします。

```
cd ~/catkin_ws/src
git clone https://github.com/rt-net/jnmouse_sim.git
```

依存関係にあるROSパッケージをダウンロード、インストールします。

```
cd ~/catkin_ws/src
git clone https://github.com/ryuichiueda/raspimouse_ros_2.git
git clone https://github.com/rt-net/jnmouse_description.git
rosdep install -r -y -i --from-paths .
```

`catkin build`コマンドでこのROSパッケージを含む`~/catkin_ws`以下のROSパッケージをビルド、インストールします

```
cd ~/catkin_ws && catkin build
source ~/catkin_ws/devel/setup.bash
```

Gazeboにて使用するハードウェアモデルデータをダウンロードします。

```
rosrun jnmouse_gazebo download_gazebo_models.sh
```

## Gazeboの起動

インストール完了後、以下のコマンドを実行することで机＋缶ジュースの環境にてロボットを起動できます。

```
roslaunch jnmouse_gazebo jnmouse_with_table.launch
```

また、Gazeboが起動した状態で以下のコマンドを実行することで`odom`可視化用のRVizと[teleop_twist_keyboard](https://wiki.ros.org/teleop_twist_keyboard)を同時に起動できます。

```
roslaunch jnmouse_gazebo keyboard_teleop.launch rviz:=true
```