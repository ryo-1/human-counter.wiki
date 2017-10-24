# Kerasについて
## Kerasのパラメータについて
### Dense  <br>
全結合 <br>
### activation <br>
活性化関数 <br>
### Dropout <br> 
全結合との繋がりをランダムに削除する 引数は切断する割合 過学習を抑制できる <br>
### validation_split  <br>
学習データの何パーセントをvalidation用データにするか(各エポックのテスト) <br>
各エポックで学習してlossとacc計算 その後、validation_splitで区切ったデータでテスト <br>
### batch_size <br>
バッチサイズ 全データをvalidation_splitで分けた後、一度の学習で使うデータの個数 <br>
ex. 全データが1,000個, validation_split = 0.1, batch_size = 100 の場合、 <br>
データ900個を100個ずつに区切り9回学習したものが1エポックになる **たぶん**<br>
参考 https://qiita.com/Ishotihadus/items/b171272b954147976bfc <br>
　