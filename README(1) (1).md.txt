# Student Club Membership & Event Budget

## Project Overview

**Project Domain:** College Administration\
**Project Type:** Console-Based OOP Application\
**Primary OOP Concept:** Constructors and Destructors, including the
Copy Constructor

The **Student Club Membership & Event Budget** project is a C++ console
application for managing college clubs and their members. It
demonstrates how a club can store its members in a dynamically allocated
array, calculate an event budget per member, and create an independent
copy of a club for event planning.

A key feature of this project is **deep copying**. When a club is
copied, the new club receives its own dynamically allocated member
array. Changes made to the copied club do not affect the original club.

## Project Objectives

-   Use default, parameterized, and copy constructors.
-   Use destructors to release dynamically allocated memory.
-   Store club members in a dynamically allocated array.
-   Demonstrate deep copy and independent objects.
-   Calculate the event budget per member.
-   Display constructor and destructor messages to understand object
    life cycles.

## Problem Statement

Manage college clubs. Each `Club` keeps its members in a dynamically
allocated array. Copying a club for planning an event must create an
independent copy. Constructors and destructors print messages. Event
budgets are computed per member.

The program displays the club's member list, creates a copy of the club
for an event plan, changes the copy, and shows that the original club
remains unchanged.

## Key Functional Requirements

1.  Create a `Club` using default, parameterized, and copy constructors.
2.  Store members in a dynamically allocated array.
3.  Demonstrate that a copied club is independent of the original.
4.  Compute the event budget per member.
5.  Print constructor and destructor messages.

## Suggested Classes

  -----------------------------------------------------------------------
  Class                               Responsibility
  ----------------------------------- -----------------------------------
  `Member`                            Stores and manages an individual
                                      club member's details.

  `Club`                              Stores club details and members;
                                      provides constructors, a copy
                                      constructor, a destructor, and
                                      event-budget calculation.

  `ClubManager`                       Coordinates club operations and
                                      demonstrates creating and modifying
                                      a copied club.
  -----------------------------------------------------------------------

## OOP Concepts Used

-   **Class and Object:** Classes define the structure and behavior of
    members and clubs; objects represent actual members and clubs.
-   **Constructors:** Initialize objects. The project demonstrates
    default, parameterized, and copy constructors.
-   **Copy Constructor:** Creates a new `Club` object from an existing
    one.
-   **Destructor:** Prints a message and releases dynamically allocated
    memory when an object is destroyed.
-   **Dynamic Memory Allocation:** Uses dynamic memory (for example,
    `new[]`) to store a club's member array.
-   **Deep Copy:** Allocates a separate member array for the copied club
    and copies the member data into it.
-   **Array of Objects:** Can be used to store multiple `Member`
    objects.

## How the Deep Copy Demonstration Works

1.  Create an original club and add or display its members.
2.  Create a second club using the original club's copy constructor.
3.  The copy constructor allocates a new member array and copies the
    original members into it.
4.  Modify a member or club detail in the copied club.
5.  Display both clubs.
6.  Verify that the original club's data has not changed.

This demonstrates that the two club objects have independent member
arrays rather than sharing the same dynamically allocated memory.

## Event Budget Calculation

The application calculates the event budget per member using:

**Per-member budget = Total event budget / Number of members**

For example, if the total event budget is ₹12,000 and the club has 30
members:

**Per-member budget = ₹12,000 / 30 = ₹400**

The program should handle a club with zero members to avoid division by
zero.

## Technologies and Requirements

-   **Language:** C++
-   **Application:** Console-based
-   **Compiler:** Any C++ compiler that supports the C++11 standard or
    later (such as GCC, Clang, or MSVC)

## How to Compile and Run

Save the source code in a file such as `main.cpp`.

### Using GCC

``` bash
g++ -std=c++11 main.cpp -o club_project
./club_project
```

On Windows Command Prompt:

``` bash
g++ -std=c++11 main.cpp -o club_project.exe
club_project.exe
```

If the project contains multiple `.cpp` files, include all of them in
the compile command.

## Expected Program Behavior

The console application is expected to:

-   Display the original club's details and member list.
-   Print messages when constructors are called.
-   Create a copied club for event planning.
-   Modify the copied club.
-   Display the copied club and original club to prove that the original
    remains unchanged.
-   Display the calculated per-member event budget.
-   Print destructor messages when objects are destroyed.

*Exact console messages and values depend on the implementation.*

## Learning Outcomes

After completing this project, students should be able to:

-   Explain the role of constructors and destructors in C++.
-   Implement a copy constructor for a class that owns dynamic memory.
-   Distinguish between shallow copy and deep copy.
-   Manage dynamically allocated arrays and release memory safely.
-   Apply classes and objects to a practical college-administration
    problem.

## Author

**Student:** Chirag Jangid\
**Course:** B.Tech -- Artificial Intelligence & Data Science\
**Project:** Student Club Membership & Event Budget

------------------------------------------------------------------------

*This README describes the project requirements and expected behavior.
Update the compile instructions or class details if your final source
code uses a different file structure or implementation.*
