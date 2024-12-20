## はじめに

我々（[gohan](https://x.com/grandchildrice), [nuno](https://x.com/nunocloth), [adust](https://x.com/adust09), [ClankPan](https://x.com/ClankPan)）は10月の[Progcrypto Camp](https://lu.ma/1rg8psb1)をキッカケにzkVMについて研究をスタートし、各手法の理論を理解したり、どうすればより最適化できるかを議論してきました。その研究の一環で、2024/12/1~12/5に、富士山の麓にある鳴沢村でzkVM合宿を開催し、「実際に既存のzkVMをちょっと良くしてみよう」ということに取り組みました。

まず初日には「[zkVM Builders Session](https://lu.ma/0ara6koc)」をオンラインで開催し、参加者74人のもとでzkVMの啓蒙に努めました。[当日の内容はYouTubeに公開しているので、参加できなかった方はそちらをご覧ください](https://www.youtube.com/playlist?list=PLothk45x3HC_8O0EZsXxbVSh-AX0sb-Ri)。

<img width="600" alt="スクリーンショット 2024-12-06 午後1 19 08" src="https://github.com/user-attachments/assets/3e9d6dc4-cf28-4860-a19a-e1c8951d7bae">


その後、zkVMへの理解を深めるために、Joltにフォーカスし、バッチ証明生成の実装に取り組みました。ここでは取り組みの内容を紹介します。

<img width="600" alt="スクリーンショット 2024-12-06 午後1 19 21" src="https://github.com/user-attachments/assets/73239a9b-3d7f-42a5-b05e-036c2e36fb31">

<br>

<img width="600" alt="スクリーンショット 2024-12-06 午後1 19 21" src="https://github.com/user-attachments/assets/f9a520c4-e9f6-472c-a03a-39c355755401">

## 並列Jolt: 背景

Ethereumでは「トランザクション手数料がスマートコントラクトプログラムの複雑さに比例する」というスケーラビリティ問題を解決する技術としてzkVMは注目されている。既存の代表的な手法としては[SP1](https://github.com/succinctlabs/sp1)、[RISC0](https://github.com/risc0/risc0)、[Nexus](https://github.com/nexus-xyz/nexus-zkvm)、[Jolt](https://github.com/a16z/jolt)、[Ceno](https://github.com/scroll-tech/ceno/tree/master/ceno_zkvm)の5つが挙げられる。

zkVMの大きな課題として「プログラムサイズに証明生成コストが比例する」というものがあったが、このうち、Joltを除く4つはバッチ証明生成技術によって対処している。
このバッチ証明生成とは、実行トレースをk個のセグメントに分割し、k個の証明をバッチ生成し、最後に証明を集約するという技術だ。

[SP1ではこれをSharding](https://drive.google.com/file/d/1aTCELr2b2Kc1NS-wZ0YYLKdw1Y2HcLTr/view?pli=1)と呼び、各シャードのバッチ証明に対して追加のパーミュテーションチェックを適用する。[実装](https://github.com/succinctlabs/sp1/blob/15be73d3acae3718a0acc529ed566f6a448b1c0e/crates/stark/src/machine.rs#L294)によると、オペコードごとにフィルターしているようだ。

<img width="600" alt="スクリーンショット 2024-12-06 午後12 35 39" src="https://github.com/user-attachments/assets/23c6439e-6bcd-4f04-8458-01016130e22e">

[RISC0ではこれをExecution Continuation](https://risczero.com/blog/designing-high-performance-zkVMs)と呼び、あるサイクルカウントに達したら、セグメントを作成し、作成できたセグメントから順番にバッチ証明生成を開始する。

<img width="600" alt="スクリーンショット 2024-12-06 午後12 38 31" src="https://github.com/user-attachments/assets/af3ebc46-63ef-49a4-b347-a658dbd392ca">

[CenoではこれをExecution Continuation](https://eprint.iacr.org/2024/387)と呼び、実行トレースを「オペコードごと(Ceno Basic)」あるいは「基本ブロックごと(Ceno Pro)」の2種類のどちらかでセグメント分割する。分割するとセグメントとその接続を表すワイヤで構成される。前者はproverが証明し、後者はverifierが証明することで証明を集約する。

<img width="600" alt="スクリーンショット 2024-12-06 午後12 44 56" src="https://github.com/user-attachments/assets/c4c64123-76a1-4b05-8f99-affbbced5483">

しかし、Joltではそのような分割方法は取り入れられていない。そのせいで、Joltは他の手法に比べて証明時間の増加が著しい(我々のベンチマーク計測による)。更に問題は、最初のwitness生成時に、多重線型多項式(MLE)のサイズが実行トレース数に比例するため、メモリ負荷が非常に高くなる点である。

<img width="600" alt="prover time" src="https://github.com/user-attachments/assets/02523328-c260-4adb-a950-8e345095d5af">

この合宿での目標は、SP1等で実装されているバッチ証明生成手法をJoltにも適用し、証明生成時間を効率的にすることである。我々はまずJoltの証明のうちInstruction Lookupのmemory checking proofから変更することを目指し、実装を進めた。

## 実行トレース分割の取り組み

基本的に分割オプションは以下の三つが考えられる
1. 命令セットの種類ごとに分割(Ceno)
2. 命令セットの数ごとに分割
3. シンプルにn分割

最終的にノードの数ごとに分割したいので、ここではノード数nとしてオプション3を採用する。

ぶつかった主な課題としては、各セグメントごとに新たにメモリ初期状態・最終状態を定義しなければいけないことである。最終的にこの整合性が合わなかった。

## 証明集約の取り組み

#### JoltにおけるInstruction Lookup Provingの仕組み (=Lasso)

Joltでは主に5つの証明が生成されている。そのうちInstructionLookupsProofは命令の実行結果をLasso Lookup Argumentによって証明する仕組みだ。

<img width="600" alt="jolt proving" src="https://github.com/user-attachments/assets/ee2a4290-c524-4010-937f-a5d939d1cc36">

Lassoの証明は、ルックアップテーブルをMLE形式で表現した上で(i)Primary Sumcheck (ii)MemoryCheckingの2段階の証明を実行する。今回はそのうちMemoryCheckingに焦点を当てる。

#### Memory Checkingの集約

MemoryCheckingは、メモリ初期集合、メモリに読み込まれた値の集合、メモリに書き込まれた値の集合、メモリ最終集合をもとに組み合わせチェックを実行することで証明する。

<img width="600" alt="lasso memorychecking" src="https://github.com/user-attachments/assets/9f12fa56-a119-411b-b7c2-74c1cbb57b66">

組み合わせをチェックするために、集合要素の値のフィンガープリントをinput(leaf)として、乗算回路(tree)を構成する。この乗算回路をGKR Protocolによって証明したうえで、組み合わせとフィンガープリントの値の整合性を検証者がチェックする。

<img width="600" alt="lasso memorychecking" src="https://github.com/user-attachments/assets/3e51ab6d-0f87-4fd1-bf44-8ba5a54903cf">

つまり、このGKR Proofを集約することができればよい。これについては[Thalerのノートの5章](https://people.cs.georgetown.edu/jthaler/gkrnotes.pdf)に記述がある。

集約方向については2種類考えられる。

水平結合は、leaf1とleaf2をconcatしてleaf1+leaf2を新たなleafとする方法だ。leafの長さが倍になる。これは実際にTimestampValidityProofで使われている。しかし、これをlassoに適用しようとするとコードの影響範囲が大きく、特にcommitmentの結合が難しかった。もともと決められたlengthの変数だったものを調整するためには深い実装の理解が必要で、最終的にlengthがマッチしないというエラーが多すぎて諦めた。

重ね合わせは、leaf1*leaf2を新たなleafとして同じ回路を構築する。乗算する代わり、leafの長さや証明に使うlengthには変更が無くて済む。この方がコードの影響範囲が少ないと見立てて、こちらの実装を進めた。

最終的に、opening/commitmentを重ね合わせるためにハードコーディングされた関数を書き換えなければならず、そこで断念しているが、これも無理やり変更してしまえば実装は可能そうだということが分かった。

https://github.com/grandchildrice/jolt/issues/1#issuecomment-2513439380

## 得られた学び

- 実行トレースセグメンテーションに元から対応していないコードベースを対応させるには破壊的な変更を伴うため、いちから書き直したほうが良さそうだった
- commitmentやopeningの値の集約が意外と難しく、普通にやると乗算回数が倍増したり、証明コストが倍増するので意味がない

## 次のステップ

- 完成したらSP1, Cenoなどとベンチマークによる比較を行なう
- Memory Checkingの畳み込み理論を構築する
