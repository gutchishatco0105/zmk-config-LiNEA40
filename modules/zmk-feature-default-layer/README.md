# zmk-feature-default-layer（取り込んで直した版）

元：https://github.com/cormoran/zmk-feature-default-layer のコミット 5e3bf04（タグ zmk-v0.3.0.0）。MIT ライセンス（LICENSE）。
2026/12/24 にこのリポジトリへ取り込み、src/behaviors/behavior_default_layer.c だけを直した。

## 直した所
元の版は「BLE のプロファイルが替わった」「USB がつながった・外れた」の知らせを受けた瞬間に、
今の接続先（zmk_endpoints_selected()）の基本レイヤーを当てていた。
ところが ZMK v0.2.1 では、今の接続先を更新する処理（app/src/endpoints.c）も同じ知らせを受けて動き、
この部品の方が先に呼ばれる（モジュールのソースが app に先に足されるので、知らせの受け手の並びで前になる）。
そのため、つなぐ先を替えた直後は「替わる前の相手」の配列を当ててしまい、次の知らせが来るまでずれたままだった。

直した後は、endpoints.c が接続先を更新し終えてから出す zmk_endpoint_changed を受けて、
その知らせに入っている接続先の配列を当てる。起動時は設定を読み込み終えた時（settings の commit）にも当て直す。
