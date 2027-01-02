# Bitlang VM

[English (日本語版からの翻訳)](README.md)

Bitlang VM の設計境界・現在の段階・次に読む仕様を確認するための入口です。対象読者は、Bitlang のバックエンドや Assam Core、VM の実装・検証に参加する開発者です。Go 製の参照 VM で Assam Core プログラムを実行し、将来は同じ VM 定義を複数の実行先へ運べることを目指します。この README はリポジトリの設計と追跡先を説明するもので、未実装の VM・translator・ABI を実装済みとは表しません。

## Bitlang ファミリー内の位置

通常の VM 向け経路は次のとおりです。

```text
Bitlang source
    -> Bitlang Explicit
    -> Bitlang Low
    -> Bitlang VM Backend
       [optional internal TreeObject IR]
    -> Bitlang VM Assembly (Assam Core profile)
    -> Bitlang VM
```

- **Bitlang Low** は、高水準の所有権・クラスなどの意味を後段で再構成しなくてよい形へ lowering します。
- **Bitlang VM Backend** は Bitlang Low を Assam Core / Bitlang VM Assembly へ変換します。
- **TreeObject** は必要な場合だけ使う backend 内部の任意 IR・直列化形式です。公開パイプライン言語、VM 入力、translator 入力として必須ではありません。backend は TreeObject を materialize せず直接 Assam Core を生成できます。
- **Assam** は共有 assembly 構文、Core profile、命令定義、参照意味論を所有します。
- **Bitlang VM** は妥当性を確認した低レベルプログラムを読み込み、実行する Go 参照・bootstrap 実装です。Bitlang source の意味論を再実装せず、Assam 文法の私的なコピーも持ちません。

## 入力契約と正本

Bitlang VM Assembly は独立した高水準言語ではなく、Assam の低レベルな Core profile です。文法・命令・profile の詳細をこの README へ複製せず、Assam の正本を参照してください。

- [Assam Core 仕様](https://github.com/tomiya7688/Assam/blob/main/doc/jp/assam-core.md)
- [Assam instruction registry](https://github.com/tomiya7688/Assam/blob/main/assam/data/instruction_registry.json)
- [Assam Core profile schema](https://github.com/tomiya7688/Assam/blob/main/assam/data/assam-core-profile-v1.schema.json)

Core profile は現在 Draft です。利用側は明示された profile marker とその版を検証し、Full Assam の便利命令や pseudo-instruction を Core 入力として受理しないでください。marker のない従来形式を読み込めたことだけでは Core 入力の検証になりません。整数幅・符号、VM target の memory model、pointer width、alignment、record layout、calling convention など未完了の条件を、この README から確定した契約として推測しないでください。

## 仕様・実装・受け入れ段階

次の証拠は別の段階です。形式や構造の検査成功は、参照 VM の正しい実行、native への変換、実 target 上での意味同等性を証明しません。翻訳器に入力できたことも、その target で guest を実行できた証拠にはなりません。

1. **形式・構造検査**: JSON、profile marker、registry/schema との整合を検査する。
2. **参照実行**: Assam の参照実装および Bitlang VM で、固定した入力に対する Core の結果を確認する。
3. **translator 検査**: x64、ARM64、RISC-V 向け mapping と出力を検査する。
4. **target 実行**: 生成物を実機または対応 emulator で起動し、同じ未変更 guest corpus の結果を参照実行と照合する。

この repo の現在のファイルや CI が検証する範囲は、各実行結果と分けて確認してください。文書・UTF-8・JSON の検査は VM build、Core 実行、ABI fixture、translator の target 実行を代替しません。

## 変換先と実行方式

初期必須の native architecture target は **x64 / x86-64、ARM64 / AArch64、RISC-V** です。主要な命令変換は Assam Core operation から target 命令列・operand rule への明示的な JSON mapping を用い、target 固有コードは encoding、register/calling-convention adaptation、relocation などに限定します。mapping の存在や網羅表だけで実行可能性を完了扱いしません。

二つの利用方式を区別します。

- **direct translation / AOT**: guest の Assam Core program を target へ直接変換し、その program を実行します。
- **hosted VM**: Bitlang VM 自身を target へ一度変換し、以後は変更していない Core guest program をその VM 上で実行します。

Wasm と JVM bytecode は native 必須 target の後段です。stack lowering、検証器への適合、container emission など専用 pass を設ける余地があります。custom CPU / FPGA は追加 mapping を提供する開発者向けの任意拡張であり、初期必須条件ではありません。

## 未完了の設計と追跡先

- [Issue #1: Go bootstrap / repository foundation](https://github.com/tomiya7688/Bitlang-VM/issues/1)
- [Issue #2: Assam Core parser and validator](https://github.com/tomiya7688/Bitlang-VM/issues/2)
- [Issue #3: VM execution state, memory, control flow, and traps](https://github.com/tomiya7688/Bitlang-VM/issues/3)
- [Issue #5: VM ABI, memory model, pointer width, layout, and calling convention](https://github.com/tomiya7688/Bitlang-VM/issues/5)
- [Issue #6: x64 / ARM64 / RISC-V JSON mapping translator](https://github.com/tomiya7688/Bitlang-VM/issues/6)
- [Issue #10: define and execute the VM in Bitlang VM Assembly](https://github.com/tomiya7688/Bitlang-VM/issues/10)

Self-hosting is accepted only when a canonical VM program executes shared Core guests and its observable results match the Go reference implementation. Native acceptance also requires running unchanged guest programs on each required target; successfully building or translating the VM alone is insufficient.

## Coreの設計条件とBitlang Lowとの互換性

Assam Core は小さく明示的なRISC風命令で構成します。命令は、x64 / ARM64 / RISC-VへJSON mappingで機械的に変換できること、ABI境界を定義したtarget非依存のVM/runtime primitiveであること、または採用済みの単純なCore命令列へ事前にlowerできることのいずれかを満たす必要があります。複雑な高水準処理をCoreへ持ち込まず、安全なmappingが難しい処理は命令列へ分解します。

Bitlang VM と backend は、該当する Bitlang Low の意味を保持します。特に、任意の意味ビット幅と符号付き整数規則、未束縛幅整数と resource exhaustion の区別、ゼロpayload型の論理identity、checked/discard arithmetic、canonical Bool、target-defined Address / Size / Offset、trap、array bounds、guest pointer + Size のruntime array、UTF-8 bytes + Size のStr/Char、正確なrecord layout、決定的な評価順、lowering済みのownership/release、guest allocation identityに基づくruntime helper、validated Ptr/Refを含みます。VM target ABI・memory model・pointer width・alignment・record layoutを定義し、Go processやC ABIのlayoutを暗黙に流用しません。

## 共有conformance corpusとprofile境界

[Assamの共有conformance corpus](https://github.com/tomiya7688/Assam/tree/main/examples/conformance/cases) は期待結果と機械可読ケースの正本です。Go VM とtranslatorはそのcorpusを利用し、命令意味論や期待値の別コピーを持ちません。各fixtureの宣言profileは入力契約の一部です。Bitlang VMはAssam Core v1を受け入れるため、Full profileの命令を単純に見えるという理由でCoreとして受理しません。Assam Issue #8 の `JumpEqual` / `JumpNotEqual` と `Je` / `Jne` alias はFull側の回帰対象です。Core側ではlowering後の `brz` / `brnz` のtaken・fallthroughと前方・後方targetを別途検査し、各経路のmemory marker、halt/trap、最終可観測memoryで誤った分岐を検出します。

End-to-end fixtureは、共通の初期guest状態、観測するguest memory範囲、終了時点、source halt/trapからCore halt/trapへの対応を明示します。sourceとCoreは同じ入力を使い、期待結果をlowered outputから作りません。FullやBitlang sourceのcaseを有効なCore v1 programに変換した場合、そのlowering境界とsource側の期待結果も検査します。[Assam Issue #8](https://github.com/tomiya7688/Assam/issues/8) はFullの参照回帰、[Assam Issue #65](https://github.com/tomiya7688/Assam/issues/65) はBitlang LowからCore/VM/nativeへの適合を追跡します。

## 現在の実装状態（基準 commit `b522ad3c0182bf9ab9b01b547dbe8c7da81d9cd9`）

`origin/main` の今回の作業基準では、この repository に Go module、VM executable、native translator はまだありません。GitHub Actions の対象は Markdown / JSON の文書データ検査です。仕様・CIがあることは実行系の実装完了を意味しません。#1 / #2 / #3 / #5 / #6 / #10 と Assam #65 の状態、および実機または emulator 上で実行した結果を、それぞれの共有Issue・CI証跡から確認してください。初期のarchitectureとAssam Core compatibilityを仕様化している段階です。

同じ canonical VM AssemblyをGo VMで検証・実行し、x64 / ARM64 / RISC-V の mappingで代表caseを変換し、mapping/conformance testで対象coverageを強制することが設計の受け入れ条件です。self-hosted VMの受け入れには、Go参照VMとの結果照合と共有Core corpus実行を含めます。target側ではVM本体の変換・linkだけで完了にせず、未変更guest corpusを実機または対応emulator上で実行して比較します。

Self-hostingは、canonical VMのhalt/trap、guest memory、I/Oなどの観測結果がGo参照VMと一致し、必須targetのpipelineでもsource-level VM変更なしに扱えることを要求します。environmentとのI/Oやhost memory予約など不可避な処理は明示した小さなruntime/host ABIに限り、命令dispatch・guest memory・arithmetic・trapなどVMの意味論をopaque host callbackへ移しません。Wasm/JVMは後段、custom CPU / FPGAは任意拡張です。

## 文書の整形と検査

固定した開発ツールを `npm ci` で準備します。README と整形設定の整形は `npm run format`、書き換えない確認は `npm run format:check` です。GitHub Actions も同じformat checkを実行します。`python tools/check_links.py README.md README.ja.md` はローカルリンクを検査し、workflowは別途Markdown/JSONのUTF-8、NUL byte、JSON構文を検査します。
