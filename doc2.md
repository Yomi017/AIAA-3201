
# Document 2: Project 2 - Visual Navigation in 3D Environments (Instruction Document)

**Project 2: Visual Navigation in 3D Environments**  
AIAA 3201—Introduction to Computer Vision  
Term Project Instruction  
Spring 2026  

## 1 Overview

**Core Task:** The goal of this project is to experience the evolution of Zero-Shot Object Navigation (ZSON) from basic 2D visual-language alignments to complex, LLM-driven cognitive planning.

1. Start with early ZSON baselines to understand how Vision-Language Models (VLMs) provide semantic priors for mapping and frontier exploration.
2. Challenge complex, high-fidelity environments (e.g., occlusions, visual distractors, multi-floor spaces) by implementing SOTA online 3D Scene Graphs or adaptive exploration strategies.
3. Explore generative priors and cognitive enhancement to resolve hallucinations and bridging the semantic gaps without massive computational overhead.

**Key Concepts:**
* **Zero-Shot Perception:** Visual-Language Feature Alignment.
* **Spatial Representation:** 2D Frontier Maps vs. Online 3D Scene Graphs.
* **Cognitive Planning:** LLM-Prompted Routing and Adaptive Exploration.
* **Generative AI:** LLM Reflection & Generative Visual Priors.

**Group Size:** 2 students per group.

## 2 Submission Requirements

* **PDF Report (Mandatory):**
  * **Format:** Use the CVPR LaTeX Template. The length must be **6–8 pages** (excluding references).
  * **ArXiv Upload:** You are required to upload your final report to **arXiv**. Remember to change the “REVIEW version” to “CAMERA-READY version” in template.
  * **Content Requirements:**
    1. **Abstract & Introduction:** Background, motivation and solution overview. **Explicitly include your GitHub repository link at the end of abstract.**
    2. **Related Work:** You must review and cite **at least** all papers listed in the Reference Section (Section 4). Expanding beyond this list is encouraged.
    3. **Method:** Explain the technical roadmaps **in your own words**.
    4. **Experiments:** Present quantitative results (Tables) and qualitative analysis (Figures).
    5. **Conclusion:** Summary, limitations, and future work.

* **Code (Mandatory):** Upload your code to a public **GitHub repository** with a clear `README.md` explaining how to run it. Do not submit raw code files.

* **Demo & Trajectories (Mandatory):** You are required to submit rendered trajectory videos (top-down view + egocentric view) for the evaluation episodes on the mandatory datasets. Pack them into a zip file named `navigation_results.zip` and upload it to Canvas.

**Important Tips for Success**
* **Method Flexibility:** You are encouraged to follow our suggested roadmap, but you are also free to design your own optimal method. Strict adherence to the “Implementation Roadmap” is not mandatory as long as the core tasks are fulfilled.
* **Completeness:** All three parts are mandatory. If you fail to complete Part 3, you must discuss the reasons and demonstrate failure cases to receive decent score. Ignoring it completely will result in an “Incomplete” grade.
* **Visuals:** Clean and aesthetic visualizations (e.g., flowcharts, generated top-down semantic maps, scene graph topologies) are crucial for a Computer Vision course and will significantly improve your score.
* **Dataset Scope:** Completing only the mandatory datasets ensures a passing grade. To achieve a high score, you are expected to report experimental results on additional data.
* **Citations:** Ensure all related works and methods are correctly cited.

## 3 Guide to Start

To help you get started efficiently, we recommend the following workflow:

1. **Step 1: Literature Review.** Carefully read the papers listed in the Recommended Reading List (Section 4). Understanding the core concepts of Zero-Shot Object Navigation (ZSON) [1] and Frontier mapping [2] is crucial before coding.
2. **Step 2: Code Familiarization.** Clone the official repositories of the baseline simulators (e.g., Habitat-Sim [8] or AI2-THOR [6]). Run their provided demos to ensure your environment is set up and you understand the RGB-D input and action outputs.
3. **Step 3: Experimentation.** Run the methods on the Mandatory Datasets (see Section 6.1). Adjust code as required by the roadmap. Save your visualization results.
4. **Step 4: Writing & Submission.** Organize your results into tables and figures. Write your report using the CVPR template, citing ALL the references. Finally, upload your report to arXiv and submit the PDF report to Canvas.

## 4 Recommended Reading List

To help you build a solid understanding and explore advanced topics, the recommended readings are categorized into four core directions:
* **ZSON Baselines & Foundations:** ZSON [1], VLFM [2], CoW [14]
* **SOTA 3D, Graph & Memory Navigation:** ConceptGraphs [11], SG-Nav [3], MG-Nav [12]
* **Adaptive & Universal Exploration:** ApexNav [4], UniGoal [13], CogNav [15], Stairway to Success [5]
* **Multi Agent:** PARTNR[17]

## 5 Implementation Roadmap

### 5.1 Part 1: The Baseline – 2D Semantic Mapping & Zero-Shot Priors
**Goal:** Understand how Vision-Language Models (VLMs) like CLIP provide semantic priors for mapping and exploration in an unseen 3D simulated environment.

**1. Feature Extraction & Mapping**
* **Plan A (Feature Matching):** Implement the core logic of **ZSON [1]**. Extract CLIP image embeddings from the egocentric RGB stream and project them into a top-down spatial map. Navigate by computing the cosine similarity between the map’s region embeddings and the text goal embedding.
* **Plan B (Frontier Evaluation):** Implement **VLFM [2]**. Instead of just mapping features, build a Vision-Language Frontier Map. Use a pre-trained VLM to score the “semantic promise” of unexplored frontiers based on the current RGB observation, and prioritize navigating to the frontier with the highest score.

**2. Key Analysis**
* Compare the exploration efficiency between Plan A (dense feature matching) and Plan B (frontier-based heuristic).
* Discuss the limitations of relying purely on 2D map projections and simple VLM scores when dealing with heavily occluded targets.
* **Output:** Generate trajectory videos and top-down semantic maps for both plans. Compare their Success Rate (SR) and Success weighted by Path Length (SPL).

### 5.2 Part 2: SOTA Reproduction – LLM-Driven & Adaptive 3D Navigation
**Goal:** Move away from “blind” heuristic exploration and handle the core challenges of complex real-world navigation: weak semantic cues, 3D structural reasoning, and cross-floor topology.  
**Requirement:** Choose ONE of the following advanced frameworks to reproduce.

* **Option A: LLM-Guided 3D Scene Graphs (Recommended: SG-Nav [3]).**
  * *System Loop:* Implement an online 3D Scene Graph builder. Extract objects and their spatial relationships from RGB-D frames.
  * *Planning:* Feed the extracted textual 3D scene graph into an LLM. Prompt the LLM to output a sequence of navigational sub-goals based on commonsense reasoning.
* **Option B: Adaptive Target-Centric Exploration (Recommended: ApexNav [4]).**
  * *System Loop:* Implement a dual-mode exploration strategy.
  * *Planning:* Dynamically switch between semantic-driven exploration (when cues are strong) and geometry-driven exploration (when cues are weak/confusing). Maintain a target-centric memory to fuse multi-frame semantic confidence, filtering out visual distractors.
* **Option C: Vertical Space Reasoning (Recommended: Stairway to Success [5]).**
  * *System Loop:* Address the often-ignored vertical dimension. Implement a coarse-to-fine exploration pipeline that perceives stairs and multi-floor structures.
  * *Planning:* Use an LLM-driven floor-aware planner to reason which floor the target is likely on, navigate to the stairs, transition floors, and execute fine-grained object search.

### 5.3 Part 3: Generative Prior & Cognitive Enhancement (Research)
**Goal:** Use generative models or large language models to resolve planning failures and semantic ambiguity in zero-shot navigation, strictly within computational constraints. Choose one of direction below:

* **Generative Prior & Reasoning:** Generate semantic or visual priors to guide exploration.
  * *Reference the LLM-Reflection paradigm:* Introduce a **“Self-Correction/Reflection” prompting mechanism** for the LLM planner. When the agent gets stuck, prompt the LLM to analyze its brief failure history and generate a pseudo-waypoint to escape the local optimum.
  * *Reference the Generative Augmentation method:* Use a lightweight Text-to-Image model offline to generate multiple visual variants of the target object. Extract CLIP embeddings from these generated images to create a robust, multi-modal target embedding for better online matching.
* **Confidence Fusion (Advanced):** To mitigate LLM/Generative hallucinations, design a **Confidence Thresholding Mechanism**. Evaluate the entropy or probability scores of the output to automatically reject unreliable reasoning and revert to safe, heuristic exploration.
* **Consistency-Aware Memory (Advanced):** Address the temporal flickering inherent in zero-shot visual models. Use basic geometric constraints or an Exponential Moving Average (EMA) memory bank to automatically **smooth and down-weight unreliable semantic observations** during online graph/map construction.
* **Multi-Agent Collaborative Exploration (Advanced):** Extend the zero-shot framework to a multi-agent setting to improve search efficiency. Design a **Shared Semantic Memory** (e.g., a synchronized topological map) and an LLM-driven intent-broadcasting mechanism to dynamically distribute search zones and prevent redundant exploration.

**Output:** Compare navigation metrics (SR and SPL) of “Standard SOTA Pipeline (Part 2)” vs. “Enhanced Pipeline (Part 3)”.

## 6 Dataset & Evaluation

### 6.1 Environments & Datasets
1. **Simulator Platform (Mandatory):** Choose either **Habitat-Sim [8]** or **AI2-THOR [6]**. Both provide python APIs for controlling an agent in realistic 3D environments.
2. **HM3D / MP3D (Mandatory) & Multi-floor Datasets (Optional but Recommended):** Standard academic datasets [9, 16] providing high-fidelity, complex building-scale indoor environments (necessary for evaluating multi-floor topologies like Stairway to Success). Required for high scores.

### 6.2 Metrics (Mandatory)
* **Navigation Performance:** Success Rate (SR) and Success weighted by Path Length (SPL) [10]. Calculate only for experiments running the full navigation policy.
* **Qualitative Evaluation:** Visual comparison of the top-down semantic maps, scene graphs, or agent trajectories generated by the baseline vs. your SOTA/Enhanced pipeline.

## References
[1] Arjun Majumdar, et al. “ZSON: Zero-Shot Object-Goal Navigation using Multimodal Goal Embeddings.” *Advances in Neural Information Processing Systems (NeurIPS)*, 2022.  
[2] Naoki Yokoyama, et al. “VLFM: Vision-Language Frontier Maps for Zero-Shot Semantic Navigation.” *IEEE International Conference on Robotics and Automation (ICRA)*, 2024.  
[3] Hang Yin, et al. “SG-Nav: Online 3D Scene Graph Prompting for LLM-based Zero-shot Object Navigation.” *Advances in Neural Information Processing Systems (NeurIPS)*, 2024.  
[4] Mingjie Zhang, et al. “ApexNav: An Adaptive Exploration Strategy for Zero-Shot Object Navigation with Target-centric Semantic Fusion.” *IEEE Robotics and Automation Letters (RA-L)*, 2025.  
[5] Zeying Gong, et al. “Stairway to Success: An Online Floor-Aware Zero-Shot Object-Goal Navigation Framework via LLM-Driven Coarse-to-Fine Exploration.” *IEEE Robotics and Automation Letters (RA-L)*, 2026.  
[6] Kolve, E., et al. “AI2-THOR: An Interactive 3D Environment for Visual AI.” *arXiv*, 2017.  
[7] Xia, F., et al. “Gibson env: Real-world perception for embodied agents.” *CVPR*, 2018.  
[8] Savva, M., et al. “Habitat: A Platform for Embodied AI Research.” *ICCV*, 2019.  
[9] Ramakrishnan, S. K., et al. “Habitat-Matterport 3D Dataset (HM3D): 1000 Large-scale 3D Environments for Embodied AI.” *NeurIPS*, 2021.  
[10] Anderson, P., et al. “On evaluation of embodied navigation agents.” *arXiv preprint arXiv:1807.06757*, 2018.  
[11] Qiao Gu, et al. “ConceptGraphs: Open-vocabulary 3D scene graphs for perception and planning.” *IEEE International Conference on Robotics and Automation (ICRA)*, 2024.  
[12] Bo Wang, Jiehong Lin, Chenzhi Liu, et al. “MG-Nav: Dual-Scale Visual Navigation via Sparse Spatial Memory.” *arXiv preprint arXiv:2511.22609*, 2025.  
[13] Hang Yin, et al. “UniGoal: Navigate to Any Goal in Zero-shot.” *Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)*, 2025.  
[14] Samir Yitzhak Gadre, et al. “CoW: CLIP on Wheels for Zero-Shot Object Navigation.” *IEEE Robotics and Automation Letters (RA-L)*, 2023.  
[15] Yihan Cao, Jiazhao Zhang, Zhinan Yu, Shuzhen Liu, Zheng Qin, Qin Zou, Bo Du, and Kai Xu. “CogNav: Cognitive Process Modeling for Object Goal Navigation with LLMs.” *Proceedings of the IEEE/CVF International Conference on Computer Vision (ICCV)*, 2025.  
[16] Angel Chang, Angela Dai, Thomas Funkhouser, Maciej Halber, Matthias Niessner, Manolis Savva, Shuran Song, Andy Zeng, and Yinda Zhang. “Matterport3D: Learning from RGB-D Data in Indoor Environments.” *International Conference on 3D Vision (3DV)*, 2017.  
[17] Matthew Chang, et al. “PARTNR: A Benchmark for Planning and Reasoning in Embodied Multi-agent Tasks.” *arXiv preprint arXiv:2411.00081*, 2024.