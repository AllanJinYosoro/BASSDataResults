This directory contains subfolders storing the **simulation checkpoints** for all models and datasets used in the paper.  
Each subfolder is named using the pattern:

**data–LLM–model**

(e.g., `Stock-DeepSeek-BASS`, `BLM-GPT5.1-AgentSociety`).

Inside each subfolder are multiple round-specific folders named: **round-i**

where each contains a **state.pkl** file representing the snapshot of the simulation at round *i+1* (round indexing starts from 0).  
Each snapshot records the full internal state of all agents and the environment at that simulation step.

To inspect or replay any simulation round, copy the corresponding `state.pkl` files into the designated checkpoint directory specified in the **BASS code repository**. Detailed instructions are provided in that repository’s README.
