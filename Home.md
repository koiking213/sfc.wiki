# 困りそうな構文解析

## module procedure
以下の3通りの意味がある。
1. procedureという名前のモジュールを定義するmodule文
2. module procedure副プログラム文
3. 引用仕様内のmodule procedure文
見分ける方法は、interface blockの中なら3, moduleのcontains中なら2, 一番外側なら1である。

## Parameterized Derived Type
型パラメタ付き派生型の構造体構成子において、型パラメタの指定を省略した場合。
(要具体例)

## aaa(i) = 1
これは配列への代入かもしれないし、文関数の定義かもしれないし、Fortran 2008ならaaaはポインタを返す関数かもしれない。