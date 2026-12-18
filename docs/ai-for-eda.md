# AI for EDA

Where machine learning meets chip design. This category covers LLM-driven assistants, ML-trained models, datasets, and runnable open systems.

## Open / Runnable Systems

- **[Vibe-IC](https://github.com/vibeic/vibe-ic)** — AI-native IC design plugin + MCP-EDA server bundling 25+ MCP-wrapped EDA tools, structural-RTL audits, and an end-to-end Phase 1 → Phase 3 flow.
  `License: Apache-2.0` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-wrapped-brightgreen) **[Author project]**
- **[AutoChip](https://github.com/shailja-thakur/AutoChip)** — Iterative LLM-driven Verilog generation that feeds compiler + simulator errors back to the model until the module compiles and passes the testbench.
  `License: Apache-2.0` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted*
- **[RTL-Coder](https://github.com/hkust-zhiyao/RTL-Coder)** — Open 7B-class LLM + 27K instruction-Verilog dataset that beats GPT-3.5 on RTLLM / VerilogEval; ships training scripts, models (DeepSeek/Mistral variants on HF), and inference harness.
  `License: Open-source (see repo)` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted*
- **[OriGen](https://github.com/pku-liang/OriGen)** — DeepSeek-Coder-7B LoRA fine-tune for Verilog with code-to-code augmentation and a self-reflection loop that surpasses GPT-4-Turbo pass@1 on VerilogEval-Human; sibling OriGen_Fix targets syntax repair.
  `License: Open-source (see repo)` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted*
- **[CodeV](https://github.com/IPRC-DIP/CodeV)** — Instruction-tuned Verilog LLM family (DeepSeek-Coder / CodeLlama / Qwen bases) trained via multi-level summarization with full training + eval scripts open.
  `License: MIT` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted*
- **[SiliconCompiler](https://github.com/siliconcompiler/siliconcompiler)** — Python-driven modular "make for silicon" build system targeting both ASIC and FPGA, with hooks for ML-driven flow exploration over open + commercial tools.
  `License: Apache-2.0` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted*
- **[OpenROAD](https://github.com/The-OpenROAD-Project/OpenROAD)** — Open RTL-to-GDSII engine (synth → FP → CTS → routing → finishing) with documented ML hook points; powers 600+ silicon tapeouts.
  `License: BSD-3-Clause` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted*
- **[OpenLane2](https://github.com/chipfoundry/openlane2)** — Modular Python rewrite of OpenLane: composable ASIC flow library on top of OpenROAD / Yosys / Magic, designed for ML / LLM-driven flow orchestration.
  `License: Apache-2.0` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted*
- **[ALADDIN](https://github.com/harvard-acc/ALADDIN)** — Pre-RTL power/performance/area simulator for fixed-function accelerators (with gem5 integration), useful as a training oracle for ML-PPA predictors.
  `License: Open-source (see repo)` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted*
- **[OpenROAD-Assistant](https://github.com/OpenROAD-Assistant/OpenROAD-Assistant)** — Fine-tuned LLM chatbot for OpenROAD physical design with separate QA and TCL-script adapters, RAG databases, and pre-trained models published on Hugging Face.
  `License: BSD-3-Clause` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[RTLFixer](https://github.com/NVlabs/RTLFixer)** — NVIDIA's runnable RAG + ReAct agent that auto-repairs syntax errors in LLM-generated Verilog (code release for the RTLFixer paper).
  `License: MIT` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[chipagent](https://github.com/samirliu/chipagent)** — EDA tool-wrapper agent toolkit for AI-assisted chip design that orchestrates SiliconCompiler, Verilator, and cocotb behind an agent interface.
  `License: Apache-2.0` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[VerilogCoder](https://github.com/NVlabs/VerilogCoder)** — NVIDIA's autonomous agent that writes and verifies Verilog using a task-graph planner and abstract-syntax-tree-based waveform-tracing tools.
  `License: Apache-2.0` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[ORAssistant](https://github.com/The-OpenROAD-Project/ORAssistant)** — Retrieval-augmented multi-agent chat assistant grounded in OpenROAD / ORFS docs and GitHub that answers tool-usage and flow questions, with a deployable front end and evaluation harness.
  `License: GPL-3.0` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[Timeloop](https://github.com/NVlabs/timeloop)** — NVIDIA's modeling, mapping, and code-generation infrastructure for tensor-algebra accelerators that evaluates performance, energy, and area across dataflows and memory hierarchies, paired with the Accelergy energy estimator.
  `License: BSD-3-Clause` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[Accelergy](https://github.com/Accelergy-Project/accelergy)** — Energy and area estimation infrastructure for hardware accelerators that plugs into Timeloop to score the cost of dataflows and memory hierarchies.
  `License: MIT` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[VGen (VeriGen)](https://github.com/shailja-thakur/VGen)** — Fine-tuning and evaluation code from the VeriGen study, training and benchmarking large language models (fine-tuned CodeGen) for automated Verilog RTL generation.
  `License: Apache-2.0` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[OpenROAD-MCP](https://github.com/The-OpenROAD-Project/OpenROAD-MCP)** — Model Context Protocol server from the OpenROAD project that exposes OpenROAD physical-design flows to LLM agents.
  `License: BSD-3-Clause` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[SemiKong](https://github.com/aitomatic/semikong)** — Semiconductor-domain open language model plus an ontology and knowledge graph covering design, fabrication, test and packaging.
  `License: MIT` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[SILICONPILOT](https://github.com/nazeeh111/SILICONPILOT)** - Compile small neural classifiers into fixed-point Verilog with recorded Lattice ECP5 FPGA synthesis results.QQNLQQ  `License: Apache-2.0` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted, wrap this in mcp-eda-server*QQNLQQ- **[DRiLLS](https://github.com/scale-lab/DRiLLS)** — Reinforcement-learning agent that searches ABC optimization-command sequences to reduce area under a delay constraint (ASP-DAC'20).
  `License: BSD-3-Clause` | `Last commit: 2023` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted*
- **[Gamora](https://github.com/Yu-Maryland/Gamora)** — Graph-neural-network framework for symbolic reasoning over large-scale Boolean networks, trained to label adder structures in gate-level And-Inverter Graphs (DAC'23).
  `License: MIT` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted*
- **[ArchGym](https://github.com/srivatsankrishnan/oss-arch-gym)** — OpenAI Gym interface for ML-driven architecture design-space exploration, pairing five search algorithms (ACO, GA, Bayesian optimization, RL, random walk) with simulator environments built on DRAMSys, Timeloop, FARSI, and Maestro.
  `License: Apache-2.0` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[AiEDA](https://github.com/OSCC-Project/AiEDA)** — AI-native EDA library that orchestrates iEDA-backed design flows and extracts vectorized design data (RTL-to-vector-to-GDS) through standardized Python APIs, for building AI-EDA task baselines.
  `License: MulanPSL-2.0` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[FASoC Datasheet Scrubber](https://github.com/idea-fasoc/datasheet-scrubber)** — Utility that mines large sets of PDF datasheets with neural-network table and text extraction to build a searchable database of commercial off-the-shelf IP for SoC assembly.
  `License: MIT` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[SmoothE](https://github.com/cornell-zhang/SmoothE)** — GPU-accelerated e-graph extraction that relaxes the discrete extraction problem into a continuous one and minimizes the expected cost by gradient descent, from the ASPLOS 2025 paper.
  `License: Apache-2.0` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[RTL-Timer](https://github.com/hkust-zhiyao/RTL-Timer)** — Machine-learning model that annotates post-synthesis timing slack directly onto RTL signals, giving fine-grained timing feedback before synthesis is run.
  `License: BSD-3-Clause` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[HOGA](https://github.com/cornell-zhang/HOGA)** — Hop-wise graph attention model for learning on circuits that replaces message passing with gated attention over precomputed hop features, removing graph dependencies during training (arXiv:2403.01317).
  `License: BSD-3-Clause` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[ORFS-Agent](https://github.com/ABKGroup/ORFS-Agent)** — LLM-based iterative optimization agent that tunes OpenROAD-flow-scripts parameters by reading flow logs and design metrics, as an alternative to a fixed Bayesian-optimization loop.
  `License: BSD-3-Clause` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[UCAgent](https://github.com/XS-MLVP/UCAgent)** — LLM-based agent for automated unit-test verification of chip designs that analyzes the DUT, generates and runs test cases, and reports functional and code coverage.
  `License: Apache-2.0` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[OpenROAD Agent](https://github.com/OpenROAD-Assistant/OpenROAD-Agent)** — Qwen2.5-Coder-based agent trained with supervised and reinforcement learning that generates and executes Python inside OpenROAD, refining scripts from tool feedback.
  `License: BSD-3-Clause` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[CHIA](https://github.com/ucb-bar/chia)** — UC Berkeley framework that expresses hardware/software co-design workflows as graphs and runs them on a distributed runtime, so AI agents can drive existing EDA tools inside a reproducible flow.
  `License: BSD-3-Clause` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[HAgent](https://github.com/masc-ucsc/hagent)** — LLM-based hardware agent framework from UC Santa Cruz that connects language models to hardware design tools for code generation, verification, debugging, and synthesis through Docker builds and YAML-described pipelines.
  `License: BSD-3-Clause` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[ReasoningV](https://github.com/BUAA-CLab/ReasoningV)** — Verilog code-generation model (ReasoningV-7B) and companion dataset of functionally verified Verilog samples with reasoning paths, using an adaptive hybrid reasoning strategy that adjusts reasoning depth to problem complexity; weights and data are published on Hugging Face and ModelScope (arXiv:2504.14560).
  `License: Apache-2.0` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[MAGE](https://github.com/stable-lab/MAGE)** — Multi-agent LLM engine for automated RTL code generation that samples and debugs RTL candidates with iterative simulation feedback, supporting OpenAI and Anthropic model back ends (arXiv:2412.07822).
  `License: MIT` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[AutoBench](https://github.com/AutoBench/AutoBench)** — LLM-based testbench generator that produces a hybrid self-checking testbench from a description of the design under test and scores it through a multi-stage evaluation framework, with an HDLBits-derived dataset (MLCAD 2024).
  `License: MIT` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[CorrectBench](https://github.com/AutoBench/CorrectBench)** — Successor to AutoBench that adds self-validation and self-correction to LLM-generated testbenches, raising the pass ratio of generated testbenches over the original framework (DATE 2025).
  `License: MIT` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[c2hlsc](https://github.com/Lucaz97/c2hlsc)** — Framework that uses LLMs to refactor plain C code into synthesizable C for high-level synthesis, driving Catapult HLS to check the result and optimize for area or latency.
  `License: GPL-3.0` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[AnalogGenie](https://github.com/xz-group/AnalogGenie)** — Generative engine for automatic discovery of analog circuit topologies that represents each circuit as an Eulerian circuit and uses a decoder-only transformer to predict the next device pin, with a processed topology dataset and model checkpoint on Hugging Face (ICLR 2025).
  `License: MIT` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[ACE-RTL](https://github.com/NVlabs/ACE-RTL)** — NVIDIA agentic system for RTL generation, verification, and iterative repair that coordinates Generator, Reflector, and Coordinator roles through a context-evolution workflow, released with agent skills and CVDP benchmark integration scripts.
  `License: Apache-2.0 / CC-BY-4.0 (docs)` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[AuDoPEDA](https://github.com/ABKGroup/AuDoPEDA)** — Public collateral for the ICCAD 2026 paper on automated quality-of-results improvement in OpenROAD with coding agents, holding the three OpenROAD diffs, their reconstruction scripts, the reported evaluation results, and Lean models of the headline contracts.
  `License: BSD-3-Clause` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[AnalogCoder](https://github.com/laiyao1/AnalogCoder)** — Official implementation of the AAAI 2025 paper on a training-free LLM agent that designs analog circuits by generating Python/SPICE code with simulation feedback.
  `License: MIT` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[DOSA](https://github.com/ucb-bar/dosa)** — Differentiable model-based one-loop design space exploration for DNN accelerators, with a learned model adapted to the Gemmini RTL implementation (MICRO 2023).
  `License: BSD-2-Clause` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[AccelForge](https://github.com/Accelergy-Project/accelforge)** — Python framework from the Accelergy project for modeling, designing, and exploring tensor-algebra accelerators; successor to the CiMLoop architecture models.
  `License: MIT` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[HWComponents](https://github.com/Accelergy-Project/hwcomponents)** — Library of area, energy, latency, and leakage-power models for hardware components used by Accelergy-based accelerator estimation flows.
  `License: MIT` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[ChipSeek](https://github.com/rong-hash/chipseek)** — Training code for ChipSeek (ACL 2026), which fine-tunes LLMs for Verilog generation with supervised cold-start data and EDA-feedback reinforcement learning.
  `License: Apache-2.0` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[EEsizer](https://github.com/eelab-dev/EEsizer)** — LLM-based agent that sizes transistors in analog/mixed-signal circuits from a SPICE netlist and natural-language specs, using ngspice in the loop.
  `License: MIT` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[ChipXplore](https://github.com/scale-lab/ChipXplore)** — LLM-based system for natural-language queries over PDK standard-cell data (LEF/Liberty) and placed-and-routed DEF design data (ICLAD 2025).
  `License: MIT` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[CorrectRTL](https://github.com/hkust-zhiyao/CorrectRTL)** — Agentic spec-to-RTL framework (ICCAD 2026) using instruction decomposition, RTL snippet retrieval, and SVA-guided self-correction, released with the ScaleBench benchmark.
  `License: MIT` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*

## LLM Benchmarks for RTL

- **[VerilogEval](https://github.com/NVlabs/verilog-eval)** — NVIDIA's HDLBits-derived benchmark (156 problems, code-completion + spec-to-RTL tracks) with iverilog-based functional scoring; V2 released 2024.
  `License: Open-source (see repo)` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted*
- **[RTLLM](https://github.com/hkust-zhiyao/RTLLM)** — 50-design natural-language → RTL benchmark across arithmetic / memory / control / misc, with reference RTL, testbenches, and "self-planning" prompt baselines.
  `License: MIT` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted*
- **[RTL-Repo](https://github.com/AUCOHL/RTL-Repo)** — AUC benchmark for evaluating LLMs on multi-file, project-scale Verilog generation rather than single-module toy problems.
  `License: Apache-2.0` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted*
- **[Verismith](https://github.com/ymherklotz/verismith)** — Random Verilog fuzzer that has found 11 confirmed bugs in Yosys, XST, Vivado, Quartus, and Icarus; usable as a robustness benchmark for LLM-generated RTL.
  `License: GPL-3.0` | `Last commit: 2023` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted*
- **[TuRTLe](https://github.com/HPAI-BSC/TuRTLe)** — Unified evaluation framework from Barcelona Supercomputing Center that scores LLMs across RTL generation, completion, and repair tasks by integrating VerilogEval, RTLLM, and other benchmarks.
  `License: Apache-2.0` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted*
- **[HSCO-Bench](https://github.com/B07901087/hsco_bench)** — SoC benchmark from the Columbia System Level Design group for evaluating LLM agents on hardware-software co-design, with driver scripts that extract FPGA-measured performance, resource area, and API cost per task.
  `License: CC-BY-4.0` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[FVEval](https://github.com/NVlabs/FVEval)** — NVIDIA benchmark for evaluating LLMs on hardware formal verification, covering natural-language-to-SystemVerilog-assertion generation and design-to-assertion tasks; the full flow drives a commercial formal tool.
  `License: Apache-2.0` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[RTL-BenchLS](https://github.com/hkust-zhiyao/RTL-BenchLS)** — Large-scale benchmark of 10,028 formally-verified Verilog designs with three self-supervised tasks — round-trip reasoning, masked-content reasoning, and repository-issue reasoning — all checked by sequential/logic equivalence rather than hand-written testbenches.
  `License: CC-BY-4.0 (data) / MIT (code)` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted*
- **[RealBench](https://github.com/IPRC-DIP/RealBench)** — Benchmark of complex, real-scenario IP design tasks at module and system level with multi-modal specifications and syntax, functional, and formal correctness verification for LLM-based RTL generation (arXiv 2507.16200).
  `License: MIT` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted*
- **[LLM4DV](https://github.com/ZixiBenZhang/ml4dv)** — Benchmarking framework that uses large language models to generate test stimuli for hardware design verification and measures coverage-bin hits on sample designs.
  `License: Apache-2.0` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[HWE-bench](https://github.com/pku-liang/hwe-bench)** — Benchmark of 417 real RTL bug-fix cases from ibex, CVA6, Caliptra, Rocket Chip, XiangShan, and OpenTitan for evaluating coding agents, each verified fail-to-pass in simulation.
  `License: Apache-2.0` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[ChipBench (zhongkaiyu)](https://github.com/zhongkaiyu/ChipBench)** — Evaluation framework for AI-aided chip design covering Verilog generation, Verilog debugging, and cross-language reference model generation tasks.
  `License: MIT` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[poRTLe](https://github.com/HPAI-BSC/poRTLe)** — Harness for running, tracking, and analyzing AI agents on RTL benchmarks such as CVDP and TuRTLe, with custom task generation and a results UI.
  `License: MIT` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[HLS-Eval](https://github.com/sharc-lab/hls-eval)** — Benchmark and evaluation framework for LLMs on high-level synthesis code generation and editing tasks, with natural-language specs, testbenches, and reference HLS designs.
  `License: AGPL-3.0` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[RTL-OPT](https://github.com/hkust-zhiyao/RTL-OPT)** — HKUST benchmark of 40 digital designs pairing suboptimal and expert-optimized RTL, with an evaluation flow that checks functional correctness and measures PPA improvement of LLM-optimized code.
  `License: MIT` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*

## Datasets

- **[MG-Verilog (HF)](https://huggingface.co/datasets/GaTech-EIC/MG-Verilog)** — Multi-grained Verilog instruction dataset pairing each code sample with line-by-line, block-level, and global descriptions (Pyramid-of-Thoughts).
  `License: MIT` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — dataset*
- **[MG-Verilog (code)](https://github.com/GaTech-EIC/MG-Verilog)** — Code release for the MG-Verilog data-generation + fine-tuning framework.
  `License: MIT` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — dataset*
- **[shailja/Verilog_GitHub (HF)](https://huggingface.co/datasets/shailja/Verilog_GitHub)** — 108K-row Verilog corpus mined from GitHub via BigQuery, used to train VeriGen.
  `License: BigCode OpenRAIL-M v1` | `Last commit: 2023` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — dataset*
- **[VeriGen-2B model](https://huggingface.co/shailja/fine-tuned-codegen-2B-Verilog)** — CodeGen-2B fine-tuned on Verilog_GitHub; the original VeriGen artefact from the 2022 NYU benchmarking paper.
  `License: BigCode OpenRAIL-M v1` | `Last commit: 2023` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — dataset*
- **[OpenABC-D](https://github.com/NYU-MLDA/OpenABC)** — 29-design × 1500-synthesis-sequence ML dataset of intermediate AIGs with area/delay/transformation labels in PyTorch format; targets QoR / GNN research.
  `License: BSD-3-Clause` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — dataset*
- **[CircuitNet](https://github.com/circuitnet/CircuitNet)** — Open EDA-ML dataset for congestion / DRC / IR-drop / net-delay prediction with feature extraction + GNN baselines (TCAD + ICLR companion papers).
  `License: BSD-3-Clause` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — dataset*
- **[EDA-Corpus](https://github.com/OpenROAD-Assistant/EDA-Corpus)** — Data corpus for EDA LLM research tailored to OpenROAD / ORFS: question-answer pairs and prompt-script pairs mined from OpenROAD issues, discussions, and docs (arXiv:2405.06676).
  `License: CC-BY-4.0` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — dataset*
- **[VerilogDB](https://arxiv.org/abs/2507.13369)** — 20,392-sample (751 MB) Verilog dataset built with an automated PostgreSQL-based collection and preprocessing pipeline for LLM RTL-generation training.
  `License: arXiv` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — dataset*
- **[hdl2v](https://arxiv.org/abs/2506.04544)** — Code-translation dataset that converts VHDL, Chisel, and PyMTL3 into Verilog to augment training data for LLM Verilog generation.
  `License: arXiv` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — dataset*
- **[AICircuit](https://github.com/AvestimehrResearchGroup/AICircuit)** — Multi-level dataset and benchmark for machine-learning-driven analog and RF circuit design, covering seven basic circuits and two wireless transceiver systems built from multiple blocks.
  `License: MIT` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[HLSFactory](https://github.com/sharc-lab/HLSFactory)** — Python framework for building high-level-synthesis datasets for machine learning, covering design-space sampling, HLS tool execution, and data aggregation across benchmark suites.
  `License: AGPL-3.0` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — dataset*
- **[ArchPower](https://github.com/hkust-zhiyao/ArchPower)** — Open dataset for architecture-level CPU power modeling: 200 samples from 25 CPU configurations across 8 workloads, each with over 100 architectural features and component-wise simulated power labels.
  `License: MIT` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — dataset*
- **[DALI-PD](https://github.com/ASU-VDA-Lab/DALI-PD)** — Diffusion-model dataset generator for physical design that synthesizes layout heatmaps covering power, IR drop, congestion, macro placement, and cell density, with 23,069 generated configurations included in the repository.
  `License: BSD-3-Clause` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[ForgeHLS](https://github.com/zedong-peng/ForgeHLS)** — Large-scale open dataset of HLS designs with pragma configurations and QoR results for QoR prediction and automatic pragma insertion.
  `License: MIT` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[ChatEDA](https://github.com/wuhy68/ChatEDA)** — EDA tool instruction dataset, the 50-task ChatEDA-Bench, and a Python API for OpenROAD from the ChatEDA (TCAD'24) and EDAid (NAACL'25) LLM-agent papers.
  `License: Apache-2.0` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[Buffering-Benchmarks](https://github.com/ieee-ceda-datc/Buffering-Benchmarks)** — IEEE CEDA DATC dataset of buffer-insertion events captured from the OpenROAD Resizer during timing-driven global placement, with original netlists, intermediate states, and final buffered results for training ML-based buffering strategies.
  `License: BSD-3-Clause` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*

## ML for Placement & Routing

- **[Circuit Training / AlphaChip](https://github.com/google-research/circuit_training)** — Google's distributed-RL chip-floorplanning framework reproducing the 2021 Nature graph-placement methodology; used in TPU production.
  `License: Apache-2.0` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted*
- **[DREAMPlace](https://github.com/limbo018/DREAMPlace)** — GPU-accelerated analytical placer cast as a deep-learning training loop; ~30× speedup vs CPU global placement.
  `License: BSD-3-Clause` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted*
- **[AutoDMP](https://github.com/NVlabs/AutoDMP)** — NVIDIA's automated macro placement and parameter-optimization framework built on the GPU-accelerated DREAMPlace, using multi-objective Bayesian optimization to tune placement configurations (ISPD'23).
  `License: Apache-2.0` | `Last commit: 2023` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[MaskPlace paper](https://arxiv.org/abs/2211.13382)** — NeurIPS 2022 RL placer that recasts macro placement as pixel-level visual representation learning, reporting 60-90% wirelength reduction with zero overlaps (companion code at github.com/laiyao1/maskplace).
  `License: arXiv preprint` | `Last commit: 2022` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[ChiPFormer paper](https://arxiv.org/abs/2306.14744)** — ICML 2023 offline-RL placer using a decision transformer to learn a transferable placement policy, reporting ~10× runtime improvement across 32 circuits (companion code at github.com/laiyao1/ChiPFormer).
  `License: arXiv preprint` | `Last commit: 2023` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[EDA-AI](https://github.com/Thinklab-SJTU/EDA-AI)** — Reference implementations from SJTU ThinkLab of deep-learning placement and routing methods, including DeepPlace, PRNet, HubRouter, PreRoutGNN, FlexPlanner, and DSBRouter.
  `License: MIT` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[OpenPARF](https://github.com/PKU-IDEA/OpenPARF)** — GPU-accelerated placement and routing framework for large-scale heterogeneous FPGAs, built on a deep-learning toolkit.
  `License: BSD-3-Clause` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[Xplace](https://github.com/cuhk-eda/Xplace)** — GPU-accelerated, extensible, and deterministic placement framework from CUHK with detailed-routability and timing optimization (DAC'22 / TCAD).
  `License: BSD-3-Clause` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[iPCL-R](https://github.com/OSCC-Project/iPCL-R)** — Pre-trained sequence model for chip layout routing from the iEDA team that treats routing patterns as token sequences, with a pipeline from EDA data extraction through training to routing generation and evaluation.
  `License: GPL-3.0` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[DE-HNN](https://github.com/TILOS-AI-Institute/DEHNN)** — Hypergraph neural network for circuit-netlist representation (AISTATS 2024), with training code and netlist datasets for predicting routing congestion and other physical-design outcomes.
  `License: BSD-3-Clause` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[OpeNPDN](https://github.com/The-OpenROAD-Project/OpeNPDN)** — Convolutional-neural-network framework from the OpenROAD project that synthesizes on-chip power delivery networks at the placement stage by classifying each chip region into a predefined PDN template.
  `License: BSD-3-Clause` | `Last commit: 2023` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[WireMask-BBO](https://github.com/lamda-bbo/WireMask-BBO)** — Black-box optimization framework for macro placement that scores candidate placements with a wire-mask-guided greedy procedure and plugs in random-search, evolutionary, and Bayesian optimizers, evaluated on the ISPD 2005 benchmarks (NeurIPS 2023).
  `License: MIT` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[MLBuf](https://github.com/ABKGroup/MLBuf_MLCAD)** — Learning-driven virtual-buffering-aware analytical global placement framework built on the OpenROAD infrastructure, with the model, training data, and placement and evaluation scripts (MLCAD 2025).
  `License: BSD-3-Clause` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[Dr. Guide](https://github.com/cuhk-eda/Dr-Guide)** — Generative framework from CUHK that produces co-planned detailed route guides for many nets at once to allocate routing resources across nets, released with model source, trained checkpoints, and an inference script.
  `License: BSD-3-Clause` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[MaskRegulate](https://github.com/lamda-bbo/macro-regulator)** — Reinforcement-learning macro placement method that refines an existing placement as a regulator rather than placing macros from scratch, released as the official NeurIPS 2024 implementation.
  `License: BSD-3-Clause` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[EfficientPlace](https://github.com/MIRALab-USTC/AI4EDA-EfficientPlace)** — Macro placement method that combines Monte Carlo tree search with a reinforcement-learning policy, released as the official ICML 2024 implementation.
  `License: MIT` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[TimingPredict](https://github.com/TimingPredict/TimingPredict)** — Official code for the DAC 2022 timing-engine-inspired graph neural network that predicts pre-routing slack on placed netlists.
  `License: BSD-3-Clause` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*
- **[Differentiable Global Router (DGR)](https://github.com/NVlabs/Differentiable-Global-Router)** — PyTorch implementation of differentiable global routing from NVIDIA Research, designed to integrate with the CUGR2 global router and run on its benchmarks.
  `License: Apache-2.0` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*

## Research Papers (LLM × EDA)

- **[ChipNeMo paper](https://arxiv.org/abs/2311.00176)** — NVIDIA's domain-adapted LLM trained on chip-design corpora. Reference for adaptation techniques.
  `License: Paper (arXiv)` | `Last commit: 2023` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[GPT4DA paper](https://arxiv.org/abs/2401.12224)** — Survey + experiments on applying GPT-class LLMs to design automation.
  `License: Paper (arXiv)` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[ChatEDA paper](https://arxiv.org/abs/2308.10204)** — LLM-driven EDA flow orchestration agent — task planning → tool calling → flow execution.
  `License: Paper (arXiv)` | `Last commit: 2023` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[RTLLM paper](https://arxiv.org/abs/2308.05345)** — ASP-DAC 2024 paper introducing the RTLLM benchmark and the self-planning prompting strategy.
  `License: Paper (arXiv)` | `Last commit: 2023` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[VerilogEval paper](https://arxiv.org/abs/2309.07544)** — ICCAD 2023 paper that defines the VerilogEval harness (HDLBits problems + iverilog functional scoring + supervised fine-tuning).
  `License: Paper (arXiv)` | `Last commit: 2023` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[VeriGen paper](https://arxiv.org/abs/2212.11140)** — NYU paper benchmarking LLMs for automated Verilog RTL generation; fine-tuned CodeGen beats Codex on functional correctness.
  `License: Paper (arXiv)` | `Last commit: 2022` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[AutoChip paper](https://arxiv.org/abs/2311.04887)** — Compiler-feedback-driven HDL generation loop; shows ~24% pass@1 improvement on HDLBits over single-shot prompting.
  `License: Paper (arXiv)` | `Last commit: 2023` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[RTLCoder paper](https://arxiv.org/abs/2312.08617)** — Open 7B Verilog LLM + quality-scored dataset that out-performs GPT-3.5 across RTLLM / VerilogEval.
  `License: Paper (arXiv)` | `Last commit: 2023` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[CodeV paper](https://arxiv.org/abs/2407.10424)** — Multi-level-summarization fine-tuning for HDL-generating LLMs across Verilog and Chisel.
  `License: Paper (arXiv)` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[OriGen paper](https://arxiv.org/abs/2407.16237)** — ICCAD 2024 paper on code-to-code augmentation + self-reflection for open-source RTL LLMs.
  `License: Paper (arXiv)` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[ChipGPT paper](https://arxiv.org/abs/2305.14019)** — Four-stage pipeline (prompt → LLM → output management → design-space search) for natural-language hardware design without retraining.
  `License: Paper (arXiv)` | `Last commit: 2023` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[Chip-Chat paper](https://arxiv.org/abs/2305.13243)** — MLCAD 2023 case study co-designing an 8-bit microprocessor with ChatGPT/Bard; claims first wholly-AI-written HDL taped out on SKY130.
  `License: Paper (arXiv)` | `Last commit: 2023` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[Hierarchical Prompting for LLM Chip Design ("Rome")](https://arxiv.org/abs/2407.18276)** — MLCAD 2024 paper showing hierarchical stepwise prompting lets small open LLMs match proprietary models, plus the first LLM-designed processor without human feedback.
  `License: Paper (arXiv)` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[Data is all you need (DAC 2024)](https://arxiv.org/abs/2403.11202)** — Automated AST → NL + buggy-pair + EDA-script augmentation framework; Llama2-13B fine-tune hits 70.6% on Verilog generation.
  `License: Paper (arXiv)` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[GPT4AIGChip paper](https://arxiv.org/abs/2309.10730)** — ICCAD 2023 paper applying LLMs to AI-accelerator design automation, lowering the expertise floor for accelerator authoring.
  `License: Paper (arXiv)` | `Last commit: 2023` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[AssertionBench paper](https://arxiv.org/abs/2406.18627)** — NAACL 2025 benchmark for evaluating LLMs on SVA / assertion generation for hardware verification.
  `License: Paper (arXiv)` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[Chip Placement with Deep RL](https://arxiv.org/abs/2004.10746)** — Foundational Google paper (Mirhoseini et al.) that recast macro placement as RL; basis for AlphaChip / Circuit Training.
  `License: Paper (arXiv)` | `Last commit: 2020` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[MAGE paper](https://arxiv.org/abs/2412.07822)** — Multi-agent engine for RTL generation with high-temperature candidate sampling and an early-error checkpoint mechanism; reports 95.7% on VerilogEval-Human v2.
  `License: arXiv preprint` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[CraftRTL paper](https://arxiv.org/abs/2409.12993)** — Synthetic-data method generating correct-by-construction non-textual representations (Karnaugh maps, state diagrams) plus targeted code-repair data for Verilog LLMs.
  `License: arXiv preprint` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[AutoVCoder paper](https://arxiv.org/abs/2407.18333)** — Verilog-generation framework combining a hardware-dataset generator, two-round fine-tuning, and a domain-specific RAG mechanism.
  `License: arXiv preprint` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[Make Every Move Count (MCTS RTL)](https://arxiv.org/abs/2402.03289)** — LLM RTL generation guided by Monte-Carlo tree search with lookahead in the decoder to cut compile failures and improve PPA.
  `License: arXiv preprint` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[The Dawn of AI-Native EDA](https://arxiv.org/abs/2403.07257)** — Position paper proposing Large Circuit Models and multimodal circuit representation learning over specs, RTL, netlists, and layouts.
  `License: arXiv preprint` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[Code LLMs for HLS hardware generation](https://arxiv.org/abs/2502.13921)** — Benchmark, infrastructure, and analysis for fine-tuned code LLMs generating High-Level-Synthesis hardware code with chain-of-thought prompting.
  `License: arXiv preprint` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[AnalogCoder paper](https://arxiv.org/abs/2405.14918)** — Training-free LLM agent that designs analog circuits via Python code generation; designed 20 circuits vs 15 for standard GPT-4o (companion code at github.com/laiyao1/AnalogCoder).
  `License: arXiv preprint` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[Evolutionary LLMs for Hardware Security (survey)](https://arxiv.org/abs/2404.16651)** — Comparative survey of LLM approaches for detecting and auto-repairing security vulnerabilities in RTL designs.
  `License: arXiv preprint` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[awesome-AI4EDA](https://github.com/ai4eda/awesome-AI4EDA)** — Curated and continuously updated bibliography of AI-for-EDA papers, organized by design stage and published as a browsable webpage.
  `License: MIT` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper list*
- **[HiVeGen paper](https://arxiv.org/abs/2412.05393)** — Hierarchical LLM-based Verilog generation that decomposes a design into submodules, with design-space exploration and interactive error correction for domain-specific accelerators.
  `License: arXiv preprint` | `Last commit: 2024` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[DeepCircuitX paper](https://arxiv.org/abs/2502.18297)** — Repository-level RTL dataset with chain-of-thought annotations and PPA labels for training and evaluating LLMs on RTL understanding, generation, and completion.
  `License: arXiv preprint` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[HWE-Bench paper](https://arxiv.org/abs/2604.14709)** — Repository-level benchmark of 417 real hardware bug-repair tasks drawn from open-source projects, scoring LLM agents through the projects' native simulation and validation flows.
  `License: arXiv preprint` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[RTL-BenchMT paper](https://arxiv.org/abs/2605.15537)** — Agent-assisted framework that analyses and revises flawed cases in RTL-generation benchmarks and flags model overfitting to existing benchmark sets.
  `License: arXiv preprint` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[HighTide paper](https://arxiv.org/abs/2606.04126)** — Agent-curated open-source VLSI benchmark suite that pairs diverse open hardware designs with agent skills and decision logs for the RTL-to-GDS flow.
  `License: arXiv preprint` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[CHIA paper](https://arxiv.org/abs/2606.27350)** — Open-source framework for agentic AI-driven hardware/software co-design research that expresses design flows as directed cyclic graphs coordinating tools and agents.
  `License: arXiv preprint` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[ChipVerilog paper](https://arxiv.org/abs/2607.13079)** — Benchmark of 64 Verilog generation tasks derived from OpenCores designs, covering single-module and hierarchical cross-module targets that reach beyond 1,000 lines of code.
  `License: arXiv preprint` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[EvolVE paper](https://arxiv.org/abs/2601.18067)** — Evolutionary-search framework for Verilog generation and optimization that pairs Monte-Carlo tree search for functional correctness with idea-guided refinement for performance.
  `License: arXiv preprint` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[From Natural Language to Silicon](https://arxiv.org/abs/2604.17097)** — Study of LLM hardware design across intermediate representations, reporting that the choice of representation rather than the model determines success and describing an accessibility-competence paradox.
  `License: arXiv preprint` | `Last commit: 2026` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*

## Bug-Fixing / Debug Agents

- **[RTLFixer paper](https://arxiv.org/abs/2311.16543)** — RAG + ReAct-driven LLM agent that auto-repairs ~98.5% of Verilog syntax errors and lifts pass@1 by 10-32% on VerilogEval variants.
  `License: Paper (arXiv)` | `Last commit: 2023` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *N/A — paper*
- **[CirFix](https://github.com/hammad-a/verilog_repair)** — Artifact for the ASPLOS 2022 CirFix paper, which automatically repairs functional defects in Verilog designs using fault localization and a genetic-programming search driven by testbench outputs.
  `License: MIT` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *contribution wanted — wrap this in mcp-eda-server*

## Commercial (cross-listed for reference)

- **[Synopsys.ai](https://www.synopsys.com/ai.html)** — Synopsys's AI-driven EDA portfolio (DSO.ai, VSO.ai, TSO.ai). Closed-source; listed for landscape completeness.
  `License: Proprietary` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *commercial — wrapping out of scope*
- **[Cadence Cerebrus](https://www.cadence.com/en_US/home/tools/digital-design-and-signoff/soc-implementation-and-floorplanning/cerebrus-intelligent-chip-explorer.html)** — Cadence's RL-driven implementation explorer. Closed-source; listed for landscape completeness.
  `License: Proprietary` | `Last commit: 2025` | ![MCP](https://img.shields.io/badge/MCP-no-lightgrey) *commercial — wrapping out of scope*
