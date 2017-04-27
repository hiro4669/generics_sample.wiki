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
