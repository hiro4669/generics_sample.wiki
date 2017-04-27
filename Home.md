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
