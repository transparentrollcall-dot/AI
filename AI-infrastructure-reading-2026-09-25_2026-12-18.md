# AI基盤リーディング｜文献索引

2026-09-25 〜 2026-12-18 ｜ 13週 ｜ 収録101件（論文57・実務44）  
**通常掲載99件**（論文55・実務44）／ **保留2件**（論文、末尾に別掲）

## 2026-12-18 照合記録

週見出しは紹介日（日本時間）。実務記事は公開日で遡及整理したものを含む。論文の日付は原則arXiv初回提出日、著者は先頭のみ。PDFは版指定がなければ最新版を指す。  
旧索引の記述とは別に原典を取得し、ID・表題・日付・発行元、論文の表題頁や本文、記事の関連節を照合した。設計メモは応用案で、効果の保証ではない。閲覧できた範囲の点検であり、査読・実験追試・過去の配信全文の検証ではない。

- A：掲載する主張・数値・前提を原典の該当箇所まで確認。
- B：本文の該当部分まで確認。今回の通常掲載はすべてB。論文は書誌と本文の対応、実務記事は主題と設計メモの対応まで。結果全体や後続の改訂版は未検証。
- C：書誌・抄録まで。D：不一致未解消・出典不明。いずれも通常掲載から除外。
- 旧「†」7件のうち5件は本文照合、2件はC。旧略題を補完し、改題と版の違いを注記。対象の識別にはarXiv IDまたは原典URLを使う。

## 2026-12-18

### 論文

- **B**｜[vHarness: Formally Verifying AI Agent Harnesses via a Microkernel Architecture](https://arxiv.org/abs/2612.20556) · 2612.20556 · [PDF](https://arxiv.org/pdf/2612.20556)
  - 2026-12-13 · Hengbin Zhang · PDF p.1
- **B**｜[Fast Agent-native Filesystem Recovery via Dependency-Guided Rollback with Lancet](https://arxiv.org/abs/2612.19986) · 2612.19986 · [PDF](https://arxiv.org/pdf/2612.19986)
  - 2026-12-12 · Fangqi Bi · PDF p.1
- **B**｜[SSGM: A Framework and Evaluation Protocol for Governed Memory in Agentic AI Systems](https://arxiv.org/abs/2612.20681) · 2612.20681 · [PDF](https://arxiv.org/pdf/2612.20681)
  - 2026-12-13 · Chingkwun Lam · PDF p.1
- **B**｜[Lost Between Agents: How Do Task Instructions Drift Across LLM Agents?](https://arxiv.org/abs/2612.21020) · 2612.21020 · [PDF](https://arxiv.org/pdf/2612.21020)
  - 2026-12-13 · Zhuoying Ou · PDF p.1
- **B**｜[ToolRoute: QoS-Aware Context Routing for Agent-as-a-Service Runtimes](https://arxiv.org/abs/2612.19969) · 2612.19969 · [PDF](https://arxiv.org/pdf/2612.19969)
  - 2026-12-12 · Jize Wang · PDF p.1

### 実務・技術情報

- **B**｜2026-12-16｜Uber｜評価：[Uber SWE Benchmark: Scoring Coding Agents on Our Own Merged Pull Requests](https://www.uber.com/gb/en/blog/uber-swe-benchmark/)
  - 設計メモ：Uberは社内の変更から作った1,075課題で19モデルを評価した。自社でも課題単位の費用と品質を併記する。
  - 照合箇所：Summary
- **B**｜2026-12-15｜Anthropic｜実測：[Evidence from scaling agents at Anthropic](https://www.anthropic.com/institute/scaling-agents)
  - 設計メモ：社内の利用記録と統制実験を区別し、エージェントを増やして効果が出る条件を読む。
  - 照合箇所：How agent teams scale in controlled settings of AI R&D and science
- **B**｜2026-12-15｜vLLM｜再現性：[Zero Mismatch Across NVIDIA GPUs and Atlas 950 on DeepSeek-V4.1-Flash](https://vllm.ai/blog/2026-12-15-zero-mismatch-gpu-atlas950-deepseek-v41)
  - 設計メモ：異なるアクセラレータ間で数値計算の条件を揃え、量子化時の一致を検証する。
  - 照合箇所：2. Shared Numerical Contract and Heterogeneous RL Loop
- **B**｜2026-12-15｜vLLM｜障害分析：[When the Trace Blamed All-Reduce: Checking a Profiler Against Physical Bounds in vLLM](https://vllm.ai/blog/2026-12-15-when-the-trace-blamed-all-reduce)
  - 設計メモ：通信量と帯域から所要時間を見積もり、プロファイラーが示す原因を別の方法で検証する。
  - 照合箇所：Bound the transfer component
- **B**｜2026-12-14｜LangChain｜状態管理：[How we rebuilt LangSmith Chat into a persistent agent](https://www.langchain.com/blog/how-we-rebuilt-langsmith-chat-into-a-persistent-agent)
  - 設計メモ：実利用から評価セットを作り、単発チャットから継続実行へ変更した際の回帰を確認する。
  - 照合箇所：Build evals from real usage, then change with confidence

## 2026-12-11

### 論文

- **B**｜[RudderBench: A Benchmark for Assessing the Risk of Loss of Control in Autonomous Task Execution by LLM Agents](https://arxiv.org/abs/2612.09477) · 2612.09477 · [PDF](https://arxiv.org/pdf/2612.09477)
  - 2026-12-06 · Lijia Lv · PDF p.1
- **B**｜[HER-Bench: Can Agents Build and Evolve a Research Agent Harness?](https://arxiv.org/abs/2612.09903) · 2612.09903 · [PDF](https://arxiv.org/pdf/2612.09903)
  - 2026-12-06 · Haolun Li · PDF p.1
- **B**｜[Trace Triage: Learning to Route Recovery for Failed Agent Executions](https://arxiv.org/abs/2612.09291) · 2612.09291 · [PDF](https://arxiv.org/pdf/2612.09291)
  - 2026-12-06 · Akash Bonagiri · PDF p.1
- **B**｜[Once Generated, Many Times Served: Characterizing and Exploiting Content Recycling in Deep Research Agent Inference](https://arxiv.org/abs/2612.09298) · 2612.09298 · [PDF](https://arxiv.org/pdf/2612.09298)
  - 2026-12-06 · Yilin Yang · PDF p.1

### 実務・技術情報

- **B**｜2026-12-07｜vLLM｜状態管理：[vLLM Sleep Now Gives the Trainer the Whole GPU, Leaving Just 3 MiB](https://vllm.ai/blog/2026-12-07-sleep-whole-gpu)
  - 設計メモ：推論ワーカーを退避させて学習側にGPUを返す。休止後に残るメモリも実測する。
  - 照合箇所：Step 2: checkpoint each worker (4,887 → 3 MiB)
- **B**｜2026-12-07｜Meta｜運用：[From Domain Expertise to AI Agents: Scaling Ads Inference Fleet Optimization at Meta - Engineering at Meta](https://engineering.fb.com/2026/12/07/ml-applications/from-domain-expertise-to-ai-agents-scaling-ads-inference-fleet-optimization-at-meta/)
  - 設計メモ：推論設備の効率低下を追う専門エージェントを統括し、定型処理と状況判断を分担する。
  - 照合箇所：ASEA’s Agentic Harness Architecture
- **B**｜2026-12-05｜Netflix｜監査：[How Netflix Sees Inside GenAI Requests](https://netflixtechblog.com/how-netflix-sees-inside-genai-requests-09a835d6335a)
  - 設計メモ：ストリーミング応答や大きな入出力を扱う観測基盤。通常の運用メトリクスと内容分析の経路を分ける。
  - 照合箇所：Streaming responses are not analytical records

## 2026-12-04

### 論文

- **B**｜[Safe Continuation in LLM Agents: Runtime and Tool-Contract Boundaries](https://arxiv.org/abs/2612.02524) · 2612.02524 · [PDF](https://arxiv.org/pdf/2612.02524)
  - 2026-12-01 · Zihao Wang · PDF p.1
- **B**｜[Drift Monitor: Calling a Smarter Model Only When a Cheaper Agent Drifts](https://arxiv.org/abs/2612.06122) · 2612.06122 · [PDF](https://arxiv.org/pdf/2612.06122)
  - 2026-12-03 · William Bird · PDF p.1
- **B**｜[From Availability to Utility: Auditing Skill Uptake and Conversion in LLM Agents](https://arxiv.org/abs/2612.01715) · 2612.01715 · [PDF](https://arxiv.org/pdf/2612.01715)
  - 2026-12-01 · Penghao Jiang · PDF p.1
- **B**｜[Right Intent, Malicious Action: Intent-Bound Authorization for Model Context Protocol Tool Calls](https://arxiv.org/abs/2612.03586) · 2612.03586 · [PDF](https://arxiv.org/pdf/2612.03586)
  - 2026-12-02 · Ridwan Amure · PDF p.1

### 実務・技術情報

- **B**｜2026-12-03｜Databricks｜評価：[One attempt isn't enough: Letting coding agents try again changes the leaderboard](https://www.databricks.com/blog/one-attempt-isnt-enough-letting-coding-agents-try-again-changes-leaderboard)
  - 設計メモ：再試行を許すとコーディングエージェントの順位が変わる。試行回数とフィードバック条件を評価結果に添える。
  - 照合箇所：Experiments & results
- **B**｜2026-12-02｜vLLM｜監査：[vLLM Semantic Router v0.5 Ariadne: Routing the World's Intelligence](https://vllm.ai/blog/2026-12-02-v0.5-vllm-sr-ariadne-release)
  - 設計メモ：モデル選択の根拠とコストを各リクエストに結び付ける設計。ルーターの判断とプラグインの実行を分離する。
  - 照合箇所：6. Evidence for Every Route
- **B**｜2026-11-30｜vLLM｜推論：[Suffix Decoding on the GPU: Draft-Model-Free Speculation in vLLM's Model Runner V2](https://vllm.ai/blog/2026-11-30-suffix-decoding-mrv2)
  - 設計メモ：補助モデルを用いず既出のトークン列から続きを予測。GPU上の探索コストを含めて比較する。
  - 照合箇所：Architecture

## 2026-11-27

### 論文

- **B**｜[LLM Agent Authorization Across Context Compaction](https://arxiv.org/abs/2611.32194) · 2611.32194 · [PDF](https://arxiv.org/pdf/2611.32194)
  - 2026-11-24 · Zeming Fei · PDF p.1
- **B**｜[PROVE: Mitigating Long-Horizon LLM Collusion with Reinforcement Learning from Verified Evidence](https://arxiv.org/abs/2611.34215) · 2611.34215 · [PDF](https://arxiv.org/pdf/2611.34215)
  - 2026-11-25 · Haochen Luo · PDF p.1
- **B**｜[Conartist: Adaptive Agentic Red-Teaming of Computer-Using Agents against Multi-Step Prompt Injection](https://arxiv.org/abs/2611.29977) · 2611.29977 · [PDF](https://arxiv.org/pdf/2611.29977)
  - 2026-11-23 · Jiaqi Rong · [HTML](https://arxiv.org/html/2611.29977v1)・冒頭

### 実務・技術情報

- **B**｜2026-11-26｜vLLM｜実行制御：[Full-Duplex Conversations with vLLM-Omni](https://vllm.ai/blog/2026-11-26-vllm-omni-unified-duplex)
  - 設計メモ：音声応答への割り込み時に、出力の停止とツール呼び出しの状態遷移をどう扱うかを検討する。
  - 照合箇所：When the user speaks during a reply
- **B**｜2026-11-25｜Anthropic｜移行：[Migrating our Messages API to Rust](https://www.anthropic.com/research/migrating-api-to-rust)
  - 設計メモ：API実装をRustへ移す際に、テストと本番挙動の比較を組み合わせて互換性を確認する。
  - 照合箇所：How we verified the migration
- **B**｜2026-11-23｜vLLM｜コスト：[Skip the DRAM Tier: MoRI UMBP Runs the Agentic KV Cache on NVMe](https://vllm.ai/blog/2026-11-23-skip-the-dram-tier)
  - 設計メモ：KVキャッシュで同容量のNVMeとDRAMを比較。単純な媒体速度に加え、保持できる履歴と再利用率を見る。
  - 照合箇所：At the same size, NVMe matched DRAM
- **B**｜2026-11-23｜Uber｜評価：[How Uber Evals 1 Million Agent Skill Invocations a Month](https://www.uber.com/se/en/blog/optimizing-ubers-agent-skills/)
  - 設計メモ：フックから利用イベントを収集し、スキルの呼び出し頻度と実行品質を分けて評価する。
  - 照合箇所：Measuring Skill Usage

## 2026-11-20

### 論文

- **B**｜[Idempotency Is Not Recovery: A Fault-Injection Study of Language-Model Agent Tool Actions](https://arxiv.org/abs/2611.23353) · 2611.23353 · [PDF](https://arxiv.org/pdf/2611.23353)
  - 2026-11-17 · Song Xu · PDF p.1
- **B**｜[Do Verifier Judgments Survive Abstraction? Measuring Verification Transport for LLM Agent Evaluation](https://arxiv.org/abs/2611.18471) · 2611.18471 · [PDF](https://arxiv.org/pdf/2611.18471)
  - 2026-11-13 · Disha Sheshanarayana · PDF p.1
- **B**｜[Auditable Authorization for LLM Agents: Empirical Evidence Across Model, Harness, and Workflow Layers](https://arxiv.org/abs/2611.19237) · 2611.19237 · [PDF](https://arxiv.org/pdf/2611.19237)
  - 2026-11-14 · Bangjie Deng · PDF p.1
- **B**｜[Cap-and-Track: Optimizing LLM Inference Request Dispatch Across Shifting Capacity](https://arxiv.org/abs/2611.24891) · 2611.24891 · [PDF](https://arxiv.org/pdf/2611.24891)
  - 2026-11-18 · Benjamin Novotny · PDF p.1
- **B**｜[Probing agent overeagerness in realistic settings with continuation audits](https://arxiv.org/abs/2611.24491) · 2611.24491 · [PDF](https://arxiv.org/pdf/2611.24491)
  - 2026-11-18 · Sean Lim · PDF p.1

### 実務・技術情報

- **B**｜2026-11-19｜OpenAI｜運用：[How OpenAI’s Performance Factory keeps ChatGPT fast](https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast/)
  - 設計メモ：性能調査をタスク化し、割り当てから検証までを繰り返せるワークフローにする。
  - 照合箇所：The Performance Factory system’s four parts
- **B**｜2026-11-18｜vLLM｜推論：[Keeping Agents Fast: High-Interactivity Decode with FlyDSL MonoKernels in vLLM](https://vllm.ai/blog/2026-11-18-flydsl-monokernels)
  - 設計メモ：対話時の生成遅延を抑えるためのカーネル統合。モデルごとに統合範囲を検討する。
  - 照合箇所：How MonoKernels Reduce Decode Latency
- **B**｜2026-11-18｜OpenAI｜隔離：[Inside the Codex sandbox](https://openai.com/index/inside-the-codex-sandbox/)
  - 設計メモ：ファイル操作とネットワークの許可範囲を定め、実行環境とハーネスの責任を切り分ける。
  - 照合箇所：Choosing the sandbox boundaries
- **B**｜2026-11-17｜Netflix｜実行制御：[Engineering AI Discover](https://netflixtechblog.com/engineering-ai-discover-e244944cdc38)
  - 設計メモ：検索処理を組み合わせ可能にし、計画と実行を分離する構成を実サービスの制約から読む。
  - 照合箇所：3. Plan first, then execute

## 2026-11-13

### 論文

- **B**｜[Dependable Long-Horizon LLM Agents: A Trajectory-Centered Empirical Study of Where Errors Enter and Which Controls Reach Them](https://arxiv.org/abs/2611.13254) · 2611.13254 · [PDF](https://arxiv.org/pdf/2611.13254)
  - 2026-11-09 · Shaohuang Wang · PDF p.1
- **B**｜[When Should Agents Remember? Falsification-Gated Self-Evolution for LLM Agents](https://arxiv.org/abs/2611.14326) · 2611.14326 · [PDF](https://arxiv.org/pdf/2611.14326)
  - 2026-11-10 · Runxuan Tang · PDF p.1
- **B**｜[Synapse-Control: Making Agent Experience Actionable with Lightweight Runtime Control](https://arxiv.org/abs/2611.13615) · 2611.13615 · [PDF](https://arxiv.org/pdf/2611.13615)
  - 2026-11-10 · Zhiyuan Huang · PDF p.1
- **B**｜[Same Error, Different Recovery: How Delivery Changes LLM Agent Behavior](https://arxiv.org/abs/2611.11581) · 2611.11581 · [PDF](https://arxiv.org/pdf/2611.11581)
  - 2026-11-08 · Sunghyeun Woo · PDF p.1
- **B**｜[WorkflowArena: Benchmarking Executable Workflow Orchestration in LLM-Based Multi-Agent Systems](https://arxiv.org/abs/2611.12856) · 2611.12856 · [PDF](https://arxiv.org/pdf/2611.12856)
  - 2026-11-09 · Zheng Jiang · [HTML](https://arxiv.org/html/2611.12856v1)・冒頭

### 実務・技術情報

- **B**｜2026-11-13｜Cursor｜障害報告：[An update on our recent security incident](https://cursor.com/blog/security-incident-update)
  - 設計メモ：実行記録に残った認証情報の事例。保存前のマスキングと記録へのアクセス制御を別々に検証する。
  - 照合箇所：認証情報の未マスキングに関する段落
- **B**｜2026-11-13｜Anthropic｜評価：[Building strong safety evaluations](https://www.anthropic.com/research/building-strong-safety-evaluations)
  - 設計メモ：安全性評価が測りたい能力に対応するか、評価環境自体が安全かを設計段階で点検する。
  - 照合箇所：Match the design to the question
- **B**｜2026-11-11｜vLLM｜推論：[Encoder Disaggregation in vLLM: Scaling Multimodal Serving with EPD](https://vllm.ai/blog/2026-11-11-encoder-disaggregation-epd)
  - 設計メモ：エンコーダーを別プロセスに分け、メタデータを渡してマルチモーダル入力の重複処理を抑える。
  - 照合箇所：Metadata-Only Requests: Avoiding Duplicate Preprocessing

## 2026-11-06

### 論文

- **B**｜[Verified but Vacuous: Three Failure Surfaces of LLM-Driven Verified Code Generation](https://arxiv.org/abs/2611.05590) · 2611.05590 · [PDF](https://arxiv.org/pdf/2611.05590)
  - 2026-11-03 · Aditya Vempaty · 本文・検証結果を三段階に区別する箇所 · 旧略題：Verified but Vacuous。
- **B**｜[MAServeBench: Benchmarking Multi-Agent LLM Serving Systems with Hierarchical Collaboration Workloads](https://arxiv.org/abs/2610.40293) · 2610.40293 · [PDF](https://arxiv.org/pdf/2610.40293)
  - 2026-10-29 · Shengxuan Qiu · PDF p.1 · 初回提出は対象週より前。10月31日にv2へ改訂。
- **B**｜[AgentOrch: How Close Can Global Orchestration Come to Step-by-Step Interaction?](https://arxiv.org/abs/2610.33375) · 2610.33375 · [PDF](https://arxiv.org/pdf/2610.33375) · [紹介時の版](https://arxiv.org/abs/2610.33375v2)
  - 2026-10-24 · Zijie Liu · [HTML](https://arxiv.org/html/2610.33375v1)・冒頭 · 本文照合はv1。紹介時のv2の差分は未確認。
- **B**｜[Replicability, Reproducibility, and Robustness in Political and Social Science Research with Large Language Models](https://arxiv.org/abs/2611.06639) · 2611.06639 · [PDF](https://arxiv.org/pdf/2611.06639)
  - 2026-11-04 · Joan C. Timoneda · 本文・研究の再現性をめぐる論点と本章の目的

### 実務・技術情報

- **B**｜2026-11-06｜vLLM｜再現性：[Zero Mismatch, Simple Async RL: REINFORCE Zero, DeepSeek-V4.1 and Kimi K3.1](https://vllm.ai/blog/2026-11-06-zero-mismatch-async-rl)
  - 設計メモ：非同期学習のモデル更新遅れと推論・学習間の数値差を別の問題として切り分ける。
  - 照合箇所：4. REINFORCE Zero
- **B**｜2026-11-06｜Uber｜権限：[Securing AI Agents: Lessons From Real-World Deployment](https://www.uber.com/us/en/blog/securing-ai-agents/)
  - 設計メモ：初回の認可だけでなく、実行中の振る舞いを監視し、既存のセキュリティ基盤に組み込む。
  - 照合箇所：Beyond Authorization: Governing Agent Behavior
- **B**｜2026-11-06｜Anthropic｜状態管理：[The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory)
  - 設計メモ：将来必要になる情報を予測して記憶する方式。何を保存するかと、後からどう修正するかを分けて考える。
  - 照合箇所：Memory can be a prediction about what the future will need
- **B**｜2026-11-02｜OpenAI｜基盤：[Scaling Git at OpenAI](https://openai.com/index/scaling-git-at-openai/)
  - 設計メモ：Gitの分散書き込みを複数段階に分け、並列実行時に更新を確定する条件を明示する。
  - 照合箇所：Three-phase commit (3PC)

## 2026-10-30

### 論文

- **B**｜[Trial by Trace: Benchmarking AI Agent Harnesses for Reliability and Failure Attribution](https://arxiv.org/abs/2610.32285) · 2610.32285 · [PDF](https://arxiv.org/pdf/2610.32285)
  - 2026-10-23 · Zhiyong Cao · PDF p.1 · 登録著者はarXiv表記。PDFの冒頭はチーム名 TraceLite AI。
- **B**｜[Tool-Calling LLM Agents Under Realistic MCP Faults: Scale Does Not Purchase Fault Tolerance](https://arxiv.org/abs/2610.32555) · 2610.32555 · [PDF](https://arxiv.org/pdf/2610.32555)
  - 2026-10-23 · Antonio Ken Iannillo · PDF p.1
- **B**｜[MarkovSim: an LLM Agent Harness with Bounded Context for Long-Horizon Computational Simulation](https://arxiv.org/abs/2610.35349) · 2610.35349 · [PDF](https://arxiv.org/pdf/2610.35349)
  - 2026-10-26 · Yeui-Lung Lei · [HTML](https://arxiv.org/html/2610.35349v2)・冒頭 · 本文照合は12月16日改訂のv2。
- **B**｜[Think Before You Act: Decision Gate for LLM Agents](https://arxiv.org/abs/2610.38620) · 2610.38620 · [PDF](https://arxiv.org/pdf/2610.38620)
  - 2026-10-28 · Iftach Shoham · PDF p.1
- **B**｜[Sandman: A Sandbox Service for Production Agentic Reinforcement Learning](https://arxiv.org/abs/2610.39711) · 2610.39711 · [PDF](https://arxiv.org/pdf/2610.39711)
  - 2026-10-29 · Yiming Yan · PDF p.1 · 10月31日改訂のv2表題。旧索引名：Sandman: Building and Operating Sandboxes for Agentic Reinforcement Learning on Shared Kubernetes

### 実務・技術情報

- **B**｜2026-10-29｜Meta｜評価：[Catching Bugs Before They Land: JiTTesting’s Human-on-the-Loop Approach at Full Scale - Engineering at Meta](https://engineering.fb.com/2026/10/29/security/catching-bugs-before-they-land-jittestings-human-on-the-loop-approach-at-full-scale/)
  - 設計メモ：コード差分に応じてテストを生成し、変更を取り込む前に不具合を検出する。人に戻す条件も参考になる。
  - 照合箇所：How It Works
- **B**｜2026-10-29｜OpenAI｜監査：[How we detect frontier model misalignment](https://openai.com/index/how-we-detect-frontier-model-misalignment/)
  - 設計メモ：検知・モデルによる精査・調査・人への引き継ぎを段階化し、各段階で見逃しと負荷を測る。
  - 照合箇所：Layer 2: investigative agent
- **B**｜2026-10-26｜Netflix｜障害分析：[Making Failure Diagnosis Reliable with Pensive AI](https://netflixtechblog.com/making-failure-diagnosis-reliable-with-pensive-ai-6b0811a1c015)
  - 設計メモ：大量のログから診断に必要なエラーを抽出し、その選別と最終診断の品質を分けて評価する。
  - 照合箇所：Part 2: Full failure diagnosis and the product experience

## 2026-10-23

### 論文

- **B**｜[KEEP-Bench: Evaluating Evidence Preservation in Context Compression](https://arxiv.org/abs/2610.26827) · 2610.26827 · [PDF](https://arxiv.org/pdf/2610.26827)
  - 2026-10-19 · Ziqing Man · PDF p.1
- **B**｜[Latent Failure, Distant Repair: Benchmarking and Data Synthesis for Error Recovery of Computer-Use Agents in Long-Horizon Cross-Application Workflows](https://arxiv.org/abs/2610.27645) · 2610.27645 · [PDF](https://arxiv.org/pdf/2610.27645) · CUA-Recovery
  - 2026-10-20 · Xu Hu · PDF p.1
- **B**｜[RITE: Evaluating End-to-End Resilience to Silent Tool Errors in E-Commerce Agentic Systems](https://arxiv.org/abs/2610.27777) · 2610.27777 · [PDF](https://arxiv.org/pdf/2610.27777)
  - 2026-10-20 · Wenshuo Zhang · 本文・評価環境と検証経路

### 実務・技術情報

- **B**｜2026-10-23｜OpenAI｜基盤：[Rapidly scaling online storage to serve over 1 billion ChatGPT users (Part II)](https://openai.com/index/scaling-storage-one-billion-users-part-two/)
  - 設計メモ：マルチテナント環境の負荷偏りとパーティションの制限を踏まえ、テナント間の干渉を試験する。
  - 照合箇所：Making multi-tenancy reliable at scale
- **B**｜2026-10-20｜Modal｜状態管理：[Serverless routing made sticky](https://modal.com/blog/serverless-routing-made-sticky)
  - 設計メモ：同じセッションを同じ実行先に送る際の認可・負荷分散・自動伸縮の衝突を検討する。
  - 照合箇所：Making serverless infrastructure session-aware
- **B**｜2026-10-19｜vLLM｜可用性：[Achieving near-zero-downtime scaling in Elastic Expert Parallelism](https://vllm.ai/blog/2026-10-19-elastic-ep-near-zero-downtime)
  - 設計メモ：ワーカー再構成の準備を配信中に進め、処理を止める区間を切り替え時に絞る。
  - 照合箇所：Overlapping topology preparation with serving
- **B**｜2026-10-19｜Meta｜実行制御：[The Thin Orchestrator: How We Made Our AI Agents More Reliable by Giving the Router Less to Do - Engineering at Meta](https://engineering.fb.com/2026/10/19/ml-applications/thin-orchestrator-ai-agent-architecture/)
  - 設計メモ：ルーターは振り分けに限定し、専門知識を担当ワーカーへ移す。共通手順はテンプレートとして再利用する。
  - 照合箇所：The Approach: A Thin Router With Specialist Workers

## 2026-10-16

### 論文

- **B**｜[Proactive Agentic Orchestration](https://arxiv.org/abs/2610.13485) · 2610.13485 · [PDF](https://arxiv.org/pdf/2610.13485)
  - 2026-10-09 · Xueyang Feng · PDF p.1
- **B**｜[Re-executing Coding-Agent Evaluations: Unchanged Decisions and Unresolved Policy Risk](https://arxiv.org/abs/2610.14460) · 2610.14460 · [PDF](https://arxiv.org/pdf/2610.14460)
  - 2026-10-10 · Tianyu Ding · PDF p.1
- **B**｜[Revocation Is Not Complete at Receipt: An Executable Outcome Contract for Distributed Agent-Tool Gateways](https://arxiv.org/abs/2610.15991) · 2610.15991 · [PDF](https://arxiv.org/pdf/2610.15991)
  - 2026-10-11 · Lifei Liu · PDF p.1
- **B**｜[Task-State Governance: A Virtual Machine for Verifiable and Recoverable GUI Agent Execution](https://arxiv.org/abs/2610.20100) · 2610.20100 · [PDF](https://arxiv.org/pdf/2610.20100)
  - 2026-10-14 · Wenkui Yang · PDF p.1

### 実務・技術情報

- **B**｜2026-10-14｜vLLM｜再現性：[Finish RL Training Faster: Bitwise-Consistent, High-Performance, Agent-Driven](https://vllm.ai/blog/2026-10-14-train-inference-consistency)
  - 設計メモ：学習と推論で計算経路を揃え、カーネル最適化が数値の一致を崩さないか検証する。
  - 照合箇所：2. What train-inference consistency requires
- **B**｜2026-10-14｜Netflix｜復旧：[Reliable GPU compute for large training & inference jobs](https://netflixtechblog.com/reliable-gpu-compute-for-large-training-inference-jobs-d62b03a96d7a)
  - 設計メモ：GPU単体とネットワークの異常を検査し、故障機の隔離・復帰と長時間ジョブの継続を組み合わせる。
  - 照合箇所：How the health checks work
- **B**｜2026-10-13｜Anthropic｜基盤：[Redesigning source control at Anthropic](https://www.anthropic.com/research/redesigning-source-control)
  - 設計メモ：大量の並列変更を扱うScionのデータ構造を参照し、作業コピーと共有履歴を分離する。
  - 照合箇所：Data structures
- **B**｜2026-10-12｜vLLM｜状態管理：[Improve TTFT for Multi-Turn Agentic Workloads with Bi-Directional KV Transfer in vLLM](https://vllm.ai/blog/2026-10-12-bidirectional-kvxfer-multiturn-agentic-workload)
  - 設計メモ：複数ターンのKVキャッシュを双方向転送。保持期限と再計算に切り替える閾値を調整する。
  - 照合箇所：KV recompute threshold

## 2026-10-09

### 論文

- **B**｜[OnTrack: Real-Time Monitoring and Intervention in LLM Agent Trajectories via Streaming Structure-Aware Optimal Transport](https://arxiv.org/abs/2610.12375) · 2610.12375 · [PDF](https://arxiv.org/pdf/2610.12375)
  - 2026-10-08 · Babak Barazandeh · [HTML](https://arxiv.org/html/2610.12375v1)・冒頭
- **B**｜[What Output-Only Review Cannot Verify: Study Contracts for Research Agents](https://arxiv.org/abs/2610.11754) · 2610.11754 · [PDF](https://arxiv.org/pdf/2610.11754)
  - 2026-10-08 · Eitan Waks · 本文・研究の妥当性と完了判定
- **B**｜[Safe Actions Alone Do Not Ensure Safe Agents: Identifying Unfulfilled Obligations with Guard Models](https://arxiv.org/abs/2610.11773) · 2610.11773 · [PDF](https://arxiv.org/pdf/2610.11773)
  - 2026-10-08 · Youwei Feng · [PDF v1](https://arxiv.org/pdf/2610.11773v1) p.1
- **B**｜[Structure Tax: How Structured Output affects LLMs Performance](https://arxiv.org/abs/2610.12056) · 2610.12056 · [PDF](https://arxiv.org/pdf/2610.12056)
  - 2026-10-08 · Vineet Kumar · [HTML](https://arxiv.org/html/2610.12056)・冒頭
- **B**｜[When Should Agents Think? Adaptive Reasoning via Cross-Turn Estimation](https://arxiv.org/abs/2610.12061) · 2610.12061 · [PDF](https://arxiv.org/pdf/2610.12061)
  - 2026-10-08 · Yiruo Cheng · PDF p.1

### 実務・技術情報

- **B**｜2026-10-09｜vLLM｜推論：[vLLM Support for NVIDIA Vera Rubin NVL72: 7.8x Throughput over GB200 NVL72](https://vllm.ai/blog/2026-10-09-vera-rubin-preview)
  - 設計メモ：計算資源の世代比較では、通信の局所性・並列構成・測定ワークロードを揃えたか確認する。
  - 照合箇所：The Vera Rubin platform
- **B**｜2026-10-08｜Uber｜実行制御：[Scaling AI in Legal: Building Uber’s Redlining Agent](https://www.uber.com/us/en/blog/building-ubers-redlining-agent/)
  - 設計メモ：契約レビューを検索だけに任せず、明文化できる規則とモデル判断を分け、修正フィードバックを反映する。
  - 照合箇所：Iteration 2: Feedback
- **B**｜2026-10-07｜vLLM｜推論：[DeepSeek-V4.1-Flash on vLLM: 5x Agentic Throughput Since Day 0](https://vllm.ai/blog/2026-10-07-deepseek-v41-flash)
  - 設計メモ：スライディング窓の再計算範囲とCUDAグラフを見直し、初回応答と総処理量を別々に測る。
  - 照合箇所：SWA bounded replay

## 2026-10-02

### 論文

- **B**｜[Continuous Process-Level Evaluation for Evolving Enterprise AI Agent Skills](https://arxiv.org/abs/2610.01833) · 2610.01833 · [PDF](https://arxiv.org/pdf/2610.01833)
  - 2026-10-01 · Ngoc Phuoc An Vo · PDF p.1
- **B**｜[Agents Are Systems, Not Models: Rethinking Agentic Evaluation](https://arxiv.org/abs/2610.01618) · 2610.01618 · [PDF](https://arxiv.org/pdf/2610.01618)
  - 2026-10-01 · Luis Wiedmann · PDF p.1
- **B**｜[Semantics, Workflows, and Infrastructure: Understanding Agent Serving at Production Scale](https://arxiv.org/abs/2609.34432) · 2609.34432 · [PDF](https://arxiv.org/pdf/2609.34432)
  - 2026-09-28 · Yihao Zheng · [HTML](https://arxiv.org/html/2609.34432v1)・冒頭
- **B**｜[Beyond Memory: Harnessing Long-Horizon Agents with Explicit Belief States](https://arxiv.org/abs/2610.01415) · 2610.01415 · [PDF](https://arxiv.org/pdf/2610.01415)
  - 2026-10-01 · Yu Luo · [HTML](https://arxiv.org/html/2610.01415v1)・冒頭
- **B**｜[Mingbird: A Local-First Agent Harness Enabling Small Open Models to Complete Real Tasks](https://arxiv.org/abs/2610.02001) · 2610.02001 · [PDF](https://arxiv.org/pdf/2610.02001)
  - 2026-10-01 · Hao Wang · 本文 §3

### 実務・技術情報

- **B**｜2026-10-01｜Modal｜隔離：[Sidecars: A low-latency trust boundary for Sandboxes](https://modal.com/blog/introducing-sandbox-sidecars-trust-boundary)
  - 設計メモ：信頼する処理を生成コードとは別のサイドカーに置き、境界を越える操作を絞る。
  - 照合箇所：Sidecars in action: Building custom egress proxies at Ramp
- **B**｜2026-10-01｜Uber｜権限：[Designing MCP Gateway Uber's MCP Management Platform](https://www.uber.com/us/en/blog/designing-mcp-gateway/)
  - 設計メモ：MCPサーバーの発見・登録と実行経路を分離。ゲートウェイでツールの公開範囲と下流の認可を管理する。
  - 照合箇所：Control Plane
- **B**｜2026-09-29｜vLLM｜推論：[Taking vLLM Apart: A Practical Guide to Disaggregated Serving](https://vllm.ai/blog/2026-09-29-disaggregated-serving-guide)
  - 設計メモ：入力処理・生成・CPU側の整形を分離する際、各段階の待ち時間と転送負荷を計測する。
  - 照合箇所：One Server Doing Three Unrelated Jobs

## 2026-09-25

### 論文

- **B**｜[MCP-GRANITE Benchmark: GRANularity Interface TEsting for MCP-Based LLM Agents](https://arxiv.org/abs/2609.24161) · 2609.24161 · [PDF](https://arxiv.org/pdf/2609.24161)
  - 2026-09-21 · Demetris Paschalides · PDF p.1
- **B**｜[Accelerating the Mitigation of LLM Inference Nondeterminism Across GPU Architectures](https://arxiv.org/abs/2609.25624) · 2609.25624 · [PDF](https://arxiv.org/pdf/2609.25624)
  - 2026-09-22 · Liam Cooper · PDF p.1
- **B**｜[Fast Recovery for LLM Serving via Decoupled Device Memory Lifetime in Dynamo](https://arxiv.org/abs/2609.25451) · 2609.25451 · [PDF](https://arxiv.org/pdf/2609.25451)
  - 2026-09-21 · Schwinn Saereesitthipitak · PDF p.1

### 実務・技術情報

- **B**｜2026-09-25｜Fetch Hive｜評価：[We Thought Our AI Workflow Compiler Was Ready. Then We Doubled the Eval Set.](https://www.fetchhive.com/blog-post/ai-workflow-compiler-evals)
  - 設計メモ：初回成功と再試行後の成功を分け、同じビルドで反復。評価集合を広げ、生成計画の不変条件も検査する。
  - 照合箇所：What we actually needed to test

## 保留｜通常掲載の件数外

- **C**｜[When to Forget: Risk-Controlled Context Adaptation for Long-Horizon Agents](https://arxiv.org/abs/2610.22897) · 2610.22897 · [PDF](https://arxiv.org/pdf/2610.22897)
  - 2026-10-16 · Chenle Chen · 紹介週 2026-10-23／抄録のみ。本文の確認待ち。 · 旧略題：When to Forget。
- **C**｜[RELAY: Scaling Historical Build Restoration through Rule Reuse and Agentic Repair](https://arxiv.org/abs/2610.27784) · 2610.27784 · [PDF](https://arxiv.org/pdf/2610.27784)
  - 2026-10-20 · Olivier Nourry · 紹介週 2026-10-23／抄録のみ。本文の確認待ち。
