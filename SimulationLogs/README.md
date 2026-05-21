This folder contains `.log` files recording the full simulation logs for all models across all datasets.  
Each file is named following the pattern: **data–LLM–model**

(e.g., `Stock-DeepSeek-BASS.log`, `BLM-GPT5.1-AgentSociety.log`).

The logs were generated during runtime and, by default, contain **Chinese-language outputs**. For the three datasets used in the paper, we clean and translate the BASS model logs to provide clearer, English-accessible documentation of agent reasoning and system dynamics.

The processed and translated logs are in the folder: `log_to_csv`.
