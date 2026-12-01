# zmk-config-moNa2

<img src="keymap-drawer/mona2_01.svg">

## Bluetooth接続先ごとのOSレイヤー

Bluetoothプロファイルを切り替えると、通常入力用のレイヤーも自動で切り替わります。

- BT1（`BT_SEL 1`、2番目の接続先）：Windows（レイヤー0）
- BT0・BT2・BT3・BT4：Mac（レイヤー1）

起動時にも保存済みのBluetoothプロファイルに合わせて反映します。
右側（central）でMacレイヤーの有効・無効を切り替えるため、Bluetooth選択中などの上位レイヤーは維持されます。
既存のコンボによる手動OS切り替えも使用でき、次のBluetoothプロファイル変更時に自動選択へ戻ります。

# COROPITを使用するへ

COROPITを使用する方は以下のようにコードを編集してください。

mona2_r.overlay

修正前
```
  trackball_central: trackball_central@0 {
        status = "okay";
        compatible = "pixart,pmw3610";  //トラボセンサ用のドライバとバインド
        reg = <0>;
        spi-max-frequency = <2000000>;
        irq-gpios = <&gpio0 2 (GPIO_ACTIVE_LOW | GPIO_PULL_UP)>; //P0.02を指定(MOTION)
        cpi = <600>;
        //swap-xy;
        //invert-x; //COROPIT版ではコメントアウトを外す
        //invert-y; //COROPIT版ではコメントアウトを外す
        evt-type = <INPUT_EV_REL>;
        x-input-code = <INPUT_REL_X>;
        y-input-code = <INPUT_REL_Y>;
    };
};

```
**修正後**
```
  trackball_central: trackball_central@0 {
        status = "okay";
        compatible = "pixart,pmw3610";  //トラボセンサ用のドライバとバインド
        reg = <0>;
        spi-max-frequency = <2000000>;
        irq-gpios = <&gpio0 2 (GPIO_ACTIVE_LOW | GPIO_PULL_UP)>; //P0.02を指定(MOTION)
        cpi = <600>;
        //swap-xy;
        invert-x; //COROPIT版ではコメントアウトを外す
        invert-y; //COROPIT版ではコメントアウトを外す
        evt-type = <INPUT_EV_REL>;
        x-input-code = <INPUT_REL_X>;
        y-input-code = <INPUT_REL_Y>;
    };
};

```
