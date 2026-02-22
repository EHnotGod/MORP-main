# Embodied Intelligence: A Comprehensive Survey of Advances in 2025-2026

## I. Foundation Models and Vision-Language-Action (VLA) Models

### 1.1 Core Architecture and Innovation

Vision-Language-Action (VLA) models have emerged as the dominant paradigm in embodied AI, representing a fundamental shift from traditional robotic systems with hand-crafted perception pipelines to unified neural networks that directly map visual observations and text instructions to executable robot actions. The technical foundation consists of two primary architectural stages: a pre-trained vision-language model (VLM) serving as the perception and reasoning core, encoding camera images and language instructions into shared latent representations, followed by an action decoder transforming these representations into continuous or discrete executable actions.

Two primary approaches have crystallized for action representation: **discrete token output** used by models like RT-2 and OpenVLA, which represents motion primitives as token sequences enabling language-model-like training, and **continuous output via diffusion models** employed by π0, enabling accurate dexterity and high-frequency control up to 50Hz. The discrete approach maintains compatibility with language model architectures but may limit spatial precision, while continuous approaches achieve superior accuracy for contact-rich manipulation tasks.

### 1.2 Leading VLA Models

**OpenVLA** (Stanford, 2024-2025): A 7-billion parameter open-source breakthrough trained on the Open X-Embodiment dataset containing over 1 million episodes across 22 robot embodiments. OpenVLA fuses image features using DINOv2 and CLIP with a Llama-2 language backbone, achieving performance comparable to larger proprietary models while democratizing access to state-of-the-art vision-language-action capabilities for research institutions and smaller companies.

**RT-2 and RT-X Family** (Google DeepMind): RT-2 takes camera images paired with text descriptions and outputs discretized robot actions as discrete tokens, demonstrating substantially stronger generalization through multi-step reasoning using chain-of-thought approaches. RT-X models trained on 1M+ trajectories across 22 robot embodiments show how cross-embodiment pretraining enables better transfer learning, with RT-2-X (55B parameters) achieving superior performance across diverse platforms.

**Physical Intelligence π0 and π0.5**: π0 combines a 3B Paligemma VLM backbone with a 300M diffusion model action expert, while π0.5 extends through co-training on heterogeneous tasks achieving broadly generalizable real-world manipulation. π0.5 demonstrates for the first time that end-to-end learning enables robotic systems to perform long-horizon dexterous tasks like cleaning entire kitchens or bedrooms in entirely new homes without prior exposure.

**NVIDIA Isaac GR00T N1**: The world's first open humanoid robot foundation model with dual-system architecture—"System 1" for fast reflexive actions and "System 2" for deliberate decision-making. Trained on human demonstrations combined with massive synthetic data from NVIDIA Omniverse, GR00T N1 generalizes across common manipulation tasks and complex multi-step behaviors requiring long context.

**Google DeepMind Gemini Robotics 1.5**: Incorporates advanced embodied reasoning capabilities for understanding physical spaces, planning multi-step behaviors, and logical decision-making. The model performs complex tasks requiring fine motor skills from folding origami to preparing salads, adapting to diverse embodiments from bimanual arms to humanoid platforms.

**Figure AI's Helix**: A decoupled architecture combining a large VLM for scene understanding with a fast visuomotor policy for real-time control, trained on approximately 500 hours of robot teleoperation paired with automatically generated text descriptions. Helix achieves human-level capability in bimanual manipulation tasks and scales to complex humanoid embodiments.

### 1.3 Trends in 2025-2026

The explosive growth of VLA research is evidenced by 164 submissions to ICLR 2026 focusing on vision-language-action models, representing dramatic acceleration in the field. **Discrete diffusion VLAs** have gained prominence as they generate action sequences in parallel rather than sequentially, requiring only a few forward passes compared to hundreds for autoregressive approaches, significantly improving inference speed. **Embodied Chain-of-Thought (ECoT)** approaches now bridge action generation with intermediate visual and textual reasoning steps, incorporating subtasks, bounding-box predictions, and 2D motion trajectories to improve task grounding and generalization performance. Novel tokenizer designs combining Residual Vector Quantization for higher compression with spline-based parameterizations for smooth trajectories have emerged, alongside integration of video prediction models providing rich temporal dynamics representations. The convergence toward unified multimodal architectures demonstrates the field's maturation from specialized robotic control to general-purpose physical intelligence capable of few-shot adaptation across diverse tasks and embodiments.

---

## II. Robotic Manipulation and Dexterous Control

### 2.1 Hardware Evolution

Recent hardware developments have dramatically expanded manipulation capabilities available to robot learning researchers. Figure AI's seventh-generation robotic hand features over 20 degrees of freedom with advanced force feedback sensors enabling precise manipulation of fragile objects. Sanctuary AI developed unique miniaturized hydraulic valve technology offering an order of magnitude higher power density than cable systems, enabling 21-DoF hands to perform in-hand manipulation—reorienting objects while maintaining grasp. Their hydraulic approach achieves exceptional strength, speed, and controllability with tests showing over 2 billion cycles without leakage or degradation.

Tesla's humanoid platform incorporates 55-DoF hands enabling superhuman precision, while companies like Kyber Labs and Magic Lab have demonstrated advanced dexterity through threading needles and performing acrobatic flips. The proliferation of capable dexterous hardware platforms has created unprecedented opportunities for learning-based approaches to develop sophisticated manipulation skills beyond traditional industrial grippers.

### 2.2 Interactive Imitation Learning

Dexterous manipulation research in 2025-2026 emphasizes **interactive imitation learning**, where human feedback actively refines robot behavior during training. This approach addresses the critical challenge that existing learning methods struggle to capture subtle coordination required for fine manipulation. Researchers demonstrated 33% improvement in fine-tuning performance on household manipulation tasks using two 16-DoF robotic hands by providing residual action corrections on top of policy outputs or complete teleoperated control when necessary. This correction-driven approach mitigates covariate shift—the fundamental problem where policies encounter states during autonomous execution differing significantly from training demonstration distributions.

Key techniques involve collecting datasets through teleoperation using intuitive interfaces that preserve natural human movement patterns, then using interactive feedback to correct and refine policies during training. The human-in-the-loop paradigm proves particularly valuable for contact-rich tasks requiring delicate force control, where subtle adjustments distinguish success from failure.

### 2.3 Large-Scale Manipulation Datasets

**Open X-Embodiment Dataset**: Over 1 million real robot trajectories spanning 22 different robot embodiments from single arms to bimanual and quadrupedal systems. This collaborative effort involved 21 institutions pooling 60 existing datasets from 34 robotic research labs worldwide, establishing unprecedented scale and diversity for cross-embodiment robot learning.

**DROID Dataset** (Distributed Robot Interaction Dataset): 76,000 demonstration trajectories totaling 350 hours of interaction data collected across 564 scenes and 86 tasks by 50 data collectors in North America, Asia, and Europe over 12 months. Geographically distributed collection captures natural environmental and cultural variations, with training on DROID leading to policies with higher performance, greater robustness, and improved generalization compared to single-location datasets.

**RH20T Dataset**: Over 110,000 contact-rich robot manipulation sequences across diverse skills, contexts, robots, and camera viewpoints all collected in the real world. Each platform contains robots with force-torque sensors, grippers with in-hand cameras, multiple calibrated global RGBD cameras, and microphones, enabling multimodal data collection including visual, force, audio, and action information along with corresponding human demonstration videos.

**EgoDex**: 829 hours of egocentric video with paired 3D hand and finger tracking collected using Apple Vision Pro, covering 194 different tabletop tasks from tying shoelaces to folding laundry. The egocentric perspective directly addresses perception-action alignment problems where third-person views create mismatches between training and deployment perspectives, leveraging Apple's on-device SLAM capabilities for precise 3D hand tracking.

### 2.4 Sim-to-Real Transfer Advances

Sim-to-real transfer has emerged as critical infrastructure for scaling robot learning without prohibitive real-world experimentation costs. The 2025 comprehensive guide identifies key strategies including domain randomization (varying simulation parameters to force robustness), system identification (tuning simulator parameters to match observed behavior), and staged real-world validation. The most reliable pipelines combine multiple techniques: training in simulation with heavy randomization, fine-tuning on limited real data, and incremental validation across complexity levels.

Recent research demonstrates that world models trained on simulator data can achieve effective online imitation learning through leveraging robot simulators for policy optimization. By combining online imitation pretraining with offline fine-tuning, researchers achieved improvements of 31.7% in sim-to-sim transfer and 23.3% in sim-to-real transfer over offline imitation learning baselines.

### 2.5 Trends in 2025-2026

The manipulation domain in 2025-2026 is characterized by convergence of capable dexterous hardware, massive-scale diverse datasets, and sophisticated learning algorithms enabling generalist policies. The dramatic growth in dataset scale—with RH20T exceeding 110,000 sequences and Open X-Embodiment surpassing 1 million trajectories—provides the data foundation for emergent generalization capabilities across diverse objects, tasks, and environments. Interactive imitation learning has proven critical for contact-rich tasks where subtle force control distinguishes success from failure, with human-in-the-loop correction enabling 33% performance improvements. Hardware evolution toward anthropomorphic multi-fingered hands with high DoF counts and sophisticated tactile sensing enables in-hand manipulation previously restricted to human operators. The maturation of sim-to-real transfer methodology combining domain randomization, system identification, and staged validation has established reliable pathways from simulated training to real-world deployment, with demonstrated improvements exceeding 30% over baselines.

---

## III. Mobile Manipulation and Whole-Body Coordination

### 3.1 Hardware Architectures

Mobile manipulation systems present unique hardware design challenges compared to fixed-base or purely mobile platforms. Bimanual arms require significant power and control complexity, torso structures affect balance and reach, while choices between wheeled or legged bases create fundamental trade-offs between stability, mobility, and carrying capacity. The field has seen emergence of diverse form factors: single-arm mobile platforms optimized for industrial logistics, dual-arm humanoids targeting service environments, and quadrupedal robots with arm attachments for extreme terrain navigation combined with manipulation.

The RSS 2025 workshop on mobile manipulation examined how advances in large-scale robot data for tabletop manipulation converge with progress in universal cross-embodiment navigation to create unprecedented opportunities for mobile manipulators operating in unstructured environments. The integration challenge involves coordinating perception, navigation, and manipulation into unified systems capable of long-horizon tasks spanning multiple rooms and environmental contexts.

### 3.2 MoveIt Pro Integration Framework

MoveIt Pro provides integrated infrastructure combining navigation, perception, and manipulation into cohesive workflows. The framework supports mobile manipulation through dedicated Nav2 integration behaviors enabling standard navigation tasks like pose-based goal navigation and path following within the same objective-based architecture used for manipulation. This unified framework ensures modular, reusable, and scalable approaches to whole-body mobile manipulation where movement and task execution are seamlessly coordinated.

Visualization capabilities within MoveIt Pro's interface provide real-time monitoring of occupancy maps, costmaps for obstacle avoidance, and global paths for trajectory planning. Standardized action server integration with Nav2 using action requests allows users to leverage existing navigation stacks while benefiting from MoveIt Pro's high-level task orchestration, enabling mobile manipulators with established navigation pipelines to immediately integrate sophisticated manipulation capabilities.

### 3.3 Multi-Agent Coordination

As embodied AI systems deploy in real-world facilities, orchestrating multiple robots to work collaboratively becomes essential infrastructure. Natural language increasingly serves as the interface for fleet operations, with operators describing tasks in text rather than programming specific waypoints or actions. This paradigm shift lowers barriers to entry for non-roboticists while generating valuable training data as the orchestration layer becomes a data flywheel, where deployed systems automatically produce demonstrations for training improved policies.

Multi-agent coordination requires sophisticated spatial reasoning to avoid inter-robot collisions, task allocation algorithms to efficiently distribute workload, and communication protocols enabling information sharing about environmental state and task progress. The shift toward language-based coordination enables human operators to focus on high-level objectives while autonomous systems handle low-level motion planning and execution.

### 3.4 Trends in 2025-2026

Mobile manipulation has emerged as a critical integration frontier where navigation and manipulation capabilities converge into unified systems capable of long-horizon tasks spanning large-scale environments. The development of standardized frameworks like MoveIt Pro with Nav2 integration establishes infrastructure for seamless coordination between locomotion and manipulation, moving beyond ad-hoc integration toward reusable modular architectures. Natural language-based fleet orchestration represents a paradigm shift enabling non-expert operators to deploy and coordinate multiple robots through intuitive text-based interfaces, simultaneously lowering deployment barriers and generating valuable training data. Hardware diversification continues with single-arm wheeled platforms for industrial logistics, dual-arm humanoids for service environments, and quadrupedal manipulators for extreme terrain, each optimized for specific environmental constraints and task requirements. The convergence of large-scale tabletop manipulation datasets with universal navigation capabilities creates unprecedented opportunities for learning policies that seamlessly integrate perception, navigation, and manipulation across diverse unstructured environments.

---

## IV. Sim-to-Real Transfer and World Models

### 4.1 World Model Systems

World models represent a fundamental paradigm shift in how embodied AI systems understand and interact with physical environments. Rather than predicting the next word like language models, world models predict the next state of physical environments given actions taken within them, enabling planning, reasoning about physics, understanding cause-effect relationships, and maintaining persistent memory of world state over time.

**Genie 3** (Google DeepMind): The first real-time interactive general-purpose world model generating navigable 3D worlds at 24 frames per second from text descriptions. Unlike previous systems requiring significant processing time, Genie 3 produces dynamic photorealistic environments maintaining consistency for several minutes with memory extending back a full minute, enabling users to interact with infinitely diverse worlds in real-time. The breakthrough involves sophisticated handling of auto-regressive frame generation where the model refers to previously generated frames while processing new user inputs multiple times per second.

**Marble** (World Labs, Fei-Fei Li): Focuses on semantic world generation enabling object-level specification and control. Marble generates controlled, semantically meaningful worlds transforming manual scene design into infinite purposeful variation, directly addressing the challenge of generating diverse training data for embodied AI systems with explicit control over object placement, physics properties, and semantic relationships.

**AMI Labs** (Yann LeCun): Raising €500 million at €3 billion valuation to build AI systems understanding physics rather than merely predicting text. LeCun frames world models as "mental models of how the world behaves," enabling systems to imagine sequences of actions and predict their effects. The technical foundation builds on I-JEPA (Image Joint Embedding Predictive Architecture), which learns by predicting representations of image regions from other regions, developing abstract understanding of visual scenes without explicit labels.

**NVIDIA Cosmos**: Industry-scale platform with open world foundation models comprising three model types: **Cosmos-Predict** simulates and predicts future world states in video form, **Cosmos-Transfer** produces high-quality simulations conditioned on spatial control inputs, and **Cosmos-Reason** provides reasoning capabilities for physical AI development. NVIDIA released the reasoning model openly and fully customizable, enabling developers to generate diverse training data using text, image, and video prompts.

### 4.2 Autonomous Driving World Models

**Wayve's GAIA-3**: A generative foundation model with 15 billion parameters specifically for autonomous driving validation, using ten times more data than previous versions across continents, vehicle types, and driving conditions. GAIA-3 enables simulation and stress-testing of autonomous driving models across diverse safety-critical conditions, improving video tokenizers representing objects and lighting effects for more consistent and repeatable evaluation. The model improves visual details, lighting, textures, and road signs representation, particularly valuable for validating edge cases and safety-critical scenarios rarely encountered in real-world testing.

World models address critical limitations in training embodied AI systems, particularly for robotics and autonomous vehicles where understanding physics cannot be learned from text alone. The ability to generate realistic simulations conditioned on actions enables data augmentation for rare scenarios, safe exploration of dangerous situations, and systematic evaluation of policies under diverse conditions.

### 4.3 Sim-to-Real Transfer Methodologies

Comprehensive sim-to-real transfer strategies identified in 2025 include: **domain randomization** varying simulation parameters like lighting, textures, object properties, and dynamics to force robustness across variations; **system identification** tuning simulator parameters to match observed real-world behavior through iterative refinement; **staged real-world validation** incrementally testing policies on progressively complex real-world scenarios; and **reality gap analysis** systematically quantifying differences between simulation and reality to guide simulator improvements.

The most reliable pipelines combine multiple techniques: initial training in simulation with heavy randomization across visual appearance, dynamics parameters, and sensor noise characteristics; fine-tuning on limited real data using techniques like domain adaptation or few-shot learning; and incremental validation starting with constrained scenarios before progressing to full task complexity. This staged approach balances sample efficiency from simulation with real-world validation ensuring robust deployment.

### 4.4 Trends in 2025-2026

World models have transitioned from research curiosities to practical infrastructure enabling safe training, testing, and validation of embodied systems, with real-time interactive systems like Genie 3 generating navigable 3D worlds at 24 FPS representing genuine breakthroughs in generation speed and consistency. Industry-scale platforms like NVIDIA Cosmos with open models for prediction, transfer, and reasoning democratize access to world model capabilities, enabling developers without massive computational resources to generate diverse synthetic training data. Domain-specific world models like Wayve's GAIA-3 demonstrate the value of specialized architectures trained on ten times more domain-relevant data for autonomous driving validation and safety testing across rare scenarios. The maturation of sim-to-real transfer methodology combining domain randomization, system identification, and staged validation has established reliable pathways achieving 30%+ performance improvements over naive transfer. The convergence of world models with VLA policies creates powerful synergies where world models provide safe exploration and data augmentation while VLAs enable direct execution, accelerating the path from simulation training to real-world deployment.

---

## V. Humanoid Robotics and Whole-Body Control

### 5.1 Behavior Foundation Models

**Behavior Foundation Models (BFMs)** emerge as the paradigm addressing fundamental challenges in humanoid whole-body control—coordinating numerous joints, contacts, and actuators to achieve balanced, agile, and safe full-body motions while generalizing across diverse scenarios. Rather than retraining for each new scenario, BFMs leverage large-scale pre-training to learn reusable primitive skills and broad behavioral priors enabling zero-shot or rapid adaptation to downstream tasks.

The evolution of humanoid whole-body control reflects progression from traditional model-based approaches through flexible learning-based systems toward generalist controllers solving broad tasks across diverse scenarios. Early hierarchical task control established theoretical foundations, while later hierarchical quadratic programming solvers enabled real-time performance in multi-task scenarios balancing walking, manipulation, and balance. Whole-body operational space control integrated multiple body parts while handling redundancy and dynamic constraints, setting the stage for learning-based approaches.

**ExBody**: Develops expressive WBC frameworks decoupling upper-body imitation learning for stylistic motions from robust lower-body locomotion, enabling humanoid robots to dynamically adapt gaits while performing diverse movements. This modular approach overcomes instability from full-body imitation caused by morphological mismatches between human demonstrations and robot embodiments.

**HugWBC**: Explores learning versatile locomotion skills without relying on pre-collected motion data, instead automatically generating adaptive behaviors through structured reinforcement learning. By reformulating WBC as a self-supervised command-tracking problem where a general command space dynamically produces feasible velocity, gait, and posture targets during training, this approach establishes new directions for general-purpose humanoid controllers learning robust skills through environmental interaction rather than imitation.

**ModSkill**: Introduces modular frameworks decoupling full-body motion into part-specific skills for individual body parts. This modularization enables efficient and scalable learning where each body part is independently controlled by low-level controllers driven by part-specific skill embeddings, enhancing generalization across various tasks like reaching or striking.

**BFM-Zero**: Successfully deployed BFMs from the Foundation Behavior framework in real-world humanoid robots through key architectural innovations enhancing sim-to-real robustness. The dual-critic architecture augments adversarial imitation objectives with separate critic networks trained to maximize auxiliary stability rewards like action smoothness and joint limit avoidance, critically improving real-world performance.

### 5.2 Cutting-Edge Humanoid Platforms

**Boston Dynamics Atlas**: Developed with the Robotics & AI Institute, demonstrates advanced whole-body learning enabling human-like flips, balance, and balance recovery. All behaviors from natural walking shown at CES 2026 to dynamic acrobatics were trained through reinforcement learning in simulation and transferred to hardware, representing a milestone in sim-to-real transfer for complex locomotion. Enterprise Atlas designed for manufacturing features 56 degrees of freedom and four-digit tactile sensing grippers for precision part handling, with deployment planned at Hyundai Motor Group MetaPlant America by 2028.

**Figure AI's Figure 03**: Third-generation humanoid robot with ground-up hardware and software redesign specifically for Helix, their proprietary VLA AI. The completely redesigned sensory suite features twice the camera frame rate, one-quarter the latency, and 60% wider field of view compared to previous versions. Each hand integrates an embedded palm camera providing redundant close-range visual feedback during grasps, enabling Helix to maintain visual awareness when main cameras are occluded. First-generation internal tactile sensors detect forces as small as three grams, enabling fine-grained dexterous control. The design is engineered for high-volume manufacturing with BotQ initially capable of producing 12,000 robots annually with a goal of 100,000 over four years.

**1X's NEO Home Robot**: Available for pre-order with delivery starting in 2026, represents the world's first consumer-ready humanoid designed for home use. At just 66 pounds with 22-DoF hands and capability to lift over 150 pounds, NEO uses 1X's patented Tendon Drive actuators enabling gentle movements suitable for shared home environments. Operating at only 22 decibels—quieter than modern refrigerators—with machine-washable soft body components. NEO's core AI comprises Redwood—1X's generalist model trained on real-world data enabling continuous learning and skill development.

**Tesla Optimus Gen 3**: Achieved 8.5 miles per hour locomotion capability representing light jogging speed for a machine operating 24/7 without fatigue. The system incorporates 50-actuator hands for superhuman precision, demonstrating rapid hardware evolution driving capabilities forward. Tesla's deployment plan: several thousand units for internal operations in 2025, external sales beginning 2026, target pricing $20,000-$30,000 at mass production scale with 50,000-100,000 units projected by 2026.

**Agibot's Mass Production**: Reached 5,000 mass-produced general-purpose embodied robots in December 2025, demonstrating feasibility of large-scale delivery and proving to the entire industry the viability of mass production for general-purpose embodied robots. Sixteen humanoid robots performed at Shanghai Spring Festival Gala executing complex choreography requiring sophisticated coordination and timing, sustaining complex high-intensity performances for a full hour demonstrating system stability, consistency, and sophistication in coordinated multi-robot operation.

### 5.3 Trends in 2025-2026

The acceleration of humanoid robotics development in 2025-2026 has been startling, with systems progressing from barely walking to performing backflips, coffee pouring, and laundry folding within 24 months, reflecting convergence of improved hardware, sophisticated control algorithms, and large-scale learning-based approaches. Behavior Foundation Models have emerged as the dominant paradigm addressing whole-body coordination challenges through large-scale pre-training learning reusable primitive skills enabling zero-shot or rapid adaptation to downstream tasks, contrasting sharply with prior task-specific approaches. Hardware platforms have achieved genuine human-level capabilities with Atlas demonstrating dynamic acrobatics, Figure 03 incorporating three-gram-sensitive tactile sensors, and Optimus Gen 3 achieving 8.5 mph locomotion—all trained primarily through reinforcement learning in simulation and transferred to hardware. The transition from research prototypes to commercial deployment accelerates dramatically with NEO shipping to homes at $500 monthly subscription, Agibot reaching 5,000 mass-produced units, and Figure planning 12,000-100,000 units annually, demonstrating the field's maturation from laboratory curiosity to deployable commercial product. Modular architectures decoupling upper-body imitation from lower-body locomotion have proven critical for overcoming morphological mismatches between human demonstrations and robot embodiments, enabling expressive movements while maintaining stable locomotion.

---

## VI. Multimodal Learning and Perception Systems

### 6.1 Multimodal Integration in Foundation Models

The dominant paradigm for 2026 AI systems is multimodality—the ability to process and generate synchronized data from diverse sources. Superior datasets integrate various data streams providing holistic scene views, combining visual inputs with tactile, audio, and proprioceptive information to achieve higher accuracy and robustness in complex scenarios. As applications move into high-stakes fields like healthcare and autonomous driving where error margins have effectively vanished, precision becomes defined by "annotation density"—the amount of labeled data within datasets. Development has shifted from simple bounding boxes toward pixel-perfect masks and 3D metadata capturing scene entirety, particularly critical for embodied AI requiring recognition of subtle features like specific object orientations in dense warehouses.

### 6.2 Egocentric Vision for Robot Learning

**Egocentric datasets** solve fundamental perception-action misalignment problems in robot learning by capturing world views from the actor's perspective using head-mounted, wrist-mounted, or robot-mounted cameras. Because vision and action are aligned, egocentric data proves especially effective for learning manipulation and fine-grained interactions where perspective and motion critically matter.

**Ego4D Dataset**: The largest egocentric benchmark at 3,670 hours of daily-life video spanning 74 locations across 9 countries, offering 20 times more footage than previous collections. The scale and diversity enable training models that generalize across cultural contexts, environmental conditions, and task variations.

**EgoDex**: 829 hours of egocentric video with paired 3D hand and finger tracking using Apple Vision Pro, enabling robot learning from first-person demonstrations across 194 diverse manipulation tasks. The precise 3D hand tracking from Apple's on-device SLAM capabilities enables accurate transfer from human demonstrations to robot execution.

**Ego-Exo4D**: Synchronizes egocentric and exocentric views with expert commentary and proficiency ratings, enabling learning of skilled activities across sports, cooking, and repair domains. The dual-perspective approach combines the action-alignment benefits of egocentric views with the spatial reasoning advantages of exocentric perspectives.

### 6.3 Tactile Sensing and Contact-Rich Manipulation

Tactile sensing plays critical roles in advancing embodied robotic intelligence, allowing robots to understand complex contact scenarios, interact with unstructured environments, and perform manipulation more efficiently and robustly. Current robotic tactile capabilities remain far from matching human touch across sensing granularity, coverage, response speed, and other dimensions. IROS 2025 workshop dedicated to tactile robotics brought together experts spanning hardware design, modeling, simulation, grasping, manipulation, and robot learning, addressing novel sensing technologies, graceful degradation for hardware robustness, and integration of tactile feedback into learned policies.

Austrian Robotics Workshop 2026 focused on **Tactile Robotics**, addressing dexterous and sensitive object manipulation and proficient tool use as unsolved challenges despite progress in AI and reinforcement learning. Critical research areas included integrable tactile sensing technologies, tactile gripping systems as mechatronic integrations, and control and regulation of grasping, manipulation, and interaction tasks requiring force feedback.

Figure AI's Figure 03 incorporates first-generation internal tactile sensors enabling force detection as fine as three grams—sensitive enough to distinguish between secure grips and impending slips before they occur. This precision enables fine-grained dexterous control over fragile, irregular, or moving objects where visual feedback alone proves insufficient.

### 6.4 Audio and Multimodal Reasoning

The 2026 AI systems landscape increasingly recognizes audio as critical for embodied agents operating in real-world environments. NEO Home Robot incorporates four beamforming microphones and three-stage speakers enabling conversational interaction and contextual understanding based on auditory cues. This multimodal integration allows robots to understand instructions not just from visual scenes but from natural spoken language in their operating environments, enabling natural human-robot interaction in home settings.

### 6.5 Ultra-High-Resolution Spatial Reasoning

**XLRS-Bench**: Sets new standards for ultra-high-resolution remote sensing evaluation designed specifically for Multimodal Large Language Models. With average images at 8,500 × 8,500 pixels—roughly 10-20 times larger than standard benchmarks—XLRS-Bench includes 45,942 human-annotated vision-language pairs across 16 sub-tasks covering 10 perception and 6 reasoning dimensions. The ultra-high resolution enables evaluation of fine-grained spatial reasoning capabilities essential for robotics applications requiring precise object localization and spatial relationship understanding.

### 6.6 Trends in 2025-2026

Multimodal perception has emerged as essential infrastructure for robust embodied AI, with systems integrating vision, tactile sensing, audio, and proprioception achieving substantially higher performance and robustness than vision-only approaches in complex manipulation tasks. Egocentric datasets like EgoDex with 829 hours of video and precise 3D hand tracking solve fundamental perception-action alignment problems by capturing the world from the actor's perspective, proving especially effective for fine-grained manipulation where perspective critically matters. Tactile sensing advances with sensors detecting forces as fine as three grams enable robots to distinguish secure grips from impending slips before visual feedback indicates problems, proving critical for contact-rich manipulation of fragile or irregular objects. The shift toward ultra-high-resolution datasets with images averaging 8,500 × 8,500 pixels—10-20 times larger than standard benchmarks—addresses the precision requirements of high-stakes applications where annotation density defines performance limits. Multimodal integration combining visual, tactile, audio, and proprioceptive streams has transitioned from research exploration to deployment reality, with commercial platforms like NEO incorporating four beamforming microphones and Figure 03 integrating tactile sensors throughout hands for comprehensive environmental perception enabling robust real-world operation.

---

## VII. Benchmark Datasets and Evaluation Frameworks

### 7.1 LIBERO-X: Hierarchical Evaluation for VLA Robustness

**LIBERO-X** introduces comprehensive benchmarking for manipulation through progressively challenging evaluation frameworks with multi-label annotations. The benchmark systematically characterizes model performance under multi-dimensional distribution shifts, with a high-diversity training dataset comprising 2,520 demonstrations, 600 tasks, and 100 scenes collected via human teleoperation. Evaluation results reveal significant performance degradation as task complexity increases, exposing limitations in scene understanding and instruction grounding that persist across state-of-the-art models. π0.5 maintains the most robust generalization across all difficulty levels, though all models exhibit downward trends as complexity increases. Detailed fine-grained multi-label evaluation across levels enables comprehensive assessment of model abilities handling different task dimensions including object novelty, scene complexity, instruction ambiguity, and temporal horizon.

### 7.2 MultiNet v1.0: Cross-Domain Generality Assessment

**MultiNet v1.0** measures cross-domain generality of vision-language models and VLAs across six foundational capability regimes: visual grounding, spatial reasoning, tool use, physical commonsense, multi-agent coordination, and continuous robot control. Evaluating GPT-5, π0, and Magma, the benchmark finds that no model demonstrates consistent generality across domains, with all exhibiting substantial failures, indicating that isolated capability optimization within narrow domains provides poor proxy for real-world cross-domain generalization. The unified benchmark integrates heterogeneous datasets spanning robotics, cooperative gameplay, commonsense reasoning, 3D spatial question-answering, in-the-wild grounding, and structured API workflows, establishing the first comprehensive evaluation framework for general-purpose embodied AI.

### 7.3 RoboCasa365: Large-Scale Simulation Benchmarking

**RoboCasa365** extends the RoboCasa platform with 365 everyday tasks across 2,500 diverse kitchen environments. The benchmark includes over 600 hours of human demonstration data and over 1,600 hours of synthetically generated demonstration data, representing one of the most diverse and large-scale resources for studying generalist policies. RoboCasa365 design supports evaluation across key settings including multi-task learning, robot foundation model training, and lifelong learning, with extensive experiments analyzing how task diversity, dataset scale, and environment variation shape generalization. The massive scale enables study of scaling laws for embodied AI, revealing power-law relationships between dataset diversity and generalization performance.

### 7.4 REALM: Real-to-Sim Validated Benchmarking

**REALM** addresses the critical gap of evaluating VLA generalization capabilities through a simulation environment and benchmark with strong correlation between simulated and real-world performance. The environment offers 15 perturbation factors, seven manipulation skills, and over 3,500 objects, enabling systematic evaluation of how factors affect generalization. Evaluation of π0, π0-FAST, and GR00T N1.5 shows generalization and robustness remain open challenges, with simulation providing valuable proxy for real-world performance enabling systematic weakness quantification. The correlation between simulated and real-world results validates REALM as reliable evaluation infrastructure reducing the need for expensive real-world testing during development cycles.

### 7.5 SA-1B: Foundational Segmentation Dataset

**SA-1B (Segment Anything 1-Billion)** comprises 11 million high-resolution, privacy-protected licensed images with over 1.1 billion high-quality segmentation masks—the largest segmentation dataset to date. Average resolution of 3,300 × 4,950 pixels ensures granular detail for small objects critical for robotic manipulation planning. The three-stage "data engine" comprising assisted-manual, semi-automatic, and fully automatic mask generation, combined with features from over 200 countries, ensures broad geographical and cultural representation. SA-1B establishes new standards for segmentation quality and diversity, enabling training of foundation models with unprecedented object recognition capabilities.

### 7.6 Trends in 2025-2026

Benchmark proliferation in 2025-2026 reflects the field's maturation toward rigorous evaluation standards, with frameworks like LIBERO-X revealing significant performance degradation as task complexity increases, exposing fundamental limitations in scene understanding and instruction grounding across even state-of-the-art models. MultiNet v1.0's finding that no model demonstrates consistent cross-domain generality—with all exhibiting substantial failures—establishes that isolated capability optimization provides poor proxy for real-world generalization, driving research toward genuinely general-purpose architectures. The scale of evaluation infrastructure has expanded dramatically with RoboCasa365 providing 365 tasks across 2,500 environments and over 2,200 hours of demonstration data, enabling systematic study of scaling laws for embodied AI. REALM's strong correlation between simulated and real-world performance validates simulation as reliable evaluation infrastructure, reducing expensive real-world testing needs during development. The convergence toward standardized evaluation across hierarchical difficulty levels, cross-domain capabilities, large-scale simulation, and real-to-sim correlation establishes comprehensive infrastructure for measuring progress toward general-purpose physical intelligence.

---

## VIII. Industry Applications and Commercial Deployments

### 8.1 China's Embodied Intelligence Boom

China's embodied intelligence industry showed dramatic acceleration in 2025, with the National Development and Reform Commission announcing that industrial value is set to surge 50% annually to reach 100 billion yuan (approximately $14.2 billion) by 2030. In the second half of 2025 alone, total order value claimed by Chinese humanoid robot companies exceeded 2 billion yuan. Venture capital data showed total primary market financing for the robot industry reached over 38.6 billion yuan in the first eight months of 2025—1.8 times the entire 2024 figure.

Multiple industry leaders filed initial public offering applications or prepared for stock market debuts. Unitree Robotics, which supplied the 16 robots performing at the Spring Festival Gala, completed pre-listing tutoring in November 2025 with market value topping 12 billion yuan following Series C financing in May. Nearly 50 robotics companies announced IPO progress within 2025. Asset managers increasingly targeted robotics companies, with mutual fund companies conducting over 600 surveys in Q4 2025 focusing on AI and robot companies. The Abu Dhabi Investment Authority surveyed five A-share companies in Q4 2025, with four being robot-related.

### 8.2 Commercial Robot Deployment Timeline

The timeline for humanoid robot deployment has dramatically accelerated. Late 2025 saw 1X's NEO shipping to first homes at $500 monthly subscription or $20,000 purchase prices, with Sunday Robotics deploying 50 MIMO robots in beta households. By early 2026, factory integration is scaling with Figure 2 deployment at BMW and Agile One in automotive at $16,000-$80,000 per unit versus $35,000-$50,000 annual labor costs. Mid-2026 represents the "uncanny valley moment" where robots achieve synthetic skin and fluid movements sufficiently convincing that promotional videos require cutting robots open to prove they are not humans in costumes.

Tesla outlined plans for Optimus deployment: 2025 saw several thousand units for internal Tesla operations, with external sales beginning in 2026 and target pricing of $20,000-$30,000 at mass production scale, with 50,000-100,000 units projected by 2026. The aggressive pricing strategy aims to undercut human labor costs in repetitive manufacturing tasks while achieving sufficient scale for continued cost reduction through manufacturing optimization.

### 8.3 Autonomous Driving Regulation and Deployment

Wayve's achievement of global regulatory alignment for assisted and automated driving through UNECE frameworks represents critical infrastructure enabling commercial deployment. The newly adopted regulatory frameworks provide internationally aligned approval pathways and safety standards for advanced driver assistance and automated driving systems. They establish high safety expectations through evidence-based, outcome-focused requirements that remain technology-agnostic, supporting both rule-based systems and next-generation end-to-end learning architectures.

Beginning 2027, these regulations apply across Europe, Japan, the UK and other type-approval markets, establishing new benchmarks for safe and consistent driver assistance. The outcome-focused approach explicitly enables AV2.0 rather than constraining next-generation architectures. From 2027, advanced driver-assistance systems may perform system-initiated maneuvers including lane changes, navigating roundabouts, and junction handling in urban environments, with hands-off highway driving permitted when strict driver monitoring requirements are met.

### 8.4 Industrial Robotics Integration

NVIDIA's physical AI announcements at CES 2026 revealed partnerships with major robotics companies including Boston Dynamics, Caterpillar, Franka Robotics, Humanoid, LG Electronics, and NEURA Robotics, all building next-generation robots on NVIDIA technologies. LeRobot open-source integration with NVIDIA Isaac technologies and libraries represents effort to accelerate the global robotics community. Boston Dynamics' Atlas deployment at Hyundai Motor Group facilities for parts sequencing and eventual full component assembly demonstrates industrial acceptance of humanoid platforms.

LEM Surgical demonstrates healthcare applications, using NVIDIA Isaac for Healthcare and Cosmos Transfer to train autonomous arms of the Dynamis surgical robot, powered by NVIDIA Jetson AGX Thor. XRlabs enables surgical guidance through NVIDIA technology. The convergence of surgical robotics with embodied AI foundation models represents high-stakes deployment requiring exceptional precision and reliability.

### 8.5 Data Collection at Scale

**AgiBot World** dataset demonstrates industrial-grade data production, exceeding Google's OpenX-Embodiment by ten times in long-term data scale. The scope of scenarios is 100 times broader, with data quality elevated from laboratory-grade to industrial standards. The dataset covers 22 different robot types from single-arm to dual-arm and quadrupedal robots with over 1 million demonstration trajectories, 311 scenarios, 527 skills, and 160,266 tasks. Eighty percent of tasks are long-duration with 60-150 second durations, more than 10 times that of DROID and OpenX-Embodiment. The industrial-scale data collection demonstrates China's commitment to building the data infrastructure necessary for training general-purpose embodied AI systems.

### 8.6 Trends in 2025-2026

The 2025-2026 period marks the critical inflection point where embodied AI transitions from research curiosity to deployed commercial systems generating real economic value, particularly pronounced in China where industrial value is projected to surge 50% annually reaching 100 billion yuan by 2030. The acceleration of commercial deployment timelines is startling: NEO shipping to homes in late 2025, Figure deploying at BMW in early 2026, and Tesla planning 50,000-100,000 Optimus units by 2026 at $20,000-$30,000 price points competitive with annual labor costs. Global regulatory alignment through UNECE frameworks establishes internationally consistent approval pathways and safety standards for autonomous driving systems beginning 2027, explicitly enabling next-generation end-to-end learning architectures rather than constraining innovation to rule-based approaches. Industrial integration accelerates dramatically with partnerships spanning Boston Dynamics, Caterpillar, Franka Robotics, LG Electronics, and NEURA Robotics building on NVIDIA technologies, alongside healthcare applications in surgical robotics requiring exceptional precision. China's data collection reaching industrial scale—with AgiBot World exceeding OpenX-Embodiment by 10× in scale and 100× in scenario diversity—demonstrates the infrastructure investments necessary for training general-purpose embodied AI, positioning Chinese firms competitively in the global race toward deployable physical intelligence.

---

## IX. Emerging Paradigms and Future Directions

### 9.1 Self-Evolving Embodied AI

Emerging research introduces **self-evolving embodied AI**, a paradigm where agents operate based on changing states and environments with memory self-updating, task self-switching, environment self-prediction, embodiment self-adaptation, and model self-evolution. This framework moves beyond human-crafted experimental settings toward in-the-wild deployment, enabling continually adaptive intelligence with autonomous evolution. The paradigm involves five tightly coupled modules evolving jointly through continuous environmental interaction: memory systems that update representations based on new experiences, task selection mechanisms that autonomously switch between objectives based on environmental state, predictive models that anticipate future states enabling proactive behavior, embodiment adaptation that adjusts control policies for hardware variations, and meta-learning systems that improve the learning process itself.

This self-evolution paradigm addresses fundamental limitations of current approaches that require human intervention for adaptation to new scenarios, instead enabling lifelong learning systems that autonomously discover and master new skills through environmental interaction. The vision extends beyond supervised learning from human demonstrations toward genuinely autonomous agents that bootstrap capabilities through self-directed exploration and learning.

### 9.2 Hierarchical Options and Abstract World Models

**AgentOWL** (Option and World Model Learning Agent) jointly learns hierarchical neural options and abstract world models in sample-efficient ways. By modeling effects of options and planning within abstract world representations, agents can rule out many options before real-world execution, effectively leveraging world models to guide hierarchical skill composition. This approach enables composition of existing skills into new capabilities—a long-standing goal in AI research.

The hierarchical framework operates at multiple abstraction levels: low-level motor primitives execute concrete actions, mid-level options compose primitives into reusable skills, and high-level planners compose options into complex behaviors achieving long-horizon objectives. The abstract world model operates at the option level rather than primitive action level, dramatically reducing planning computational complexity while maintaining predictive accuracy for task-relevant state transitions.

### 9.3 Embodied AI for Science

Embodied AI extends beyond robotics and autonomous vehicles into scientific research, enabling AI systems to conduct experiments, analyze results, and adapt investigation strategies autonomously. This represents transformation in how scientific discovery progresses, with AI agents autonomously designing and executing experiments while maintaining experimental rigor and hypothesis-driven investigation.

Applications span chemistry with autonomous synthesis and characterization, biology with high-throughput screening and analysis, materials science with combinatorial exploration of composition spaces, and physics with automated measurement and theory validation. The embodied paradigm proves particularly valuable for exploring vast parameter spaces where exhaustive human-driven experimentation proves infeasible, accelerating the pace of scientific discovery while maintaining rigorous experimental methodology.

### 9.4 Trends and Open Challenges

Emerging paradigms in 2025-2026 point toward genuinely autonomous lifelong learning systems that self-evolve through environmental interaction, contrasting sharply with current supervised approaches requiring human demonstrations and intervention for adaptation. Hierarchical options with abstract world models enable sample-efficient learning of complex behaviors through composition of reusable skills, addressing the fundamental challenge that planning in raw action spaces becomes intractable for long-horizon tasks. The extension of embodied AI into scientific research demonstrates the paradigm's applicability beyond traditional robotics domains, enabling autonomous experimentation and discovery across chemistry, biology, materials science, and physics where vast parameter spaces exceed human exploration capacity. Critical open challenges persist including establishing reliable scaling laws for embodied AI (which may diverge from language model dynamics due to physical interaction constraints), achieving robust long-horizon task composition and planning requiring fundamental algorithmic advances beyond current approaches, deeply integrating tactile and multimodal perception which remains preliminary despite recent progress, and bridging the gap from largely-supervised learning to truly autonomous adaptation in dynamic environments requiring breakthroughs in self-directed exploration and curriculum learning. The field stands at the threshold of genuinely general-purpose physical intelligence, with convergence of hardware advances, learning algorithms, large-scale data, world models, and regulatory frameworks suggesting that the systems deployed in 2026 represent the beginning of this era rather than its culmination.

---

## X. Conclusion

The 2025-2026 period represents a genuine inflection point in embodied AI development, characterized by convergence of multiple technological advances into increasingly capable integrated systems. Vision-Language-Action models have become the dominant learning paradigm, enabling robots to inherit semantic understanding from internet-scale pretraining while adapting rapidly to new tasks through modest amounts of robotic data. Simultaneously, world models have transitioned from research curiosities to practical infrastructure enabling safe training, testing, and validation of embodied systems. Humanoid robotics has achieved unprecedented capabilities through sophisticated whole-body control and learning-based approaches, with deployment timelines shifting from aspirational to near-certain within commercial applications.

The democratization of embodied AI through open-source models like OpenVLA and GR00T N1, combined with large-scale standardized datasets like Open X-Embodiment and RoboCasa365, has lowered barriers to entry for research and industry alike. Benchmarking frameworks from LIBERO-X to REALM establish rigorous evaluation standards, revealing persisting challenges in long-horizon reasoning, out-of-distribution generalization, and robust real-world deployment.

China's demonstrated capacity for mass production and rapid commercialization—with Agibot reaching 5,000 units, industrial value projected to surge 50% annually, and dataset scale exceeding Western efforts by 10×—contrasts sharply with Western cautious regulatory approaches, raising questions about innovation leadership timelines. The emergence of standardized safety frameworks for autonomous driving through UNECE demonstrates that appropriate governance can accelerate rather than inhibit deployment.

Looking forward, the field faces several critical open challenges: scaling laws for embodied AI remain uncertain and may diverge from language model dynamics due to physical interaction constraints; long-horizon task composition and planning require fundamental algorithmic advances beyond current approaches; tactile and multimodal perception integration remains preliminary despite recent progress; and bridging the gap from largely-supervised learning to truly autonomous adaptation in dynamic environments demands substantial innovation in self-directed exploration and curriculum learning.

The convergence of hardware advances, learning algorithms, large-scale data collection, world models, and now global regulatory frameworks suggests that truly general-purpose embodied AI capable of autonomous operation across diverse real-world environments transitions from distant possibility to near-term probability. The systems deployed in 2026—from NEO in homes to Atlas in factories to Optimus in Tesla facilities—represent the beginning of this era, not its culmination. The race toward general-purpose physical intelligence has begun, with the next five years likely to witness acceleration matching or exceeding the transformative progress of the past two years.
