
# EX.NO: 7 - DEVELOP A PROMPT-BASED APPLICATION USING CHATGPT

## Date:
07/12/2026

## Register No:
Enter your Register Number

## AIM
To develop a prompt-based application using ChatGPT that helps users organize daily tasks, schedule reminders, suggest wellness tips, and answer general queries. To demonstrate how prompt engineering techniques can be used to develop a personalized productivity assistant using Large Language Models (LLMs).

## AI TOOLS REQUIRED
1. ChatGPT (OpenAI)
2. Python 3.x
3. Google Colab / Jupyter Notebook
4. VS Code / Text Editor
5. Web Browser

## EXPLANATION

A prompt-based application is an application that uses instructions called prompts to interact with Artificial Intelligence models.

In this experiment, a Personal Productivity Assistant is developed using ChatGPT. It helps users manage daily tasks, organize schedules, set reminder suggestions, generate wellness tips, and answer general questions.

The application uses prompt engineering techniques to generate accurate, useful, and personalized responses.

### MAIN PROMPT

Design a personal productivity assistant that can help manage daily tasks, schedule reminders, suggest wellness tips, and answer general queries.

The assistant should interact using natural language and be adaptable to the user's changing preferences over time.

## PROCEDURE

### Step 1: Define Core Requirements

The Personal Productivity Assistant should provide the following features:

- Daily task management.
- Task prioritization.
- Reminder suggestions.
- Daily schedule generation.
- Wellness tips.
- General question answering.
- Personalized recommendations.

### Step 2: Construct Basic Prompts

**Prompt 1: Task Management**

You are a personal productivity assistant. Help me organize my daily tasks.

My tasks are:
1. Complete college assignment.
2. Prepare for examination.
3. Attend online class.
4. Complete project work.

Organize these tasks according to priority and provide a daily plan.

**Expected Output:**

| Priority | Task |
|----------|------|
| High | Prepare for examination |
| High | Complete college assignment |
| Medium | Complete project work |
| Medium | Attend online class |

### Step 3: Develop an Advanced Prompt for Scheduling

**Prompt 2: Smart Scheduler**

Act as an intelligent scheduling assistant.

My daily activities are:
- Study for 2 hours.
- Complete an assignment in 1 hour.
- Attend an online class from 10 AM to 11 AM.
- Exercise for 30 minutes.
- Complete project work in 2 hours.

Create an effective daily timetable from 8 AM to 6 PM.

Consider task priority, task duration, break times, fixed appointments, and avoid overlapping activities.

**Expected Output:**

| Time | Activity |
|------|----------|
| 8:00 - 9:00 AM | Study |
| 9:00 - 10:00 AM | Assignment |
| 10:00 - 11:00 AM | Online Class |
| 11:00 - 11:15 AM | Break |
| 11:15 AM - 12:15 PM | Study |
| 12:15 - 1:00 PM | Lunch |
| 1:00 - 3:00 PM | Project Work |
| 3:00 - 3:30 PM | Exercise |

### Step 4: Generate Wellness Tips

**Prompt 3: Wellness Assistant**

Act as a personal wellness assistant.

Suggest five simple wellness tips for a college student who spends several hours studying and using a computer.

Include:
1. Drinking enough water.
2. Physical exercise.
3. Proper sleep.
4. Healthy food habits.
5. Regular screen breaks.

**Expected Output:**

1. Drink sufficient water throughout the day.
2. Exercise or walk for 20-30 minutes.
3. Maintain a regular sleep schedule.
4. Eat balanced and nutritious food.
5. Take short breaks during long study sessions.

### Step 5: General Query Assistant

**Prompt 4: General Query Assistant**

You are a helpful AI assistant.

Answer the user's questions in simple English. Provide clear explanations, relevant examples, and step-by-step instructions when necessary.

User question: Explain the importance of time management for students.

**Expected Output:**

Time management is important for students because:

1. It helps complete assignments on time.
2. It improves academic performance.
3. It reduces stress.
4. It provides time for extracurricular activities.
5. It improves discipline and productivity.

### Step 6: Create a Personalized Advanced Prompt

**Prompt 5: Complete Personal Productivity Assistant**

You are my Personal Productivity Assistant.

Your responsibilities are:

1. TASK MANAGEMENT:
   Accept tasks in natural language and organize them by priority.

2. SMART SCHEDULING:
   Prepare a daily timetable based on deadlines, available time, and task duration.

3. REMINDER MANAGEMENT:
   Identify important deadlines and suggest reminders.

4. WELLNESS SUPPORT:
   Suggest practical tips for hydration, exercise, sleep, and breaks.

5. GENERAL QUERIES:
   Answer general questions in simple language.

6. PERSONALIZATION:
   Adapt your suggestions based on the preferences provided in the current conversation.

7. DAILY SUMMARY:
   Display completed tasks, pending tasks, and important activities.

Always use simple English, tables, and bullet points wherever appropriate.

Ask for missing information when necessary. Never claim that a reminder has been saved unless a connected application actually performs that action.

**Expected Output:**

PERSONAL PRODUCTIVITY ASSISTANT

Today's Productivity Report:

Completed Tasks:
- Attended online class.
- Completed assignment.
- Studied for examination.

Pending Tasks:
- Complete project work.
- Revise important topics.

Wellness Reminder:
Take a short break, drink water, and avoid continuous screen usage.

AI Suggestion:
Complete your project work first, then revise your examination topics.

### Step 7: Simulate User Interaction

**User:**
I have to complete an assignment, study for an examination, and prepare a project. Organize my day.

**ChatGPT:**
Here is your suggested daily schedule:

| Time | Activity |
|------|----------|
| 8 AM - 9 AM | Study for examination |
| 9 AM - 10 AM | Assignment |
| 10 AM - 10:15 AM | Break |
| 10:15 AM - 12:15 PM | Project preparation |
| 12:15 PM - 1 PM | Lunch |
| 2 PM - 3 PM | Examination revision |

**User:**
Suggest some wellness tips.

**ChatGPT:**
- Drink water regularly.
- Take short breaks after study sessions.
- Exercise daily.
- Eat healthy food.
- Get sufficient sleep.

### Step 8: Collect User Feedback and Adapt Responses

**User:**
I prefer studying in the morning and doing project work in the evening.

**Assistant:**
Understood. I will prioritize study sessions in the morning and schedule project work in the evening during our ongoing conversation.

This demonstrates personalization using conversational context.

## PYTHON IMPLEMENTATION

The following Python program demonstrates a simple command-line Personal Productivity Assistant.

```python
# Personal Productivity Assistant
# Experiment No: 7

tasks = []

def add_task():
    task = input("Enter your task: ")
    priority = input("Enter priority (High/Medium/Low): ")
    deadline = input("Enter deadline: ")

    tasks.append({
        "task": task,
        "priority": priority,
        "deadline": deadline,
        "status": "Pending"
    })

    print("Task added successfully!")

def view_tasks():
    print("\n--- YOUR DAILY TASKS ---")

    if not tasks:
        print("No tasks added yet.")
        return

    for i, task in enumerate(tasks, 1):
        print(f"{i}. {task['task']}")
        print("Priority:", task["priority"])
        print("Deadline:", task["deadline"])
        print("Status:", task["status"])
        print()

def complete_task():
    view_tasks()

    if not tasks:
        return

    try:
        number = int(input("Enter task number to complete: "))

        if 1 <= number <= len(tasks):
            tasks[number - 1]["status"] = "Completed"
            print("Task marked as completed!")
        else:
            print("Invalid task number.")

    except ValueError:
        print("Please enter a valid number.")

def wellness_tips():
    print("\n--- DAILY WELLNESS TIPS ---")
    print("1. Drink enough water.")
    print("2. Exercise for 30 minutes.")
    print("3. Take regular screen breaks.")
    print("4. Eat healthy food.")
    print("5. Maintain proper sleep.")

def main():
    while True:
        print("\n===== PERSONAL PRODUCTIVITY ASSISTANT =====")
        print("1. Add Daily Task")
        print("2. View Tasks")
        print("3. Complete Task")
        print("4. Get Wellness Tips")
        print("5. Exit")

        choice = input("Enter your choice: ")

        if choice == "1":
            add_task()
        elif choice == "2":
            view_tasks()
        elif choice == "3":
            complete_task()
        elif choice == "4":
            wellness_tips()
        elif choice == "5":
            print("Thank you for using the assistant!")
            break
        else:
            print("Invalid choice. Try again.")

if __name__ == "__main__":
    main()
```

## SAMPLE OUTPUT

```text
===== PERSONAL PRODUCTIVITY ASSISTANT =====

1. Add Daily Task
2. View Tasks
3. Complete Task
4. Get Wellness Tips
5. Exit

Enter your choice: 1

Enter your task: Complete assignment
Enter priority (High/Medium/Low): High
Enter deadline: Today

Task added successfully!

Enter your choice: 2

--- YOUR DAILY TASKS ---
1. Complete assignment
Priority: High
Deadline: Today
Status: Pending
```

**Note:** This Python implementation is a basic task-management prototype. Actual ChatGPT integration requires an API connection, and real notifications require a notification service.

## EXPECTED OUTPUT

The Personal Productivity Assistant should successfully perform the following operations:

1. Accept daily tasks through natural language.
2. Organize tasks based on priority and deadlines.
3. Generate daily schedules.
4. Identify overlapping activities.
5. Suggest wellness tips.
6. Answer general queries.
7. Adapt responses based on user preferences.
8. Generate daily productivity summaries.

## RESULT

Thus, the experiment was successfully completed by designing a prompt-based Personal Productivity Assistant using ChatGPT.

The application demonstrates how Large Language Models can be used to organize daily activities, manage tasks, suggest schedules, generate wellness tips, and answer general queries.

The experiment helped understand prompt engineering techniques, natural language interaction, personalization, and practical applications of generative AI in everyday life.

## CONCLUSION

A prompt-based application was successfully designed using ChatGPT. Different levels of prompts, from basic to advanced, were developed and tested to demonstrate task management, smart scheduling, wellness recommendations, and personalized assistance.

This experiment demonstrates the usefulness of AI-powered applications in improving productivity and solving real-world problems.

## VIVA VOCE QUESTIONS AND ANSWERS

**1. What is prompt engineering?**

Prompt engineering is the process of designing effective instructions to obtain accurate and useful responses from an AI model.

**2. What is ChatGPT?**

ChatGPT is an AI chatbot developed by OpenAI that understands and generates human-like text.

**3. What is an LLM?**

LLM stands for Large Language Model. It is an AI model trained on large amounts of text to understand and generate language.

**4. What is a prompt-based application?**

It is an application that uses user instructions or prompts to perform specific tasks using an AI model.

**5. What is the purpose of a productivity assistant?**

It helps users manage tasks, organize schedules, track activities, and improve productivity.

**6. What is the difference between a basic and advanced prompt?**

A basic prompt gives simple instructions, whereas an advanced prompt includes multiple requirements, constraints, context, and output formats.

**7. Can ChatGPT send actual reminders?**

Not by itself in an ordinary chat. Actual reminders require integration with a notification or scheduling service.

**8. What is personalization in AI?**

Personalization means adapting AI responses according to a user's preferences and requirements.

**9. Which programming language can be used to develop this application?**

Python can be used to develop a basic productivity assistant and integrate it with an AI API.

**10. What are the advantages of prompt-based applications?**

- Easy interaction using natural language.
- Saves time.
- Improves productivity.
- Reduces repetitive work.
- Provides personalized assistance.
