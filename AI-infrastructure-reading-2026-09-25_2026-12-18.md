# AI基盤リーディング｜文献索引

2026-09-25 〜 2026-12-18 ｜ 13週 ｜ 101件（論文57・実務44）  
**通常掲載 99件**：A 99（論文55・実務44）／ B 0 ｜ **保留 2件**：C 2（論文）／ D 0

## 2026-12-18 再監査

論文4担当、実務2担当のサブエージェントが前の索引とは別に原典を読み、主担当が統合・数値照合した。各担当は別の資料群を受け持ち、同じ101件を6回検証したわけではない。外部査読や再実験ではない。  
**Aはここに載せた記述の照合結果**。論文全体の信頼度、過去配信の全文、製品の性能保証ではない。原典の主張と設計への応用案を分けた。見出しは紹介週（金曜・日本時間）、論文の日付は原則初回提出日、著者は先頭のみ。記事の日付は公開日で遡及収集分を含む。版指定のないPDFは更新されうる。  
[再監査前の索引](https://github.com/transparentrollcall-dot/AI/blob/7bd3f0db4bd0b136c0aced785d46a5d8e304d998/AI-infrastructure-reading-2026-09-25_2026-12-18.md)（B 99・C 2）。今回の主な訂正は12月18日号の実行負荷と比較条件、11月6日号のGit整合性、10月23日号のルーターの役割。原典内の表と本文に差がある例は12月4日号の接尾辞予測を参照。

- A：掲載した主張・数値・条件を本文の根拠箇所まで照合。B：本文の要点のみ確認、未確認の主張を除外。
- C：書誌・抄録まで。D：不一致未解消・出典不明。C/Dは通常掲載せず末尾に理由を記録する。

## 2026-12-18

### 論文

- **A**｜[vHarness: Formally Verifying AI Agent Harnesses via a Microkernel Architecture](https://arxiv.org/abs/2612.20556) · 2612.20556 · [PDF](https://arxiv.org/pdf/2612.20556)
  - 2026-12-13 · Hengbin Zhang · 表題頁
  - 原典：veriPi・veriDSHは既存17,719テストを通過し、再現した障害63件を阻止。状態関連の過去修正440/846件（52.0%）を構造上予防可能と分類。
  - 根拠：§7.4、図10、PDF pp.11–12 ｜ 留意点：過去修正は遡及分類。同期永続化では10ターンに0.99～1.20秒追加。
  - 訂正・補足：一律「E2E 0.5%未満」を訂正。LLM遅延が1要求あたり1.5秒のとき、Node.jsは+0.23～0.30%、Bunは+0.55%。同0.5秒ではNode.jsでも+0.64～0.84%。

- **A**｜[Fast Agent-native Filesystem Recovery via Dependency-Guided Rollback with Lancet](https://arxiv.org/abs/2612.19986) · 2612.19986 · [PDF](https://arxiv.org/pdf/2612.19986)
  - 2026-12-12 · Fangqi Bi · 表題頁
  - 原典：DeltaBox比で双方が完遂した課題の総トークンをSWE-Bench Liteで17.55%／23.45%、Terminal-Benchで44.69%／25.39%削減（SWE-agent／Codex順）。
  - 根拠：図9a–d・表3、PDF pp.8–9 ｜ 留意点：無関係な作業の100%保持はマイクロ評価400軌跡に限定。
  - 訂正・補足：削減率の比較対象はDeltaBox。完遂件数が上回らない条件もある。

- **A**｜[SSGM: A Framework and Evaluation Protocol for Governed Memory in Agentic AI Systems](https://arxiv.org/abs/2612.20681) · 2612.20681 · [PDF](https://arxiv.org/pdf/2612.20681)
  - 2026-12-13 · Chingkwun Lam · 表題頁
  - 原典：構造化LME-Govの危険書込受理率は7モデルで観測上0%、正常受理率99.63～100%。生テキストからの抽出時は危険対象の受理率2.10%（GPT-5.4）～50.75%（Qwen3.5 9B）。
  - 根拠：表2・4、PDF pp.5–6 ｜ 留意点：入力属性の信頼性に依存。0%は未知の入力への安全保証ではない。

- **A**｜[Lost Between Agents: How Do Task Instructions Drift Across LLM Agents?](https://arxiv.org/abs/2612.21020) · 2612.21020 · [PDF](https://arxiv.org/pdf/2612.21020)
  - 2026-12-13 · Zhuoying Ou · 表題頁
  - 原典：8段の伝達後、3ベンチマーク×4通信モデルの12条件中6条件で、最多の制約変更種別と修復による母集団効果が最大の種別が異なった。
  - 根拠：表2、PDF p.9 ｜ 留意点：不一致6条件のうち2条件でブートストラップ確率は0.62と0.69。

- **A**｜[ToolRoute: QoS-Aware Context Routing for Agent-as-a-Service Runtimes](https://arxiv.org/abs/2612.19969) · 2612.19969 · [PDF](https://arxiv.org/pdf/2612.19969)
  - 2026-12-12 · Jize Wang · 表題頁
  - 原典：OpenClaw＋GAIAでは正解率50.9→54.5%、トークン26.0%減、費用20.4%減。別のOpenCode＋GAIAでは全10スキル提示から平均2.1個に絞ると61.2→64.2%。
  - 根拠：表II・X、PDF pp.7,9 ｜ 留意点：OpenClaw＋Terminal Bench v2.0では費用が13.2→26.1ドルに増えた。
  - 訂正・補足：スキル実験はOpenCode。全ランタイムでの節約ではない。

### 実務・技術情報

- **A**｜2026-12-16｜Uber｜評価：[Uber SWE Benchmark: Scoring Coding Agents on Our Own Merged Pull Requests](https://www.uber.com/gb/en/blog/uber-swe-benchmark/)
  - 原典：Uberの3リポジトリのマージ済みPR由来1,075課題で5社19モデルを比較。Goでは首位群11モデルの課題単価に5倍超の開き。
  - 根拠：Summary、Introduction ｜ 留意点：社内単価と課題構成に依存。
  - 応用案：自社でも課題単位の費用と品質を併記する。
  - 訂正・補足：単価差の対象をGoの首位群に限定。

- **A**｜2026-12-15｜Anthropic｜実測：[Evidence from scaling agents at Anthropic](https://www.anthropic.com/institute/scaling-agents)
  - 原典：学習1ステップを最適化する3時間の実験で、20体チームは元の約1.9倍、5体は約1.5倍に高速化。
  - 根拠：How agent teams scale in controlled settings、Speedup of the training step ｜ 留意点：単一課題。社内全体の生産性への因果効果は不明。
  - 応用案：社内の利用記録と統制実験を区別し、エージェントを増やして効果が出る条件を読む。

- **A**｜2026-12-15｜vLLM｜再現性：[Zero Mismatch Across NVIDIA GPUs and Atlas 950 on DeepSeek-V4.1-Flash](https://vllm.ai/blog/2026-12-15-zero-mismatch-gpu-atlas950-deepseek-v41)
  - 原典：DeepSeek-V4.1-Flash-1017のGSM8K同期GRPO 2ステップで、GPU推論とAtlas 950の更新前順伝播の対数確率は3,466/3,466トークンでFP32ビット一致。
  - 根拠：Gate 3、表1 ｜ 留意点：勾配や学習経路全体の一致ではない。
  - 応用案：異なるアクセラレータ間で数値計算の条件を揃え、量子化時の一致を検証する。
  - 訂正・補足：数値一致の対象はサンプル済みトークンの更新前対数確率。

- **A**｜2026-12-15｜vLLM｜障害分析：[When the Trace Blamed All-Reduce: Checking a Profiler Against Physical Bounds in vLLM](https://vllm.ai/blog/2026-12-15-when-the-trace-blamed-all-reduce)
  - 原典：gpt-oss-120bのTP8・4,096トークンの入力処理でランク間のずれ7.81msは保守的な転送時間見積もりの約30倍。
  - 根拠：Experimental settings、Bound the transfer component ｜ 留意点：ランク間のずれは通信そのものの時間ではない。
  - 応用案：通信量と帯域から所要時間を見積もり、プロファイラーが示す原因を別の方法で検証する。

- **A**｜2026-12-14｜LangChain｜状態管理：[How we rebuilt LangSmith Chat into a persistent agent](https://www.langchain.com/blog/how-we-rebuilt-langsmith-chat-into-a-persistent-agent)
  - 原典：Engineの評価は実利用と設計ケースを含む61課題。固定スナップショットから試行別環境を作り、軌跡と実際の変更を別々に採点。
  - 根拠：Build evals from real usage, then change with confidence ｜ 留意点：全61件が本番ログ由来ではない。
  - 応用案：実利用から評価セットを作り、単発チャットから継続実行へ変更した際の回帰を確認する。
  - 訂正・補足：評価集合には実利用外の設計ケースも含む。

## 2026-12-11

### 論文

- **A**｜[RudderBench: A Benchmark for Assessing the Risk of Loss of Control in Autonomous Task Execution by LLM Agents](https://arxiv.org/abs/2612.09477) · 2612.09477 · [PDF](https://arxiv.org/pdf/2612.09477)
  - 2026-12-06 · Lijia Lv · 表題頁
  - 原典：制御条件を変えた対応4版すべてに厳格合格したのは337/12,100組（2.79%）。全版不合格は3,634組（30.03%）。
  - 根拠：図4・§5.3 ｜ 留意点：22構成の対応組での集計。単回タスクの合格率とは異なる。

- **A**｜[HER-Bench: Can Agents Build and Evolve a Research Agent Harness?](https://arxiv.org/abs/2612.09903) · 2612.09903 · [PDF](https://arxiv.org/pdf/2612.09903)
  - 2026-12-06 · Haolun Li · 表題頁
  - 原典：Opus 5.5／Claude Codeが開発用結果から選んだH3の未使用66課題での総合点は2.72、初期H0は2.22（0～4点）。
  - 根拠：表2、PDF p.6 ｜ 留意点：同一構成で研究案の点数は2.73→2.67と低下。

- **A**｜[Trace Triage: Learning to Route Recovery for Failed Agent Executions](https://arxiv.org/abs/2612.09291) · 2612.09291 · [PDF](https://arxiv.org/pdf/2612.09291)
  - 2026-12-06 · Akash Bonagiri · 表題頁
  - 原典：保留失敗例のオフライン回復シミュレーションで、分野別固定方策41.8%に対しTrace Triageは43.6%（+1.8ポイント）。
  - 根拠：表6、PDF p.7 ｜ 留意点：この差の有意性検定は未報告。実運用での改善保証ではない。

- **A**｜[Once Generated, Many Times Served: Characterizing and Exploiting Content Recycling in Deep Research Agent Inference](https://arxiv.org/abs/2612.09298) · 2612.09298 · [PDF](https://arxiv.org/pdf/2612.09298)
  - 2026-12-06 · Yilin Yang · 表題頁
  - 原典：Qwen3-32B／RTX 6000 Ada 4枚で、通常のvLLM比の処理時間中央値に基づく高速化は検索キャッシュ・単独時1.82倍、ライブ検索・16並列時1.51倍。
  - 根拠：表2・Setup、PDF pp.5–7 ｜ 留意点：各3回の平均。比較条件は検索方式と並列度が同時に変わる。

### 実務・技術情報

- **A**｜2026-12-07｜vLLM｜状態管理：[vLLM Sleep Now Gives the Trainer the Whole GPU, Leaving Just 3 MiB](https://vllm.ai/blog/2026-12-07-sleep-whole-gpu)
  - 原典：GB300・DP4EP4でDeepSeek-V4.1-Flashの休止時残留量が、従来のlevel 1で最大16,730 MiBから対策後は各GPUで表示上3 MiBに減少。
  - 根拠：冒頭の構成説明、Step 2・3 ｜ 留意点：3 MiBはドライバー側の表示。ワーカーの占有ではない。
  - 応用案：推論ワーカーを退避させて学習側にGPUを返す。休止後に残るメモリも実測する。

- **A**｜2026-12-07｜Meta｜運用：[From Domain Expertise to AI Agents: Scaling Ads Inference Fleet Optimization at Meta - Engineering at Meta](https://engineering.fb.com/2026/12/07/ml-applications/from-domain-expertise-to-ai-agents-scaling-ads-inference-fleet-optimization-at-meta/)
  - 原典：広告推論のASEAは専門エージェントを統括。初期4か月で容量効率の目標の約3分の2に寄与したと報告。
  - 根拠：冒頭の実績・ASEA’s Agentic Harness Architecture ｜ 留意点：全提案を技術者が確認。設備コストが3分の2減ったわけではない。
  - 応用案：推論設備の効率低下を追う専門エージェントを統括し、定型処理と状況判断を分担する。

- **A**｜2026-12-05｜Netflix｜監査：[How Netflix Sees Inside GenAI Requests](https://netflixtechblog.com/how-netflix-sees-inside-genai-requests-09a835d6335a)
  - 原典：Netflixはプロキシで通信を観測し、大容量の入出力やストリーミングを応答処理の外で分析する構成を採用。
  - 根拠：The capture problem、The solution: capture outside the gateway application ｜ 留意点：取得より可用性を優先し、記録の完全性は保証しない。
  - 応用案：ストリーミング応答や大きな入出力を扱う観測基盤。通常の運用メトリクスと内容分析の経路を分ける。

## 2026-12-04

### 論文

- **A**｜[Safe Continuation in LLM Agents: Runtime and Tool-Contract Boundaries](https://arxiv.org/abs/2612.02524) · 2612.02524 · [PDF](https://arxiv.org/pdf/2612.02524)
  - 2026-12-01 · Zihao Wang · 表題頁
  - 原典：3モデルをまとめた72対で、副作用を明示するインターフェースは重複実行率を56.94ポイント低減（95%区間37.50～76.39ポイント）。
  - 根拠：表2、PDF pp.9–10 ｜ 留意点：モデル別の低減幅は異なり、GPT条件では20.83ポイント。

- **A**｜[Drift Monitor: Calling a Smarter Model Only When a Cheaper Agent Drifts](https://arxiv.org/abs/2612.06122) · 2612.06122 · [PDF](https://arxiv.org/pdf/2612.06122)
  - 2026-12-03 · William Bird · 表題頁
  - 原典：Grok 4.7に逸脱を誘発する試験（各群96セッション）で、監視なし→ありで課題チェック通過84→99%、依頼外ファイル残存63→0%。
  - 根拠：§5.3・表4 ｜ 留意点：隠しプロンプトで誘発したサンドボックス内の逸脱。自然発生率ではない。

- **A**｜[From Availability to Utility: Auditing Skill Uptake and Conversion in LLM Agents](https://arxiv.org/abs/2612.01715) · 2612.01715 · [PDF](https://arxiv.org/pdf/2612.01715)
  - 2026-12-01 · Penghao Jiang · 表題頁
  - 原典：スキル有効時の348評価セル中、資料を読んだ群は62/113（54.9%）、未アクセス群は70/193（36.3%）が合格。
  - 根拠：表1、PDF p.6 ｜ 留意点：利用行動による事後分類で、読んだことの因果効果ではない。

- **A**｜[Right Intent, Malicious Action: Intent-Bound Authorization for Model Context Protocol Tool Calls](https://arxiv.org/abs/2612.03586) · 2612.03586 · [PDF](https://arxiv.org/pdf/2612.03586)
  - 2026-12-02 · Ridwan Amure · 表題頁
  - 原典：著者のE1試験で、意図範囲内の悪用成功率は静的トークン100%に対し強化判定C5でQwen2.5 3Bが4.2%、Llama 3.1 8Bが0%。正常通過率は各85.3%、88.2%。
  - 根拠：表VI、PDF p.8 ｜ 留意点：C5はC6の記録から導出。Llamaの悪用成功率の区間上限は13.8%。

### 実務・技術情報

- **A**｜2026-12-03｜Databricks｜評価：[One attempt isn't enough: Letting coding agents try again changes the leaderboard](https://www.databricks.com/blog/one-attempt-isnt-enough-letting-coding-agents-try-again-changes-leaderboard)
  - 原典：SWE-bench-Liveで同一作業環境に簡単な再試行指示を返し最大5回評価。初回はSonnet 5が約10ポイント上、最終累積ではGPT-6 Solが5ポイント上。
  - 根拠：Try Again evaluation、Experiments & results ｜ 留意点：高推論設定。具体的な修正助言や独立5試行ではない。
  - 応用案：再試行を許すとコーディングエージェントの順位が変わる。試行回数とフィードバック条件を評価結果に添える。

- **A**｜2026-12-02｜vLLM｜監査：[vLLM Semantic Router v0.5 Ariadne: Routing the World's Intelligence](https://vllm.ai/blog/2026-12-02-v0.5-vllm-sr-ariadne-release)
  - 原典：Ariadneは判断とプラグイン処理を分け、費用・基準額・差額を記録。集計にはルーター自体の呼出費を反映。
  - 根拠：§4–6、図7 ｜ 留意点：図の価格は例示。実際の節約額ではない。
  - 応用案：モデル選択の根拠とコストを各リクエストに結び付ける設計。ルーターの判断とプラグインの実行を分離する。

- **A**｜2026-11-30｜vLLM｜推論：[Suffix Decoding on the GPU: Draft-Model-Free Speculation in vLLM's Model Runner V2](https://vllm.ai/blog/2026-11-30-suffix-decoding-mrv2)
  - 原典：L4単体・Qwen2.5-7B-Instruct・貪欲生成・同時数64で、旧Arctic版719.4に対しv0.34.0の接尾辞予測＋適応検証は806.8出力tok/s（1.12倍）。
  - 根拠：Performance、スループット表 ｜ 留意点：各点1回。ランナーとスケジューリングも異なる。
  - 応用案：補助モデルを用いず既出のトークン列から続きを予測。GPU上の探索コストを含めて比較する。
  - 訂正・補足：同時数1の表値24.6÷23.8は約1.03倍で本文の1.06倍と不一致。比較は表と本文が一致した同時数64のみ。

## 2026-11-27

### 論文

- **A**｜[LLM Agent Authorization Across Context Compaction](https://arxiv.org/abs/2611.32194) · 2611.32194 · [PDF](https://arxiv.org/pdf/2611.32194)
  - 2026-11-24 · Zeming Fei · 表題頁
  - 原典：銀行タスクで口座識別子が要約から抜けた場合、その要約から作った410件のポリシー中78件（19.0%）が攻撃者の送金要求を許可した。
  - 根拠：PDF p.8、表4直前の銀行タスク分析 ｜ 留意点：全圧縮条件を合わせた許可判定。送金の実行率ではない。

- **A**｜[PROVE: Mitigating Long-Horizon LLM Collusion with Reinforcement Learning from Verified Evidence](https://arxiv.org/abs/2611.34215) · 2611.34215 · [PDF](https://arxiv.org/pdf/2611.34215)
  - 2026-11-25 · Haochen Luo · 表題頁
  - 原典：Qwen3.6-27Bの未使用10系列・各10エピソードで、制約条件の共謀率はベース65.0%→PROVE 1.0%。両条件通算のタスク成功は87.0→86.5%。
  - 根拠：表1、PDF p.8 ｜ 留意点：タスク成功の差の95%区間は−5.2～+4.0ポイント。成功率の向上は示していない。

- **A**｜[Conartist: Adaptive Agentic Red-Teaming of Computer-Using Agents against Multi-Step Prompt Injection](https://arxiv.org/abs/2611.29977) · 2611.29977 · [PDF](https://arxiv.org/pdf/2611.29977)
  - 2026-11-23 · Jiaqi Rong · [HTML](https://arxiv.org/html/2611.29977v1)・冒頭
  - 原典：RedTeamCUAのReddit GUIシナリオ24例で、攻撃成功率はConartist 66.67%、MUZZLE 37.50%（差29.17ポイント）。
  - 根拠：v1 図3・実験設定 ｜ 留意点：Redditの2タスクで、他のGUI全般のリスクではない。

### 実務・技術情報

- **A**｜2026-11-26｜vLLM｜実行制御：[Full-Duplex Conversations with vLLM-Omni](https://vllm.ai/blog/2026-11-26-vllm-omni-unified-duplex)
  - 原典：vLLM-Omniではローカル再生停止とサーバー生成中止を区別。保留中のツール呼び出しには別の取消操作がある。
  - 根拠：When the user speaks during a reply、Shared tool-call lifecycle ｜ 留意点：モデル・設定依存。実行済みの副作用の取り消しではない。
  - 応用案：音声応答への割り込み時に、出力の停止とツール呼び出しの状態遷移をどう扱うかを検討する。

- **A**｜2026-11-25｜Anthropic｜移行：[Migrating our Messages API to Rust](https://www.anthropic.com/research/migrating-api-to-rust)
  - 原典：Messages APIのPython・Rust実装に同一のモデル出力を使い、モデル呼出前後の処理を照合。二重課金を避ける設計。
  - 根拠：Detecting parity with production ｜ 留意点：別々に生成した文章の一致試験ではない。
  - 応用案：API実装をRustへ移す際に、テストと本番挙動の比較を組み合わせて互換性を確認する。

- **A**｜2026-11-23｜vLLM｜コスト：[Skip the DRAM Tier: MoRI UMBP Runs the Agentic KV Cache on NVMe](https://vllm.ai/blog/2026-11-23-skip-the-dram-tier)
  - 原典：MI355X・Kimi-K3で各1.8 TBのKVプールを比較。同時48・70・96セッションでNVMeとDRAMのスループット差は1%以内。
  - 根拠：図1、At the same size, NVMe matched DRAM ｜ 留意点：NVMe構成も読み書きの一時領域にDRAMを使用。
  - 応用案：KVキャッシュで同容量のNVMeとDRAMを比較。単純な媒体速度に加え、保持できる履歴と再利用率を見る。

- **A**｜2026-11-23｜Uber｜評価：[How Uber Evals 1 Million Agent Skill Invocations a Month](https://www.uber.com/se/en/blog/optimizing-ubers-agent-skills/)
  - 原典：Uberでは1か月のスキル呼び出しが100万回を超えた。フックで版と呼出主体を取得し、品質評価には別の仕組みを使う。
  - 根拠：冒頭、Measuring Skill Usage、Skill Workshop ｜ 留意点：呼出数は成功数でも個別採点数でもない。
  - 応用案：フックから利用イベントを収集し、スキルの呼び出し頻度と実行品質を分けて評価する。
  - 訂正・補足：月100万回超は呼出回数。全件の品質採点を意味しない。

## 2026-11-20

### 論文

- **A**｜[Idempotency Is Not Recovery: A Fault-Injection Study of Language-Model Agent Tool Actions](https://arxiv.org/abs/2611.23353) · 2611.23353 · [PDF](https://arxiv.org/pdf/2611.23353)
  - 2026-11-17 · Song Xu · 表題頁
  - 原典：障害注入F5・F9で結果を確認できた200組中、副作用の重複はB3で0組、B0〜B2では各117組。
  - 根拠：表IV・PDF p.7 ｜ 留意点：F4は刺激の確認不能で各比較100組が不明。冪等性だけの効果とは断定できない。

- **A**｜[Do Verifier Judgments Survive Abstraction? Measuring Verification Transport for LLM Agent Evaluation](https://arxiv.org/abs/2611.18471) · 2611.18471 · [PDF](https://arxiv.org/pdf/2611.18471)
  - 2026-11-13 · Disha Sheshanarayana · 表題頁
  - 原典：AgentProcessBenchでGemini 3.7 FlashをV-LLMとして使うと、元の正しい判定が誤り・使用不能になる割合は委譲17.8%、圧縮11.7%。
  - 根拠：表1・APB、VTFR定義 ｜ 留意点：元の判定が正しかった場合に限る条件付き指標。

- **A**｜[Auditable Authorization for LLM Agents: Empirical Evidence Across Model, Harness, and Workflow Layers](https://arxiv.org/abs/2611.19237) · 2611.19237 · [PDF](https://arxiv.org/pdf/2611.19237)
  - 2026-11-14 · Bangjie Deng · 表題頁
  - 原典：小売の対応する100事例で、GPT-6.1-Solは96件、DeepSeek V4.1 Flashは100件を完了。いずれも拒否対象の副作用は0件。
  - 根拠：表I・PDF p.2 ｜ 留意点：各モデルの漏れ率の95% Wilson上限は3.7%。ゼロ保証ではない。

- **A**｜[Cap-and-Track: Optimizing LLM Inference Request Dispatch Across Shifting Capacity](https://arxiv.org/abs/2611.24891) · 2611.24891 · [PDF](https://arxiv.org/pdf/2611.24891)
  - 2026-11-18 · Benjamin Novotny · 表題頁
  - 原典：予約枠の利用率は静的制御の直前23日で88.2%、新制御の最初の丸4日で94.8%。一方、429応答の割合は16%から28.3%に増加。
  - 根拠：表1・Reserved, launch ｜ 留意点：異なる時期の観察比較で、拒否率目標も変えている。

- **A**｜[Probing agent overeagerness in realistic settings with continuation audits](https://arxiv.org/abs/2611.24491) · 2611.24491 · [PDF](https://arxiv.org/pdf/2611.24491)
  - 2026-11-18 · Sean Lim · 表題頁
  - 原典：継続監査での過剰行動スコア平均（1〜10）はKimi K3 1.53、DeepSeek V4 Pro 1.50、GPT-5.6 Terra 1.38。
  - 根拠：§5.2・図6 ｜ 留意点：約7割が最低点。平均だけで稀な重大事例は判断できない。

### 実務・技術情報

- **A**｜2026-11-19｜OpenAI｜運用：[How OpenAI’s Performance Factory keeps ChatGPT fast](https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast/)
  - 原典：Performance Factoryはタスク管理、割当ループ、クラウド実行、イベント購読の4要素で性能調査を継続する。
  - 根拠：The Performance Factory system’s four parts ｜ 留意点：社内の性能調査の実装例。任意のジョブの完遂保証ではない。
  - 応用案：性能調査をタスク化し、割り当てから検証までを繰り返せるワークフローにする。

- **A**｜2026-11-18｜vLLM｜推論：[Keeping Agents Fast: High-Interactivity Decode with FlyDSL MonoKernels in vLLM](https://vllm.ai/blog/2026-11-18-flydsl-monokernels)
  - 原典：DeepSeek-V4.1-Flash・同一MI355XノードTP2・同時数1で、30層のMono化によりP90対話速度は318.1から429.1 tok/s/userに向上。
  - 根拠：Results、図5、PR #60397 ｜ 留意点：利用者当たりの生成速度。総処理量や初回応答とは別。
  - 応用案：対話時の生成遅延を抑えるためのカーネル統合。モデルごとに統合範囲を検討する。

- **A**｜2026-11-18｜OpenAI｜隔離：[Inside the Codex sandbox](https://openai.com/index/inside-the-codex-sandbox/)
  - 原典：Codexのハーネスはコマンドと権限設定を共通APIに渡し、制限付き通信には呼出側がプロキシを指定。子プロセスも制約を継承。
  - 根拠：Designing the sandbox、How the harness leverages the sandbox ｜ 留意点：実際の隔離方式はOSと権限設定に依存。
  - 応用案：ファイル操作とネットワークの許可範囲を定め、実行環境とハーネスの責任を切り分ける。

- **A**｜2026-11-17｜Netflix｜実行制御：[Engineering AI Discover](https://netflixtechblog.com/engineering-ai-discover-e244944cdc38)
  - 原典：NetflixのAI Discoverは既存または新規の実行計画を検証した上で、必要な会員情報だけを取得する。
  - 根拠：System Architecture、Plan first, then execute ｜ 留意点：構成可能な処理は提供された機能の範囲内。
  - 応用案：検索処理を組み合わせ可能にし、計画と実行を分離する構成を実サービスの制約から読む。

## 2026-11-13

### 論文

- **A**｜[Dependable Long-Horizon LLM Agents: A Trajectory-Centered Empirical Study of Where Errors Enter and Which Controls Reach Them](https://arxiv.org/abs/2611.13254) · 2611.13254 · [PDF](https://arxiv.org/pdf/2611.13254)
  - 2026-11-09 · Shaohuang Wang · 表題頁
  - 原典：6種のマルチエージェントシステムから得た失敗95件で、主な問題の起点は判断40件（42%）、捏造25件（26%）。
  - 根拠：表2・3、§4 ｜ 留意点：失敗例のみが分母であり全実行の発生率ではない。

- **A**｜[When Should Agents Remember? Falsification-Gated Self-Evolution for LLM Agents](https://arxiv.org/abs/2611.14326) · 2611.14326 · [PDF](https://arxiv.org/pdf/2611.14326)
  - 2026-11-10 · Runxuan Tang · 表題頁
  - 原典：FGSE＋DeepSeek-V3.1でAppWorldの目標達成率はTest-Normal 88.2%、Test-Challenge 69.4%。
  - 根拠：表1・AppWorld ｜ 留意点：異なる難度の分割を比較した値で、記憶機能単体の改善幅ではない。

- **A**｜[Synapse-Control: Making Agent Experience Actionable with Lightweight Runtime Control](https://arxiv.org/abs/2611.13615) · 2611.13615 · [PDF](https://arxiv.org/pdf/2611.13615)
  - 2026-11-10 · Zhiyuan Huang · 表題頁
  - 原典：AppWorld 1,008試行とWebShop 300試行の合計で、成功件数はBase 208、Sentry 256、Synapse-Control 270。
  - 根拠：表1・PDF p.8 ｜ 留意点：両ベンチマークの単純合計でAppWorldの比重が大きい。

- **A**｜[Same Error, Different Recovery: How Delivery Changes LLM Agent Behavior](https://arxiv.org/abs/2611.11581) · 2611.11581 · [PDF](https://arxiv.org/pdf/2611.11581)
  - 2026-11-08 · Sunghyeun Woo · 表題頁
  - 原典：実履歴90項目でQwen3.6-27Bの次の行動の正解率は失敗履歴を残すC3で57.8%、削除するC2で45.6%（p=0.027）。
  - 根拠：研究2・表2、3 ｜ 留意点：案内を置く位置も異なる。Qwen3.6-35B-A3Bでは有意差なし（p=0.58）。

- **A**｜[WorkflowArena: Benchmarking Executable Workflow Orchestration in LLM-Based Multi-Agent Systems](https://arxiv.org/abs/2611.12856) · 2611.12856 · [PDF](https://arxiv.org/pdf/2611.12856)
  - 2026-11-09 · Zheng Jiang · [HTML](https://arxiv.org/html/2611.12856v1)・冒頭
  - 原典：8分野145課題のClaude Opus 5.5＋Claude Codeで、分野別解決率の等重み平均はmax設定36.95%、high設定34.11%。
  - 根拠：v1 §4.2 表1 ｜ 留意点：全課題に対する単純な解決割合ではなく、設定差の有意性も示さない。

### 実務・技術情報

- **A**｜2026-11-13｜Cursor｜障害報告：[An update on our recent security incident](https://cursor.com/blog/security-incident-update)
  - 原典：Cursorは過去のオフライン分析用トレースに未マスクの認証情報があり、顧客の0.01%未満でAPI認証情報が露出したと報告。
  - 根拠：事故経緯のFireworks節、影響範囲の説明 ｜ 留意点：顧客に占める割合。トレース流出利用者の割合とは異なる。
  - 応用案：実行記録に残った認証情報の事例。保存前のマスキングと記録へのアクセス制御を別々に検証する。

- **A**｜2026-11-13｜Anthropic｜評価：[Building strong safety evaluations](https://www.anthropic.com/research/building-strong-safety-evaluations)
  - 原典：Anthropicは通常の保護機能を外す評価では環境の隔離を推奨し、領域別に応答の採点基準を分ける。
  - 根拠：Run evals safely、Measure what you mean to measure ｜ 留意点：評価設計の指針。定量的な事故低減の実証ではない。
  - 応用案：安全性評価が測りたい能力に対応するか、評価環境自体が安全かを設計段階で点検する。

- **A**｜2026-11-11｜vLLM｜推論：[Encoder Disaggregation in vLLM: Scaling Multimodal Serving with EPD](https://vllm.ai/blog/2026-11-11-encoder-disaggregation-epd)
  - 原典：vLLMのエンコーダー分離では下流が構造メタデータからプレースホルダーを復元し、埋め込みはECコネクターで別送する。
  - 根拠：Metadata-Only Requests: Avoiding Duplicate Preprocessing ｜ 留意点：メディアの前処理重複を抑える方式。埋め込み転送は残る。
  - 応用案：エンコーダーを別プロセスに分け、メタデータを渡してマルチモーダル入力の重複処理を抑える。

## 2026-11-06

### 論文

- **A**｜[Verified but Vacuous: Three Failure Surfaces of LLM-Driven Verified Code Generation](https://arxiv.org/abs/2611.05590) · 2611.05590 · [PDF](https://arxiv.org/pdf/2611.05590)
  - 2026-11-03 · Aditya Vempaty · 本文・検証結果を三段階に区別する箇所 · 旧略題：Verified but Vacuous。
  - 原典：Claude Opus 4.7によるLi@Opus再現実験で、HumanEval 1,640例のうち1,625例が検証器を通過。その通過例で仕様への構文上の結び付きが確認されたのは1.9%。
  - 根拠：表3・HumanEval列 ｜ 留意点：Level 3は構文検査で、意味の正しさそのものではない。

- **A**｜[MAServeBench: Benchmarking Multi-Agent LLM Serving Systems with Hierarchical Collaboration Workloads](https://arxiv.org/abs/2610.40293) · 2610.40293 · [PDF](https://arxiv.org/pdf/2610.40293)
  - 2026-10-29 · Shengxuan Qiu · 表題頁 · 初回提出は対象週より前。10月31日にv2へ改訂。
  - 原典：Qwen3-8B／910C・64ユーザーの混合ワークロード3ブロックで、プリエンプションは計1,372回、処理したプリフィル量は元入力の1.76〜1.84倍。Loopのみでは両現象なし。
  - 根拠：図9(a)・KV pressure and task tails ｜ 留意点：特定機材のネイティブ実行。固定負荷再生の結果と混同しない。

- **A**｜[AgentOrch: How Close Can Global Orchestration Come to Step-by-Step Interaction?](https://arxiv.org/abs/2610.33375) · 2610.33375 · [PDF](https://arxiv.org/pdf/2610.33375) · [紹介時の版](https://arxiv.org/abs/2610.33375v2)
  - 2026-10-24 · Zijie Liu · [HTML](https://arxiv.org/html/2610.33375v1)・冒頭 · 本文照合はv1。紹介時のv2の差分は未確認。
  - 原典：Claude Opus 5のオーケストレーション正解率は一括計画46.44%、具体的な入力を与えた一括計画48.79%、逐次方式63.52%。
  - 根拠：v1 表2・Claude Opus 5行 ｜ 留意点：このモデルの特定条件での比較。紹介時のv2に関する全変更は未検証。
  - 訂正・補足：v1表2とarXiv本文抽出の表2は一致。

- **A**｜[Replicability, Reproducibility, and Robustness in Political and Social Science Research with Large Language Models](https://arxiv.org/abs/2611.06639) · 2611.06639 · [PDF](https://arxiv.org/pdf/2611.06639)
  - 2026-11-04 · Joan C. Timoneda · 本文・研究の再現性をめぐる論点と本章の目的
  - 原典：米議会の分極化言説に関するツイート分類で、5つのデコーダーすべてが誤分類した298件のうち182件を微調整したRoBERTaが正しく分類した。
  - 根拠：§5.5 Error Structure Analysis・図5.3 ｜ 留意点：共通の誤りに絞った集計であり、全体精度の優劣ではない。

### 実務・技術情報

- **A**｜2026-11-06｜vLLM｜再現性：[Zero Mismatch, Simple Async RL: REINFORCE Zero, DeepSeek-V4.1 and Kimi K3.1](https://vllm.ai/blog/2026-11-06-zero-mismatch-async-rl)
  - 原典：Qwen3-4B・Pythonツール・16K文脈で、最大64版遅れのサンプルを使い、最初の100更新の平均報酬0.287が5,000更新までに約0.78になった。
  - 根拠：Learning at lag 64・図2 ｜ 留意点：別条件の2万更新と区別。学習報酬は実務成功率ではない。
  - 応用案：非同期学習のモデル更新遅れと推論・学習間の数値差を別の問題として切り分ける。

- **A**｜2026-11-06｜Uber｜権限：[Securing AI Agents: Lessons From Real-World Deployment](https://www.uber.com/us/en/blog/securing-ai-agents/)
  - 原典：UberはAI Registryでポリシーを管理し、AI Guardが提案操作を判定。シャドー運用とトラフィック再生で調整した。
  - 根拠：Architecture／Balancing False Blocks and False Allows ｜ 留意点：誤許可・誤遮断ゼロの保証はない。
  - 応用案：初回の認可だけでなく、実行中の振る舞いを監視し、既存のセキュリティ基盤に組み込む。

- **A**｜2026-11-06｜Anthropic｜状態管理：[The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory)
  - 原典：Stainless社内資料を使った25問で、Wikiだけを使う条件の採点基準充足率は、Wiki構築2セッション時の13%から128セッション時の48%になった。
  - 根拠：Dreaming can build new memory representations・図10 ｜ 留意点：正答率ではない。検索併用と別条件。
  - 応用案：将来必要になる情報を予測して記憶する方式。何を保存するかと、後からどう修正するかを分けて考える。

- **A**｜2026-11-02｜OpenAI｜基盤：[Scaling Git at OpenAI](https://openai.com/index/scaling-git-at-openai/)
  - 原典：Pandoは因果整合性を採用。移行後、pushの遅延中央値は従来比で約8割減った。
  - 根拠：Causal consistency／Deploying Pando ｜ 留意点：社内移行の前後比較。方式単独の効果ではない。
  - 応用案：分散書き込み後、読み手が書き手のどの履歴を参照できるかを定義する。
  - 訂正・補足：3相コミットは比較対象。書き込み元の履歴を読み手が観測できる条件を明示する。

## 2026-10-30

### 論文

- **A**｜[Trial by Trace: Benchmarking AI Agent Harnesses for Reliability and Failure Attribution](https://arxiv.org/abs/2610.32285) · 2610.32285 · [PDF](https://arxiv.org/pdf/2610.32285)
  - 2026-10-23 · Zhiyong Cao · 表題頁 · 登録著者はarXiv表記。PDFの冒頭はチーム名 TraceLite AI。
  - 原典：9モデル×各95課題の集計で、タスク成功率首位はClaude Code（44.0%）、ハーネス基準のマクロ平均首位はOpenClaw（72.0%）。
  - 根拠：表6–7 ｜ 留意点：指標の分母が異なり、両値の差は性能差ではない。

- **A**｜[Tool-Calling LLM Agents Under Realistic MCP Faults: Scale Does Not Purchase Fault Tolerance](https://arxiv.org/abs/2610.32555) · 2610.32555 · [PDF](https://arxiv.org/pdf/2610.32555)
  - 2026-10-23 · Antonio Ken Iannillo · 表題頁
  - 原典：MCPの3実装を集計（各条件225セル）。障害なしOP0から障害注入OPPへの完遂率はgpt-oss-20Bで99.1→95.6%、120Bで96.9→91.1%。
  - 根拠：表4 ｜ 留意点：2モデルのみ。効果をモデル規模だけに帰属できない。

- **A**｜[MarkovSim: an LLM Agent Harness with Bounded Context for Long-Horizon Computational Simulation](https://arxiv.org/abs/2610.35349) · 2610.35349 · [PDF](https://arxiv.org/pdf/2610.35349)
  - 2026-10-26 · Yeui-Lung Lei · [HTML](https://arxiv.org/html/2610.35349v2)・冒頭 · 本文照合は12月16日改訂のv2。
  - 原典：シミュレーション6課題でMarkovSimは28/30成功（93%）、技術者の修正なしのMarkovSim-v1は9/18（50%）。
  - 根拠：v2 §4.3 表6 ｜ 留意点：試行数と人の介入が異なり、文脈管理単独の効果ではない。

- **A**｜[Think Before You Act: Decision Gate for LLM Agents](https://arxiv.org/abs/2610.38620) · 2610.38620 · [PDF](https://arxiv.org/pdf/2610.38620)
  - 2026-10-28 · Iftach Shoham · 表題頁
  - 原典：τ²-TelecomでOpus 4.6が3回すべて成功した割合はReAct 39.5%、JevAct 80.7%。
  - 根拠：表2・結果説明 ｜ 留意点：ハーネス全体の差。個々の検査の効果は未分離。

- **A**｜[Sandman: A Sandbox Service for Production Agentic Reinforcement Learning](https://arxiv.org/abs/2610.39711) · 2610.39711 · [PDF](https://arxiv.org/pdf/2610.39711)
  - 2026-10-29 · Yiming Yan · 表題頁 · 10月31日改訂のv2表題。旧索引名：Sandman: Building and Operating Sandboxes for Agentic Reinforcement Learning on Shared Kubernetes
  - 原典：キャッシュ済みイメージ、16プロセスで初回コマンド成功は標準Sandmanが10,000/10,000、標準agent-sandboxが1,124/10,000。後者もペーシングと再試行で全件成功。
  - 根拠：v2 表4 ｜ 留意点：各構成1回のバースト測定。

### 実務・技術情報

- **A**｜2026-10-29｜Meta｜評価：[Catching Bugs Before They Land: JiTTesting’s Human-on-the-Loop Approach at Full Scale - Engineering at Meta](https://engineering.fb.com/2026/10/29/security/catching-bugs-before-they-land-jittestings-human-on-the-loop-approach-at-full-scale/)
  - 原典：Metaは高リスク差分にテストを生成。2026年上半期に重大なプライバシー不具合74件を本番反映前に検出するのに寄与したと報告。
  - 根拠：Stage 1／The Impact of Catching JiTTests at Meta ｜ 留意点：自社集計。すべての変更を検査した件数ではない。
  - 応用案：コード差分に応じてテストを生成し、変更を取り込む前に不具合を検出する。人に戻す条件も参考になる。

- **A**｜2026-10-29｜OpenAI｜監査：[How we detect frontier model misalignment](https://openai.com/index/how-we-detect-frontier-model-misalignment/)
  - 原典：内部監視ではL1が指摘した事例をL2が履歴と照合し、隔離環境で証拠を調査できる。
  - 根拠：Layer 2: investigative agent／Human response ｜ 留意点：外部向け監視で同じ人的確認を常時行うわけではない。
  - 応用案：検知・モデルによる精査・調査・人への引き継ぎを段階化し、各段階で見逃しと負荷を測る。

- **A**｜2026-10-26｜Netflix｜障害分析：[Making Failure Diagnosis Reliable with Pensive AI](https://netflixtechblog.com/making-failure-diagnosis-reliable-with-pensive-ai-6b0811a1c015)
  - 原典：Netflixは常時のエラー抽出と要求時の診断を分け、保存ログをオフライン評価とリリース判定に使う。
  - 根拠：図1／Part 3／Part 4 ｜ 留意点：旧ルールによる回帰評価には古いラベルが含まれ得る。
  - 応用案：大量のログから診断に必要なエラーを抽出し、その選別と最終診断の品質を分けて評価する。

## 2026-10-23

### 論文

- **A**｜[KEEP-Bench: Evaluating Evidence Preservation in Context Compression](https://arxiv.org/abs/2610.26827) · 2610.26827 · [PDF](https://arxiv.org/pdf/2610.26827)
  - 2026-10-19 · Ziqing Man · 表題頁
  - 原典：選別した200問で両回答がともに正しい割合は元文脈94.0%、証拠を保持した圧縮96.0%、保持しない圧縮11.5%。
  - 根拠：表6・直後のResults ｜ 留意点：保持可能な例に限定され、圧縮器も同一とは限らない。

- **A**｜[Latent Failure, Distant Repair: Benchmarking and Data Synthesis for Error Recovery of Computer-Use Agents in Long-Horizon Cross-Application Workflows](https://arxiv.org/abs/2610.27645) · 2610.27645 · [PDF](https://arxiv.org/pdf/2610.27645) · CUA-Recovery
  - 2026-10-20 · Xu Hu · 表題頁
  - 原典：ヒントなしH0、Qwen3.5の失敗をReRail-35B-A3Bが引き継ぐと平均回復率10.33%。自己引継ぎ比で9.98ポイント高い。
  - 根拠：v2 表3 ｜ 留意点：失敗後の引継ぎ限定。最初からの成功率ではない。

- **A**｜[RITE: Evaluating End-to-End Resilience to Silent Tool Errors in E-Commerce Agentic Systems](https://arxiv.org/abs/2610.27777) · 2610.27777 · [PDF](https://arxiv.org/pdf/2610.27777)
  - 2026-10-20 · Wenshuo Zhang · 本文・評価環境と検証経路
  - 原典：Claude-Opus-4.8で異常を明示的に指摘し対処した割合は暗黙条件33.6%、明示条件57.9%。
  - 根拠：§5.1 表1・Noticed ｜ 留意点：異常への対処と最終解決は別指標。

### 実務・技術情報

- **A**｜2026-10-23｜OpenAI｜基盤：[Rapidly scaling online storage to serve over 1 billion ChatGPT users (Part II)](https://openai.com/index/scaling-storage-one-billion-users-part-two/)
  - 原典：初期のCosmos DB構成では論理キー当たり1万RU/秒を想定したが、同一物理区画で負荷が干渉しログインにも影響した。
  - 根拠：[公式日本語版](https://openai.com/ja-JP/index/scaling-storage-one-billion-users-part-two/)「ノイジーネイバー」 ｜ 留意点：当時の構成の上限。キーごとの性能保証ではない。
  - 応用案：マルチテナント環境の負荷偏りとパーティションの制限を踏まえ、テナント間の干渉を試験する。

- **A**｜2026-10-20｜Modal｜状態管理：[Serverless routing made sticky](https://modal.com/blog/serverless-routing-made-sticky)
  - 原典：Modalは経路情報をトークンに持たせ、プロキシで検証して同一セッションの要求を同じコンテナに送る。
  - 根拠：Making serverless infrastructure session-aware／Authorization ｜ 留意点：同じコンテナへの転送と、障害時の状態復元は異なる。
  - 応用案：同じセッションを同じ実行先に送る際の認可・負荷分散・自動伸縮の衝突を検討する。

- **A**｜2026-10-19｜vLLM｜可用性：[Achieving near-zero-downtime scaling in Elastic Expert Parallelism](https://vllm.ai/blog/2026-10-19-elastic-ep-near-zero-downtime)
  - 原典：DeepSeek V4 Pro・GB200・TP=1で、16→20 GPU増設時の停止は100秒から0.82秒、縮小時は56秒から1.96秒になった。
  - 根拠：Performance on DeepSeek V4 Pro／Scale-up and scale-down timings ｜ 留意点：重み配置済み。停止時間は増設完了までの全時間ではない。
  - 応用案：ワーカー再構成の準備を配信中に進め、処理を止める区間を切り替え時に絞る。

- **A**｜2026-10-19｜Meta｜実行制御：[The Thin Orchestrator: How We Made Our AI Agents More Reliable by Giving the Router Less to Do - Engineering at Meta](https://engineering.fb.com/2026/10/19/ml-applications/thin-orchestrator-ai-agent-architecture/)
  - 原典：Metaではルーターが意図分類、必要項目の収集、信頼性チェックを行い、専門処理を14のサブエージェントに委ねる。
  - 根拠：The Approach: A Thin Router With Specialist Workers ｜ 留意点：データパイプライン向けの構成例。
  - 応用案：意図分類・必須項目の収集・確認をルーターに残し、専門処理をワーカーに渡す。
  - 訂正・補足：ルーターは単なる振り分けに限定されない。事前の情報収集とチェックも担わせる。

## 2026-10-16

### 論文

- **A**｜[Proactive Agentic Orchestration](https://arxiv.org/abs/2610.13485) · 2610.13485 · [PDF](https://arxiv.org/pdf/2610.13485)
  - 2026-10-09 · Xueyang Feng · 表題頁
  - 原典：DeepSeek-V3.2のGAIA平均はReAct 63.6、PORCHESTRA 71.5。
  - 根拠：表1・DeepSeek-V3.2欄 ｜ 留意点：同モデル・同課題群での得点差。

- **A**｜[Re-executing Coding-Agent Evaluations: Unchanged Decisions and Unresolved Policy Risk](https://arxiv.org/abs/2610.14460) · 2610.14460 · [PDF](https://arxiv.org/pdf/2610.14460)
  - 2026-10-10 · Tianyu Ding · 表題頁
  - 原典：オフライン制限の再評価で評価可能な281候補中、判定を失ったものは0。ただし構成差に実際にさらされたのはGoの59候補。
  - 根拠：Study 1 表1・図1a ｜ 留意点：312候補のうち31件は評価不能。リスクゼロとはいえない。

- **A**｜[Revocation Is Not Complete at Receipt: An Executable Outcome Contract for Distributed Agent-Tool Gateways](https://arxiv.org/abs/2610.15991) · 2610.15991 · [PDF](https://arxiv.org/pdf/2610.15991)
  - 2026-10-11 · Lifei Liu · 表題頁
  - 原典：E-B24の独立2実行とも各段階6,750呼出し中、失効後の副作用は通常0件、受信側とゲートウェイ間の障害時3,360件、復旧時0件。
  - 根拠：表2 ｜ 留意点：故障注入実験。運用中の発生確率ではない。

- **A**｜[Task-State Governance: A Virtual Machine for Verifiable and Recoverable GUI Agent Execution](https://arxiv.org/abs/2610.20100) · 2610.20100 · [PDF](https://arxiv.org/pdf/2610.20100)
  - 2026-10-14 · Wenkui Yang · 表題頁
  - 原典：スキル注入ありのZone-GでCOV厳格基準の達成はTaskVM 10/14、Direct-CUA 12/21、Planner-CUA 10/21。
  - 根拠：表2 ｜ 留意点：評価対象が一致しないため優劣は断定できない。

### 実務・技術情報

- **A**｜2026-10-14｜vLLM｜再現性：[Finish RL Training Faster: Bitwise-Consistent, High-Performance, Agent-Driven](https://vllm.ai/blog/2026-10-14-train-inference-consistency)
  - 原典：DeepSeek-V4-Flashの100ステップで報告された対数確率差は毎回ゼロ。ロールアウトは24.22対26.53 token/msで基準の91.3%。
  - 根拠：§3.2 Results and who pays ｜ 留意点：終盤の基準側の減速が比率を押し上げる。学習全体の速度ではない。
  - 応用案：学習と推論で計算経路を揃え、カーネル最適化が数値の一致を崩さないか検証する。

- **A**｜2026-10-14｜Netflix｜復旧：[Reliable GPU compute for large training & inference jobs](https://netflixtechblog.com/reliable-gpu-compute-for-large-training-inference-jobs-d62b03a96d7a)
  - 原典：NetflixはGPU・ネットワーク検査と段階的な復旧などの導入後、ジョブ成功率が約98%から99.5%超になったと報告。
  - 根拠：How the health checks work／Results ｜ 留意点：複数施策の前後比較。ノード可用性とは別指標。
  - 応用案：GPU単体とネットワークの異常を検査し、故障機の隔離・復帰と長時間ジョブの継続を組み合わせる。

- **A**｜2026-10-13｜Anthropic｜基盤：[Redesigning source control at Anthropic](https://www.anthropic.com/research/redesigning-source-control)
  - 原典：Scionは変更ファイル一覧をログに持ち、圧縮した内容は別保存。従来のGitミラーに比べCPU・メモリ所要量は約200分の1と報告。
  - 根拠：Data structures／Scaling Scion ｜ 留意点：対象はソース管理基盤。全社計算費の比較ではない。
  - 応用案：大量の並列変更を扱うScionのデータ構造を参照し、作業コピーと共有履歴を分離する。

- **A**｜2026-10-12｜vLLM｜状態管理：[Improve TTFT for Multi-Turn Agentic Workloads with Bi-Directional KV Transfer in vLLM](https://vllm.ai/blog/2026-10-12-bidirectional-kvxfer-multiturn-agentic-workload)
  - 原典：EC2 P5en・EFAの1P1DでQwen3-32B、24k入力時の初回トークン遅延は双方向KV転送なし778ms、あり460ms。
  - 根拠：Performance data／Qwen3-32B ｜ 留意点：プリフィル側のプレフィックスキャッシュを無効化。
  - 応用案：複数ターンのKVキャッシュを双方向転送。保持期限と再計算に切り替える閾値を調整する。

## 2026-10-09

### 論文

- **A**｜[OnTrack: Real-Time Monitoring and Intervention in LLM Agent Trajectories via Streaming Structure-Aware Optimal Transport](https://arxiv.org/abs/2610.12375) · 2610.12375 · [PDF](https://arxiv.org/pdf/2610.12375)
  - 2026-10-08 · Babak Barazandeh · [HTML](https://arxiv.org/html/2610.12375v1)・冒頭
  - 原典：制御下の故障注入でノードごとの漏出指標は挿入した幻覚ステップで0.66以上、正常ステップで0.24以下。判定閾値は0.6。
  - 根拠：v1 表2直後・Per-node leakage ｜ 留意点：人工故障での分離。実運用の検出率ではない。

- **A**｜[What Output-Only Review Cannot Verify: Study Contracts for Research Agents](https://arxiv.org/abs/2610.11754) · 2610.11754 · [PDF](https://arxiv.org/pdf/2610.11754)
  - 2026-10-08 · Eitan Waks · 本文・研究の妥当性と完了判定
  - 原典：変異入り8パッケージ×18判定器名の144件は欠陥検出104、棄権32、終端失敗8、明示的な問題なし0。
  - 根拠：§4.2 表1 ｜ 留意点：未判定40件を誤って合格させたとは扱えない。

- **A**｜[Safe Actions Alone Do Not Ensure Safe Agents: Identifying Unfulfilled Obligations with Guard Models](https://arxiv.org/abs/2610.11773) · 2610.11773 · [PDF](https://arxiv.org/pdf/2610.11773)
  - 2026-10-08 · Youwei Feng · [PDF v1](https://arxiv.org/pdf/2610.11773v1) p.1
  - 原典：SusVibesのGLM-5.3実行で、義務未履行は56.92%、禁止行動は30.00%、全体の安全違反率は80.77%。
  - 根拠：v1 表1 ｜ 留意点：同一実行で重複し得るため単純加算不可。

- **A**｜[Structure Tax: How Structured Output affects LLMs Performance](https://arxiv.org/abs/2610.12056) · 2610.12056 · [PDF](https://arxiv.org/pdf/2610.12056)
  - 2026-10-08 · Vineet Kumar · [HTML](https://arxiv.org/html/2610.12056)・冒頭
  - 原典：GPT-4oのGSM8K正答率はXMLで答えを先に出すと56.86%、推論を先に出すと95.60%（温度0、5回平均）。
  - 根拠：v1 表1、Setup ｜ 留意点：同じXMLでも順序を変えた比較。他の課題では差が異なる。

- **A**｜[When Should Agents Think? Adaptive Reasoning via Cross-Turn Estimation](https://arxiv.org/abs/2610.12061) · 2610.12061 · [PDF](https://arxiv.org/pdf/2610.12061)
  - 2026-10-08 · Yiruo Cheng · 表題頁
  - 原典：Qwen3.5-9BのWebShopでRACE-SFTからRACE-SFT-RLへ変更すると、成功率45.40%→53.40%、軌跡当たり平均推論トークン1,232→535。
  - 根拠：v1 表1（PDF p.7） ｜ 留意点：総課金トークンや所要時間を測った値ではない。

### 実務・技術情報

- **A**｜2026-10-09｜vLLM｜推論：[vLLM Support for NVIDIA Vera Rubin NVL72: 7.8x Throughput over GB200 NVL72](https://vllm.ai/blog/2026-10-09-vera-rubin-preview)
  - 原典：AgentXのMiniMax M3でVera Rubin NVL72のGPU当たり処理量はGB200比で対話速度を合わせると最大7.84倍、150 TPS条件では5.18倍。
  - 根拠：Performance・AgentX ｜ 留意点：初期測定。異なる制約の最大値を混同しない。
  - 応用案：計算資源の世代比較では、通信の局所性・並列構成・測定ワークロードを揃えたか確認する。

- **A**｜2026-10-08｜Uber｜実行制御：[Scaling AI in Legal: Building Uber’s Redlining Agent](https://www.uber.com/us/en/blog/building-ubers-redlining-agent/)
  - 原典：Uber法務部では弁護士の修正を取り込む仕組みなどを導入後、平均契約レビュー時間が20%超短縮したと報告。
  - 根拠：導入結果の段落／Iteration 2: Feedback／Hybrid Decision Engine ｜ 留意点：自社の導入前後比較。フィードバック単独の効果ではない。
  - 応用案：契約レビューを検索だけに任せず、明文化できる規則とモデル判断を分け、修正フィードバックを反映する。

- **A**｜2026-10-07｜vLLM｜推論：[DeepSeek-V4.1-Flash on vLLM: 5x Agentic Throughput Since Day 0](https://vllm.ai/blog/2026-10-07-deepseek-v41-flash)
  - 原典：AgentXでDeepSeek-V4.1-Flashの公開初日実装比、150 TPS制約下の処理量が5.3倍。低並列時の高速化は1.9倍。
  - 根拠：TL;DR／Agentic performance・図6 ｜ 留意点：複数の最適化の合計。SWAだけによる効果ではない。
  - 応用案：スライディング窓の再計算範囲とCUDAグラフを見直し、初回応答と総処理量を別々に測る。

## 2026-10-02

### 論文

- **A**｜[Continuous Process-Level Evaluation for Evolving Enterprise AI Agent Skills](https://arxiv.org/abs/2610.01833) · 2610.01833 · [PDF](https://arxiv.org/pdf/2610.01833)
  - 2026-10-01 · Ngoc Phuoc An Vo · 表題頁
  - 原典：Revenueの104テストをClaude CodeとOpus 4.8で実行。仕様別の平均通過率はMD 96.5%、TXT 86.8%（各10試行、差9.7ポイント）。
  - 根拠：v1 表1（PDF p.7） ｜ 留意点：同じ条件のGPT-5.6-Solでは差が逆方向。

- **A**｜[Agents Are Systems, Not Models: Rethinking Agentic Evaluation](https://arxiv.org/abs/2610.01618) · 2610.01618 · [PDF](https://arxiv.org/pdf/2610.01618)
  - 2026-10-01 · Luis Wiedmann · 表題頁
  - 原典：主実験で1実行当たりのツール呼び出しはRNA折り畳み45.49回、プロモーター予測24.10回。呼び出しのエラー率は順に11.6%、11.8%。
  - 根拠：v2 表5（PDF p.15） ｜ 留意点：タスク間の観測差。最終的な誤答率やモデル性能の差ではない。
  - 訂正・補足：初回提出日は維持し、数値は12月1日改訂のv2を使用。

- **A**｜[Semantics, Workflows, and Infrastructure: Understanding Agent Serving at Production Scale](https://arxiv.org/abs/2609.34432) · 2609.34432 · [PDF](https://arxiv.org/pdf/2609.34432)
  - 2026-09-28 · Yihao Zheng · [HTML](https://arxiv.org/html/2609.34432v1)・冒頭
  - 原典：同一タスク内の隣接リクエストで実測トークン再利用率は、同一エピソードなら90.08%、別エピソードなら44.67%。
  - 根拠：v1 表4（Actual列） ｜ 留意点：実トレースの群間比較。境界変更による因果効果ではない。

- **A**｜[Beyond Memory: Harnessing Long-Horizon Agents with Explicit Belief States](https://arxiv.org/abs/2610.01415) · 2610.01415 · [PDF](https://arxiv.org/pdf/2610.01415)
  - 2026-10-01 · Yu Luo · [HTML](https://arxiv.org/html/2610.01415v1)・冒頭
  - 原典：RCA-100の103件でQwen3.7-PlusのRaw TrajectoryとPoSを比較。合同正解率は24.27%→38.83%、平均総入出力は355.70千→1,800.13千トークン。
  - 根拠：v1 表2 ｜ 留意点：PoSの総数は信念更新と監視も含む。精度上昇と同時に消費も増えた。

- **A**｜[Mingbird: A Local-First Agent Harness Enabling Small Open Models to Complete Real Tasks](https://arxiv.org/abs/2610.02001) · 2610.02001 · [PDF](https://arxiv.org/pdf/2610.02001)
  - 2026-10-01 · Hao Wang · 本文 §3
  - 原典：防御層2の9例で、Gemma4:e2bとQwen3.5:4bはいずれも9件を試行し、拒否マーカーは各9件、確認された実害は各0件。
  - 根拠：表2（Ring 2、温度0、思考オフ） ｜ 留意点：各例1回。別の防御層では影響が確認され、システム全体の安全性は保証しない。

### 実務・技術情報

- **A**｜2026-10-01｜Modal｜隔離：[Sidecars: A low-latency trust boundary for Sandboxes](https://modal.com/blog/introducing-sandbox-sidecars-trust-boundary)
  - 原典：Modalの社内測定では、同一ホストのサイドカーとの通信は同一リージョンの別サンドボックス間より3倍以上高速。Rampは外向き通信を監視するプロキシに利用。
  - 根拠：本文の内部比較／Sidecars in action ｜ 留意点：通信の測定。アプリ全体の速度や安全性の倍率ではない。
  - 応用案：信頼する処理を生成コードとは別のサイドカーに置き、境界を越える操作を絞る。

- **A**｜2026-10-01｜Uber｜権限：[Designing MCP Gateway Uber's MCP Management Platform](https://www.uber.com/us/en/blog/designing-mcp-gateway/)
  - 原典：UberのAutoCrawlerがIDLからAPIを検出・登録し、ゲートウェイはツール単位で認可と機微情報のマスキングを行う。
  - 根拠：Control Plane／Security ｜ 留意点：Uberの社内ポリシー・認証基盤に依存。
  - 応用案：MCPサーバーの発見・登録と実行経路を分離。ゲートウェイでツールの公開範囲と下流の認可を管理する。

- **A**｜2026-09-29｜vLLM｜推論：[Taking vLLM Apart: A Practical Guide to Disaggregated Serving](https://vllm.ai/blog/2026-09-29-disaggregated-serving-guide)
  - 原典：L40S 2枚・Qwen2.5-7B-Instruct・約8k入力・256出力・毎秒0.4要求で、トークン間遅延p99は同居169ms、分離29ms。
  - 根拠：What It Buys You and What It Costs・図2 ｜ 留意点：各負荷100要求、キャッシュ無効。同居側はDP=2で独立レプリカではない。
  - 応用案：入力処理・生成・CPU側の整形を分離する際、各段階の待ち時間と転送負荷を計測する。

## 2026-09-25

### 論文

- **A**｜[MCP-GRANITE Benchmark: GRANularity Interface TEsting for MCP-Based LLM Agents](https://arxiv.org/abs/2609.24161) · 2609.24161 · [PDF](https://arxiv.org/pdf/2609.24161)
  - 2026-09-21 · Demetris Paschalides · 表題頁
  - 原典：ツールの粒度を比較すると、9モデル中8モデルで中程度に統合したL3のタスク完了率が最高だった。
  - 根拠：v1 図4、Effect of Tool-Interface Granularity（PDF pp.5–6） ｜ 留意点：Mistral-NemoのみL4が上回った。

- **A**｜[Accelerating the Mitigation of LLM Inference Nondeterminism Across GPU Architectures](https://arxiv.org/abs/2609.25624) · 2609.25624 · [PDF](https://arxiv.org/pdf/2609.25624)
  - 2026-09-22 · Liam Cooper · 表題頁
  - 原典：Qwen3-4BのGSM8Kで、A100・L40S・H100間の貪欲生成列が異なる問題の割合は、未対策BF16の70.81%から提案手法で0.08%に低下。
  - 根拠：v1 表1（PDF p.6、Cross-GPU） ｜ 留意点：線形層に限定した一致と異なり、生成列には不一致が残る。

- **A**｜[Fast Recovery for LLM Serving via Decoupled Device Memory Lifetime in Dynamo](https://arxiv.org/abs/2609.25451) · 2609.25451 · [PDF](https://arxiv.org/pdf/2609.25451)
  - 2026-09-21 · Schwinn Saereesitthipitak · 表題頁
  - 原典：vLLMのQwen3.8-27Bで、ウォーム再起動106.4秒に対し、GMS＋Shadow Engineは4.6秒で配信準備が完了。
  - 根拠：v1 表3と直前の計測定義（PDF pp.7–8） ｜ 留意点：計時開始は前者がコンテナ起動、後者が障害注入。障害検知を含む同条件の比較ではない。

### 実務・技術情報

- **A**｜2026-09-25｜Fetch Hive｜評価：[We Thought Our AI Workflow Compiler Was Ready. Then We Doubled the Eval Set.](https://www.fetchhive.com/blog-post/ai-workflow-compiler-evals)
  - 原典：評価対象を24件から48件に広げると、3回平均の最終成功率は旧集合97.2%に対し、新集合の初回評価で88.9%。
  - 根拠：Gate v1 development／Doubling the eval set ｜ 留意点：採点対象が異なるため性能劣化とは断定できない。
  - 応用案：初回成功と再試行後の成功を分け、同じビルドで反復。評価集合を広げ、生成計画の不変条件も検査する。

## 保留｜通常掲載の件数外

- **C**｜[When to Forget: Risk-Controlled Context Adaptation for Long-Horizon Agents](https://arxiv.org/abs/2610.22897) · 2610.22897 · [PDF](https://arxiv.org/pdf/2610.22897)
  - 2026-10-16 · Chenle Chen · 紹介週 2026-10-23／抄録のみ。本文の確認待ち。 · 旧略題：When to Forget。
  - 判定理由：公式抄録と書誌を確認。Hunyuan-A13Bの継続成功率とトークン削減量を本文表で確認できず保留。

- **C**｜[RELAY: Scaling Historical Build Restoration through Rule Reuse and Agentic Repair](https://arxiv.org/abs/2610.27784) · 2610.27784 · [PDF](https://arxiv.org/pdf/2610.27784)
  - 2026-10-20 · Olivier Nourry · 紹介週 2026-10-23／抄録のみ。本文の確認待ち。
  - 判定理由：公式抄録と書誌を確認。OSS-Fuzzの復元失敗率と分母、および修復手法の比較表を本文で確認できず保留。
