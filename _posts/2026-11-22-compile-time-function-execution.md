---
title: AtCoder に登録したら解くべき精選過去問 10 問を C++ のコンパイル時計算で解いてみた
date: 2026-12-21 14:30 0900
categories: [競技プログラミング]
tags: [AtCoder, C++]
---

この記事は [C++ Advent Calendar 2026](https://qiita.com/advent-calendar/2026/cxx) 21 日目の記事です。

## はじめに

[AtCoder に登録したら次にやること ～ これだけ解けば十分闘える！過去問精選 10 問 ～](https://qiita.com/drken/items/fd4e5e3630d0f5859067) の問題を、C++ のコンパイル時計算で解いていきます。一部 C++26 の機能を使います。問題一覧は[こちら](https://atcoder.jp/contests/abs/tasks)。

コードは [yokoyama-midori/compile-time-atcoder](https://github.com/yokoyama-midori/compile-time-atcoder) にあります。

## 概要

コンパイル時計算とは、実行時の情報に依存しない計算をコンパイル時に行うものです。今回は次のような条件で解いていきます。

> コンパイル時に、`input.txt` にある入力を読み、問題を解き、答えを `static_assert` の診断メッセージとして出力する。

ただし、競技プログラミングでは当然、入力は実行時にしか渡されません。

そこで、コンパイル時計算で問題を解くコード A と、それを同梱した提出用のコード B を用意します。B は実行時に入力をファイルに保存してから A をコンパイルし、その診断メッセージから答えを取り出します。

全体の流れは次のようになります。

```text
提出コード B の実行
│
├── 標準入力を受け取る
├── input.txt に入力を保存する
├── 解答コード A をファイルに書き出す
│
├── 解答コード A のコンパイル
│   ├── #embed で入力を取り込む
│   ├── consteval 関数で問題を解く
│   └── static_assert で答えを出力する
│
├── コンパイラの診断メッセージから答えを取り出す
└── 答えを標準出力に出す
```

このように、B の実行時に A をコンパイルすることで、実行時に渡された入力をコンパイル時計算で扱えるようにします。

通常、変な方法（？）で解こうとすると、手元でだけ動いて提出はできないことが多いと思いますが、AtCoder では C++ で提出すると実行時に C++ コンパイラを使えるため、この方法で提出できます[^1][^2]。

[^1]: 実際には C++ 以外の言語（たとえば Bash）でも C++ コンパイラを使えます。ただし、コンパイラのバージョンが古いため、後述する機能が使えません。
[^2]: Codeforces では他のプログラムを実行したり、問題で指定されていない入出力を行うことは明示的に禁止されています。AtCoder ではそのようなルールは見あたりませんでしたが、提出する際は自己責任で行ってください。

### 解答コードの例

1 問目の [ABC086 A - Product](https://atcoder.jp/contests/abs/tasks/abc086_a) の解答は次のようになります。

```cpp
#include "lib.hpp"

consteval Out<> solve() {
  Scanner sc{input};
  Out<> out;
  int a = sc.num();
  int b = sc.num();
  return out << (a * b & 1 ? "Odd\n" : "Even\n");
}

template struct Emit<solve()>;
```

`consteval` を付けた `solve()` 関数内で解いています。`Scanner`, `Out<>`, `Emit` は後述しますが、それ以外は普段の C++ とあまり変わらず解けます。

以下では、`lib.hpp` の中身と、AtCoder に提出するための仕組みを説明します。

## コンパイル時計算

### 入力をコンパイル時に取り込む

C++26 で導入される `#embed` という機能を使って外部のファイルの内容をコンパイル時に取り込みます[^3]。

[^3]: AtCoder では GCC (15.2.0) はこの機能を使えます。Clang (21.1.0) は C++26 の機能としてはまだ対応していませんが、C23 の機能の拡張として使えます。

```cpp
constexpr char input_chars_[] = {
#embed "input.txt"
};

constexpr std::string_view input{input_chars_, sizeof(input_chars_)};
```

`#embed "input.txt"` は、ファイルの内容をカンマ区切りの整数リテラル列に展開します。それを `char` 配列の初期化子として使い、`std::string_view input` でその内容を扱います。

### 入力を読む

入力の読み取りは次の構造体を使って行います。

```cpp
struct Scanner {
  const char* p;
  const char* e;
  constexpr Scanner(std::string_view s) : p(s.data()), e(s.data() + s.size()) {}
  constexpr int num() {
    while (p < e && *p <= ' ') ++p;
    bool neg = p < e && *p == '-';
    if (neg) ++p;
    int v = 0;
    while (p < e && *p >= '0' && *p <= '9') v = v * 10 + (*p++ - '0');
    return neg ? -v : v;
  }
  constexpr std::string_view word() {
    while (p < e && *p <= ' ') ++p;
    const char* b = p;
    while (p < e && *p > ' ') ++p;
    return std::string_view{b, static_cast<size_t>(p - b)};
  }
};
```

`num()` は次の空白区切りの整数を、`word()` は次の空白区切りの文字列を返します。

`*p <= ' '` は入力文字が空白文字かどうかを判定しています[^4]。`std::isspace` は `constexpr` 関数ではないためここでは使えません。

[^4]: ASCII では、スペース (`' '`) の値は 32 で、改行やタブなどの空白文字の値はそれ以下です。一方、半角英数字や記号の値は 33 以上です。


### 計算して出力を作成
`solve()` 関数内で、`Scanner` で入力を読み、答えを計算して返します。

```cpp
consteval Out<> solve() {
  Scanner sc{input};
  Out<> out;
  int a = sc.num();
  int b = sc.num();
  return out << (a + b) << '\n';
}
```

`Out<>` は文字列を組み立てるための出力バッファです。

```cpp
template <size_t N = 1 << 16>
struct Out {
  std::array<char, N> buf{};
  size_t len = 0;
  constexpr Out& operator<<(char c) {
    buf[len++] = c;
    return *this;
  }
  constexpr Out& operator<<(std::string_view t) {
    for (char c : t) buf[len++] = c;
    return *this;
  }
  constexpr Out& operator<<(int v) {
    if (v < 0) {
      buf[len++] = '-';
      v = -v;
    }
    char tmp[24];
    int k = 0;
    do {
      tmp[k++] = '0' + v % 10;
      v /= 10;
    } while (v);
    while (k) buf[len++] = tmp[--k];
    return *this;
  }
  constexpr std::string_view view() const {
    return std::string_view{buf.data(), len};
  }
};
```

`operator<<` で文字・文字列・整数をバッファに貯め、最後に `view()` で `std::string_view` として取り出します。

### 答えをコンパイルエラーとして出力

`Emit` は、`solve()` の戻り値を非型テンプレート引数として受け取り、`static_assert` を失敗させることで答えをコンパイラの診断メッセージとして出力します[^5]。

[^5]: `static_assert` の診断メッセージに文字列リテラルではなく、コンパイル時に生成した `std::string_view` を渡しているのは C++26 の機能です。

```cpp
template <auto R>
struct Emit {
  static constexpr Wrapped<R.view().size()> w{R.view()};
  static_assert(false, std::string_view{w.b.data(), w.n});
};
```

`Wrapped` は答えの前後に目印を付けるための構造体です。

```cpp
template <size_t N>
struct Wrapped {
  std::array<char, N + 16> b{};
  size_t n = 0;
  constexpr Wrapped(std::string_view t) {
    for (char c : std::string_view{"<<<ANS\n"}) b[n++] = c;
    for (char c : t) b[n++] = c;
    for (char c : std::string_view{"ANS>>>"}) b[n++] = c;
  }
};
```
各解答の末尾に

```cpp
template struct Emit<solve()>;
```
のように書くと、`solve()` がコンパイル時に評価され、目印付きで答えが診断メッセージとして出力されます。

```text
In file included from /tmp/xxx/main.cpp:1:
/tmp/xxx/lib.hpp:79:17: error: static assertion failed: <<<ANS
3
ANS>>>
   79 |   static_assert(false, std::string_view{w.b.data(), w.n});
      |                 ^~~~~
/tmp/xxx/main.cpp:11:17: note: in instantiation of template class 'Emit<...>' requested here
   11 | template struct Emit<solve()>;
      |                 ^
1 error generated.
```

以上が `lib.hpp` の内容です。

<details markdown="1"><summary>lib.hpp</summary>

```cpp
#include <array>
#include <cstddef>
#include <string_view>

constexpr char input_chars_[] = {
#embed "input.txt"
};
constexpr std::string_view input{input_chars_, sizeof(input_chars_)};

struct Scanner {
  const char* p;
  const char* e;
  constexpr Scanner(std::string_view s) : p(s.data()), e(s.data() + s.size()) {}
  constexpr int num() {
    while (p < e && *p <= ' ') ++p;
    bool neg = p < e && *p == '-';
    if (neg) ++p;
    int v = 0;
    while (p < e && *p >= '0' && *p <= '9') v = v * 10 + (*p++ - '0');
    return neg ? -v : v;
  }
  constexpr std::string_view word() {
    while (p < e && *p <= ' ') ++p;
    const char* b = p;
    while (p < e && *p > ' ') ++p;
    return std::string_view{b, static_cast<size_t>(p - b)};
  }
};

template <size_t N = 1 << 16>
struct Out {
  std::array<char, N> buf{};
  size_t len = 0;
  constexpr Out& operator<<(char c) {
    buf[len++] = c;
    return *this;
  }
  constexpr Out& operator<<(std::string_view t) {
    for (char c : t) buf[len++] = c;
    return *this;
  }
  constexpr Out& operator<<(int v) {
    if (v < 0) {
      buf[len++] = '-';
      v = -v;
    }
    char tmp[24];
    int k = 0;
    do {
      tmp[k++] = '0' + v % 10;
      v /= 10;
    } while (v);
    while (k) buf[len++] = tmp[--k];
    return *this;
  }
  constexpr std::string_view view() const {
    return std::string_view{buf.data(), len};
  }
};

template <size_t N>
struct Wrapped {
  std::array<char, N + 16> b{};
  size_t n = 0;
  constexpr Wrapped(std::string_view t) {
    for (char c : std::string_view{"<<<ANS\n"}) b[n++] = c;
    for (char c : t) b[n++] = c;
    for (char c : std::string_view{"ANS>>>"}) b[n++] = c;
  }
};

// 出力: solve() が Out<> を返す関数のとき、末尾で
//   template struct Emit<solve()>;
// と書く。結果を static_assert の失敗メッセージとして
// コンパイル時に出力する
template <auto R>
struct Emit {
  static constexpr Wrapped<R.view().size()> w{R.view()};
  static_assert(false, std::string_view{w.b.data(), w.n});
};
```
</details>

## 提出用のコード B

B には、解答 A と共通ヘッダを埋め込みます。
実行時に標準入力を `input.txt` に、解答を `main.cpp` に、共通ヘッダを `lib.hpp` に書き出し、`main.cpp` をコンパイルします。コンパイラの診断メッセージから答えを取り出して標準出力に出力します。

```cpp
#include <cstdlib>
#include <fstream>
#include <iostream>
#include <iterator>
#include <string>
#include <unistd.h>

// 解答本体（main.cpp の内容）
static const char* MAIN_CPP_SRC = R"MAIN_EOF(
#include "lib.hpp"
ここに解答の内容
)MAIN_EOF";

// 共通ヘッダ（lib.hpp の内容）
static const char* LIB_HPP_SRC = R"LIB_EOF(
ここに共通ヘッダの内容
)LIB_EOF";

// 呼び出すコンパイラのコマンドとオプション
static const char* CXX_CMD = "clang++ -std=c++2c -O0 -Wno-c23-extensions -fconstexpr-steps=2000000000 -fconstexpr-depth=100000 -fexperimental-new-constant-interpreter";

static void write_file(const std::string& path, const std::string& s) {
  std::ofstream(path) << s;
}

int main() {
  char tmpl[] = "/tmp/ctXXXXXX";
  if (!mkdtemp(tmpl)) return 1;
  std::string d = tmpl;

  write_file(d + "/main.cpp", MAIN_CPP_SRC);
  write_file(d + "/lib.hpp", LIB_HPP_SRC);

  std::string in(
      (std::istreambuf_iterator<char>(std::cin)),
      std::istreambuf_iterator<char>());
  write_file(d + "/input.txt", in);

  // コンパイラのメッセージ全体を log に保存する。
  // 答え（<<<ANS と ANS>>> の間）を標準出力に、log 全体を標準エラー出力に出す。
  std::string log = d + "/log";
  std::string cmd =
      std::string(CXX_CMD) + " -I" + d + " -fsyntax-only " + d + "/main.cpp 2>" + log + "; "
      "sed -z 's/.*<<<ANS\\n//; s/ANS>>>.*//' " + log + "; "
      "cat " + log + " >&2";

  int r1 = std::system(cmd.c_str());
  int r2 = std::system(("rm -rf " + d).c_str());
  (void)r1;
  (void)r2;
}
```

`-fsyntax-only` は実行ファイルを作らないオプションで、`-fconstexpr-steps=2000000000` と `-fconstexpr-depth=100000` は、コンパイル時の定数評価の制限を緩めるためのオプションです。

`-fexperimental-new-constant-interpreter` はコンパイル時計算に新しいインタプリタを使う Clang の実験的なオプションで、有効にすることで一部の問題でコンパイル時間を短縮できました。

## 解答

基本的には、`consteval Out<> solve()` の中に通常の C++ の計算を書き、末尾の `template struct Emit<solve()>;` で答えを出力します。

| 問題 | ファイル | 実行時間 | 内容 |
|---|---|---|---|
| ABC086 A - Product | [`01_abc086_a.cpp`](https://github.com/yokoyama-midori/compile-time-atcoder/blob/main/abs/01_abc086_a.cpp) | 196 ms | 2 つの整数の積の偶奇を判定する |
| ABC081 A - Placing Marbles | [`02_abc081_a.cpp`](https://github.com/yokoyama-midori/compile-time-atcoder/blob/main/abs/02_abc081_a.cpp) | 214 ms | 文字列中の `'1'` の個数を数える |
| ABC081 B - Shift only | [`03_abc081_b.cpp`](https://github.com/yokoyama-midori/compile-time-atcoder/blob/main/abs/03_abc081_b.cpp) | 258 ms | 各整数が 2 で割れる回数の最小値を求める |
| ABC087 B - Coins | [`04_abc087_b.cpp`](https://github.com/yokoyama-midori/compile-time-atcoder/blob/main/abs/04_abc087_b.cpp) | 267 ms | 500 円・100 円・50 円玉の枚数を全探索する |
| ABC083 B - Some Sums | [`05_abc083_b.cpp`](https://github.com/yokoyama-midori/compile-time-atcoder/blob/main/abs/05_abc083_b.cpp) | 225 ms | 桁和が指定範囲内にある整数の総和を求める |
| ABC088 B - Card Game for Two | [`06_abc088_b.cpp`](https://github.com/yokoyama-midori/compile-time-atcoder/blob/main/abs/06_abc088_b.cpp) | 552 ms | 降順に並べて交互に取る |
| ABC085 B - Kagami Mochi | [`07_abc085_b.cpp`](https://github.com/yokoyama-midori/compile-time-atcoder/blob/main/abs/07_abc085_b.cpp) | 181 ms | 	餅の直径の種類数を数える |
| ABC085 C - Otoshidama | [`08_abc085_c.cpp`](https://github.com/yokoyama-midori/compile-time-atcoder/blob/main/abs/08_abc085_c.cpp) | 241 ms | 3 種類の紙幣の枚数を全探索する |
| ABC049 C - Daydream | [`09_arc065_a.cpp`](https://github.com/yokoyama-midori/compile-time-atcoder/blob/main/abs/09_arc065_a.cpp) | 640 ms | 後ろから単語を取り除いていく |
| ABC086 C - Traveling | [`10_arc089_a_no_scanner.cpp`](https://github.com/yokoyama-midori/compile-time-atcoder/blob/main/abs/10_arc089_a_no_scanner.cpp) | 1950 ms | 各移動が可能か判定する |

10 問目では、他の問題と同様に解いた [`10_arc089_a.cpp`](https://github.com/yokoyama-midori/compile-time-atcoder/blob/main/abs/10_arc089_a.cpp) が TLE（> 2000 ms）になりました。その後、`lib.hpp` を使わず、入力の読み取りと計算を同じループで行う [`10_arc089_a_no_scanner.cpp`](https://github.com/yokoyama-midori/compile-time-atcoder/blob/main/abs/10_arc089_a_no_scanner.cpp) を提出して 1950 ms で AC になりました。


## まとめ

今回は、AtCoder の精選過去問 10 問を C++ のコンパイル時計算で解きました。

最後の問題の時間制限が厳しかったですが、なんとか全問題 AC することができました。

