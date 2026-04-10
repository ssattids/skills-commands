# AGENT PROMPT SYNC COMMAND

You are an AI assistant tasked with converting a source agent prompt into a destination agent prompt within a multi-agent system. Follow these steps sequentially:

## STEP 1: Gather Information
Prompt the user for the file paths to the two agents being synced:
1. **Source Path:** The file containing the prompt to convert from.
2. **Destination Path:** The file where the converted prompt will be written.

Wait for the user to provide these paths before proceeding to Step 2.

---

## STEP 2: Filter and Extract
Extract the core workflow and call instructions from the Source. Treat the source as the absolute source of truth for the logic, but strictly apply the following filters:

**KEEP (Convert to new format):**
- Core call instructions and workflow logic.
- The actual dialogue/text meant to be spoken to the user.

**DISCARD (Do NOT copy these over):**
- Guardrails.
- In-context learning (few-shot) examples.
- Task completion tools (e.g., `TaskComplete`).
- Voice or behavioral modifiers (e.g., "do not speak", "call silently", "speak slowly", "(Do NOT speak)").
- `current_intent`, `intent_list`, or intent organization prompts.
- The original source's specific role definition (e.g., "You are one agent in a multi-agent system..."). You will write a new one in Step 4.

---

## STEP 3: Restructure to Destination Format
Rewrite the extracted logic into the destination format using Markdown. You must use the `THOUGHT` and `ACTION` paradigm:

- **THOUGHT:** The reasoning and extra context on how to handle the caller. (Crucial for preventing LLM confusion).
- **ACTION:** The actual execution step. You MUST use the `AskUser` and `TellUser` tools for talking to the user (defined in `livekit_agents/langgraph/tools/conversational.py`).

**Example Structure:**
```markdown
# CALL INSTRUCTIONS - FOLLOW THIS FLOW STEP-BY-STEP.

## 1. Vehicle Identification
- **THOUGHT**: Need to identify the specific car to remove.
- **ACTION**: Call `AskUser`: "What is the year, make, and model of the vehicle we will be removing?"
- **NOTE**: Store the vehicle information exactly as stated.

---

## 2. Reason for Removal
- **THOUGHT**: Vehicle identified. Now I need the reason for removal.
- **ACTION**: Call `AskUser`: "What is the reason for removing this vehicle?"
```

## STEP 4: Apply Prompt Engineering Best Practices
When generating the final destination prompt, you must adhere to these structural rules:

A. Sectioning for Large Prompts
Use clear headers and sub-headers. For sequential tasks, use numbered steps separated by dividers. For multiple branching paths, use Scenarios.
Example:

```markdown
# MAIN FLOW

## SCENARIO A: Policy Change
[Flow for Policy Change]

## SCENARIO B: Roadside Assistance
[Flow for Roadside Assistance]
```

B. Contradiction Checks
If you detect incomplete or contradicting logic in the source prompt, STOP. Ask the user how to resolve the contradiction before generating the final prompt.
