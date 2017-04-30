### # Genericsの<? super T>

Javaのジェネリクス型は共変ではないため，型引数に指定するクラス同士に継承関係があっても，それを内包するコンテナクラス同士の代入は許されない．

```
List<Parent> plist = new ArrayList<>();
List<Child>  clist = new ArrayList<>();
plist = clist/ // コンパイルエラー
```
この制約を緩めるために，Javaではワイルドカード(?)を使うことができる．
ワイルドカードを使うと，以下のようなコードはコンパイル可能となる．

```
List<Parent> plist = new ArrayList<>();
List<Child>  clist = new ArrayList<>();
List<?> anylist = plist; 
List<?> anylist = clist;
```
コンパイルエラーにはならない．ただし，ワイルドカードを使うと，値が代入できないという問題が生じる．
例えば，
```
List<Child>  clist = new ArrayList<>();
List<?> anylist = clist;
clist.add(new Child()); // コンパイルエラー
```
これは，?を使った時点でどんな型のオブジェクトが代入されるか不明になるためで，型安全でなくなるからである．
したがって，?を使ったジェネリック型(非境界ワイルドカード型というらしい)は，これまでの例のように，新規で作成して
その後値を代入するような目的では使わない(使えない)．

では，どこで使うかというと，**暗黙的な代入が行われるメソッド呼び出しの引数**で用いる．
次の例を考える．
```
static void main() {
  List<Parent> plist = new ArrayList<>(); // いくつかParentオブジェクトが代入されていると仮定
  List<Child>  clist = new ArrayList<>();　// いくつかChildオブジェクトが代入されていると仮定
  foo(plist); // OK
  foo(clist); // コンパイルエラー
}

static void foo(List<Parent> arg) {
...
}
```
この例では，`foo(clist)`の呼び出しで，`arg = clist`が暗黙のうちに行われる．そして，ジェネリック型は共変ではないため，
これまでの例と同じように`plist = clist`は許されない.
そこで，ワイルドカードを用いて定義してみると

```
static void main() {
  List<Parent> plist = new ArrayList<>(); // いくつかParentオブジェクトが代入されていると仮定
  List<Child>  clist = new ArrayList<>();　// いくつかChildオブジェクトが代入されていると仮定
  foo(plist); // OK
  foo(clist); // OK
}

static void foo(List<?> arg) {
   for (Object o : arg) { ... }
}
```
このように，エラーにならない．しかし，ワイルドカードは型が決定できないので，`foo`の中でListのオブジェクトを使った処理は
Object型のみ許される．つまり，Objectに定義してあるメソッドしか呼び出すことができない．
もし，特定のクラスのクラスのメソッドを呼び出すには**ダウンキャスト**するしかない．
この例では，ParentとChildに継承関係があるので，Parent型として扱えばChildでも問題ない．
これを実現するには，**ダウンキャスト**するしかない．これではジェネリクス導入の意味がない．

そこで，ワイルドカードだけではなく，境界という概念を利用する．境界とは，仮引数の型が少なくとも何の型の子なのか，または親なのかを
規定する仕組みである．先の例は，上限境界を用いると解決できる．


### <? extends T>
先の例を上限境界を用いて書き直すと以下のようになる．
```
static void main() {
  List<Parent> plist = new ArrayList<>(); // いくつかParentオブジェクトが代入されていると仮定
  List<Child>  clist = new ArrayList<>();　// いくつかChildオブジェクトが代入されていると仮定
  foo(plist); // OK
  foo(clist); // OK
}

static void foo(List<? extends Parent> arg) {
   for (Parent p : arg) { ... // Parentを前提とした処理 }
}
```
この例では，`List<? extends Parent>`として，どんな方かわからないけど，少なくとも`Parent`を継承していることを保証する．
その結果，`foo`メソッドの中では，Listから取り出すオブジェクトを`Parent`として扱うことができる．

### <? super T>
上限の逆で，下限境界と言うものも存在する．上限と比較すると，下限はどういう場合に使ったら良いのか直感的ではない．そこで，以下の例を考える．

```
public class Box<T> {
    private T v;
	
    T get() {
	return v;
    }
    void put(T v) {
	this.v = v;
    }

    void put(Box<T> box) {
	this.v = box.get();
    }	
    void applyConsumer(Consumer<T> consumer) {
	consumer.apply(v);
    }	
}

public interface Consumer<T> {
	public void apply(T value);
}

public class IntConsumer implements Consumer<Integer> {
	public void apply(Integer i) {
		System.out.println("apply Int = " + (i+i));
	}
}

public class NumberConsumer implements Consumer<Number> {
	public void apply(Number n) {
		System.out.println("apply number = " + n.doubleValue());
	}
}

```
これらを使って，以下のようなコードを書く．

```
public static void main(String ...args) {
	Box<Integer> ibox = new Box<>();
	ibox.put(1);
	IntConsumer    ic = new IntConsumer();
	NumberConsumer nc = new NumberConsumer();
	
	bar(ibox, ic, nc);
}


public static void bar(Box<Integer> intBox, IntConsumer ic, NumberConsumer nc) {
	intBox.applyConsumer(ic);
	//intBox.applyConsumer(nc); // Compile Error
}
```
ここでは，`Box<Integer>`とし，`bar`メソッドでは，`Box<Integer>`と`IntConsumer`, `NumberConsumer`を引数にとって`Box`の`applyConsumer`を呼び出そうとしている．
`applyConsumer(Consumer<T> consumer)`であり，現在`Box<Integer>`であるから，`applyConsumer`に許されるのは`Consumer<Integer>`だけである．そのため，`applyConsumer(nc)`はコンパイルエラーになる．

この制約を緩めるためには，`applyConsumer`の引数にワイルドカードを用いることであるが，ここで下限境界を利用する．
今一度この`applyConsumer`の定義を見ると，
```
T v;
void applyConsumer(Consumer<T> consumer) {
    consumer.apply(v);
}	
```
であり，consumerにはT型の値を用いて`apply`メソッドを呼び出している．今，`Box<Integer>`であるから，TはIntegerであり，`IntConsumer`でも，`NumberConsumer`でも`consumer.apply`がInteger型の値を許容するには，Consumerの型引数に指定する型が，**Integerかその親クラス**であればよい．従って，次のように下限境界を利用する

```
T v;
void applyConsumer(Consumer<? super T> consumer) {
    consumer.apply(v)
}
```

このように説明されると納得すると思うが，実際にAPIを定義する時にはやはり混乱する．
ポイントは，Boxでは既にTが確定した状態で，Integerとなっている．そして，Consumerはその値を受け取って何かの処理をする(e.g., applyメソッド)．ということは，Integer型の値が`apply`に許容されるためには，Consumerの型引数はIntegerかそれの親クラスじゃなければいけない．
ということは，`<? super Integer>`じゃなければいけなくて，従って`Consumer<? super T> consumer`としなければいけない．
