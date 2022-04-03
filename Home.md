# A Swift Tour
新しい言語のプログラムをはじめて実行する際は、画面に`"Hello, world!"`を表示する伝統がありますが、 Swiftはこれを1行で完了できます。

```Swift
print("Hello, world!")
// Prints "Hello, world!"
```

CやObjective-Cでコードを書いたことがある人はよく知っていると思いますが、Swiftではこれだけでプログラムが完成です。
入出力や文字列処理のような機能のために、別のライブラリをインポートする必要はありません。
グローバルスコープで書かれたコードをプログラムのエントリポイントにするための`main()`関数は必要ありません。
また、すべての文の最後にセミコロン`;`を記述する必要もありません。

このツアーでは、様々なタスクを果たすプログラムを示すことで、Swiftコーディングを始めるために十分な情報を提供します。
このツアーを進めていくにあたって理解できないことがあっても、残りの部分で詳しく説明されているので心配しないでください。

> NOTE\
> For the best experience, open this chapter as a playground in Xcode. Playgrounds allow you to edit the code listings and see the result immediately.
> [Download Playground]()

# 単純な値
_Simple Values_

定数を作るには`let`、変数を作るには`var`を使用します。
定数の値はコンパイル時に決定していなくても、一度だけ値を代入しておく必要があります。
つまり、定数を使って、一度決めた値をいろいろなところで呼び出せるように名前をつけることができます。

```Swift
var myVariable = 42
myVariable = 50
let myConstant = 42
```

定数や変数は、代入したい値と同じ型でなければなりません。
しかし、常に型を明示する必要はありません。
定数や変数を作るときに値を与えると、コンパイラがその型を推論してくれます。
上の例では、初期値が整数なので、コンパイラーは定数`myVariable`の型が整数であると推論します。

初期値で十分な情報が得られない場合（あるいは初期値がない場合）、変数の後にコロン`:`で区切って型を指定します。

```Swift
let implicitInteger = 70
let implicitDouble = 70.0
let explicitDouble: Double = 70
```

> EXPERIMENT\
> Create a constant with an explicit type of Float and a value of 4.

値が暗黙のうちに別の型に変換されることはありません。
もし、値を別の型に変換する必要がある場合は、明示的に目的の型のインスタンスを作成してください。

```Swift
let label = "The width is "
let width = 94
let widthLabel = label + String(width)
```

> EXPERIMENT\
> Try removing the conversion to String from the last line. What error do you get?

文字列に値を含める方法も簡単です。
値を括弧で囲み、括弧の前にバックスラッシュ記号`\`を書きます。
例えば...

```Swift
let apples = 3
let oranges = 5
let appleSummary = "I have \(apples) apples."
let fruitSummary = "I have \(apples + oranges) pieces of fruit."
```

> EXPERIMENT\
> Use \() to include a floating-point calculation in a string and to include someone’s name in a greeting.

複数行に渡る文字列には、3つのダブルクォーテーション記号`"""`を使用します。各
引用符の行頭の字下げは、閉じる引用符の字下げと一致する限り、削除されます。
例えば...

```Swift
let quotation = """
I said "I have \(apples) apples."
And then I said "I have \(apples + oranges) pieces of fruit."
"""
```

配列や辞書は角括弧`[]`で作成します。
そして、その要素にアクセスするには角括弧にインデックスまたはキーを記述します。
最後の要素の後にカンマ記号`,`を書くことができます。

```Swift
var shoppingList = ["catfish", "water", "tulips"]
shoppingList[1] = "bottle of water"

var occupations = [
    "Malcolm": "Captain",
    "Kaylee": "Mechanic",
]
occupations["Jayne"] = "Public Relations"
```

配列のサイズは、要素を追加すると自動的に大きくなります。

```Swift
shoppingList.append("blue paint")
print(shoppingList)
```

空の配列や辞書を作成するには、初期化構文を使用します。

```Swift
let emptyArray: [String] = []
let emptyDictionary: [String: Float] = [:]
```

型情報を推論できる場合は、変数に新しい値を設定する際や関数に引数を渡す際に空の配列を`[]`あるいは空の辞書を`[:]`と記述できます。

```Swift
shoppingList = []
occupations = [:]
```

# 制御フロー
_Control Flow_

条件分岐には`if`構文と`switch`構文を使用します。
ループには`for-in`構文、`while`構文、`repeat-while`構文を使用します。
条件やループの変数は、括弧`()`で囲むこともできます。
ボディは常に、波括弧`{}`は囲みます。

```Swift
let individualScores = [75, 43, 103, 87, 12]
var teamScore = 0
for score in individualScores {
    if score > 50 {
        teamScore += 3
    } else {
        teamScore += 1
    }
}
print(teamScore)
// Prints "11"
```

`if`条件分岐構文の評価式は真偽値でなければなりません。
つまり、`if score { ... }`のようなコードはエラーとなり、暗黙のうちにゼロと比較されたりしません。

`if`と`let`を一緒に使うと、値が存在しない可能性に対処できます。
これらの値はオプショナルとして表現されます。
オプショナルは「値があるか、値がないことを示す`nil`」のどちらかです。
値がオプショナルであることを示すには、型の直後に疑問符`?`を書きます。

```Swift
var optionalString: String? = "Hello"
print(optionalString == nil)
// Prints "false"

var optionalName: String? = "John Appleseed"
var greeting = "Hello!"
if let name = optionalName {
    greeting = "Hello, \(name)"
}
```

> EXPERIMENT\
> Change optionalName to nil. What greeting do you get? Add an else clause that sets a different greeting if optionalName is nil.

オプショナル値が`nil`の場合、条件式は`false`となり、波括弧`{}`の中のコードはスキップされます。
そうでない場合は、オプショナル値はラップされることなく定数に割り当てられます。
そして、ラップされていない値はコードブロックの内部で利用できるようになります。

オプショナル値を扱う別の方法は、`??`演算子を使って既定値を提供することです。
オプショナル値が`nil`である場合、代わりに既定値が使用されます。

```Swift
let nickname: String? = nil
let fullName: String = "John Appleseed"
let informalGreeting = "Hi \(nickname ?? fullName)"
```

`switch`条件分岐構文は、あらゆる種類のデータに対する（整数や等値性の評価以外の）多様な比較演算をサポートしています。

```Swift
let vegetable = "red pepper"
switch vegetable {
case "celery":
    print("Add some raisins and make ants on a log.")
case "cucumber", "watercress":
    print("That would make a good tea sandwich.")
case let x where x.hasSuffix("pepper"):
    print("Is it a spicy \(x)?")
default:
    print("Everything tastes good in soup.")
}
// Prints "Is it a spicy red pepper?"
```

> EXPERIMENT\
> Try removing the default case. What error do you get?

パターンに一致した値を定数に代入するために、パターン内で`let`が使用できることに注目してください。

一致した`switch`ケース内のコードを実行した後、プログラムは`switch`構文から脱出します。
実行は次のケースに続かないので、各ケースの終わりで明示的に`switch`から抜け出すコードは不要です。

`for-in`ループ構文では、キーと値をペアにした名前を指定することで、辞書の各アイテムに対して処理を反復できます。
辞書のアイテムには順番がないので、そのキーと値は任意の順序で反復処理されます。

```Swift
let interestingNumbers = [
    "Prime": [2, 3, 5, 7, 11, 13],
    "Fibonacci": [1, 1, 2, 3, 5, 8],
    "Square": [1, 4, 9, 16, 25],
]
var largest = 0
for (_, numbers) in interestingNumbers {
    for number in numbers {
        if number > largest {
            largest = number
        }
    }
}
print(largest)
// Prints "25"
```

> EXPERIMENT\
> Replace the _ with a variable name, and keep track of which kind of number was the largest.

`while`ループ構文を使用すると、条件が変更されるまでコードのブロックを繰り返すことができます。
`repeat-while`ループ構文では条件を末尾に置くことで、ループが少なくとも一度は実行されることを保証できます。

```Swift
var n = 2
while n < 100 {
    n *= 2
}
print(n)
// Prints "128"

var m = 2
repeat {
    m *= 2
} while m < 100
print(m)
// Prints "128"
```

`..<`を使ってインデックスの範囲を作ることで、ループの中でインデックスを維持することができます。

```Swift
var total = 0
for i in 0..<4 {
    total += i
}
print(total)
// Prints "6"
```

上限値を除外した範囲を作るには`...<`を使用します。
また、上限と下限の両方を含む範囲を作るには`...`を使用します。

# 関数とクロージャ
_Functions and Closures_

関数を宣言するには`func`キーワードを使用します。
関数を呼び出すには、関数名の後に括弧`()`で引数のリストを記述します。
「関数が返す値の型」と引数リストを書き分けるには、矢印マーク`->`を使用します。

```Swift
func greet(person: String, day: String) -> String {
    return "Hello \(person), today is \(day)."
}
greet(person: "Bob", day: "Tuesday")
```

> EXPERIMENT\
> Remove the day parameter. Add a parameter to include today’s lunch special in the greeting.

原則として、関数は引数の名前を「呼び出し時のラベル」としても使用します。
パラメータ名の前に、独自の引数ラベルを記述することもできます。
引数ラベルを使用しない場合は、アンダースコア`_`を記述します。

```Swift
func greet(_ person: String, on day: String) -> String {
    return "Hello \(person), today is \(day)."
}
greet("John", on: "Wednesday")
```

タプルは、関数から複数の値を返すなど、まとまった値を作成するために使用します。
タプルの要素は、名前または番号で参照できます。

```Swift
func calculateStatistics(scores: [Int]) -> (min: Int, max: Int, sum: Int) {
    var min = scores[0]
    var max = scores[0]
    var sum = 0

    for score in scores {
        if score > max {
            max = score
        } else if score < min {
            min = score
        }
        sum += score
    }

    return (min, max, sum)
}
let statistics = calculateStatistics(scores: [5, 3, 100, 3, 9])
print(statistics.sum)
// Prints "120"
print(statistics.2)
// Prints "120"
```

関数の定義はネスト（入れ子）にできます。
ネストされた関数は、その外側の関数で宣言された変数にアクセスできます。
ネストされた関数は、長くて複雑になりがちな関数内のコードを整理するために使用できます。

```Swift
func returnFifteen() -> Int {
    var y = 10
    func add() {
        y += 5
    }
    add()
    return y
}
returnFifteen()
```

関数は、型としての概念を全て満たしています。
つまり、関数は「他の関数」を値として返すことができます。

```Swift
func makeIncrementer() -> ((Int) -> Int) {
    func addOne(number: Int) -> Int {
        return 1 + number
    }
    return addOne
}
var increment = makeIncrementer()
increment(7)
```

関数は「他の関数」を引数として受け取ることもできます。

```Swift
func hasAnyMatches(list: [Int], condition: (Int) -> Bool) -> Bool {
    for item in list {
        if condition(item) {
            return true
        }
    }
    return false
}
func lessThanTen(number: Int) -> Bool {
    return number < 10
}
var numbers = [20, 19, 7, 12]
hasAnyMatches(list: numbers, condition: lessThanTen)
```

実際のところ、関数とは「クロージャの特殊な例」であり、要は「後から呼び出せるコードのブロック」です。
クロージャのコードは、そのクロージャが「作成されたスコープと同じ変数や関数」にアクセスできます。
たとえ、そのクロージャが実行されたときに「別のスコープ」にあったとしても使用できます。
クロージャは波括弧`{}`で囲むと、名前を付けずに書くことができます。
`in`キーワードを使って、引数および返り値の型をボディから切り離します。

```Swift
numbers.map({ (number: Int) -> Int in
    let result = 3 * number
    return result
})
```

> EXPERIMENT\
> Rewrite the closure to return zero for all odd numbers.

いくつかの方法によって、クロージャをより簡潔に記述できます。
デリゲートのコールバックのようにクロージャの型が既に分かっている場合、「パラメータの型と返り値の型」または「いずれかの型」を省略できます。
単行ステートメントのクロージャは、`return`キーワード無しにその値を返します。

```Swift
let mappedNumbers = numbers.map({ number in 3 * number })
print(mappedNumbers)
// Prints "[60, 57, 21, 36]"
```

パラメータは名前ではなく、番号でも参照できます。
この方法は、非常に短いクロージャで特に有効です。
関数の最後の引数としてクロージャが渡される場合は、関数呼び出しにつける括弧`()`の直後にクロージャを分けることができます。
さらに、クロージャの他に関数の引数がない場合、括弧`()`自体も省略できます。

```Swift
let sortedNumbers = numbers.sorted { $0 > $1 }
print(sortedNumbers)
// Prints "[20, 19, 12, 7]"
```

# オブジェクトとクラス
_Objects and Classes_

クラスを定義するには、`class`キーワードの後にクラス名を指定します。
クラスでプロパティを宣言するには、定数や変数の宣言と同じように記述します。
同様に、メソッドも関数の宣言と同じように記述します。

```Swift
class Shape {
    var numberOfSides = 0
    func simpleDescription() -> String {
        return "A shape with \(numberOfSides) sides."
    }
}
```

> EXPERIMENT\
> Add a constant property with let, and add another method that takes an argument.

クラスのインスタンスを作成するには、クラス名の後に括弧`()`を付けます。
インスタンスのプロパティとメソッドにアクセスするには、ドット構文を使用します。

```Swift
var shape = Shape()
shape.numberOfSides = 7
var shapeDescription = shape.simpleDescription()
```

この`Shape`クラスの定義には、インスタンス作成時にクラスをセットアップするためのイニシャライザがありません。
イニシャライザは、`init`キーワードを使用して定義します。

```Swift
class NamedShape {
    var numberOfSides: Int = 0
    var name: String

    init(name: String) {
        self.name = name
    }

    func simpleDescription() -> String {
        return "A shape with \(numberOfSides) sides."
    }
}
```

`name`プロパティとイニシャライザの`name`引数を区別するために、`self`が使われていることに注目してください。
クラスのインスタンスを生成する際は、関数を呼び出した時のようにイニシャライザの引数に値が渡されます。
インスタンス作成時には、すべてのプロパティに値を割り当てる必要があります。
`numberOfSides`プロパティのようにその宣言で値を割り当てるか、`name`プロパティのようにイニシャライザで行います。

オブジェクトが解放される前に何らかのクリーンアップを行う必要がある場合は、`deinit`キーワードを使用してイニシャライザを定義します。

サブクラスには、クラス名の後にコロン`:`で区切ってそのスーパークラス名を記述できます。
クラスは、標準的な基底クラスをサブクラス化する必要はないので、必要に応じてスーパークラスを継承できます。

サブクラスにおいて、スーパークラスのメソッドの実装をオーバーライドするには、`override`キーワードをマークします。
誤って、`override`キーワード無しにメソッドをオーバーライドしようとすると、コンパイラがエラーを報告します。
実際には、コンパイラはスーパークラスのどのメソッドもオーバーライドしていない`override`キーワード付きのメソッドも検出します。

```Swift
class Square: NamedShape {
    var sideLength: Double

    init(sideLength: Double, name: String) {
        self.sideLength = sideLength
        super.init(name: name)
        numberOfSides = 4
    }

    func area() -> Double {
        return sideLength * sideLength
    }

    override func simpleDescription() -> String {
        return "A square with sides of length \(sideLength)."
    }
}
let test = Square(sideLength: 5.2, name: "my test square")
test.area()
test.simpleDescription()
```

> EXPERIMENT\
> Make another subclass of NamedShape called Circle that takes a radius and a name as arguments to its initializer. Implement an area() and a simpleDescription() method on the Circle class.

単純な格納プロパティ以外に、プロパティにゲッターとセッターを設定できます。

```Swift
class EquilateralTriangle: NamedShape {
    var sideLength: Double = 0.0

    init(sideLength: Double, name: String) {
        self.sideLength = sideLength
        super.init(name: name)
        numberOfSides = 3
    }

    var perimeter: Double {
        get {
            return 3.0 * sideLength
        }
        set {
            sideLength = newValue / 3.0
        }
    }

    override func simpleDescription() -> String {
        return "An equilateral triangle with sides of length \(sideLength)."
    }
}
var triangle = EquilateralTriangle(sideLength: 3.1, name: "a triangle")
print(triangle.perimeter)
// Prints "9.3"
triangle.perimeter = 9.9
print(triangle.sideLength)
// Prints "3.3000000000000003"
```

`perimeter`プロパティのセッターは、暗黙的に新しい値に`newValue`という名前が設定されています。
`set`の後に括弧`()`をつけて、明示的に名前を指定することもできます。

`EquilateralTriangle`クラスのイニシャライザでは、3つのステップがあることに注目してください。

1. サブクラスで宣言している`sideLength`プロパティに値を設定する。
2. スーパークラスのイニシャライザを呼び出す。
3. スーパークラスで定義された`numberOfSides`プロパティの値を変更する。この時点でメソッド、ゲッター、セッターを使った追加的な設定もできる可能。

計算プロパティは必要はないが、新しい値を設定する前あるいは後にコードを実行したい場合は、`willSet`あるいは`didSet`を使用します。
`willSet`あるいは`didSet`のコードは、イニシャライザ以外でプロパティ値が変更されたときに実行されます。
たとえば、以下のクラスは、三角形と四角形の「辺の長さ」が常に同じになるようにします。

```Swift
class TriangleAndSquare {
    var triangle: EquilateralTriangle {
        willSet {
            square.sideLength = newValue.sideLength
        }
    }
    var square: Square {
        willSet {
            triangle.sideLength = newValue.sideLength
        }
    }
    init(size: Double, name: String) {
        square = Square(sideLength: size, name: name)
        triangle = EquilateralTriangle(sideLength: size, name: name)
    }
}
var triangleAndSquare = TriangleAndSquare(size: 10, name: "another test shape")
print(triangleAndSquare.square.sideLength)
// Prints "10.0"
print(triangleAndSquare.triangle.sideLength)
// Prints "10.0"
triangleAndSquare.square = Square(sideLength: 50, name: "larger square")
print(triangleAndSquare.triangle.sideLength)
// Prints "50.0"
```

オプショナル値を扱う場合は、そのメソッド、プロパティ、添え字などの直前に疑問符`?`を配置できます。
疑問符`?`以前の値が`nil`の場合、疑問符`?`以降の値はすべて無視されて式全体が`nil`になります。
疑問符`?`以前の値が`nil`でない場合は、オプショナル値がアンラップされて疑問符`?`以降のすべてが「アンラップされた値」に対して動作します。
なお、いずれにしても、式全体はオプショナル値になります。

```Swift
let optionalSquare: Square? = Square(sideLength: 2.5, name: "optional square")
let sideLength = optionalSquare?.sideLength
```

# 列挙型と構造体
_Enumerations and Structures_

列挙型を作成するには`enum`キーワードを使用します。
クラスや他のあらゆる型と同様に、列挙型にもメソッドを定義できます。

```Swift
enum Rank: Int {
    case ace = 1
    case two, three, four, five, six, seven, eight, nine, ten
    case jack, queen, king

    func simpleDescription() -> String {
        switch self {
        case .ace:
            return "ace"
        case .jack:
            return "jack"
        case .queen:
            return "queen"
        case .king:
            return "king"
        default:
            return String(self.rawValue)
        }
    }
}
let ace = Rank.ace
let aceRawValue = ace.rawValue
```

> EXPERIMENT\
> Write a function that compares two Rank values by comparing their raw values.

原則として、Swiftでは列挙型に「`0`から始まり1ずつ増分する未加工値」を割り当てますが、明示的に値を指定することもできます。
上記の例では、`Ace`には明示的に未加工値`1`が与えられ、残りには1ずつ増分した未加工値が順に割り当てられます。
列挙型の未加工値の型として、文字列や浮動小数点数を使用することもできます。
列挙ケースの未加工値にアクセスするには、`rawValue`プロパティを使用します。

未加工値を指定して列挙型のインスタンスを作成するには、`init?(rawValue:)`イニシャライザを使用します。
このイニシャライザは「指定した未加工値に一致する列挙ケース」を作成できますが、一致する`Rank`がなかった場合は`nil`を返します。

```Swift
if let convertedRank = Rank(rawValue: 3) {
    let threeDescription = convertedRank.simpleDescription()
}
```

列挙ケースこそが実際の値であり、その未加工値を別の方法で示しているわけではありません。
事実として、未加工値は不要なら提供しなくても構いません。

```Swift
enum Suit {
    case spades, hearts, diamonds, clubs

    func simpleDescription() -> String {
        switch self {
        case .spades:
            return "spades"
        case .hearts:
            return "hearts"
        case .diamonds:
            return "diamonds"
        case .clubs:
            return "clubs"
        }
    }
}
let hearts = Suit.hearts
let heartsDescription = hearts.simpleDescription()
```

> EXPERIMENT\
> Add a color() method to Suit that returns “black” for spades and clubs, and returns “red” for hearts and diamonds.

上記の列挙型の`hearts`ケースを参照する方法が、2通りあることに注目してください。
定数`hearts`に代入する値は、定数の型が明示されていないので、フルネームの`Suit.hearts`で参照しています。
一方で、`switch`の内部では`self`の値がすでに`Suit`型であることが分かっています。
そのため、列挙ケースは`.hearts`という省略形で参照できます。
値の型が推論可能であれば、いつでもこのようにして記述を省略できます。

列挙型の未加工値は、宣言の一部として決定されます。
つまり、特定の列挙ケースを示すすべてのインスタンスは、常に同じ未加工値です。
対照的に、関連値はインスタンスを作成するときに決定されますが、列挙ケースのインスタンス毎に異なる値にすることができます。
関連値は、列挙ケースのインスタンスにおける格納プロパティのように振る舞うと考えることができます。
例えば、「日の出と日の入りの時刻」をサーバに要求する場合を考えてみます。
サーバーは「要求された情報」か、あるいは「何が問題だったかの説明」を応答します。

```Swift
enum ServerResponse {
    case result(String, String)
    case failure(String)
}

let success = ServerResponse.result("6:00 am", "8:09 pm")
let failure = ServerResponse.failure("Out of cheese.")

switch success {
case let .result(sunrise, sunset):
    print("Sunrise is at \(sunrise) and sunset is at \(sunset).")
case let .failure(message):
    print("Failure...  \(message)")
}
// Prints "Sunrise is at 6:00 am and sunset is at 8:09 pm."
```

> EXPERIMENT \
> Add a third case to ServerResponse and to the switch.

スイッチケースと値を照合する際に、`ServerResponse`の値から「日の出と日の入りの時刻」が抽出されていることに注目してください。

構造体を作成するには`struct`を使用します。
構造体はメソッドやイニシャライザなど、クラスと同じ動作の多くをサポートしています。
構造体とクラスの重要な違いは、構造体はコード内で代入されるときに値がコピーされますが、クラスは値ではなく参照が渡されることです。

```Swift
struct Card {
    var rank: Rank
    var suit: Suit
    func simpleDescription() -> String {
        return "The \(rank.simpleDescription()) of \(suit.simpleDescription())"
    }
}
let threeOfSpades = Card(rank: .three, suit: .spades)
let threeOfSpadesDescription = threeOfSpades.simpleDescription()
```

> EXPERIMENT\
> Write a function that returns an array containing a full deck of cards, with one card of each combination of rank and suit.

# プロトコルとエクステンション
`Protocols and Extensions`

プロトコルを宣言するには、`protocol`キーワードを使用します。

```Swift
protocol ExampleProtocol {
    var simpleDescription: String { get }
    mutating func adjust()
}
```

すべてのクラスと列挙型、および構造体はプロトコルを採用できます。

```Swift
class SimpleClass: ExampleProtocol {
    var simpleDescription: String = "A very simple class."
    var anotherProperty: Int = 69105
    func adjust() {
        simpleDescription += "  Now 100% adjusted."
    }
}
var a = SimpleClass()
a.adjust()
let aDescription = a.simpleDescription

struct SimpleStructure: ExampleProtocol {
    var simpleDescription: String = "A simple structure"
    mutating func adjust() {
        simpleDescription += " (adjusted)"
    }
}
var b = SimpleStructure()
b.adjust()
let bDescription = b.simpleDescription
```

> EXPERIMENT\
> Add another requirement to ExampleProtocol. What changes do you need to make to SimpleClass and SimpleStructure so that they still conform to the protocol?

`SimpleStructure`構造体の宣言において、インスタンスのプロパティを変更するメソッドに`mutating`キーワードをマークしていることに注目してください。
クラスのメソッドは常に、そのインスタンスを変更できるので、`SimpleClass`クラスの宣言ではメソッドに`mutating`キーワードはありません。

エクステンションは、既存の型にメソッドや計算プロパティなどの新たな機能を追加します。
エクステンションを使用すれば「他の場所で宣言された型」や「ライブラリまたはフレームワークからインポートした型」を新しいプロトコルに準拠させることもできます。

```Swift
extension Int: ExampleProtocol {
    var simpleDescription: String {
        return "The number \(self)"
    }
    mutating func adjust() {
        self += 42
    }
}
print(7.simpleDescription)
// Prints "The number 7"
```

> EXPERIMENT\
> Write an extension for the Double type that adds an absoluteValue property.

例えば、プロトコルを型として使用することによって、「各要素の型は異なるが、すべてがひとつのプロトコルに準拠するオブジェクト」のコレクションを作成できます。
プロトコル型の値を扱う場合、そのプロトコル以外で定義されたメソッドは使用できません。

```Swift
let protocolValue: ExampleProtocol = a
print(protocolValue.simpleDescription)
// Prints "A very simple class.  Now 100% adjusted."
// print(protocolValue.anotherProperty)  // Uncomment to see the error
```

実行時に変数`protocolValue`の型が`SimpleClass`クラスであっても、コンパイラはそれを`ExampleProtocol`型として扱います。
つまり、プロトコル要件を超えて、そのクラスが実装しているメソッドやプロパティにアクセスすることができません。

# エラー対処
`Error Handling`

`Error`プロトコルを採用した任意の型を使用して、エラー状況を表現することができます。

```Swift
enum PrinterError: Error {
    case outOfPaper
    case noToner
    case onFire
}
```

エラーを投げるには`throw`キーワードを、エラーを投げる関数を定義するには`throws`をマークします。
関数内でエラーを投げると、その関数は即座に停止します。
そして、その関数の呼び出し側のコードでエラーに対処します。

```Swift
func send(job: Int, toPrinter printerName: String) throws -> String {
    if printerName == "Never Has Toner" {
        throw PrinterError.noToner
    }
    return "Job sent"
}
```

エラーに対処する方法はいくつかあります。
ひとつは、`do-catch`ブロックを使う方法です。
`do`ブロックの中では、エラーを投げる可能性のあるコードの直前に`try`をマークします。
なお、`catch`ブロックの中では「何か別の名前」を設定しない限り、エラーは自動的に`error`という名前でアクセスできます。

```Swift
do {
    let printerResponse = try send(job: 1040, toPrinter: "Bi Sheng")
    print(printerResponse)
} catch {
    print(error)
}
// Prints "Job sent"
```

> EXPERIMENT\
> Change the printer name to "Never Has Toner", so that the send(job:toPrinter:) function throws an error.

エラー状況に応じて個別の方法で対処するために、複数の`catch`ブロックを用意できます。
`switch`の`case`の後と同じように、`catch`の後にパターンを書きます。

```Swift
do {
    let printerResponse = try send(job: 1440, toPrinter: "Gutenberg")
    print(printerResponse)
} catch PrinterError.onFire {
    print("I'll just put this over here, with the rest of the fire.")
} catch let printerError as PrinterError {
    print("Printer error: \(printerError).")
} catch {
    print(error)
}
// Prints "Job sent"
```

> EXPERIMENT\
> Add code to throw an error inside the do block. What kind of error do you need to throw so that the error is handled by the first catch block? What about the second and third blocks?

もうひとつのエラー対処方法は、疑問符付きの`try?`キーワードを使って「結果をオプショナルにする」ことです。
この方法では、関数がエラーを投げると、エラー毎の状況は破棄されて結果が`nil`になります。
エラーが発生しなかった場合、結果は「関数が返した値をラップしたオプショナル」になります。

```Swift
let printerSuccess = try? send(job: 1884, toPrinter: "Mergenthaler")
let printerFailure = try? send(job: 1885, toPrinter: "Never Has Toner")
```

`defer`キーワードは、関数内のすべてのコードが実行された後で「呼び出し側に制御が戻る直前に実行したいコード」を記述するために使用します。
`defer`ブロックのコードは、関数がエラーを投げるかどうかに関係なく実行されます。
セットアップとクリーンアップのコードはそれぞれ別のタイミングで実行されますが、`defer`ブロックを使用すれば、これらを隣り合わせに記述できます。

```Swift
var fridgeIsOpen = false
let fridgeContent = ["milk", "eggs", "leftovers"]

func fridgeContains(_ food: String) -> Bool {
    fridgeIsOpen = true
    defer {
        fridgeIsOpen = false
    }

    let result = fridgeContent.contains(food)
    return result
}
fridgeContains("banana")
print(fridgeIsOpen)
// Prints "false"
```

# ジェネリクス
`Generics`

山括弧`<>`の中に名前を指定することによって、汎用的（ジェネリック）な関数や型を宣言できます。

```Swift
func makeArray<Item>(repeating item: Item, numberOfTimes: Int) -> [Item] {
    var result: [Item] = []
    for _ in 0..<numberOfTimes {
        result.append(item)
    }
    return result
}
makeArray(repeating: "knock", numberOfTimes: 4)
```

関数やメソッド以外にも、クラスや列挙型、構造体もジェネリックにできます。

```Swift
// Reimplement the Swift standard library's optional type
enum OptionalValue<Wrapped> {
    case none
    case some(Wrapped)
}
var possibleInteger: OptionalValue<Int> = .none
possibleInteger = .some(100)
```

`where`句を使って、ボディの直前に要件のリストを指定できます。
例えば、「あるプロトコルを実装した型である」こと、「2つの型が同じである」こと、「特定のスーパークラスを持つクラスである」こと、などを指定できます。

```Swift
func anyCommonElements<T: Sequence, U: Sequence>(_ lhs: T, _ rhs: U) -> Bool
    where T.Element: Equatable, T.Element == U.Element
{
    for lhsItem in lhs {
        for rhsItem in rhs {
            if lhsItem == rhsItem {
                return true
            }
        }
    }
    return false
}
anyCommonElements([1, 2, 3], [3])
```

> EXPERIMENT\
> Modify the anyCommonElements(_:_:) function to make a function that returns an array of the elements that any two sequences have in common.

`<T: Equatable>`は、`<T> ... where T: Equatable`と同じ意味です。