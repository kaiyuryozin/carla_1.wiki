# Welcome to the carla wiki!

CARLAは、自律走行研究のためのオープンソースシミュレータです。 CARLAは、自律的な都市部の運転システムの開発、訓練、および検証を支援するために、初めから開発されました。 オープンソースのコードとプロトコルに加えて、CARLAは、この目的のために作成され、自由に使用できるオープンなデジタル資産（都市レイアウト、建物、車両）を提供します。 シミュレーションプラットフォームは、センサスイートと環境条件の柔軟な仕様をサポートしています。
# CARLA Ecosystem
Repositories associated to the CARLA simulation platform:

[Scenario_Runner](https://github.com/carla-simulator/scenario_runner): Engine to execute traffic scenarios in CARLA 0.9.X  
[ROS-bridge](https://github.com/carla-simulator/ros-bridge): Interface to connect CARLA 0.9.X to ROS  
[Driving-benchmarks](https://github.com/carla-simulator/driving-benchmarks): Benchmark tools for Autonomous Driving tasks  
[Imitation-Learning](https://github.com/carla-simulator/imitation-learning): Code for running Conditional Imitation Learning models in CARLA  
[Reinforcement-Learning](https://github.com/carla-simulator/reinforcement-learning): Code for running Conditional Reinforcement Learning models in CARLA  

# 2019 Roadmap
![2019 Roadmap](https://github.com/carla-simulator/carla/raw/master/Docs/img/carla_timeline.png)  

私たちはCARLAの改善に引き続き取り組んでおり、地域社会からの貢献に感謝しています。  
 私たちの最も直接的な目標は次のとおりです。  

>ラフィックシナリオのシミュレーションをサポート  
>サポートROSインターフェース  
>フレキシブルでユーザーフレンドリーなマップのインポートと編集を可能にする  
>クライアント側からのすべての車両の制御  
  クライアント側からの歩行者の制御  
  クラウド内のトラフィックシナリオの並列シミュレーションをサポート  
  レーダーシミュレーション  
# Building CARLA
git cloneを使うか、このページからプロジェクトをダウンロードしてください。  
マスターブランチには最新のフィックスとフィーチャーが含まれていることに注意してください。  
最新の安定したコードは安定したブランチに切り替えるのが最も良いかもしれません。

その後、「[Linuxでビルドする方法](http://carla.readthedocs.io/en/latest/how_to_build_on_linux)」または「[Windowsでビルドする方法](http://carla.readthedocs.io/en/latest/how_to_build_on_windows)」の指示に従ってください。

残念ながら、まだMacで構築する公式の指示はありません。[問題＃150](https://github.com/carla-simulator/carla/issues/150)の進捗状況を確認してください。