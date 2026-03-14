# KBS Course Eligibility Expert System
# Name: [Fredrick-Kisenge]
# ID : [671056]


## 1. Problem Description
This project implements a rule-based Knowledge-Based System (KBS) in Python to act as a Course Eligibility Expert System. It evaluates whether a university student is eligible to take advanced courses based on two primary factors: their previously completed prerequisite courses and their current Grade Point Average (GPA). It demonstrates both Forward Chaining (data-driven) and Backward Chaining (goal-driven) reasoning methods.

## 2. Explanation of Facts
In this system, facts represent the known academic state of a student. They are structured using a custom `Student` class which contains:
* `name` (String): The student's name.
* `completed_courses` (Set): A set of strings representing courses the student has successfully passed. Using a set allows for efficient $O(1)$ lookups during inference.
* `gpa` (Float): The student's current academic performance score.

## 3. Explanation of Rules
The knowledge base relies on 5 structured rules stored in a list of dictionaries (`RULES`). Each rule contains:
* `id`: A unique identifier for the rule (e.g., "Rule 1").
* `if`: A list of prerequisite courses required to trigger the rule.
* `min_gpa`: A float representing the minimum GPA required.
* `then`: The resulting course the student becomes eligible for.

**The Rules:**
1. IF Programming I AND Mathematics I (GPA >= 0.0) → THEN Data Structures
2. IF Data Structures AND Computer Organization (GPA >= 0.0) → THEN Algorithms
3. IF Programming I AND Statistics (GPA >= 0.0) → THEN Machine Learning Basics
4. IF Algorithms (GPA >= 3.0) → THEN Advanced AI
5. IF Data Structures (GPA >= 2.5) → THEN Software Engineering

## 4. How Forward Chaining Works
Forward Chaining is implemented as a data-driven process in the `forward_chaining()` function. 
* It starts with the facts in the student's `completed_courses` (working memory).
* It iterates through the rule base. If a rule's `then` conclusion is not yet in memory, it checks if all `if` prerequisites are present and if the `min_gpa` is satisfied.
* If conditions are met, the new course is added to the inferred facts.
* A `while` loop ensures this process repeats until a full pass over the rules yields no new facts (chain reaction).

## 5. How Backward Chaining Works
Backward Chaining is implemented as a goal-driven process in the `backward_chaining()` function.
* It starts with a specific `goal` query (e.g., "Is Glory eligible for Software Engineering?").
* **Base Case:** It checks if the goal is already in the student's completed or inferred facts. If yes, it returns `True`.
* **Recursive Case:** If not, it searches the `RULES` for any rule where `then == goal`. 
* Once a rule is found, it immediately checks the `min_gpa` (failing early if unmet). If the GPA is sufficient, it recursively calls `backward_chaining()` on every prerequisite in the `if` list.
* Visual indentations are printed at each depth level to clearly trace the inference engine's reasoning steps.

## 6. Instructions on How to Run the Program
1. Ensure Python 3.x is installed on your system.
2. Open a terminal or command prompt.
3. Navigate to the directory containing the file.
4. Run the script using the command:
   `python course_eligibility_kbs.py`
5. The program will automatically output the results of 3 predefined test cases (Tamira, Maxime, and Glory).
6. After the test cases, the program will launch an **Interactive Mode** where you can dynamically enter custom student data, courses, GPAs, and queries.

## 7. Sample Output
```text
=======================================================
Student: Tamira
Completed: Programming I, Statistics
GPA: 3.2
=======================================================

--- Forward Chaining ---
  Rule 3 fired → Eligible for Machine Learning Basics
  Final Eligible Courses: Machine Learning Basics

--- Backward Chaining Query ---
  Goal: Is Tamira eligible for Machine Learning Basics?
  Tracing steps:
Checking if eligible for: 'Machine Learning Basics'...
-> Fact found: 'Machine Learning Basics' is already completed.

  Result: PROVED
=======================================================