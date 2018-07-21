### ソース選択
OBSを起動し、ソースに**ウィンドウキャプチャ**を追加します。

![ソース](https://s3-ap-northeast-1.amazonaws.com/puppet.dev/puppet3-wiki/obs-source.png)

ソースのウィンドウでPuppet3を選択します。下図のPuppet2はPuppet3に読み替えてください。

![ソース設定](https://s3-ap-northeast-1.amazonaws.com/puppet.dev/puppet3-wiki/obs-source_config.png)

Puppet3で背景を透過していても、OBSではウィンドウ背景色（上図では緑色）が映ってしまいます。この部分をクロマキーで透過させます。

![OBS表示](https://s3-ap-northeast-1.amazonaws.com/puppet.dev/puppet3-wiki/obs_display.png)

### クロマキー（背景透過）
クロマキーを指定すると、指定した色とそれに近い色を透明色にして背後にあるオブジェクトを表示します。

OBSに映っているマスコットを右クリックして**フィルタ**を開きます。エフェクトフィルタウィンドウの左下の「＋」マークから**クロマキー**を追加します。

**色のキーの種類**をマスコットの背景色を指定します。背景以外の色が抜けてしまう場合は**類似性**、**滑らかさ**、**キーカラー流出低減**を調節します。調節してもうまくいかない場合は、Puppet3の**設定**でマスコットに使用していない背景色を設定します。

![クロマキー](https://s3-ap-northeast-1.amazonaws.com/puppet.dev/puppet3-wiki/obs-chromakey.png)

クロマキーを適切に設定すると下図のようにきれいに透過できます。

![クロマキー後のOBS](https://s3-ap-northeast-1.amazonaws.com/puppet.dev/puppet3-wiki/obs-display2.png)