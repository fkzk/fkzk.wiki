# コードを簡潔に書くコツ

1つのメソッド・ファンクションに何十行・何百行のロジックを書いたりする人向けに短くするコツを説明する。  
他人が読む可能性のあるコードを書く際には（開発初期段階であろうと）必ず守るようにしてほしい。

| 項目 | 値 |
| -- | -- |
| カテゴリ | 実装設計、コーディング |
| 重要度 | ★★★★★ |

## 結論

「やりたいことの大枠・全体像」をメソッド・ファンクションに分割して書けばよい。  
詳細なやり方をべた書きするから長くなる。  
処方箋は「処理の流れを説明するコメント」を書く代わりにメソッド・ファンクションとして切り出すこと。  
「お試しで書いてみる」ような状況でこそ、べた書きよりも分割された簡潔なコードが適している。

## カレーライスで喩えると

「カレーライスの作り方」を想像してほしい。  
「まずは玉ねぎを切って…」などと具体的な手順を考え始めた場合は要注意。

もっとざっくりと

1. カレーソースを用意する
1. ご飯を炊く
1. カレーソースとご飯を盛り付ける

くらいの粒度で考える。

```csharp
public Dish CookCurryAndRice()
{
    var currySauce = CookCurrySauce();
    var rice = CookRice();
    return ServeCurryAndRice(currySauce, rice);
}
```

最初に書くコードは上記のようなものにするよう心がける。  
間違っても以下のようなコードを書いてはいけない。

```csharp
public Dish CookCurryAndRice()
{
    // たまねぎをくし切りにする
    var onion = new Onion();
    var unchoppedOnion = new OnionPiece(onion);
    var choppedOnion = new List<OnionPiece>();
    while (CanChop(unchoppedOnion, ChopType.Slice))
    {
        var newPiece = Chop(unchoppedOnion, ChopType.Slice);
        choppedOnion.Add(newPiece);
    }
    choppedOnion.Add(unchoppedOnion);

    // 肉を一口大に切る
    var meat = new Meat();
    var unchoppedMeat = new MeatPiece(meat);
    var choppedMeat = new List<MeatPiece>();
    while (CanChop(unchoppedMeat, ChopType.Rough))
    {
        var newPiece = Chop(unchoppedMeat, ChopType.Rough);
        choppedMeat.Add(newPiece);
    }
    choppedMeat.Add(unchoppedMeat);

    // 鍋を用意する
    var pot = new Pot();
    var oil = new CookingOil();
    pot.Add(oil);
    pot.Heat(HeatLevel.Medium);

    // 玉ねぎを炒める
    foreach (var onionPiece in choppedOnion)
    {
        pot.Add(onionPiece);
    }
    while (!IsSoft(choppedOnion))
    {
        pot.Stir();
        pot.HeatFor(TimeSpan.FromSeconds(30));
    }

    // 肉を炒める
    foreach (var meatPiece in choppedMeat)
    {
        pot.Add(meatPiece);
    }
    while (!IsCookedOnSurface(choppedMeat))
    {
        pot.Stir();
        pot.HeatFor(TimeSpan.FromSeconds(30));
    }

    // にんじんを乱切りにする
    var carrot = new Carrot();
    var unchoppedCarrot = new CarrotPiece(carrot);
    var choppedCarrot = new List<CarrotPiece>();
    while (CanChop(unchoppedCarrot, ChopType.Rough))
    {
        var newPiece = Chop(unchoppedCarrot, ChopType.Rough);
        choppedCarrot.Add(newPiece);
    }
    choppedCarrot.Add(unchoppedCarrot);

    // にんじんを加える
    foreach (var carrotPiece in choppedCarrot)
    {
        pot.Add(carrotPiece);
    }
    pot.Stir();
    pot.HeatFor(TimeSpan.FromMinutes(2));

    // じゃがいもを一口大に切る
    var potato = new Potato();
    var unchoppedPotato = new PotatoPiece(potato);
    var choppedPotato = new List<PotatoPiece>();
    while (CanChop(unchoppedPotato, ChopType.Rough))
    {
        var newPiece = Chop(unchoppedPotato, ChopType.Rough);
        choppedPotato.Add(newPiece);
    }
    choppedPotato.Add(unchoppedPotato);

    // じゃがいもを加える
    foreach (var potatoPiece in choppedPotato)
    {
        pot.Add(potatoPiece);
    }
    pot.Stir();
    pot.HeatFor(TimeSpan.FromMinutes(2));

    // 水を加えて煮込む
    var water = new Water(800);
    pot.Add(water);
    pot.Heat(HeatLevel.High);

    // 沸騰するまで待つ
    while (!pot.IsBoiling())
    {
        pot.HeatFor(TimeSpan.FromSeconds(30));
    }

    // アクを取る
    while (pot.HasScum())
    {
        var scum = pot.ScoopScum();
        pot.Remove(scum);
    }

    // 弱火にして具材が柔らかくなるまで煮込む
    pot.Heat(HeatLevel.Low);
    while (!IsSoft(choppedCarrot) || !IsSoft(choppedPotato))
    {
        pot.HeatFor(TimeSpan.FromMinutes(1));
        pot.Stir();
    }

    // 火を止めてカレールーを加える
    pot.TurnOffHeat();
    var curryRoux = new CurryRoux();
    var rouxPieces = curryRoux.BreakIntoPieces();
    foreach (var rouxPiece in rouxPieces)
    {
        pot.Add(rouxPiece);
        pot.Stir();
    }

    // ルーが完全に溶けるまで混ぜる
    while (!pot.IsRouxDissolved())
    {
        pot.Stir();
    }

    // 再び加熱してとろみをつける
    pot.Heat(HeatLevel.Low);
    while (!pot.HasDesiredThickness())
    {
        pot.Stir();
        pot.HeatFor(TimeSpan.FromSeconds(30));
    }

    // カレーソースの完成
    pot.TurnOffHeat();
    var currySauce = new CurrySauce(pot);

    // 米を炊く
    var rice = new Rice();
    var washedRice = WashRice(rice);
    var cookedRice = CookRice(washedRice);

    // 皿を用意する
    var dishPlate = new Dish();

    // ご飯を盛り付ける
    dishPlate.Add(cookedRice);

    // 最後にカレーソースをかけて完成
    dishPlate.Add(currySauce);
    return dishPlate;
}
```

こういったコードを正当化する理由として「このメソッドを見ればカレーライスの具材が全部わかる」といった主張がなされる。  
だが、そんなものは気になった時に一覧できれば十分だ。

```csharp
private List<Ingredient> PrepareCurrySauceIngredients()
{
    var ingredients = new List<Ingredient>();
    ingredients.Add(GetChoppedPieces(new Onion(), ChopType.Slice));
    ingredients.Add(GetChoppedPieces(new Carrot(), ChopType.Rough));
    ingredients.Add(GetChoppedPieces(new Potato(), ChopType.Rough));
    ingredients.Add(GetChoppedPieces(new Meat(), ChopType.Rough));
    return ingredients;
}
```

上記のようなメソッドにまとめておけば、材料が気になった時はここを見ればよいし、材料を増やす際にどこに書くのか迷わない。  
統合開発環境などではメソッドの定義にジャンプする機能があるため、それを活用すれば調査の苦にはならない。  
NG例のメソッドをスクロールして、材料を見つけてはメモしていくよりずっと効率よく材料を把握できる。

`PrepareCurrySauceIngredients` メソッドを見るときは具材のラインナップと切り方にしか興味がない。

- 別の工程の話：鍋に入れる順番、ご飯を炊くタイミング、皿に盛りつける順番
- 詳細な実装：具体的にどういったアルゴリズムで1かたまりの材料を細かくするのか

といったことは興味の範疇から外れた余計なことである。  
そういった余計なことを忘れさせてくれるのが、この書き方の良いところである。

鍋に入れる順番が気になったのであれば、鍋で調理をするメソッドを見る。  
どういったアルゴリズムで材料を切っているのかが気になれば、 `GetChoppedPieces` メソッドを見ればよい。

```csharp
private Ingredient GetChoppedPieces(Ingredient ingredient, ChopType chopType)
{
    var unchopped = new IngredientPiece(ingredient);
    var chopped = new List<IngredientPiece>();
    while (CanChop(unchopped, chopType))
    {
        var newPiece = Chop(unchopped, chopType);
        chopped.Add(newPiece);
    }
    chopped.Add(unchopped);
    return Ingredient.FromPieces(chopped);
}
```

さらに「処理に必要な要素が明確になる」ことが良い点として挙げられる。  
上記のメソッドは材料（ `ingredient` ）と切り方（ `chopType` ）さえわかっていればそれ以外の情報を必要としない。  
皿も、米も、カレールゥも登場しないことは明白である。  
NG例のように1メソッドになんでも詰め込むと、定義されている変数が多すぎてその中から必要なものを選別する認知負荷が生じる。

## 「何を作るかよくわかっていない」からこそ大枠でコーディングする

ここまでの話で、意図的に入れていない主張がある。

1. メソッド分割することでコードの差し替えが簡単になる
1. メソッドに共通化することで変更が生じた際に変更箇所を少なくできる

といった「将来への備え」の観点である。  
今回の例で言えば

1. ナンカレーを作る `CookNannCurry`を作る際、 `CookCurryAndRice` の3行をベースに `rice` をナン関連のコードにすれば済む
1. 材料を切る前に包丁を研ぐことになった際に各材料のカット前に処理を挿し込まなくて済む

のような主張を意図的に省いている。

上記のようなメリットがないわけではないが、こういった主張をすると「今が大事だ！将来のことはその時考えればいい！」などと考える各位により読みにくい長大なコードが生産されてしまうからである。  
遺憾ながら「今が大事」派はリファクタリングもしない傾向にあるため、その時が来ても「元の動きが変わるかもしれない」と局所的にコードを継ぎ足して *ハウルの動く城* を作り上げていく。  
「動きが変わるかもしれない」はもっともな懸念であるが、そもそも「今が大事」だからといって「動きの読めないコード」をよしとしているから窮地に陥っていく。

1つの場所にすべての処理を書くような方法は決して簡単ではない。  
アクを掬う、アクを取り除くといったレベルで作業を漏れなく洗い出す必要があるからだ。  
カレーライスの作り方を考える間、そういった細かいことに終始注意を払うことになる。

それよりは「具材を煮る処理」を切り出し、その際の注意点を考えるほうが「煮込むとアクが出るから取らないと」という発想に至りやすい。  
カレーライスを作るための大枠

1. カレーソースを用意する
1. ご飯を炊く
1. カレーソースとご飯を盛り付ける

を考える際にアクのことを念頭に入れなくても、「カレーソースを用意する＞具材を煮込む」処理を考える際には自然とアクを取り除くステップを洗い出すことができる。

「お試しで書いてみるだけ」のような何をやるのか漠然としか捉えきれていない状況でこそ、

1. やりたいことの大枠を考える
1. 切り出した各ステップについてやりたいことの大枠を考える

を再帰的に実施することで、必要な処理がそろったコードを簡単に書くことができる。

「今が大事」だからこそ、コードは最初から分割するべきだ。  
決してオーバーエンジニアリングなどではない。