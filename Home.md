Jetson Nano Mouse SimulatorはメインボードにJetson Nanoを使った左右独立二輪方式の小型移動プラットフォームロボット、[Jetson Nano Mouse](https://rt-net.jp/products/jetson-nano-mouse)のシミュレータです。

Gazebo上で動きます。ROSとGazeboがインストールされた環境で使用することができます。

![](https://rt-net.github.io/images/jetson-nano-mouse/jnmouse_gazebo_3.gif)

## 本リポジトリについて

本リポジトリは以下のブランチから構成されています。

* master
* melodic-devel

そのほかのブランチはROSのバージョンごとに分けており、'[ros distribution]-devel'となるように命名しています。  
例えば、ROS Melodicでは`melodic-devel`にて動作確認を行っており、それにあわせてREADMEを記述しています。

`master`が開発用のブランチです。PR等はこちらへ出してください。  
その他のEOLでないROSディストリビューションのブランチは`master`からコミットを取り込んでいきます。

### 動作環境

2020年11月10日現在、以下のバージョンのソフトウェアにて動作環境をしております。  
その他のバージョンのソフトウェアについては動作確認をしておりません。  
もし動くことが確認できましたら、ぜひ[Discussion](https://github.com/rt-net/jnmouse_sim/discussions)または[Issue](https://github.com/rt-net/jnmouse_sim/issues)にて報告をお願いします。

* Ubuntu
    * Ubuntu 18.04 LTS (Bionic Beaver)
* ROS
    * ROS Melodic Morenia
* Gazebo
    * Gazebo 9.x

## 関連ページ

* [製品ページ](https://rt-net.jp/products/jetson-nano-mouse)

## パッケージ

* [パッケージ概要](LibraryOverview)

### 関連パッケージ



## QuickStart

* [QuickStart](QuickStart)

## セットアップ方法

* [0. ROSのインストール](Install_0_ROS_Melodic)
* [1. Jetson Nano Mouse Simulatorのインストール](Install_1_Simulator_Melodic)
* [2. Jetson Nano Mouse Simulatorの初回起動](Install_2_InitializeSimulator_Melodic)

## 使用方法

## よくある質問

* [FAQ](FAQ)
