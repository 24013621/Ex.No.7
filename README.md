# Exno.7-Develop a prompt-based application tailored to their personal needs, fostering creativity and practical problem-solving skills while leveraging the capabilities of large language models.

**Name:** Ahamed Jaseer Sha E  
**Date:** 08/12/2026  
**Register No.:** 212224040015

## Aim
To develop a prompt-based application using ChatGPT or another large language model (LLM) to organize daily tasks. The experiment demonstrates the progression from simple to more advanced prompts and examines how the assistant can manage tasks, support scheduling, suggest wellness tips, answer general questions, and adapt to user preferences.

## AI Tools Required
- ChatGPT or another LLM
- A simple interface or command-line environment for simulating user interaction
- Optional: basic memory or storage for user preferences

## Explanation
The proposed application is a **Personal Productivity Assistant** that accepts natural-language requests. It helps organize tasks, schedule reminders, provide daily summaries, suggest general wellness habits, and answer everyday questions. With optional preference memory, it can adapt future responses to user feedback. Actual reminders require a connected calendar or notification service; otherwise, the experiment demonstrates reminder handling through sample responses only.

### Core Prompt
> Design a personal productivity assistant that can help manage daily tasks, schedule reminders, suggest wellness tips, and answer general queries. The assistant should interact using natural language and be adaptable to the user’s changing preferences over time.

## Diagrams

### Prompt Progression
![Diagram showing progression from simple task prompts to context-aware, preference-adaptive prompting](https://private-us-east-1.manuscdn.com/sessionFile/JO0cOSFs9vJRV4FnJY0aWx/sandbox/okr2nIiIhxicH7uOM5YL2M-images_1796722724244_na1fn_L2hvbWUvdWJ1bnR1L2V4N19wcm9tcHRfcHJvZ3Jlc3Npb24.png?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9wcml2YXRlLXVzLWVhc3QtMS5tYW51c2Nkbi5jb20vc2Vzc2lvbkZpbGUvSk8wY09TRnM5dkpSVjRGbkpZMGFXeC9zYW5kYm94L29rcjJuSWlJaHhpY0g3dU9NNVlMMk0taW1hZ2VzXzE3OTY3MjI3MjQyNDRfbmExZm5fTDJodmJXVXZkV0oxYm5SMUwyVjROMTl3Y205dGNIUmZjSEp2WjNKbGMzTnBiMjQucG5nIiwiQ29uZGl0aW9uIjp7IkRhdGVMZXNzVGhhbiI6eyJBV1M6RXBvY2hUaW1lIjoxNzk4NzYxNjAwfX19XX0_&Key-Pair-Id=K2QY5QTL8JSY6C&Signature=MEQCIDss5s85fztQPIAkSYW0uoE2n1g6JsyJb177KLYM-sGjAiBPjvOHXG9LrYrkJd1S559FJgPHYcrtwRL1zkZvO~BMFQ__)

### Personal Productivity Assistant Architecture
![Architecture diagram showing natural-language requests flowing through task, scheduling, wellness, and Q&A features](https://private-us-east-1.manuscdn.com/sessionFile/JO0cOSFs9vJRV4FnJY0aWx/sandbox/okr2nIiIhxicH7uOM5YL2M-images_1796722724244_na1fn_L2hvbWUvdWJ1bnR1L2V4N19hc3Npc3RhbnRfYXJjaGl0ZWN0dXJl.png?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9wcml2YXRlLXVzLWVhc3QtMS5tYW51c2Nkbi5jb20vc2Vzc2lvbkZpbGUvSk8wY09TRnM5dkpSVjRGbkpZMGFXeC9zYW5kYm94L29rcjJuSWlJaHhpY0g3dU9NNVlMMk0taW1hZ2VzXzE3OTY3MjI3MjQyNDRfbmExZm5fTDJodmJXVXZkV0oxYm5SMUwyVjROMTloYzNOcGMzUmhiblJmWVhKamFHbDBaV04wZFhKbC5wbmciLCJDb25kaXRpb24iOnsiRGF0ZUxlc3NUaGFuIjp7IkFXUzpFcG9jaFRpbWUiOjE3OTg3NjE2MDB9fX1dfQ__&Key-Pair-Id=K2QY5QTL8JSY6C&Signature=MEQCICpG0zOXVRmAvaCZ8dTQ8LdCzAY4HWqTroSHjK0nLNSfAiBtGfQqp-oavSQSXVaAUVpRf7AMubojU0gejv4OnO7KJQ__)

## Prompt Progression and Example Outputs

### 1. Simple Prompt
**Prompt:**
> Help me organize my tasks for today: finish my assignment, buy groceries, and call my project teammate.

**Example output:**
> Suggested list: 1. Finish the assignment. 2. Call your project teammate. 3. Buy groceries. Add deadlines or priorities if you want me to arrange them more precisely.

### 2. Structured Prompt
**Prompt:**
> Organize these tasks by priority and deadline: submit the lab report by 4 PM, buy groceries before 7 PM, and call my project teammate today. Return a table with task, priority, deadline, and next action. Ask a question if a deadline is unclear.

**Example output:**
> The assistant returns a task table with the lab report marked as high priority and due at 4 PM. It asks for a preferred time for the teammate call if none was provided.

### 3. Context-Aware Scheduler Prompt
**Prompt:**
> Plan my afternoon. I am available from 1 PM to 6 PM. The lab report takes about two hours and is due at 4 PM; groceries take 45 minutes. Avoid overlapping tasks. Show the schedule and any conflicts, and ask before changing existing appointments.

**Example output:**
> The assistant proposes a schedule that reserves time for the report before its deadline and places grocery shopping in a free time slot. It flags any missing information instead of assuming an existing appointment can be changed.

### 4. Preference-Adaptive Prompt
**Prompt:**
> Use these preferences for this conversation: I prefer short reminders, assignment work before errands, and a short screen break after 50 minutes of work. Organize my tasks using these preferences. After I give feedback, update the plan accordingly.

**Example output:**
> The assistant puts assignment work first, uses concise reminder wording, and suggests a break after a focused work period. It revises the plan when the user provides feedback.

### 5. Wellness Tip Prompt
**Prompt:**
> Suggest one simple, general wellness habit for a busy study day. Keep it brief and practical, and avoid medical advice.

**Example output:**
> Take a brief screen break between study sessions and stretch or rest your eyes. Adapt the suggestion to your comfort and routine.

## Procedure
1. Define the core requirements of a personal productivity assistant.
2. Construct prompts for task organization, scheduling, wellness suggestions, and general questions using an LLM.
3. Begin with a simple prompt and progressively add structure, context, constraints, and user preferences.
4. Simulate natural user interaction through a simple interface or command-line system.
5. Collect user feedback and revise the assistant's response or plan.
6. Optionally store basic preferences in memory for adaptation across interactions.
7. Review the responses for usefulness, clarity, correct handling of missing information, and respect for user preferences.

## Expected Output: Personal Productivity Assistant Features

- **Daily Task Manager:** Accepts natural-language tasks, organizes them by priority and deadline, and provides daily summaries or pending items.
- **Smart Scheduler:** Proposes schedules and identifies overlaps or free time. Real reminders and calendar updates require an authorized calendar or notification integration.
- **Wellness Tips Generator:** Provides brief general suggestions such as hydration, movement, and screen breaks, adapting to stated preferences without presenting medical advice.
- **General Query Assistant:** Answers routine questions in natural language and asks for clarification when necessary.
- **Preference Adaptation:** Uses feedback or optional basic memory to make later suggestions more relevant.

## Output
A prompt-based prototype concept was developed for a personal productivity assistant. The prompt examples show how adding task details, deadlines, constraints, and preferences can make responses more useful. The sample outputs are illustrative; they are not results from a connected calendar or notification service.

## Conclusion
The experiment demonstrates how prompt engineering can shape an LLM into a practical assistant for everyday task planning. Iterative prompts and user feedback can improve relevance, while integrations and permission are needed for real reminders and calendar actions.

## Result
A personal productivity assistant concept and a progression of prompts from simple to preference-aware were prepared.  
The experiment demonstrates how LLM prompts can support task organization, scheduling suggestions, wellness tips, and adaptive interaction.

