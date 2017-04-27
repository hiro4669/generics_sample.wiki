### # Genericsの<? super T>

Javaのジェネリクス型は共変ではないため，型引数に指定するクラス同士に継承関係があっても，それを内包するコンテナクラス同士の代入は許されない．

```
List<Parent> plist = new ArrayList<>();
List<Child>  clist = new ArrayList<>();
plist = clist/ // コンパイルエラー
```
この制約を緩めるために，Javaではワイルドカード(?)を使うことができる．
`abc`
<http://www.yahoo.co.jp>

```
asdfad
```