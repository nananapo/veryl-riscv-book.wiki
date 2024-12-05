このページは技術書典17(2024/11)で頒布した「Verylで作るCPU 基本編 RV32I/RV64Iの実装」のサポートページです。

目的の情報がここに載っておらず、最新の[Web版](https://nananapo.github.io/veryl-riscv-book)を確認しても分からない場合、このリポジトリに気軽にissueを立てて質問してください。

## Verylのバージョンについて

0.13.2以前のバージョンを利用すると、シミュレータをうまくビルドすることができない場合があります。
0.13.3以降のバージョンを利用してください。

#### 2024/11/28 追記

0.13.3では次のようなエラーが出ます。
```
verilator --cc "" -f core.f --exe src/tb_verilator.cpp --top-module core_top --Mdir obj_dir/
%Error-PKGNODECL: /home/kanataso/Documents/bluecore/core/src/memory.sv:9:20: Package/class 'core_eei' not found, and needs to be predeclared (IEEE 1800-2023 26.3)
    9 |     typedef logic [core_eei::MEM_DATA_WIDTH-1:0]     DataType;
      |                    ^~~~~~~~
                  ... For error description see https://verilator.org/warn/PKGNODECL?v=5.030
%Error: Exiting due to 1 error(s)
        ... See the manual at https://verilator.org/verilator_doc.html for more assistance.
make: *** [Makefile:19: sim] Error 1
```

core.fのファイルの順番がおかしくなっているのが原因なので、
```
/home/kanataso/Documents/bluecore/core/src/memory.sv
/home/kanataso/Documents/bluecore/core/src/membus_if.sv
/home/kanataso/Documents/bluecore/core/src/util.sv
/home/kanataso/Documents/bluecore/core/src/fifo.sv
/home/kanataso/Documents/bluecore/core/src/eei.sv
...
```
↑のようになっているcore.fを↓のように変更してください (eei.svとutil.svを上に移動してください)
```
/home/kanataso/Documents/bluecore/core/src/eei.sv
/home/kanataso/Documents/bluecore/core/src/util.sv
/home/kanataso/Documents/bluecore/core/src/memory.sv
/home/kanataso/Documents/bluecore/core/src/membus_if.sv
/home/kanataso/Documents/bluecore/core/src/fifo.sv
...
```


## 書籍のソースコード

ソースコードは[nananapo/bluecore](https://github.com/nananapo/bluecore)で管理しています。  
各章とコミットの対応は次のとおりです。

| 章 | タグ名 | URL |
|--|--|--|
| 3.3    | book/04/eei-param        | https://github.com/nananapo/bluecore/tree/book/04/eei-param        |
| 3.5    | book/04/memif            | https://github.com/nananapo/bluecore/tree/book/04/memif            |
| 3.6.2  | book/04/create-core      | https://github.com/nananapo/bluecore/tree/book/04/create-core      |
| 3.6.3  | book/04/verilator-tb     | https://github.com/nananapo/bluecore/tree/book/04/verilator-tb     |
| 3.6.4  | book/04/if-fifo          | https://github.com/nananapo/bluecore/tree/book/04/if-fifo          |
| 3.7    | book/04/id               | https://github.com/nananapo/bluecore/tree/book/04/id               |
| 3.8    | book/04/reg              | https://github.com/nananapo/bluecore/tree/book/04/reg              |
| 3.9    | book/04/alu              | https://github.com/nananapo/bluecore/tree/book/04/alu              |
| 3.10   | book/04/wb               | https://github.com/nananapo/bluecore/tree/book/04/wb               |
| 3.10.2 | book/04/wb-rm-reset      | https://github.com/nananapo/bluecore/tree/book/04/wb-rm-reset      |
| 3.11.1 | book/04/lwsw             | https://github.com/nananapo/bluecore/tree/book/04/lwsw             |
| 3.11.4 | book/04/lbhsbh           | https://github.com/nananapo/bluecore/tree/book/04/lbhsbh           |
| 3.12.1 | book/04/jump             | https://github.com/nananapo/bluecore/tree/book/04/jump             |
| 3.12.2 | book/04/br               | https://github.com/nananapo/bluecore/tree/book/04/br               |
| 4.3.1  | book/04a/create-csrunit  | https://github.com/nananapo/bluecore/tree/book/04a/create-csrunit  |
| 4.3.2  | book/04a/create-mtvec    | https://github.com/nananapo/bluecore/tree/book/04a/create-mtvec    |
| 4.4    | book/04a/create-ecall    | https://github.com/nananapo/bluecore/tree/book/04a/create-ecall    |
| 4.5    | book/04a/create-mret     | https://github.com/nananapo/bluecore/tree/book/04a/create-mret     |
| 5.4    | book/04b/detect-finish   | https://github.com/nananapo/bluecore/tree/book/04b/detect-finish   |
| 5.6    | book/04b/create-test-py  | https://github.com/nananapo/bluecore/tree/book/04b/create-test-py  |
| 6.1.1  | book/05/xlen-shift       | https://github.com/nananapo/bluecore/tree/book/05/xlen-shift       |
| 6.1.3  | book/05/xlen-csrunit     | https://github.com/nananapo/bluecore/tree/book/05/xlen-csrunit     |
| 6.1.4  | book/05/xlen-memunit     | https://github.com/nananapo/bluecore/tree/book/05/xlen-memunit     |
| 6.2    | book/05/addsubw          | https://github.com/nananapo/bluecore/tree/book/05/addsubw          |
| 6.3    | book/05/sllsrlsraw       | https://github.com/nananapo/bluecore/tree/book/05/sllsrlsraw       |
| 6.4    | book/05/lwu              | https://github.com/nananapo/bluecore/tree/book/05/lwu              |
| 6.5    | book/05/ldsd             | https://github.com/nananapo/bluecore/tree/book/05/ldsd             |
| 7.2.1  | book/05a/ifs             | https://github.com/nananapo/bluecore/tree/book/05a/ifs             |
| 7.2.2  | book/05a/create-fifo     | https://github.com/nananapo/bluecore/tree/book/05a/create-fifo     |
| 7.2.9  | book/05a/pipeline        | https://github.com/nananapo/bluecore/tree/book/05a/pipeline        |
| 7.3    | book/05a/datahazard      | https://github.com/nananapo/bluecore/tree/book/05a/datahazard      |

### 書籍版との主な差分

* FIFOがWIDTH=1の場合に別のロジックを生成するように変更
* topモジュールにメモリのパラメータに渡す値を設定するためのパラメータを新しく定義
* CsrAddr, CsrCause型をeei.verylに移動
* inst_is_から始まる関数をcorectrl.verylに移動

## 第8章 CPUを合成する

https://cpu.kanataso.net/05b-synth.html

## 補足情報 / よくある質問

#### verilatorでシミュレータをビルドできない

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

上記のエラーが出る場合は、Verylのバージョンを0.13.3以降のバージョンに更新してください
```
$ verylup update
```

#### fifoのmemを初期化していないという警告が出る

```veryl build```コマンドを実行すると、次のような警告が出ます。

```
Error:   × veryl check failed

Warning: missing_reset_statement (link)

  ⚠ mem is not reset in if_reset statement
    ╭─[/home/kanataso/Documents/bluecore/core/src/fifo.veryl:17:9]
 16 │ 
 17 │     var mem : DATA_TYPE [2 ** WIDTH];
    ·         ─┬─
    ·          ╰── Error location
 18 │     var head: Ptr                   ;
    ╰────
    ╭─[/home/kanataso/Documents/bluecore/core/src/fifo.veryl:39:9]
 38 │     always_ff {
 39 │         if_reset {
    ·         ────┬───
    ·             ╰── Not reset
 40 │             head = 0;
    ╰────
  help: add reset statement
```

この警告を抑制するには、if_resetを含むalways_ffブロックにアトリビュートをつけます。
```sv
    #[allow(missing_reset_statement)]
    always_ff {
        if_reset {
            head = 0;
            tail = 0;
        } else {
```
#### Tang Mega 138K Proについて

まえがきに、TangMega138Kを使って実機で動作確認する、と書いてありますが、
(EDAの不具合なのか)うまく合成できないので**非推奨**とします。

## 紙版の訂正情報

#### 列挙型のバリアントの使用方法 (2024/11/14)
記載を忘れていました。バリアントの値を利用するには```列挙型名::バリアント名```と指定します。

#### まえがき - RISC-V (2024/11/16)

```
訂正前 : どの拡張を実装しているかを示すISA Stringという表現では、
訂正後 : どの拡張を実装しているかを示す文字列では、
```

```32. ISA Extension Naming Conventions```の文字列について述べていますが、正式な名称が分からないので訂正します。
```ISA naming strings```と呼ばれることがあるようですが、```ISA String```としているコードが見受けられます(例:Rocket-chipとか)。

#### JALR命令の遷移先の計算 (2024/12/05)

```
訂正前 : rs1 + 即値
訂正後 : (rs1 + 即値) & ~1
```
JALR命令は```rs1 + 即値```の下位1ビット(LSB)を0にしたアドレスにジャンプします。

## 質問や問い合わせ

このリポジトリにissueを立ててください。