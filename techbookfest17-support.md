このページは技術書典17(2024/11)で頒布した「Verylで作るCPU 基本編 RV32I/RV64Iの実装」のサポートページです。

目的の情報がここに載っておらず、最新の[Web版](https://nananapo.github.io/veryl-riscv-book)を確認しても分からない場合、このリポジトリに気軽にissueを立てて質問してください。


## 書籍のソースコード

TODO

## 第8章 CPUを合成する

執筆中...

## 補足情報 / よくある質問

#### verilatorでシミュレータをビルドできない場合

以下のエラーに似たエラーが出る場合、Verilatorのバグでシミュレータをビルドすることができていません。
```
verilator --cc "" -f core.f --exe src/tb_verilator.cpp --top-module core_top --Mdir obj_dir/
%Error-UNSUPPORTED: /home/kanataso/Documents/bluecore/core/src/memory.sv:7:68: Unsupported: Interfaced port on top level module
    7 |     core___membus_if__eei_MEM_DATA_WIDTH__eei_MEM_ADDR_WIDTH.slave membus
      |                                                                    ^~~~~~
                    ... For error description see https://verilator.org/warn/UNSUPPORTED?v=5.030
%Error: /home/kanataso/Documents/bluecore/core/src/memory.sv:7:5: Parent instance's interface is not found: 'core___membus_if__eei_MEM_DATA_WIDTH__eei_MEM_ADDR_WIDTH'
    7 |     core___membus_if__eei_MEM_DATA_WIDTH__eei_MEM_ADDR_WIDTH.slave membus
      |     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
%Error: Internal Error: /home/kanataso/Documents/bluecore/core/src/membus_if.sv:97:11: ../V3LinkDot.cpp:429: Module/etc never assigned a symbol entry?
   97 | interface core___membus_if__eei_MEM_DATA_WIDTH__eei_MEM_ADDR_WIDTH;
      |           ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
                        ... See the manual at https://verilator.org/verilator_doc.html for more assistance.
```

この問題は、```membus_if```インターフェースのジェネリックパラメータに渡す値を、次のようにパッケージ名の省略無しで記述することで回避できます。

```sv
// 例 : MEM_DATA_WIDTHをeei::MEM_DATA_WIDTHに置き換える
inst membus  : membus_if::<eei::MEM_DATA_WIDTH, eei::MEM_ADDR_WIDTH>;
```

全てのmembus_ifのジェネリックパラメータの指定について、パッケージ名を指定するようにしてください。

## 紙版の訂正情報

今のところありません(2024/10/30)