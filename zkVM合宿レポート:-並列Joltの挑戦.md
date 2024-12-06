## zkVM合宿の概要

我々は10月のProgcrypto CampをキッカケにzkVMの研究を始め、各手法の理論を理解したり、どうすればより最適化できるかを議論してきました。その研究の一環で、2024/12/1~12/5に、富士山の麓にある鳴沢村でzkVM合宿を開催しました。

初日には「[zkVM Builders Session](https://lu.ma/0ara6koc)」をオンラインで開催し、参加者74人のもとでzkVMの啓蒙に努めました。[当日の内容はYouTubeに公開しているので、参加できなかった方はそちらをご覧ください](https://www.youtube.com/playlist?list=PLothk45x3HC_8O0EZsXxbVSh-AX0sb-Ri)。

<img width="600" alt="スクリーンショット 2024-12-06 午後1 19 08" src="https://github.com/user-attachments/assets/3e9d6dc4-cf28-4860-a19a-e1c8951d7bae">


その後は、zkVMへ貢献をしつつ我々のzkVMへの理解を深めるために、一つのzkVMにフォーカスし、シンプルな改善に取り組みました。ここではJoltにフォーカスし、バッチ証明生成のための並列化に取り組みました。この5日間で、zkVM設計のヒントが得られるとともに、次の研究テーマもいくつか見つかりました。

<img width="600" alt="スクリーンショット 2024-12-06 午後1 19 21" src="https://github.com/user-attachments/assets/73239a9b-3d7f-42a5-b05e-036c2e36fb31">

<br>

<img width="600" alt="スクリーンショット 2024-12-06 午後1 19 21" src="https://github.com/user-attachments/assets/f9a520c4-e9f6-472c-a03a-39c355755401">

## 並列Jolt: 背景

Ethereumにおいては「実行手数料がスマートコントラクトプログラムの複雑さに比例する」というスケーラビリティ上の課題を解決する技術としてzkVMは注目されている。現在はSP1、RISC0、Nexus、Jolt、Cenoの5つは特によく比較されている。

zkVMの大きな課題として「プログラムサイズに証明生成コストが比例する」というものがあったが、このうち、Joltを除く4つはバッチ証明生成技術によって既に解決している。
このバッチ証明生成とは、実行トレースをk個に分割し、k個の証明をバッチ生成し、最後に証明を集約するという技術だ。

[SP1ではこれをSharding](https://drive.google.com/file/d/1aTCELr2b2Kc1NS-wZ0YYLKdw1Y2HcLTr/view?pli=1)と呼び、各シャードのバッチ証明に対して追加のパーミュテーションチェックを適用する。[実装](https://github.com/succinctlabs/sp1/blob/15be73d3acae3718a0acc529ed566f6a448b1c0e/crates/stark/src/machine.rs#L294)によると、オペコードごとにフィルターしているようだ。

<img width="600" alt="スクリーンショット 2024-12-06 午後12 35 39" src="https://github.com/user-attachments/assets/23c6439e-6bcd-4f04-8458-01016130e22e">

[RISC0ではこれをExecution Continuation](https://risczero.com/blog/designing-high-performance-zkVMs)と呼び、あるサイクルカウントに達したら、セグメントを作成し、作成できたセグメントから順番にバッチ証明生成を開始する。

<img width="600" alt="スクリーンショット 2024-12-06 午後12 38 31" src="https://github.com/user-attachments/assets/af3ebc46-63ef-49a4-b347-a658dbd392ca">

[CenoではこれをExecution Continuation](https://eprint.iacr.org/2024/387)と呼び、実行トレースを「オペコードごと(Ceno Basic)」あるいは「基本ブロックごと(Ceno Pro)」の2種類のどちらかでセグメント分割する。分割するとセグメントとその接続を表すワイヤで構成される。前者はproverが証明し、後者はverifierが証明することで証明を集約する。

<img width="600" alt="スクリーンショット 2024-12-06 午後12 44 56" src="https://github.com/user-attachments/assets/c4c64123-76a1-4b05-8f99-affbbced5483">

しかし、Joltではそのような分割方法は取り入れられていない。そのせいで、Joltは他の手法に比べて証明時間の増加が著しい(我々のベンチマーク計測による)。更に問題は、最初のwitness生成時に、多重線型多項式(MLE)のサイズが実行トレース数に比例するため、メモリ負荷が非常に高くなる点である。

<img width="600" alt="prover time" src="https://github.com/user-attachments/assets/02523328-c260-4adb-a950-8e345095d5af">

この合宿での目標は、SP1等で実装されているバッチ証明生成手法をJoltにも適用し、スケーラブルにすることである。我々はまずJoltの証明のうちInstruction Lookupのmemory checkingにこれを適用することを目指した。

## 実行トレース分割の取り組み

...

## 証明集約の取り組み

#### JoltにおけるInstruction Lookup Provingの仕組み (=Lasso)

Jolt

#### Memory Checkingの

...

## 得られた学び

## 次のステップ

- 完成したらSP1, Cenoなどとベンチマークを取る
- Memory Checkingの畳み込み理論を提案する
