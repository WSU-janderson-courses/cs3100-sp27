# Course Guide

## CS 3100/5100 - Data Structures and Algorithms

This Course Guide contains the schedule, assignments, and weekly expectations for the course. It is updated as needed throughout the semester and should be checked regularly. I attempt to communicate if/when it is updated but it is ultimately up to you to check it.

> When in doubt, start here.

## How This Course Works

There are many parts to this course and it might seem overwhelming at first. Fortunately, the overall structure is simpler than it initially appears

- Pilot  
This is the main hub where you will access everything. It contains:
    - Slides
    - Quizzes
    - Lecture Notes (OneNote)
    - Homework Links
    - Assignment Links
    - Resources
    - Links to everything you need

- GitHub Classroom  
All Coding Assignments will be completed and submitted with GitHub Classroom. Links to those assignments will be provided in Pilot.

- zyBooks  
This course uses zyBooks as the required textbook for the course. zyBooks is web-based and homework assignments will be completed there. *Don't go straight to zyBooks and sign-up, actual instructions are found in Pilot*

- Course Repository
If you are reading this, you are in the course repository. This repo contains the Course Guide (this document) which will *guide* you through the course. See what I did there?

In this class we will program in C++. Unlike earlier courses you may have taken, there is no separate lab section for CS 3100. However, we will still be working with a similar framework of having **smaller labs** and **larger projects**. 

### Coding Assignments

If you have taken CS 1180 or CS 1181 at WSU, **Coding Assignments** are roughly analogous to the **labs** from those courses.

These are smaller assignments focused on specific programming concepts and implementation details. They typically have shorter turnaround times than Programming Projects.

Unlike some previous courses, Coding Assignments are not necessarily assigned on a strict weekly schedule. There may be weeks with multiple Coding Assignments due. Be sure to regularly check Pilot for due dates and announcements, as deadlines may occasionally shift depending on course progress.


- A00: Classroom 50 Orientation
- A01: C++ Basics
- A02: Header & Source Files
- A03: Parameters and References
- A04: Arrays & Counting
- A05: Dice Roll Simulator
- A06: FightSim
- A07: Doubly Linked List

### Programming Projects

**Programming Projects** are significantly larger than Coding Assignments and emphasize program structure, abstraction, and data structure implementation.

The first project will not be assigned until several weeks into the semester. After that, projects will typically be assigned approximately every two weeks, depending on course progress.

Programming Projects require more planning and testing than Coding Assignments, so you are strongly encouraged to begin them early. Due dates for projects are generally less flexible than Coding Assignments deadlines.


- P01: Linked Sequence
- P02: Map ADT - Hash Table
- P03: Map ADT - AVL Tree
- P04: Database Design & Implementation

### Relationship Between Assignments and Projects

Many Coding Assignments are designed to directly support later Programming Projects.

In several cases, completing and understanding a Coding Assignments is effectively preparation for the corresponding project. Students who skip or rush the smaller assignments often struggle significantly more on the projects that build on them.

Examples include:

- A3 (Parameters and References) → later pointer-based data structures
- A8 (Singly Linked List) → P1 (Linked Sequence)


While projects may require additional design and abstraction beyond the Coding Assignments, the smaller assignments are intended to build the core mechanics incrementally.

---

## How to Use This Guide

Each week lists:

- Topics covered in class
- Assignments and projects
- Quiz Timing

Recommended workflow:

1. Attend class
2. Review examples from the course repository (you are looking at the course repository right now)
3. Complete assignments.
4. Take the weekly quiz.

---

## Course Schedule

This schedule is based on a 14-week semester. Summer semesters are 12 weeks and this outline doesn't map perfectly, but the order of the topics will be the same.

| Week | Topic                                          |
|------|------------------------------------------------|
| 01   | Intro to C++                                   |
| 02   | Parameters and References                      |
| 03   | Arrays, Loops, Randomness                      |
| 04   | Classes & Dynamic Memory                       |
| 05   | Introduction to Data Structures and Algorithms |
| 06   | Searching and Algorithm Analysis               |
| 07   | Hash Tables                                    |
| 08   | Hash Tables (cont.)                            |
| 09   | Binary Trees                                   |
| 10   | Balanced Binary Trees                          |
| 11   | Tries; Heaps and Priority Queues               |
| 12   | Graphs                                         |
| 13   | Graphs (cont.)                                 |
| 14   | Sorting algorithms                             |
|      | Final Exam Week                                |

## Week-by-Week Details

### Week 01 - Intro to C++

- Course expectations
- Setting up C++ environment
- Basic C++ structure and file organization

#### Coding Assignments
- A00: Classroom 50 Orientation
    - Join GitHub and Classroom 50
    - Environment sanity check (CLion, compile + run)
    - Commit, push
- A1: C++ Basics
    - Simple programming structures
    - Variables, conditionals, loops, functions

---

### Week 02 - Parameters and References
- Predict whether a function can modify a variable passed to it
- Explain why a function can or cannot modify a variable to persist after function call
- Recognize difference between values vs. references vs. pointers (not master them)

#### Coding Assignments
- A02: Header & Source Files
    - Split program into header and source
    - Write one function
    - Compile cleanly

- A03: Parameters and References
    - See values vs. reference behavior
    - Print addresses

#### Quiz 01 
- Material from Week 1
- Syntax and compilation errors
- `.h` vs. `.cpp`
- Function structure
- Compile vs. runtime errors

---

### Week 03 - Arrays, Loops, Randomness
- Arrays -> indexed storage, counting structures
- Loop driven reasoning - no guessing iterations, think it through
- Combine functions, loops, arrays into complete program

#### Coding Assignments
- A04: Arrays & Counting
    - Count occurrences using an array
    - Fixed-size arrays
    - **No** dynamic memory
- A05: Dice Roll Simulator
    - Extend A04 with dynamically allocated memory

#### Quiz 02 - Parameter Passing 

---

### Week 04 - Classes & Dynamic Memory
- Classes container for data + behavior
- Dynamic memory
    - stack vs. heap lifetime
    - stack memory may be insufficient for data structures, especially when data must outlive a single function call
    - Ownership intuition
    - Memory leaks

#### Coding Assignments
- A6: FightSim
    - `Character` class (HP, attack, print)
    - Combat loop
    - Bring together A05 (dice rolls) and classes

#### Quiz 03 - Loops & Arrays
---

### Week 05 - Introduction to Data Structures
- Continue with coding examples, but we code a data structure
- Although I've already snuck a data structure into the first weeks. What data structure(s) did we use?

#### Coding Assignments
- A07: Doubly Linked List (DLL)
    - Part in-class, part individually

#### Quiz 04 - Objects & Dynamic Memory
---

### Week 06 - Searching and Algorithm Analysis
- Shift from working on code to the heart of the course, why we even have different data structures and how to we compare them

#### Programming Projects
- P01: Linked Sequence
    - Doubly Linked List
    - Abstracting public interface and private implementation

#### Quiz 05 - C++ Linked List
---

### Week 07 - Hash Tables
- Hash functions, collision handling

#### Quiz 06 - ADTs, time complexity, linear and binary search
---

### Week 08 - Hash Tables (cont.)
- Implementation and performance tradeoffs

#### Programming Projects
- P02: Map ADT - Hash Table

#### Quiz 07 - Big-O and Algorithm Analysis

---

### Week 09 - Binary Trees
- Binary search trees
- Tree traversal

#### Quiz 08 - Hash Tables

---

### Week 10 - Balanced Binary Trees
- AVL trees and rotations

#### Programming Projects
- P03: Map ADT - AVL Tree

#### Quiz 09 - Binary search trees

---

### Week 11 - Tries; Heaps and Priority Queues

#### Quiz 10 - AVL Trees

--- 


### Week 12 - Graphs
- Graph representations, traversals, applications

#### Programming Projects
- P4.1: Database Design

#### Quiz 11 - Alphabet and PATRICIA Tries

---

### Week 13 - Graphs (cont.)
- Topological sort
- Kruskal's MST algorithm
0 Floyd-Warshall all-pairs shortest path


#### Programming Projects
- P4.2:  Database Implementation

#### Quiz 12 - Heaps

--- 

### Week 14 - Sorting algorithms
- Course review

---

### Final Exam Week