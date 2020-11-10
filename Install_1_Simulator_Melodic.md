# Jetson Nano Mouse Simulatorのインストール方法

## 概要
Gazebo上でJetson Nano Mouseをシミュレートできるようにするため、以下のソフトウェアをインストールします。また、シミュレータの起動に必要なハードウェアモデルデータのダウンロードをします。

* [rt-net/jnmouse_description](https://github.com/rt-net/jnmouse_description)
* [rt-net/jnmouse_sim](https://github.com/rt-net/jnmouse_sim)
* その他上記のソフトウェアが依存しているソフトウェア

ROSのインストールがまだの場合は[ROSのインストール](Install_0_ROS_Melodic)を行ってください。

## 動作確認済み環境

* Ubuntu 18.04 LTS (64bit)

## 手順

`~/catkin_ws`にワークスペースを作っているものとします。その他のディレクトリを利用している場合は適宜読み替えてください。

```sh
cd ~/catkin_ws/src
git clone https://github.com/rt-net/jnmouse_sim.git
git clone https://github.com/rt-net/jnmouse_description.git
git clone https://github.com/ryuichiueda/raspimouse_ros_2.git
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