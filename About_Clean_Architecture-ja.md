# Clean Architecture とは？

![image](https://user-images.githubusercontent.com/838945/41458642-1d355e0a-70c2-11e8-8ba0-9c31b191f0e8.png)

Clean Architecture は 2012年8月に [8th Light のブログ](https://8thlight.com/blog/uncle-bob/2012/08/13/the-clean-architecture.html) で [Uncle Bob](https://en.wikipedia.org/wiki/Robert_C._Martin) 氏が提案したソフトウェアアーキテクチャです。

[Hexagonal Architecture](http://alistair.cockburn.us/Hexagonal+architecture) や [Onion Architecture](http://jeffreypalermo.com/blog/the-onion-architecture-part-1/) に代表される Layered Architecture の一種で、レイヤーによるソフトウェアの分離を強く意識したアーキテクチャです。

## ルール

Clean Architecture は以下のようなルールを定義しています。

* ソフトウェア・プログラムの役割に応じたレイヤーを定義する
* レイヤーの依存は単一方向である
* レイヤー間の依存解決には [依存性逆転の原則](https://en.wikipedia.org/wiki/Dependency_inversion_principle) に基づいた手法を用いる
* レイヤーの数は不定である

## レイヤーの分離

### Domain

Clean Architecture ではビジネスロジックの分離を適切に行うことが求められます。

UseCase として役割に応じたクラスを記述し互いに疎な関係を保つことで、他のレイヤーへの影響をおさえることが期待出来ます。

### Data

UI の描画にまつわるデータや、外部 DB からもたらされるデータなど、多用なデータ構造をクラスや構造体として定義します。

これらは、レイヤー間の関心の分離を実現するためにも、別のデータ構造として定義すべきです。

これらのデータを変換するためのインタフェースアダプタのようなレイヤーを定義するのも良いでしょう。