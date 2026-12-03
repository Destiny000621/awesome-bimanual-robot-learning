<h1 align="center">Awesome Robot Learning for Bimanual Manipulation</h1>

<p align="center">
  A living collection of papers, code, datasets, benchmarks, and other resources for learning-based bimanual and dual-arm manipulation.
</p>

<p align="center">
  <a href="https://github.com/Destiny000621/awesome-bimanual-robot-learning/stargazers"><img src="https://img.shields.io/badge/GitHub-star_this_repo-yellow?logo=github" alt="Star this repository"></a>
  <a href="https://github.com/Destiny000621/awesome-bimanual-robot-learning/fork"><img src="https://img.shields.io/badge/GitHub-fork_this_repo-lightgrey?logo=github" alt="Fork this repository"></a>
  <a href="https://github.com/Destiny000621/awesome-bimanual-robot-learning/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs welcome"></a>
  <img src="https://img.shields.io/badge/papers-140-blue" alt="140 papers">
</p>

This collection spans foundation models, LLM/VLM reasoning, vision-language-action models, world models, generative policies, imitation learning, reinforcement learning, planning, datasets, and benchmarks. It focuses on methods that explicitly study two-arm coordination or report meaningful bimanual evaluation.

> This is a curated, evolving bibliography rather than an exhaustive survey. Preprints are included and may change after peer review.

For a narrative synthesis of the field, see [A Survey of Robot Learning for Bimanual Manipulation](SURVEY.md).

**Last updated: November 26, 2026**

## Open to Survey Collaboration

This repository is maintained as a living bibliography for robot learning in bimanual and dual-arm manipulation. I am open to collaborating with researchers who are interested in turning this collection into a survey paper or structured field map.

Potential directions include taxonomy design, historical coverage, foundation-model methods, bimanual benchmarks, real-robot systems, and open challenges for scalable dual-arm manipulation. Contributions, corrections, and expert suggestions are welcome through issues or pull requests.

## News

- **[2026-11-26]** Added 50 recent papers, bringing the bibliography to 140 entries. This refresh covers late September-November 2026 work on bimanual foundation policies, world-action models, coordination representations, planning and recovery, dexterous learning, and new datasets and benchmarks.
- **[2026-09-28]** Added 20 recent and previously missing papers, bringing the bibliography to 90 entries. This refresh covers June-September 2026 releases and revisions, including PARTS, VLA-Precision, ENPIRE, JAMB, Vid2WAM, LingBot-VLA 2.0, and DuoBench.
- **[2026-06-09]** Released the first categorized paper list with more than 70 entries.
- **[2026-06-09]** Added explicit distinctions between bimanual-specific methods, broader bimanual-evaluated methods, and related general robot-learning foundations.

## What Is Robot Learning for Bimanual Manipulation?

Robot learning for bimanual manipulation studies how a robot can acquire perception, reasoning, coordination, and control capabilities for tasks involving two arms. Beyond generating two action streams, a capable system must learn when the arms should cooperate tightly, work independently in parallel, assume asymmetric roles, hand objects over, or sequence actions around shared spatial and physical constraints.

This repository emphasizes the learning questions that distinguish modern bimanual systems:

- How are cross-arm dependencies and coordination represented?
- How do policies generalize across objects, tasks, embodiments, and environments?
- Can reusable unimanual skills be composed into efficient bimanual behavior?
- How do high-level planners coordinate low-level learned policies?
- How should demonstrations, synthetic data, simulation, and real-world experience be combined?
- How are safety, failures, uncertainty, and recovery evaluated?

## Organization

Papers are organized by their **primary system contribution**, while tags capture overlapping properties. The collection can also be read along four complementary axes:

| Axis | Examples |
|---|---|
| System role | reasoning, planning, representation, world modeling, low-level control |
| Learning paradigm | imitation learning, reinforcement learning, self-supervision, post-training |
| Policy family | VLA, diffusion, flow matching, transformer, world-model policy |
| Coordination structure | tightly coupled, asymmetric, parallel, sequential, resource-aware |

## Scope and Tags

- **Bimanual-specific**: the method or benchmark is designed around two-arm coordination.
- **Bimanual-evaluated**: a broader robot-learning method with substantive bimanual experiments.
- `FM`: foundation/generalist model
- `VLA`: vision-language-action model
- `WM`: world model, video prediction, or predictive representation
- `Diffusion` / `Flow`: generative action modeling
- `IL`: imitation or behavior cloning
- `RL`: reinforcement learning
- `Post-Training`: adaptation of a pretrained robot policy
- `Planning`: task, skill, or motion planning
- `Real`: includes physical-robot evaluation
- `Sim`: simulation evaluation

## Contents

- [Surveys and Taxonomies](#surveys-and-taxonomies)
- [Foundation and Generalist Models](#foundation-and-generalist-models)
- [World Models and Generative Policies](#world-models-and-generative-policies)
- [Reasoning, Planning, and Skill Composition](#reasoning-planning-and-skill-composition)
- [Imitation Learning and Coordination Representations](#imitation-learning-and-coordination-representations)
- [Reinforcement Learning](#reinforcement-learning)
- [Humanoid and Dexterous Bimanual Learning](#humanoid-and-dexterous-bimanual-learning)
- [Datasets, Benchmarks, and Platforms](#datasets-benchmarks-and-platforms)
- [Related General Robot-Learning Methods](#related-general-robot-learning-methods)
- [Contributing](#contributing)
- [Citation](#citation)
- [Acknowledgments](#acknowledgments)
- [Star History](#star-history)

## Surveys and Taxonomies

- **Learning Dexterous Manipulation: Hands, Simulators, Training, and Evaluation**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.33486)] `Survey` `Dexterous` `RL` `IL`
  Surveys 113 learning-based dexterous manipulation methods and identifies bimanual coordination as a rapidly growing task family.
- **Vision Language Action (VLA) Models for Unmanned Aerial Robotics and Bimanual Manipulation: A Review**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2607.06706)] `Survey` `VLA` `Coordination`
  Broader VLA review with dedicated coverage of bimanual coordination, action representations, and training methods alongside aerial robotics.
- **A Bimanual Manipulation Taxonomy**. *IEEE Robotics and Automation Letters, 2022.* [[paper](https://doi.org/10.1109/LRA.2022.3196158)] `Taxonomy` `Coordination`
- **Reinforcement Learning of Bimanual Robot Skills**. *Robot Learning, 2020.* [[book](https://link.springer.com/book/10.1007/978-3-030-26326-3)] `Survey` `RL`
- **A Survey of Dual-Arm Robotic Issues on Assembly Tasks**. *Robot Design, Dynamics and Control, 2019.* [[paper](https://doi.org/10.1007/978-3-319-78963-7_59)] `Survey` `Assembly`
- **Dual Arm Manipulation--A Survey**. *Robotics and Autonomous Systems, 2012.* [[paper](https://doi.org/10.1016/j.robot.2012.07.005)] `Survey`

## Foundation and Generalist Models

- **HoloBrain-0.5 Technical Report**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2611.34449)] [[project](https://horizonrobotics.github.io/robot_lab/holobrain_0_5/)] `FM` `VLA` `Multi-Embodiment` `Bimanual-evaluated` `Real` `Sim`
  Pretrains continuous and discrete VLA policies on more than 10,000 hours across 15 embodiment categories, with dual-arm, mobile dual-arm, and humanoid evaluations.
- **Hi3R-VLA: Grounding Semantics and Actions in 3D**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2611.31535)] [[project](https://cshizhe.github.io/projects/hi3r_vla.html)] `FM` `VLA` `3D` `Bimanual-evaluated` `Real` `Sim`
  Grounds vision, language, and actions in a shared 3D frame and evaluates across RoboTwin 2.0, DexJoCo, DexSuite, and real robots.
- **RynnVLA-Latent: Scaling Robotic Manipulation Foundation Models with 3D-Grounded Latent Actions**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.34356)] [[project](https://alibaba-damo-academy.github.io/RynnVLA-Latent.github.io/)] [[code](https://github.com/alibaba-damo-academy/RynnVLA-Latent)] `FM` `VLA` `Latent Action` `Bimanual-evaluated` `Real` `Sim`
  Learns 3D-grounded latent actions from heterogeneous videos before embodiment-specific adaptation, including RoboTwin 2.0 and real dual-arm evaluation.
- **Arm-wise Compositional Generalization in Dual-Arm Vision-Language-Action Models**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.06184)] `VLA` `Compositional Generalization` `Coordination` `Benchmark` `Real` `Sim`
  Introduces ACG-Bench and AE-VLA to study unseen arm-wise recompositions involving reordering, synchronization, and cross-task composition.
- **Scaling Bimanual Household Manipulation from 1,500 hours of Demonstrations to On-Policy Corrections**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2609.03591)] `FM` `VLA` `IL` `DAgger` `Dataset` `Real`
  XR-2 studies scaling with 1,500 hours of bimanual demonstrations and human-intervention DAgger corrections; the post-training method is imitation learning, not RL.
- **From Foundation to Application: Improving VLA Models in Practice**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2607.06403)] [[code](https://github.com/robbyant/lingbot-vla-v2)] `FM` `VLA` `Multi-Embodiment` `Bimanual-evaluated` `Real`
  LingBot-VLA 2.0 expands pretraining, whole-body action coverage, and predictive auxiliary learning for generalist and long-horizon mobile manipulation.
- **Qwen-VLA: Unifying Vision-Language-Action Modeling across Tasks, Environments, and Robot Embodiments**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2605.30280)] `FM` `VLA` `Bimanual-evaluated` `Real` `Sim`
- **DeMaVLA: A Vision-Language-Action Foundation Model for Generalizable Deformable Manipulation**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2605.31286)] `FM` `VLA` `Deformable` `Real`
- **Mag-VLA: Vision-Language-Action Model for Bimanual Magnetically Actuated Microrobot Manipulation**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2605.28486)] `VLA` `Real`
- **A Pragmatic VLA Foundation Model**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2601.18692)] [[code](https://github.com/robbyant/lingbot-vla)] `FM` `VLA` `Multi-Embodiment` `Real` `Sim`
- **TwinVLA: Data-Efficient Bimanual Manipulation with Twin Single-Arm Vision-Language-Action Models**. *arXiv, 2025.* [[paper](https://arxiv.org/abs/2511.05275)] `FM` `VLA` `IL` `Real` `Sim`
- **ManiGaussian++: General Robotic Bimanual Manipulation with Hierarchical Gaussian World Model**. *arXiv, 2025.* [[paper](https://arxiv.org/abs/2506.19842)] [[code](https://github.com/April-Yz/ManiGaussian_Bimanual)] `FM` `WM` `Real` `Sim`
- **Towards a Generalizable Bimanual Foundation Policy via Flow-based Video Prediction**. *arXiv, 2025.* [[paper](https://arxiv.org/abs/2505.24156)] `FM` `WM` `Flow` `Real` `Sim`
- **Shake-VLA: Vision-Language-Action Model-Based System for Bimanual Robotic Manipulations and Liquid Mixing**. *arXiv, 2025.* [[paper](https://arxiv.org/abs/2501.06919)] `VLA` `Planning` `Real`
- **AnyBimanual: Transferring Unimanual Policy for General Bimanual Manipulation**. *ICCV, 2025.* [[paper](https://arxiv.org/abs/2412.06779)] [[project](https://anybimanual.github.io/)] `FM` `VLA` `IL` `Real` `Sim`
- **RDT-1B: A Diffusion Foundation Model for Bimanual Manipulation**. *ICLR, 2025.* [[paper](https://arxiv.org/abs/2410.07864)] [[project](https://rdt-robotics.github.io/rdt-robotics/)] [[code](https://github.com/thu-ml/RoboticsDiffusionTransformer)] `FM` `VLA` `Diffusion` `Real`
- **VoxAct-B: Voxel-Based Acting and Stabilizing Policy for Bimanual Manipulation**. *CoRL, 2024.* [[paper](https://arxiv.org/abs/2407.04152)] [[project](https://voxact-b.github.io/)] `VLA` `IL` `Real` `Sim`
- **Bi-VLA: Vision-Language-Action Model-Based System for Bimanual Robotic Dexterous Manipulations**. *arXiv, 2024.* [[paper](https://arxiv.org/abs/2405.06039)] `VLA` `Planning` `Real`

## World Models and Generative Policies

- **X-World: Transferring Video Priors to Cross-Embodiment Robot Control**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2611.33914)] `FM` `WM` `Video Diffusion` `Flow` `Bimanual-evaluated` `Real`
  Adapts video priors to variable-view control with a shared flow-matching action expert and evaluates six real bimanual tasks.
- **Many Senses, One World: Learning Hierarchical Multimodal World Representations for Bimanual Dexterous Manipulation**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2611.31782)] `WM` `Multimodal` `Tactile` `Dexterous` `Real`
  HiMoDex pretrains hierarchical visual, tactile, force-torque, and audio world-state representations for a shared world-action transformer.
- **ClothCast: Generative Cloth World Modeling under Partial Observability**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2611.29369)] `WM` `Generative Model` `Deformable` `Bimanual` `Sim`
  Predicts cloth dynamics from RGB-D observations and planned gripper trajectories, and releases a 10,000-episode dual-arm benchmark.
- **Distilling World Action Models for Efficient Bimanual Manipulation via Anchored Path Matching**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2611.22592)] [[project](https://jialonglong.github.io/Anchored-Path-Matching/)] `WM` `Distillation` `Flow` `Bimanual-evaluated` `Real` `Sim`
  Distills iterative joint video-action generation into deployment-selectable few-step policies while preserving teacher endpoints.
- **Utility-WAM: Correcting Future-Induced Action Changes**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.39367)] `WM` `WAM` `Safety` `Bimanual-evaluated` `Real` `Sim`
  Diagnoses when predicted futures harm action generation and selectively corrects future-induced negative transfer.
- **UniFlowWAM: A Unified World-Action Model with Visual Semantics and 4D Geometry**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.30991)] [[project](https://kksham111.github.io/UniFlowWAM_ProjectPage/)] `WM` `Flow` `4D Geometry` `Bimanual-evaluated` `Real` `Sim`
  Treats vision, action, and 3D scene flow as jointly modeled modalities and evaluates four real bimanual tasks.
- **In-Context Learning World Models for Robot Dual-Arm Manipulation of Soft Garment with Partial Observations**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.30988)] `WM` `In-Context Learning` `Deformable` `Planning` `Real` `Sim`
  Learns material- and shape-aware garment dynamics from partial point-cloud histories and couples the model to a goal-conditioned planner.
- **Agentic World Action Models**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.30136)] [[project](https://agentic-wam.github.io/)] `WM` `WAM` `Code` `Planning` `Bimanual-evaluated` `Real` `Sim`
  AW-0 jointly generates code, future video, and actions to connect reusable programs with predictive physical grounding.
- **UMI-WM: Interactive World Modeling for Bimanual Manipulation from Wrist Cameras**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.23913)] `WM` `UMI` `Video Generation` `Bimanual`
  Jointly predicts two wrist-camera streams from per-arm camera trajectories and gripper commands while enforcing cross-view consistency.
- **JAMB: Joint Action-Motion Diffusion for Bimanual Manipulation**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2609.25322)] `WM` `Diffusion` `IL` `Real` `Sim`
  Jointly denoises dual-arm actions and future 3D point tracks, with evaluation on RoboTwin 2.0 and real-world bimanual tasks.
- **Vid2WAM: Distilling Video Diffusion Priors into World Action Models**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2608.08558)] [[project](https://qch-fa.github.io/vid2wam-website/)] [[code](https://github.com/qch-FA/Vid2WAM)] `WM` `Diffusion` `Distillation` `Bimanual-evaluated` `Real` `Sim`
  Distills generated futures and inferred actions into a compact world-action model; includes RoboTwin 2.0 and nine real-world bimanual tasks.
- **Native Video-Action Pretraining for Generalizable Robot Control**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2607.08639)] `FM` `WM` `Video-Action` `Bimanual-evaluated` `Real` `Sim`
  LingBot-VA 2.0 combines causal video-action pretraining, a semantic visual-action tokenizer, and asynchronous closed-loop inference; evaluated on RoboTwin and physical robots.
- **Morphologically Equivariant Flow Matching for Bimanual Mobile Manipulation**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2605.12228)] `Flow` `IL` `Real` `Sim`
- **Foundational World Models Accurately Detect Bimanual Manipulator Failures**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2603.06987)] `WM` `Safety` `Failure Detection` `Sim`
- **ManiFlow: A General Robot Manipulation Policy via Consistency Flow Training**. *arXiv, 2025.* [[paper](https://arxiv.org/abs/2509.01819)] [[project](https://maniflow-policy.github.io/)] `Flow` `IL` `Bimanual-evaluated` `Real` `Sim`
- **Diffusion-Based Imaginative Coordination for Bimanual Manipulation**. *ICCV, 2025.* [[paper](https://arxiv.org/abs/2507.11296)] [[code](https://github.com/return-sleep/Diffusion_based_imaginative_Coordination)] `WM` `Diffusion` `IL` `Real` `Sim`
- **D-CODA: Diffusion for Coordinated Dual-Arm Data Augmentation**. *arXiv, 2025.* [[paper](https://arxiv.org/abs/2505.04860)] [[project](https://dcodaaug.github.io/D-CODA/)] `Diffusion` `Data Augmentation` `Real` `Sim`
- **Planning-Guided Diffusion Policy Learning for Generalizable Contact-Rich Bimanual Manipulation**. *arXiv, 2024.* [[paper](https://arxiv.org/abs/2412.02676)] [[project](https://glide-manip.github.io/)] `Diffusion` `Planning` `IL` `Real` `Sim`
- **FabricFlowNet: Bimanual Cloth Manipulation with a Flow-Based Policy**. *CoRL, 2021.* [[paper](https://proceedings.mlr.press/v164/weng22a.html)] [[project](https://sites.google.com/view/fabricflownet)] `Flow` `IL` `Deformable` `Sim`

## Reasoning, Planning, and Skill Composition

- **PyRUA-Dex: Learning Programmatic Policies for Dexterous Bimanual Manipulation with Coding Agents**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2611.33144)] [[project](https://vme0522.github.io/PyRUA-Dex/)] `Coding Agent` `Planning` `Programmatic Policy` `Dexterous` `Real` `Sim`
  Coding agents explore, distill, compose, and refine programmatic dexterous policies without demonstrations.
- **BiPOP: Partial-Order Planning for Long-Horizon Bimanual Robotic Manipulation**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2611.15317)] `LLM` `Planning` `Partial Order` `Scheduling` `Long-Horizon`
  Combines LLM task decomposition with temporal partial-order planning to coordinate reusable unimanual and synchronous bimanual skills.
- **Bridging Task Planning and Execution for Language-Conditioned Bimanual Manipulation**. *Humanoids, 2026.* [[paper](https://arxiv.org/abs/2611.12409)] `VLM` `Planning` `Execution-Aware` `Humanoid` `Real`
  Grounds language planning in semantic scene relations and execution constraints for zero-shot bimanual manipulation.
- **LOGIV: Graph-Verified Execution with Causal Local Repair for Long-Horizon Robot Tasks**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.40016)] `Planning` `Verification` `Recovery` `Bimanual-evaluated` `Real` `Sim`
  Uses condition-support and resource-ordering graphs to verify effects, trace invalidated dependencies, and repair long-horizon executions locally.
- **ScheduleGen: Demonstration Generation via Skill Scheduling for Multi-Arm Imitation Learning**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.39429)] [[project](https://njawale42.github.io/ScheduleGen/)] `Planning` `Scheduling` `Data Generation` `Multi-Arm` `Real` `Sim`
  Synthesizes safe multi-arm demonstrations by scheduling skills under precedence, collision, and shared-resource constraints.
- **Embodiment-Aware Planning for Heterogeneous Bimanual Manipulation**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.23551)] [[project](https://sukhvansh2004.github.io/Bimanual-Manipulation/)] `Planning` `Heterogeneous Grippers` `Human Demonstration` `Real`
  Optimizes role assignment and execution for complementary suction and parallel-jaw grippers from a single human demonstration.
- **Which Hand Was Late? Diagnosis for Robot Failure Recovery in Bimanual Tool Use**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.37533)] `VLM` `Failure Diagnosis` `Recovery` `Bimanual` `Sim`
  Studies which bimanual failures are identifiable from different sensing channels and how diagnosis uncertainty should guide repair.
- **VLBiMan++: Expanding the Generalization Boundary of Vision-Language Anchored One-Shot Bimanual Manipulation**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2609.14310)] [[project](https://hnuzhy.github.io/projects/VLBiManPlus/)] [[code](https://github.com/hnuzhy/BiRoMan)] `VLM` `Planning` `One-Shot` `Skill Composition` `Real`
  Extends VLBiMan with object-state-aware adaptation and closed-loop skill composition across objects, scenes, embodiments, and execution disturbances.
- **ENPIRE: Agentic Robot Policy Self-Improvement in the Real World**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2606.19980)] [[project](https://research.nvidia.com/labs/gear/enpire/)] [[code](https://github.com/NVlabs/ENPIRE)] `LLM` `Agentic Learning` `RL` `Bimanual-evaluated` `Real` `Sim`
  Coding-agent infrastructure for reset, outcome verification, policy improvement, and evaluation; includes a fleet of bimanual [I2RT YAM](https://i2rt.com/collections/yam-arm) stations and multiple learning regimes.
- **What Matters in Orchestrating Robot Policies: A Systematic Study of Hierarchical VLA Agents**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2606.10267)] [[project](https://jiahenghu.github.io/hi-vla/)] `VLM` `VLA` `Planning` `Hierarchy` `Bimanual-evaluated` `Real` `Sim`
  Studies planner-controller interfaces, switching, observations, and memory in hierarchical VLA systems, including real ALOHA evaluation.
- **Bimanual Robot Manipulation via Multi-Agent In-Context Learning**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2604.20348)] `LLM` `Planning` `In-Context Learning` `Sim`
- **Learning to Plan & Schedule with Reinforcement-Learned Bimanual Robot Skills**. *arXiv, 2025.* [[paper](https://arxiv.org/abs/2510.25634)] `Planning` `Scheduling` `RL` `Sim`
- **Reflective VLM Planning for Dual-Arm Desktop Cleaning: Bridging Open-Vocabulary Perception and Precise Manipulation**. *arXiv, 2025.* [[paper](https://arxiv.org/abs/2506.17328)] `VLM` `Planning` `Reflection` `Sim`
- **RoboPARA: Dual-Arm Robot Planning with Parallel Allocation and Recomposition Across Tasks**. *arXiv, 2025.* [[paper](https://arxiv.org/abs/2506.06683)] `LLM` `Planning` `Scheduling`
- **DAG-Plan: Generating Directed Acyclic Dependency Graphs for Dual-Arm Cooperative Planning**. *arXiv, 2024.* [[paper](https://arxiv.org/abs/2406.09953)] `LLM` `Planning` `Scheduling` `Sim`
- **Large Language Models for Orchestrating Bimanual Robots**. *Humanoids, 2024.* [[paper](https://arxiv.org/abs/2404.02018)] [[project](https://labor-agent.github.io/)] `LLM` `Planning` `Skill Composition` `Sim`
- **Efficient Bimanual Manipulation Using Learned Task Schemas**. *ICRA, 2020.* [[paper](https://arxiv.org/abs/1909.13874)] `RL` `Skill Composition` `Real` `Sim`
- **Learning and Composing Primitive Skills for Dual-Arm Manipulation**. *arXiv, 2019.* [[paper](https://arxiv.org/abs/1905.10578)] `IL` `Skill Composition` `Real`
- **A Certified-Complete Bimanual Manipulation Planner**. *IEEE T-ASE, 2018.* [[paper](https://arxiv.org/abs/1705.02573)] `Planning`

## Imitation Learning and Coordination Representations

- **Duo: Towards Spatiotemporal Action Coordination in Bimanual Policies**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2611.32108)] `IL` `Flow` `Action Representation` `Coordination` `Real` `Sim`
  Separates the two arms into per-timestep action tokens so cross-arm attention can model spatial and temporal dependencies explicitly.
- **BiCAT: Bimanual Coordination Action Tokenization**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2611.23499)] `VLA` `Action Tokenization` `Coordination` `Bimanual` `Real` `Sim`
  Shares motion representations across arms while preserving arm identity and modeling cross-arm dependencies in discrete action tokens.
- **Direct Action-Manifold Modeling for Efficient and Robust Bimanual Manipulation**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.41643)] `IL` `Transformer` `Action Representation` `Efficient Inference` `Real` `Sim`
  DMAT directly predicts clean joint-action chunks from stochastic interpolants for single-step bimanual action generation.
- **Learn the Task, Not the Schedule: Reducing Spurious Cross-Arm Coupling in Bimanual Imitation Learning**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.26507)] `IL` `Temporal Augmentation` `Coordination` `Scheduling` `Real` `Sim`
  Constraint-preserving temporal recombination retimes demonstrations to separate task-required coordination from incidental schedules.
- **Coordi-pi: Coordination-Aware Dual-Hand Action Representation for Bimanual Dexterous Manipulation**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.19753)] `VLA` `Action Representation` `Dexterous` `Coordination` `Real` `Sim`
  Interleaves left- and right-side action tokens and explicitly encodes hand identity and temporal synchronization.
- **From Instrument-Mounted Demonstrations to In-Vivo Execution: Learning Bimanual Laparoscopic Appendectomy Without Robot-Collected Demonstrations**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2609.25625)] `IL` `Diffusion` `Surgical` `Dataset` `Real` `Sim`
  Learns a bimanual surgical diffusion policy from instrument-mounted demonstrations; in-vivo evaluation retains surgeon-selected phase transitions.
- **Bimanual Manipulation Within an 8 GB Budget: Zero-Copy Sensing and Quantized ACT on an Entry-Level Jetson**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2608.03938)] `IL` `ACT` `Efficient Inference` `Real`
  Studies sensing and quantized ACT deployment on an embedded Jetson using a bimanual SO-101 system.
- **Language-Guided Dual-Mode Policy for Dual-Arm Manipulation**. *Sensors, 2026.* [[paper](https://www.mdpi.com/1424-8220/26/15/4883)] `IL` `Flow` `Coordination` `Mode Routing` `Real` `Sim`
  LGDM routes language instructions to synchronous or asynchronous policy branches; the selected mode remains fixed during each task execution.
- **One Hand Watches The Other: Dynamic Multi-Agent Cooperation for Sample-Efficient Bimanual Manipulation in Dynamic Environments**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2607.22119)] `IL` `Coordination` `Dynamic Environments` `Real` `Sim`
  DynaMAC models the other arm as a dynamic task parameter and introduces DynaBench for evaluating moving objects and coordination perturbations.
- **Ag2x2: Robust Agent-Agnostic Visual Representations for Zero-Shot Bimanual Manipulation**. *arXiv, 2025.* [[paper](https://arxiv.org/abs/2507.19817)] `Representation` `Zero-Shot` `Sim`
- **Rethinking Bimanual Robotic Manipulation: Learning with Decoupled Interaction Framework**. *ICCV, 2025.* [[paper](https://arxiv.org/abs/2503.09186)] `IL` `Flow` `Representation` `Sim`
- **InterACT: Inter-dependency Aware Action Chunking with Hierarchical Attention Transformers for Bimanual Manipulation**. *CoRL, 2024.* [[paper](https://arxiv.org/abs/2409.07914)] [[project](https://soltanilara.github.io/interact/)] `IL` `Transformer` `Real` `Sim`
- **Bi-KVIL: Keypoints-based Visual Imitation Learning of Bimanual Manipulation Tasks**. *ICRA, 2024.* [[paper](https://arxiv.org/abs/2403.03270)] [[project](https://sites.google.com/view/bi-kvil)] `IL` `Representation` `Real`
- **Mobile ALOHA: Learning Bimanual Mobile Manipulation with Low-Cost Whole-Body Teleoperation**. *CoRL, 2024.* [[paper](https://arxiv.org/abs/2401.02117)] [[project](https://mobile-aloha.github.io/)] `IL` `Mobile Manipulation` `Real`
- **Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware**. *RSS, 2023.* [[paper](https://arxiv.org/abs/2304.13705)] [[project](https://tonyzhaozh.github.io/aloha/)] [[code](https://github.com/tonyzhaozh/aloha)] `IL` `ACT` `Real`
- **Stabilize to Act: Learning to Coordinate for Bimanual Manipulation**. *CoRL, 2023.* [[paper](https://arxiv.org/abs/2309.01087)] [[project](https://sites.google.com/view/stabilizetoact)] `IL` `Role Assignment` `Real`
- **Passive Bimanual Skills Learning from Demonstration with Motion Graph Attention Networks**. *IEEE RA-L, 2022.* [[paper](https://ieeexplore.ieee.org/document/9720487)] `IL` `Graph Network` `Real`
- **Goal-conditioned Dual-Action Imitation Learning for Dexterous Dual-Arm Robot Manipulation**. *arXiv, 2022.* [[paper](https://arxiv.org/abs/2203.09749)] `IL` `Real`
- **Transformer-Based Deep Imitation Learning for Dual-Arm Robot Manipulation**. *IROS, 2021.* [[paper](https://arxiv.org/abs/2108.00385)] `IL` `Transformer` `Real`
- **Deep Imitation Learning for Bimanual Robotic Manipulation**. *NeurIPS Workshop, 2020.* [[paper](https://arxiv.org/abs/2010.05134)] `IL` `Real`

## Reinforcement Learning

- **SimDuoReal: Object-Centric Bimanual Policy for Emergent Dexterity**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2611.10410)] [[project](https://simduoreal.github.io/)] `RL` `DAgger` `Dexterous` `Sim-to-Real` `Real` `Sim`
  Distills object-centric RL experts into one policy that composes pre-grasp, regrasp, in-hand adjustment, and handover behaviors.
- **PatternDex: Learning Interaction Patterns to Guide Reinforcement Learning of Bimanual Dexterous Manipulation of Articulated Objects**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.04765)] [[project](https://patterndex.github.io/PatternDex/)] `RL` `Dexterous` `Human Demonstrations` `Real` `Sim`
  Learns object-centric interaction patterns from human demonstrations and transfers them across robot-hand embodiments as RL guidance.
- **Scaling Latent Motor Adaptation to Coordinated Bimanual Manipulation**. *IROS Bimanual Manipulation Workshop, 2026.* [[paper](https://arxiv.org/abs/2610.14833)] `RL` `Adaptation` `Coordination` `Sim`
  Extends latent motor adaptation to coupled bimanual contacts under randomized object mass, friction, scale, and shape.
- **Many Ways to Succeed: Diversity-Driven RL Fine-Tuning for VLA Generalization**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.09943)] `VLA` `RL` `Post-Training` `Generalization` `Bimanual-evaluated` `Real` `Sim`
  DRIVE rewards diversity among successful trajectories to improve OOD performance, including on a physical dual-arm platform.
- **From Pretraining to Proficiency: Real-World Subtask RL for Long-Horizon Manipulation with Minimal Human Intervention**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2609.21788)] [[project](https://destiny000621.github.io/PARTS/)] `RL` `Post-Training` `Residual RL` `Long-Horizon` `Bimanual-evaluated` `Real`
  PARTS post-trains targeted residual corrections around a frozen pretrained policy, using subtask rewards for long-horizon manipulation. Real-world evaluation includes earbud insertion and LEGO sorting on bimanual [I2RT YAM](https://i2rt.com/collections/yam-arm) systems, plus single-arm Franka cable manipulation.
- **VLA-Precision: Asymmetric Co-Bootstrapping for Efficient Real-World Online RL of Vision-Language-Action Models**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2609.04355)] [[project](https://vla-precision.github.io/)] `VLA` `RL` `Post-Training` `Human-in-the-Loop` `Bimanual-evaluated` `Real`
  Online VLA post-training combines intervention-guided learning with calibrated value estimates; evaluation includes bimanual coordination in precision chemistry tasks.
- **COMBO-Grasp: Learning Constraint-Based Manipulation for Bimanual Occluded Grasping**. *arXiv, 2025.* [[paper](https://arxiv.org/abs/2502.08054)] `RL` `Self-Supervised` `Real` `Sim`
- **Efficient Bimanual Handover and Rearrangement via Symmetry-Aware Actor-Critic Learning**. *ICRA, 2023.* [[paper](https://irisli17.github.io/publication/icra23_bimanual/bimanual_handover.pdf)] `RL` `Symmetry` `Sim`
- **Bi-Manual Manipulation and Attachment via Sim-to-Real Reinforcement Learning**. *arXiv, 2022.* [[paper](https://arxiv.org/abs/2203.08277)] `RL` `Sim-to-Real` `Real` `Sim`
- **DAIR: Disentangled Attention Intrinsic Regularization for Safe and Efficient Bimanual Manipulation**. *ICLR, 2022.* [[paper](https://arxiv.org/abs/2106.05907)] [[project](https://mehooz.github.io/bimanual-attention)] `RL` `Safety` `Coordination` `Sim`
- **Bimanual Regrasping for Suture Needles Using Reinforcement Learning for Rapid Motion Planning**. *arXiv, 2020.* [[paper](https://arxiv.org/abs/2011.04813)] `RL` `Planning` `Surgical`
- **Exploiting Symmetries in Reinforcement Learning of Bimanual Robotic Tasks**. *IEEE RA-L, 2019.* [[paper](https://ieeexplore.ieee.org/document/8637816)] `RL` `Symmetry` `Sim`
- **Extracting Bimanual Synergies with Reinforcement Learning**. *IROS, 2017.* [[paper](https://doi.org/10.1109/IROS.2017.8206356)] `RL` `Synergy`

## Humanoid and Dexterous Bimanual Learning

- **DexLink: Synthesizing Dexterous Behaviors from Chained Hand-object Poses**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2611.34936)] `Dexterous` `RL` `Retargeting` `Bimanual-evaluated` `Sim-to-Real`
  Chains sparse hand-object interaction templates into references and refines them with residual RL across dexterous behaviors.
- **Ego2Real: Learning Bimanual Dexterous Manipulation from Egocentric Visuo-Tactile Demonstrations**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2611.32101)] `Dexterous` `Tactile` `Human Demonstrations` `RL` `Real` `Sim`
  Uses tactile-guided interaction reconstruction and contact-informed RL to transfer egocentric human demonstrations to robot hands.
- **DexDuet: Learning Contact-Preserving Bimanual Dexterity from Human Demonstrations**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2611.30495)] `Dexterous` `Human Demonstrations` `RL` `Coordination` `Sim`
  Preserves human hand-object contacts with cross-conditioned weight-sharing hand policies and an assisted curriculum.
- **AcrossDEX 1.0: From Human Motion Pretraining to Bimanual Dexterous Manipulation across Hand Embodiments**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.40210)] `Dexterous` `Human Video` `Pretraining` `Multi-Embodiment` `Real` `Sim`
  Connects human-motion pretraining, simulation experts, robot data collection, and closed-loop execution across hand embodiments.
- **DONIC: Generalist Dexterous Bimanual Tracking Control from Human Demonstrations**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.29997)] `Dexterous` `RL` `IL` `Human Demonstrations` `Dataset` `Sim`
  Trains a single bimanual tracker across operation categories and human-motion sources, alongside the BiHOI interaction dataset.
- **Dexterous Robot Manipulation from Human Demonstrations via Contact-Anchored Retargeting and Residual Policy Learning**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2609.24093)] [[code](https://github.com/DexGEM-Lab/real2sim2real)] `Dexterous` `Human Demonstrations` `RL` `Sim-to-Real` `Bimanual-evaluated` `Real` `Sim`
  Transfers contact structure from human motion capture and uses residual RL to recover physically feasible robot behavior, including real bimanual tasks.
- **Policy-Induced Hand Priors in Humanoid Dual-Arm Manipulation: Diagnosing and Mitigating Initial-Pose Dependence**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2608.11769)] `Humanoid` `VLA` `Hand Selection` `Robustness` `Sim`
  Analyzes pose-dependent hand preferences and tests how initial-pose coverage and data composition affect dual-arm policy robustness.
- **DexMan: Learning Bimanual Dexterous Manipulation from Human and Generated Videos**. *arXiv, 2025.* [[paper](https://arxiv.org/abs/2510.08475)] `Humanoid` `Dexterous` `IL` `Video` `Sim`
- **HumanoidGen: Data Generation for Bimanual Dexterous Manipulation via LLM Reasoning**. *arXiv, 2025.* [[paper](https://arxiv.org/abs/2507.00833)] `Humanoid` `LLM` `Data Generation` `Sim`
- **Learning Diverse Bimanual Dexterous Manipulation Skills from Human Demonstrations**. *arXiv, 2024.* [[paper](https://arxiv.org/abs/2410.02477)] `Humanoid` `Dexterous` `RL` `IL` `Sim`
- **Bi-Touch: Bimanual Tactile Manipulation with Sim-to-Real Deep Reinforcement Learning**. *IEEE Robotics and Automation Letters, 2023.* [[paper](https://arxiv.org/abs/2307.06423)] `Tactile` `RL` `Sim-to-Real` `Real` `Sim`

## Datasets, Benchmarks, and Platforms

- **DUALingo: A Dual-Hand Instruction-Guided Dataset for Affordance Grounding on 3D Objects**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2611.31919)] [[project](https://nycu-pair-labs.github.io/DUALingo/)] `Dataset` `Affordance` `3D` `Bimanual`
  Provides 271,000 role-aware dual-hand tasks over 71,000 objects with cooperative surface-affordance heatmaps.
- **FabricBench: A Standardized Policy Benchmark for Bimanual Fabric Manipulation with a Contact-Driven Deformable Simulator**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2611.31577)] `Benchmark` `Deformable` `Dataset` `Bimanual` `Sim`
  Defines six fabric tasks, 10,000 simulation-ready assets, and contact-driven evaluation of configuration and appearance generalization.
- **HIVE-Bench: Evaluating Patch-Level Visual Representations for Egocentric Robot Manipulation**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2611.30813)] `Benchmark` `Representation` `Egocentric` `Bimanual` `Sim`
  Compares 20 visual encoders on 24 egocentric bimanual tasks under controlled policy and adaptation settings.
- **RoboColosseum: Evaluating Physical Intelligence at Scale In-The-Wild**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2611.02497)] [[project](https://robocolosseum.ai/)] `Benchmark` `VLA` `Multi-Embodiment` `Bimanual-evaluated` `Real`
  Standardizes distributed physical evaluation across four embodiments, including Bimanual-YAM, with open and fine-tuning tracks.
- **ClothDojo: Learned Data Generation and Benchmarking for Bimanual Garment Flattening and Folding**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2611.01190)] [[project](https://clothdojo.github.io/)] `Benchmark` `Data Generation` `Deformable` `Bimanual` `Sim`
  Generates adaptive cloth trajectories at scale and evaluates closed-loop flattening and folding across garments and initial states.
- **UMI-Live for In-The-Wild Bimanual Robotics Data Collection**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.39385)] `Platform` `Dataset` `UMI` `Teleoperation` `Real`
  Releases a full-stack open-source bimanual UMI system with onboard sensing, reconstruction, and training-ready data pipelines.
- **DexSuite: An All-in-One Framework for Dexterous Manipulation Across Arms, Hands, and Tasks**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.37799)] [[project](https://dexsuiteorg.github.io/)] `Benchmark` `Platform` `Dexterous` `Dataset` `Sim`
  Provides 30 tasks, thousands of bimanual embodiment pairs, integrated teleoperation and tactile simulation, and 4,700 successful episodes.
- **BiDex-100: A Comprehensive Benchmark for Bimanual Dexterous Manipulation Across 100+ Simulation Tasks**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.25459)] `Benchmark` `Dexterous` `Generalization` `Long-Horizon` `Sim`
  Covers 106 tasks and matched OOD variants across generalization, instruction following, few demonstrations, long horizon, and memory.
- **MABEL: An Open Anthropomorphic Mobile Bimanual Platform for Teleoperation and Learning**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2611.04083)] [[project](https://robotmabel.github.io/website/)] `Platform` `Mobile Manipulation` `Dexterous` `Teleoperation` `Real`
  Introduces an open-source 56-DoF mobile bimanual robot with dexterous hands, adjustable reach, active perception, and XR teleoperation.
- **BiGym 2.0: Benchmarking Learned and Agent-Developed Policies for Humanoid Household Manipulation**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.07594)] [[code](https://github.com/swirl-uk/BiGym2)] `Benchmark` `Humanoid` `Coding Agent` `VLA` `RL` `Sim`
  Benchmarks VLA fine-tuning, imitation learning, demo-driven RL, and coding agents on 20 Unitree G1 household tasks.
- **DexJoCo-X: Benchmarking Action Representations for Multi-Hand Dexterous Manipulation**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.03278)] [[project](https://jxw-wei.github.io/DexJoCo-X-website/)] `Benchmark` `Action Representation` `Dexterous` `Multi-Embodiment` `Sim`
  Enables controlled comparison across seven hands, six single-arm and bimanual tasks, and 2,100 balanced demonstrations.
- **FineART: Fine-Grained Annotated Robotic Trajectory Dataset and Vision-Language-Action Model for Bimanual Manipulation**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2609.36416)] [[code](https://github.com/huggingface/lerobot)] `Dataset` `VLA` `Long-Horizon` `Subtask Annotation` `Real`
  Releases 40,543 episodes with 533,913 subtask annotations across 151 bimanual tasks and trains a subtask-predictive VLA.
- **MEVION: Low-Cost Open-Source Data Collection System for Powerful and High-Speed Dual-Arm Manipulation**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2607.17970)] [[code](https://github.com/haraduka/mevion)] `Platform` `Teleoperation` `IL` `Real`
  Open-source dual-arm data-collection hardware designed for higher-force and faster manipulation, with imitation-learning demonstrations.
- **DexTele: A Dual-Arm Dexterous Teleoperation System Based on Motion Retargeting and Adaptive Force Control**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2607.05883)] `Platform` `Teleoperation` `VLM` `Dexterous` `Real`
  Combines learned motion retargeting with VLM-guided adaptive force control for cross-platform dexterous teleoperation.
- **DuoBench: A Reproducible Benchmark for Bimanual Manipulation in Simulation and the Real World**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2606.11901)] [[project](https://duobench.github.io/)] `Benchmark` `Dataset` `Coordination` `Real` `Sim`
  Eleven FR3 Duo tasks across four coordination categories, with stage-based evaluation, teleoperated datasets, and partial real-world reproduction.
- **BiCoord: A Bimanual Manipulation Benchmark towards Long-Horizon Spatial-Temporal Coordination**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2604.05831)] [[project](https://buaa-colalab.github.io/BiCoord/)] `Benchmark` `Long-Horizon` `Coordination` `Sim`
- **ST-BiBench: Benchmarking Multi-Stream Multimodal Coordination in Bimanual Embodied Tasks for MLLMs**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2602.08392)] `Benchmark` `MLLM` `Planning` `Control`
- **RoboCOIN: An Open-Sourced Bimanual Robotic Data Collection for Integrated Manipulation**. *arXiv, 2025.* [[paper](https://arxiv.org/abs/2511.17441)] [[project](https://FlagOpen.github.io/RoboCOIN/)] `Dataset` `Multi-Embodiment` `Real`
- **RoboEval: Where Robotic Manipulation Meets Structured and Scalable Evaluation**. *arXiv, 2025.* [[paper](https://arxiv.org/abs/2507.00435)] [[project](https://robo-eval.github.io/)] `Benchmark` `Diagnostics` `Dataset` `Sim`
- **Benchmarking Generalizable Bimanual Manipulation: RoboTwin Dual-Arm Collaboration Challenge at CVPR 2025 MEIS Workshop**. *arXiv, 2025.* [[paper](https://arxiv.org/abs/2506.23351)] [[challenge](https://robotwin-benchmark.github.io/cvpr-2025-challenge/)] `Benchmark` `Real` `Sim`
- **RoboTwin 2.0: A Scalable Data Generator and Benchmark with Strong Domain Randomization for Robust Bimanual Robotic Manipulation**. *arXiv, 2025.* [[paper](https://arxiv.org/abs/2506.18088)] [[project](https://robotwin-platform.github.io/)] [[code](https://github.com/robotwin-Platform/robotwin)] `Benchmark` `Dataset` `Domain Randomization` `Sim-to-Real`
- **PerAct2: Benchmarking and Learning for Robotic Bimanual Manipulation Tasks**. *CoRL Workshop, 2024.* [[paper](https://arxiv.org/abs/2407.00278)] [[project](http://bimanual.github.io/)] `Benchmark` `VLA` `IL` `Sim`
- **Empowering Embodied Manipulation: A Bimanual-Mobile Robot Manipulation Dataset for Household Tasks**. *arXiv, 2024.* [[paper](https://arxiv.org/abs/2405.18860)] [[project](https://embodiedrobot.github.io/)] `Dataset` `Mobile Manipulation` `Real`
- **RoboTwin: Dual-Arm Robot Benchmark with Generative Digital Twins**. *CVPR, 2024.* [[paper](https://arxiv.org/abs/2409.02920)] [[project](https://robotwin-platform.github.io/)] `Benchmark` `Data Generation` `Sim`
- **The KIT Bimanual Manipulation Dataset**. *Humanoids, 2021.* [[paper](https://doi.org/10.1109/HUMANOIDS47582.2021.9555788)] [[dataset](https://motion-database.humanoids.kit.edu/)] `Dataset` `Human Motion`
- **Benchmarking Bimanual Cloth Manipulation**. *IEEE RA-L, 2020.* [[paper](https://ieeexplore.ieee.org/document/8957044)] `Benchmark` `Deformable` `Real`

## Related General Robot-Learning Methods

- **RTPolicy: Real-Time (32.9 Hz) Multi-View Visuomotor Policy for Robotic Manipulation on Edge Devices**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.41625)] [[project](https://d-robotics-ai-lab.github.io/RTPolicy.project)] `Flow` `Efficient Inference` `Bimanual-evaluated` `Real` `Sim`
  Compresses multi-view features for real-time action generation on edge hardware and evaluates asynchronous execution on a physical bimanual platform.
- **ODE Policy: Robot Learning via Action Dynamics, Not Actions**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2611.01729)] `IL` `RL` `Continuous-Time` `Bimanual-evaluated` `Real` `Sim`
  Learns action vector fields whose integration produces continuous trajectories, with evaluation on real dual-arm manipulation.
- **RoboPace: Contact-Aware Time-Optimal Retiming for Action-Chunk Policies**. *arXiv, 2026.* [[paper](https://arxiv.org/abs/2610.09696)] [[project](https://research.airoa.io/publications/robopace/)] `VLA` `Retiming` `Contact` `Bimanual-evaluated` `Real`
  Retimes action chunks online to move quickly in free space while respecting contact-dependent speed and robot constraints.
These papers are not exclusively about bimanual manipulation, but are frequently used as architectures, baselines, or conceptual foundations in bimanual work.

- **pi0.5: A Vision-Language-Action Model with Open-World Generalization**. *arXiv, 2025.* [[paper](https://arxiv.org/abs/2504.16054)] `FM` `VLA` `Bimanual-evaluated`
- **Fine-Tuning Vision-Language-Action Models: Optimizing Speed and Success**. *RSS, 2025.* [[paper](https://arxiv.org/abs/2502.19645)] [[project](https://openvla-oft.github.io/)] [[code](https://github.com/moojink/openvla-oft)] `VLA` `Fine-Tuning` `Bimanual-evaluated` `Real`
- **pi0: A Vision-Language-Action Flow Model for General Robot Control**. *arXiv, 2024.* [[paper](https://arxiv.org/abs/2410.24164)] `FM` `VLA` `Flow` `Bimanual-evaluated`
- **3D Diffusion Policy: Generalizable Visuomotor Policy Learning via Simple 3D Representations**. *RSS, 2024.* [[paper](https://arxiv.org/abs/2403.03954)] [[project](https://3d-diffusion-policy.github.io/)] `Diffusion` `IL` `Bimanual Baseline`
- **Diffusion Policy: Visuomotor Policy Learning via Action Diffusion**. *RSS, 2023.* [[paper](https://arxiv.org/abs/2303.04137)] [[project](https://diffusion-policy.cs.columbia.edu/)] `Diffusion` `IL` `Bimanual Baseline`

## Contributing

This project is actively maintained, and contributions are welcome through [pull requests](https://github.com/Destiny000621/awesome-bimanual-robot-learning/pulls) or [issues](https://github.com/Destiny000621/awesome-bimanual-robot-learning/issues). Missing papers, corrected metadata, code releases, project pages, and improved classifications are all useful contributions.

Please add papers only when they satisfy at least one criterion:

1. The method explicitly addresses bimanual or dual-arm coordination.
2. The paper introduces a bimanual dataset, benchmark, platform, or evaluation protocol.
3. A general robot-learning method reports substantive bimanual experiments and is clearly marked **Bimanual-evaluated**.

Use the following format:

```markdown
- **Paper Title**. *Venue, Year.* [[paper](URL)] [[project](URL)] [[code](URL)] `Tag1` `Tag2`
```

Please prefer the archival paper or arXiv abstract URL, verify the title and year, place the paper in its primary methodological category, and avoid duplicate entries.

## Citation

If this repository helps your research, please consider citing it:

```bibtex
@misc{awesome_bimanual_robot_learning,
  title        = {Awesome Robot Learning for Bimanual Manipulation},
  author       = {Sichang Su},
  year         = {2026},
  howpublished = {\url{https://github.com/Destiny000621/awesome-bimanual-robot-learning}},
  note         = {A curated bibliography for robot learning in bimanual and dual-arm manipulation}
}
```

## Related Collections

- [awesome-bimanual-manipulation](https://github.com/Skylark0924/awesome-bimanual-manipulation): broad collection covering learning, modeling, planning, control, teleoperation, devices, and applications.
- [Awesome Embodied AI](https://github.com/fendouai/awesome-embodied-ai): robotics resource index with bimanual robot-learning policies, datasets, simulation environments, and benchmarks.
- [Awesome RL for Multimodal Foundation Models](https://github.com/weijiawu/Awesome-RL-for-Multimodal-Foundation-Models): a large, actively maintained bibliography whose presentation and contribution workflow inspired parts of this repository.

## Acknowledgments

This repository builds on the community effort behind existing bimanual-manipulation bibliographies while focusing specifically on modern robot learning and foundation-model methods.

If this collection helps your research, please consider giving it a star and contributing missing work.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=Destiny000621/awesome-bimanual-robot-learning&type=Date)](https://www.star-history.com/#Destiny000621/awesome-bimanual-robot-learning&Date)
