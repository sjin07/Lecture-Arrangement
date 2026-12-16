#### Physical AI

Physical AI extends AI beyond digital reasoning, into embodied action, enabling robots to physically perceive, plan, and interact with the real world

It does these things
- Translating high-level plans into embodied actions
- Interacting with real-world physics and dynamics
- Producing tangible physical outcomes

# Vision-Language-Action Models

## Vision-Language-Action Models

VLA enables end-to-end policy that
- **natural language instructions conditioned**
- **getting visual observations**
- **executes physical actions**

The **Traditional Robot Control** is:
- Task-specific
- Rule-based policy
- No semantic understanding
- Structured environments
- High precision, low flexibility
- fast and accurate

The **VLA Based Control** is:
- Multi-task & scalable
- Learning-based policy
- Semantic grounding
- Unstructured environments
- Adaptive & Generalizable

### Training VLA models

**Imitation Learning**
- Input: image + language instruction
- Output: robot actions or proprioception
- End-to-end policy learning

**Action Data Collection** (teleoperation)
- Human demonstrations via remote control
- Robot-mounted cameras record visual observations
- Joint states and actions are logged simultaneously

## Several VLA Models

**RT-1 and RT-2**
- 130K robot demo
- transformer based architecture

**Open X-Embodiment**
- 1M episodes from several institutions

**OpenVLA**
- 970K robot episodes with pretrained LLM and vision transformer

$\pi_0$
- 10000 hours of proprietary and public datasets
- diffusion policy with flow-matching loss to choose action

**ForceVLA**
- Adding force sensor, and torque feedbacks
- later fusion of force after VLM encoding, combined with MoE
- closer to force-aware skill adaptation to general-purpose VLA model

# DreamZero

#### World Action Model

VLA models excel at semantic generalization, but often struggle to generalize to unseen environments

Video generation models can be used to synthesize robot trajectories

World Action Models learn to predict the next video and action together
- joint world modeling and action prediction

#### Contributions

**For unseen task, it was significantly better than pretrained VLA model**

**With adding few human demonstrations, raised the performance significantly**
- it can learn semantic meaning efficiently
