# Exno.7-Develop a prompt-based application tailored to their personal needs, fostering creativity and practical problem-solving skills while leveraging the capabilities of large language models.

# Date:10/12/26
# Register no. 212225040172
# Aim: To develop a prompt-based application using ChatGPT - To demonstrate how to create a prompt-based application to organize daily tasks, showing the progression from simple to more advanced prompt designs and their corresponding outputs.

#AI Tools Required: 


# Explanation: 
Prompt:
"Design a personal productivity assistant that can help manage daily tasks, schedule reminders, suggest wellness tips, and answer general queries. The assistant should interact using natural language and be adaptable to the user’s changing preferences over time."
Procedure:
1. Define the core requirements of a personal productivity assistant.
2. Identify and construct appropriate prompts for each task using an LLM (e.g., ChatGPT).
3. Simulate natural user interaction through a simple interface or command-line system.
4. Collect feedback or inputs from users and adapt responses accordingly.
5. (Optional) Integrate basic memory to simulate preference adaptation.
EXPECTED OUTPUT: - (attached the drive link)
Output (Example Response by LLM):
Personal Productivity Assistant Features:
1. Daily Task Manager:
o Accept tasks via natural language (e.g., "Remind me to call mom at 6 PM").
o Organize tasks by priority and deadline.
o Provide daily summaries and pending items.
2. Smart Scheduler:
o Schedule events and set reminders using contextual understanding.
o Notify user of overlapping appointments or free time slots.
3. Wellness Tips Generator:
o Suggest daily wellness advice (hydration, exercise, screen-time breaks).
o Adapt suggestions based on past user preferences and responses.

# output:

## AI Tool Required
ChatGPT (OpenAI GPT model, used through the chat interface and the Python API)

---

## 1. Core Requirements of the Personal Productivity Assistant

| Module | Requirement |
|---|---|
| Daily Task Manager | Accept tasks in natural language, organize them by priority and deadline, and give daily summaries and pending items |
| Smart Scheduler | Schedule events and reminders, detect overlapping appointments, and suggest free time slots |
| Wellness Tips Generator | Suggest hydration, exercise and screen-time break tips, adapted to the user's past responses |
| General Query Answering | Answer everyday questions briefly and clearly |
| Natural Language Interface | Understand plain English commands, with no fixed syntax |
| Preference Memory | Store likes, dislikes and habits, and adapt future responses |

---

## 2. Prompt Design: Simple to Advanced

### Level 1: Basic Prompt (no role, no format)

**Prompt**
```
Remind me to call mom at 6 PM and help me plan my day.
```
**Output**
```
Sure! I'll remind you to call mom at 6 PM. Here's a simple plan: morning
work, afternoon tasks, evening relax. Let me know if you want more details.
```
**Analysis:** The reply is vague. It has no structure, no priorities and no actual reminder format.

---

### Level 2: Role-Based Prompt (persona pattern)

**Prompt**
```
Act as a personal productivity assistant. The user will give tasks in
natural language. Extract the task, time and priority, and reply as a list.

User: Remind me to call mom at 6 PM and submit the lab record by tomorrow.
```
**Output**
```
1. Task: Call mom | Time: Today 6:00 PM | Priority: Medium
2. Task: Submit lab record | Deadline: Tomorrow | Priority: High
```
**Analysis:** The role and output format give structured, usable output.

---

### Level 3: Structured Prompt with Rules and Context

**Prompt**
```
You are "PlanBuddy", a personal productivity assistant.

Rules:
1. Convert every user message into a task or event with: title, date,
   time, priority (High/Medium/Low).
2. If two events overlap, warn the user and suggest the nearest free slot.
3. Give a short daily summary when the user types "summary".
4. Keep replies under 80 words and friendly.

Today's schedule: Class 9:00-12:00, Lab 2:00-4:00.

User: Schedule a team meeting at 3 PM today and remind me to drink water
every 2 hours.
```
**Output**
```
Conflict found: Team meeting at 3:00 PM overlaps with Lab (2:00-4:00 PM).
Suggested free slot: 4:00 PM or 12:30 PM.

Reminder set: Drink water every 2 hours (10 AM, 12 PM, 2 PM, 4 PM, 6 PM).
Which slot should I choose for the meeting?
```
**Analysis:** The assistant now detects overlaps, suggests alternatives and follows the length and tone rules.

---

### Level 4: Advanced Prompt with Memory and Adaptation

**Prompt**
```
You are "PlanBuddy", a personal productivity assistant.

User preference memory:
- Likes: morning workouts, short tips, Tamil/English mix
- Dislikes: long explanations, late-night reminders
- Past feedback: "Stretching breaks are useful", "Too many water reminders"

Tasks: (1) Wellness tip generator (2) Task manager (3) Scheduler

Instructions:
- Adapt every answer to the stored preferences.
- After each reply, ask for a thumbs up or thumbs down so memory can be updated.
- Never schedule reminders after 9 PM.

User: Give me a wellness tip for today and plan my evening study.
```
**Output**
```
Wellness tip: Take a 5-minute stretch break after every hour of study.
It helps with focus and posture.

Evening plan:
6:00 PM  Snacks and short walk
6:30 PM  Study session 1 (45 min)
7:15 PM  Stretch break (5 min)
7:20 PM  Study session 2 (45 min)
8:30 PM  Revise and plan tomorrow

Was this helpful? (thumbs up / thumbs down)
```
**Analysis:** The reply is short, includes the preferred stretch tip, reduces water reminders, avoids late-night reminders and asks for feedback.

---

## 3. Command-Line Application with Memory (Python)

```python
import json, os
from openai import OpenAI

client = OpenAI(api_key=os.environ["OPENAI_API_KEY"])
MEMORY_FILE = "memory.json"

def load_memory():
    if os.path.exists(MEMORY_FILE):
        with open(MEMORY_FILE) as f:
            return json.load(f)
    return {"likes": [], "dislikes": [], "feedback": []}

def save_memory(mem):
    with open(MEMORY_FILE, "w") as f:
        json.dump(mem, f, indent=2)

def build_system_prompt(mem):
    return f"""You are PlanBuddy, a personal productivity assistant.
You manage tasks (with priority and deadline), schedule reminders,
detect overlapping events, suggest wellness tips and answer general queries.
Keep replies short and friendly.
User likes: {mem['likes']}
User dislikes: {mem['dislikes']}
Past feedback: {mem['feedback'][-5:]}
Adapt your answers to these preferences. Never set reminders after 9 PM."""

def chat():
    mem = load_memory()
    history = [{"role": "system", "content": build_system_prompt(mem)}]
    print("PlanBuddy: Hi! Type 'like <x>', 'dislike <x>', 'good', 'bad' or 'exit'.")
    last_reply = ""
    while True:
        user = input("You: ").strip()
        if user.lower() == "exit":
            save_memory(mem)
            print("PlanBuddy: Bye! Preferences saved.")
            break
        if user.lower().startswith("like "):
            mem["likes"].append(user[5:])
        elif user.lower().startswith("dislike "):
            mem["dislikes"].append(user[8:])
        elif user.lower() in ("good", "bad"):
            mem["feedback"].append(f"{user}: {last_reply[:60]}")
        else:
            history.append({"role": "user", "content": user})
            r = client.chat.completions.create(model="gpt-4o", messages=history)
            last_reply = r.choices[0].message.content
            history.append({"role": "assistant", "content": last_reply})
            print("PlanBuddy:", last_reply)
            continue
        save_memory(mem)
        history[0]["content"] = build_system_prompt(mem)  # adapt immediately
        print("PlanBuddy: Preference updated.")

chat()
```

---

## 4. Sample User Interaction (Output)

```
PlanBuddy: Hi! Type 'like <x>', 'dislike <x>', 'good', 'bad' or 'exit'.

You: Remind me to call mom at 6 PM
PlanBuddy: Done! Reminder set: Call mom - Today, 6:00 PM (Priority: Medium).

You: Add lab record submission tomorrow, it is urgent
PlanBuddy: Added: Submit lab record - Tomorrow (Priority: High).

You: Schedule a meeting at 3 PM, I have lab from 2 to 4
PlanBuddy: Overlap with Lab (2-4 PM). Free slots: 4:00 PM or 1:00 PM.

You: summary
PlanBuddy: Today: Lab (2-4 PM), Call mom (6 PM).
Pending: Submit lab record (High, tomorrow), Meeting (to reschedule).

You: Give me a wellness tip
PlanBuddy: Drink a glass of water now and look away from your screen for 20 seconds.

You: dislike too many water reminders
PlanBuddy: Preference updated.

You: like stretching and short walks
PlanBuddy: Preference updated.

You: Give me a wellness tip
PlanBuddy: Take a 5-minute stretch or short walk after your next study hour.

You: good
PlanBuddy: Preference updated.
You: exit
PlanBuddy: Bye! Preferences saved.
```

**Stored memory (memory.json)**
```json
{
  "likes": ["stretching and short walks"],
  "dislikes": ["too many water reminders"],
  "feedback": ["good: Take a 5-minute stretch or short walk after your n"]
}
```

---

## 5. Feedback and Adaptation Summary

| Stage | User Feedback | Change in Assistant Response |
|---|---|---|
| Before feedback | None | General tip: drink water, rest your eyes |
| Feedback 1 | Dislikes too many water reminders | Water reminders reduced |
| Feedback 2 | Likes stretching and short walks | Tips shifted to stretching and walking |
| Feedback 3 | "good" | Reinforced as helpful feedback |

---

## 6. Comparison of Prompt Levels

| Level | Technique | Output Quality |
|---|---|---|
| 1 | Simple instruction | Vague, unstructured |
| 2 | Role (persona) and output format | Structured task list |
| 3 | Rules, context and constraints | Conflict detection, concise replies |
| 4 | Memory and feedback loop | Personalized and adaptive |

---

## Result
The prompt-based application was developed successfully using ChatGPT. The lab exercise resulted in the creation of a prototype of a personal assistant powered by large language models. The work demonstrated that:

- LLM prompts can be tailored to real-life applications such as task management, scheduling and wellness.
- Creativity is fostered by designing features suited to personal or academic life.
- Prompt engineering techniques (role, format, rules, context and memory) improve interaction with AI tools.
- Generative AI is versatile and useful for solving everyday problems.

---



# Result: 
The lab exercise resulted in the creation of a prototype concept for a personal assistant powered by large language models. Students were able to:
 Understand how to tailor LLM prompts to real-life applications.
 Foster creativity by designing features suited to their personal or academic lives.
 Learn prompt engineering techniques for optimal interaction with AI tools.
 Experience the versatility and utility of generative AI in solving everyday problems.
