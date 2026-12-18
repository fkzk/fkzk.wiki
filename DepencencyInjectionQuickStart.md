# 依存注入（Depencency Injection）クイックスタート

個人的に最も大きい影響を受けた概念の1つである依存注入（Depencency Injection；DI）を知らない人向けの説明。

| 項目 | 値 |
| -- | -- |
| カテゴリ | 実装設計、コーディング |
| 重要度 | ★★★★★ |

## 今日から始めるための「依存注入4原則」

まずは形から。書いたコードが下記のルールに違反している場合はリファクタリング推奨。

1. 密造するな、完成品を受け取れ
1. 密輸もするな、堂々と受け取れ
1. 改造するな、そのまま使え
1. 最初にもらえ、無理ならその場限り受け取れ

## 原則1. 密造するな、完成品を受け取れ

違反例：必要なものを自前で作っている

```csharp
public class PaymentProcessor
{
    public PaymentProcessor() {}
 
    public void Process(Order order)
    {
        // 必要な部品を直接インスタンス化して自前で作成している
        var gateway = new StripePaymentGateway();
        gateway.Charge(order.Amount);
    }
}
```

改善例：必要なもの（完成品）を受け取っている

```csharp
public class PaymentProcessor
{
    private readonly StripePaymentGateway gateway;

    // コンストラクタで受け取る
    public PaymentProcessor(StripePaymentGateway gateway)
    {
        this.gateway = gateway;
    }

    public void Process(Order order)
    {
        gateway.Charge(order.Amount);
    }
}
```

解説

プログラムはさまざまな部品を組み合わせて作り上げる。  
上記の例では `PaymentProcessor` が `Order` や `StripePaymentGateway` を使用している。  
これを言い換えると「`PaymentProcessor` は `Order` と `StripePaymentGateway` に **依存** している」状態。  
転じて、あるプログラム部品 $${X}$$ に注目したとき、 $${X}$$ が使用しているプログラム部品 $${Y_1, \cdots, Y_n}$$ を $${X}$$ の **依存** と呼ぶ。  
この **依存** を自分で用意させずに外から渡すことを **注入** という。  
原則1「密造するな、完成品を受け取れ」は「依存は注入しろ」を専門用語なしで言い換えたもの。  

違反例のプログラムは一見すると処理の詳細を `StripePaymentGateway` に委譲して（任せて）いるので悪くないように見える。  
ただ、 `PaymentProcessor` クラスには2つの責務が発生している。

- `StripePaymentGateway` インスタンスを使える状態にする
- `StripePaymentGateway` インスタンスを使う

この2つが正しくできて初めてちゃんと動く。  
このうち前者の責務を `PaymentProcessor` クラスから取り除いたのが改善例。  
つまり、 `PaymentProcessor` は `StripePaymentGateway` インスタンスを正しく使うことだけに集中できるようになっている。

もちろん、誰かが必要なものを渡す必要があるため、どこかで以下のような処理は発生する。

``` csharp
// PaymentProcessorを使える状態にする
var gateway = new StripePaymentGateway();
var processor = new PaymentProcessor(gateway);
```

ただ、コメントにも記載した通り、その部分では「使える状態にする」という責務に集中できる。  
なお、こういったプログラム部品の作り方を決める場所は突き詰めると1箇所（合成基点）に集約できる。

- プログラム部品の作り方が変わる → 作り方のプログラム（1箇所）を修正する
- プログラム部品の使い方が変わる → 使い方のプログラム（全箇所）を修正する

合成基点に作り方のロジックを集約することで、作り方が変わった際の変更箇所を1箇所に留めることができる。    
違反例のように使いたいインスタンスをそれぞれの場所で「密造する」ようにしていると、作り方の変更はすべての使用箇所（の直前の密造パート）に反映させる必要が生じる。

また、他のプログラム部品を取り扱う際、基本的にはその部品の「機能」が目当て。  
「準備」は機能を使用するために仕方なくやっているにすぎない。  
本当にやりたいことは機能を使用することのはずなのに「準備」のコードが混ざるのは可読性を下げる。  
必要な部品が $${Y_1, Y_2, Y_3}$$ の3つ存在する場合、これらを自前で用意してしまうと

- パターンA：準備を序盤でまとめてやる
  - $${Y_1}$$ の準備
  - $${Y_2}$$ の準備
  - $${Y_3}$$ の準備
  - $${Y_1}$$ の使用
  - $${Y_2}$$ の使用
  - $${Y_3}$$ の使用
- パターンB：準備と使用を交互にやる
  - $${Y_1}$$ の準備
  - $${Y_1}$$ の使用
  - $${Y_2}$$ の準備
  - $${Y_2}$$ の使用
  - $${Y_3}$$ の準備
  - $${Y_3}$$ の使用

のように余計な準備パートが入り混じった長いコードになってしまう。  
使いたいインスタンスを「自前で作る」のではなく、「誰かに作ってもらったものをもらう」ようにすることで

- $${Y_1}$$ の使用
- $${Y_2}$$ の使用
- $${Y_3}$$ の使用

のようにロジックの見通しが良くなる。

「自分で使うためではなく、他のプログラムから使うものを作る」「一瞬だけ使って使い捨てるものを作る」といった例外はいくつかあるが、基本的にはインスタンスの生成を記述した時点で怪しい。  
誰かからもらうことはできないか検討することが望ましい。

## 原則2. 密輸もするな、堂々と受け取れ

違反例：使いたいものをメソッドの中でこっそり受け取っている

```csharp
public class AuditService
{
    public AuditService() {}
 
    public void Audit(string data)
    {
        // 密輸：静的メソッド経由でロガーをこっそり取得
        var logger = Logger.GetLogger("Audit");
        logger.Log(data);
    }
}
```

改善例：引数として明示的に受け取っている

```csharp
public class AuditService
{
    private readonly Logger logger;

    // コンストラクタから明示的にもらう
    public AuditService(Logger logger)
    {
        this.logger = logger;
    }

    public void Audit(string data)
    {
        logger.Log(data);
    }
}
```

解説

違反例のプログラムは原則1「密造するな、完成品を受け取れ」には反していない。  
ログを出力するためのロガーを準備する部分は `Logger.GetLogger` メソッドに任せ、完成品を受け取っている。  
ここで禁止したいのは `Audit` メソッドの中で受け取っているという点。
パラメーター以外の方法で「機能を利用したいインスタンス」を取得することを個人的に「密輸」と呼んでいる。

「密輸」の良くない点は主に2つある。

- 使用しているプログラム部品が一覧化されないこと
- 部品の差し替えが困難になること

まず1点目「使用しているプログラム部品が一覧化されないこと」。  
違反例のプログラムでは「Audit」メソッドの処理を追わない限り、 `AuditService` が `Logger` に依存していることはわからない。  
一方、改善例のプログラムではインスタンス化する段階で、 `AuditService` が `Logger` を必要としていることがわかる。  
依存を常にパラメーターとして受け取るようにしておけば、そのクラス・機能が何に依存しているのかがわかりやすくなる。

次に2点目「部品の差し替えが困難になること」。  
違反例のプログラムでは `Audit` メソッドで使用するロガーの設定は `Audit` メソッドを直接編集しない限り変更できない。  
たとえば、テストの時は `Logger.GetLogger("AuditTest")` にしたいといった状況で困る。  
テストのために本番用のソースコードを書き替えたり、デバッグビルドで分岐させたりといった、良くない方向に転がる危険もある。  
改善例のようにパラメーターとして `Logger` インスタンスを受け取るようにしておけば、

- 本番用のソースコードでは `Logger.GetLogger("Audit")` を注入する
- テストコードでは「Logger.GetLogger("AuditTest")」を注入する

ようにすることで部品の差し替えが容易になる。

特に、日時は `DateTime.Now` のような静的な方法で密輸されがちだが、密輸してしまうとテストの実施日時に結果が左右されてしまう。

```csharp
public interface IClock
{
    DateTime Now();
}

// 本番用（実際の現在日時を返す）
public class SystemClock : IClock
{
    // 自分用ではなく、提供用のため例外的に DateTime.Now してもOK
    public DateTime Now() => DateTime.Now;
}

// テスト用（常に同じ日時を返す）
public class TestClock : IClock
{
    public DateTime Now() => new DateTime(2026, 1, 2, 3, 45, 56, 789);
}

// 「現在日時」を使用するクラス
public class LastNewYearsDayProvider
{
    private readonly IClock clock;

    // 「現在日時」取得用のインスタンスを外から受け取るようにする
    public LastNewYearsDayProvider(IClock clock)
    {
        this.clock = clock;
    }

    // テストしたいメソッド（「現在日時」を使用）
    public DateTime Provide()
    {
        // 自分で使うための時刻は受け取ったインスタンスから取得
        var now = clock.Now();
        return new DateTime(now.Year, 1, 1, 0, 0, 0, 0);
    }
}
```

上記のような `IClock` インターフェースを導入することで、

- 本番では `SystemClock` インスタンスを注入し、 `Provide` メソッドでその年の1月1日を取得
- テストでは `TestClock` インスタンスを注入し、2027年以降も `Provide` メソッドの期待値を「2026年1月1日」で固定

が両立できる。

「自身が使うことを目的として」静的メソッドから「密輸」するのはやめたほうがいい。  
※上記の例の `SystemClock` は「自身が使うことを目的として」はいないので `DateTime.Now` を例外的に使用している。

おまけ：密輸されがちなもの

- ロガー
- 設定値
- データベース接続
- HTTPクライアント
- キャッシュ
- 現在の日時
- 乱数

これらの密輸品を厳しく取り締まることが重要。

## 原則3. 改造するな、そのまま使え

違反例：受け取った依存をカスタマイズして使用

```csharp
public class ReportGenerator
{
    private ILogger logger;

    public ReportGenerator(ILogger logger)
    {
        this.logger = logger;
    }

    public void Generate()
    {
        // 受け取った依存のプロパティを上書きしてしまっている
        var originalLogLevel = logger.LogLevel;
        try {
            logger.LogLevel = LogLevel.Info;
            logger.Log("Report generated");
        }
        finally
        {
            // 設定を戻すための仕組みも必要
            logger.LogLevel = originalLogLevel;
        }
    }
}
```

改善例：受け取った依存をそのまま使用

```csharp
public class ReportGenerator
{
    // readonlyで再代入も防止
    private readonly ILogger logger;

    public ReportGenerator(ILogger logger)
    {
        this.logger = logger;
    }

    public void Generate()
    {
        // 受け取った依存をそのまま使用
        logger.Log("Report generated");
    }
}
```

解説

依存注入で受け取るのは「完成品」でなければならない。  
したがって、受け取る側は完成品をそのまま使うことに集中するべきである。
  
受け取った依存に対してなんらかのアレンジを加えてはならない。  
必要なセットアップはすべて依存を注入する前におこなう。

受け取った依存は「他のオブジェクトにも注入される」ケースもある。  
アルゴリズムやロジックといった共通部品はプログラムの随所に現れ、再利用可能にできる。  
複数のインスタンスで1つの依存インスタンスを共有した場合、設定変更が他のオブジェクトに波及する。  
同時に使わないにせよ、次のオブジェクトが使うために設定を指し戻したりする必要も生じるかもしれない。  
依存の準備は「する」ものではなく「してもらう」ように心がけたほうが、考えることが少なくて済む。

## 原則4. 最初にもらえ、無理ならその場限り受け取れ

違反例：コンストラクタで受け取れる依存を後からセッターで受け取る設計

```csharp
public class ReportService
{
    // 依存は外部からもらうが、コンストラクタではなくセッターで受け取る
    private IReportRepository repository;

    public ReportService() { }

    // セッターから依存を受け取る → 必須依存を“後から”セットしている
    public void SetRepository(IReportRepository repository)
    {
        this.repository = repository;
    }

    public void Generate(Report report)
    {
        // new や ServiceLocator、再代入もないので原則1～3はクリア
        repository.SaveReport(report);
    }
}
```

改善例：必須依存はコンストラクタでまとめて受け取る

```csharp
public class ReportService
{
    private readonly IReportRepository repository;

    // 必須依存はコンストラクタでまとめて受け取る
    public ReportService(IReportRepository repository)
    {
        this.repository = repository;
    }

    // 毎回変化する依存はメソッド引数でその場限り受け取る
    public void Generate(Report report)
    {
        repository.SaveReport(report);
    }
}
```

注入される依存は大きく分けて2種類ある。

- アルゴリズムやロジックなど「プログラムを起動してから終了するまで使いまわせる依存」
- 処理したいデータなど「実行するたびに変化する依存」

前者については可能な限りコンストラクタで注入し、後者はメソッド実行時に引数渡しするのが原則。  
なお、コンストラクタで注入した依存は言語仕様で再代入禁止にできるならしたほうがよい。

インスタンス生成後にプロパティを書き換えて依存を変更することも可能な言語が多いが、可能な限り控える。  
例外的に「プログラムを起動してから終了するまで使いまわせる依存」をインスタンス化するタイミングでどうしても注入することが難しい場合だけ可とする。

理由としては、「インスタンス化が完了した時点で利用可能かつ不変」であることが望ましいからである。  
インスタンス化してもさらに準備が必要なものは「参照してもまだ使えるかわからない」という疑念がつきまとう。  
インスタンス化した後にプロパティが何度も書き換わる場合は使用時に「今、求めている状態にあるか」を考慮する必要が生じる。  
こうした文脈依存の無駄な認知負荷を取り除くため、オブジェクトに不必要に状態を持たせないように心がけて設計する。

## 参考文献

- [なぜ依存を注入するのか　DIの原理・原則とパターン](https://book.mynavi.jp/ec/products/detail/id=143373)