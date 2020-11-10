# Jetson Nano Mouse Simulatorの初回起動方法

## 概要

Gazebo上でJetson Nano Mouseをシミュレートできるようにするため、ハードウェアモデルデータのダウンロードをします。また、シミュレータを起動して動作確認まで行います。

ROSのインストールがまだの場合は[ROSのインストール](Install_0_ROS_Melodic)を行ってください。

Jetson Nano Mouse Simulatorのインストールがまだの場合は[Jetson Nano Mouse Simulatorのインストール方法](Install_1_Simulator_Melodic.md)を行ってください。

## 動作確認済み環境

* Ubuntu 18.04 LTS (64bit)

## 手順


Gazeboにて使用するハードウェアモデルデータをダウンロードします。

```
rosrun jnmouse_gazebo download_gazebo_models.sh
```

以上でシミュレータに必要なモデルデータのダウンロードが完了しました。

インストール完了後、以下のコマンドを実行することで机＋缶ジュースの環境にてロボットを起動できます。

```
roslaunch jnmouse_gazebo jnmouse_with_table.launch
```

また、Gazeboが起動した状態で以下のコマンドを実行することで`odom`可視化用のRVizと[teleop_twist_keyboard](https://wiki.ros.org/teleop_twist_keyboard)を同時に起動できます。

```
roslaunch jnmouse_gazebo keyboard_teleop.launch rviz:=true
```

![](https://rt-net.github.io/images/jetson-nano-mouse/jnmouse_gazebo_3.gif)