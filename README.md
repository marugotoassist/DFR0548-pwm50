# DFR0548-pwm50

DFRobot micro:Driver(DFR0548)用の MakeCode スケッチ雛形。
[marugotoassist/pxt-motor](https://github.com/marugotoassist/pxt-motor)(DFRobot/pxt-motor のフォーク、日本語ブロック付き)を
拡張機能として導入済み。

**PWM 周波数は既定の 50Hz**(DFRobot オリジナルと同じ)。
1526Hz(PCA9685 上限)版は [DFR0548-pwm1526](https://github.com/marugotoassist/DFR0548-pwm1526)、
1526Hz+起動ブースト+最低速度補正版は [DFR0548-pwm1526-kick](https://github.com/marugotoassist/DFR0548-pwm1526-kick) を参照。

> このページを開く [https://marugotoassist.github.io/DFR0548-pwm50/](https://marugotoassist.github.io/DFR0548-pwm50/)

## このプロジェクトを編集します

MakeCode でこのリポジトリを編集します。

* [https://makecode.microbit.org/](https://makecode.microbit.org/) を開く
* **読み込む** をクリックし、 **URLから読み込む...** をクリックしてください
* **https://github.com/marugotoassist/DFR0548-pwm50** を貼り付けてインポートをクリックしてください

## 拡張機能について

`pxt.json` の `motor` 依存は marugotoassist/pxt-motor の特定コミットに固定してある。
フォーク側を更新したら、ハッシュを新しいコミットに差し替えること。

フォークで追加したブロック(`PWM周波数を設定 … Hz`)を使えば、
このスケッチ内から 24〜1526Hz の範囲で周波数を変えられる。
サーボは 50Hz 前提なので、周波数を変えるとサーボブロックは正常動作しない。

## 関連

* 実験計画: robotcar リポジトリ `2026/pxt-motor-pwmfreq/README.md`
* 参考にした雛形: [scramble-robot/DFR0548-Japanese](https://github.com/scramble-robot/DFR0548-Japanese)
