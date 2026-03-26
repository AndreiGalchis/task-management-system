# Task Management System

A Java application for managing employees, tasks, and task assignments with a graphical user interface.
Demonstrates OOP principles, design patterns, and persistent data storage.

## Overview

This project implements task management system where users can:
- Create and manage employee records
- Create simple (time-bounded) and complex (hierarchical) tasks
- Assign tasks to employees
- Monitor task status and calculate employee workload
- Create task hierarchies (composite pattern)
- Persistent data storage with automatic serialization

## Features

### Core Functionality
- **Employee Management**: Add and manage employee records with unique IDs
- **Task Types**:
  - **Simple Tasks**: Time-bounded tasks with start/end hours
  - **Complex Tasks**: Hierarchical tasks that can contain subtasks (composite pattern)
- **Task Assignment**: Assign tasks to employees with validation
- **Status Tracking**: Modify task status (e.g., Pending, Completed)
- **Workload Calculation**: Calculate total completed work duration per employee
- **Data Persistence**: Automatic serialization/deserialization of all data

### Design Patterns
- **Composite Pattern**: Complex tasks containing nested subtasks
- **Sealed Classes**: Type-safe task hierarchy
- **MVC Architecture**: Separation of concerns (Model, View, Controller)
- **Layered Architecture**: 
  - Data Model
  - Business Logic
  - GUI (Presentation)
  - Data Access

## Project Structure

```
src/main/java/org/example/
├── Main.java                          # Application entry point
├── business_logic/
│   ├── TaskManagement.java            # Core business logic
│   └── Utility.java                   # Utility functions
├── data_model/
│   ├── Task.java                      # Abstract task base class
│   ├── SimpleTask.java                # Time-bounded task implementation
│   ├── ComplexTask.java               # Hierarchical task implementation
│   └── Employee.java                  # Employee entity
├── data_access/
│   └── Saver.java                     # Serialization/deserialization
└── gui/
    ├── Presentation.java              # Main menu
    ├── AddEmployees.java              # Employee creation UI
    ├── AddTask.java                   # Task creation UI
    ├── AddSimpleTask.java             # Simple task creation
    ├── AssignTaskToEmployee.java      # Task assignment UI
    ├── ModifyStatusOfTask.java        # Status modification UI
    ├── TieTasks.java                  # Task hierarchy creation UI
    └── ViewEmployeesAndTheirTasks.java # Display UI
```

## Technology Stack

- **Language**: Java 23
- **Build Tool**: Maven
- **GUI Framework**: Swing (javax.swing, java.awt)
- **Persistence**: Java Serialization
- **Architecture**: Layered MVC Pattern

## Requirements

- Java 23 or higher
- Maven 3.6+

## Build Instructions

```bash
# Clone the repository
git clone https://github.com/AndreiGalchis/task-management-system.git
cd TaskManagementSystem

# Build the project
mvn clean package

# Run the application
mvn exec:java -Dexec.mainClass="org.example.Main"
```

Or use your IDE (IntelliJ IDEA, Eclipse, VS Code) to build and run directly.

## Usage

1. **Start the Application**: Run `Main.java` or execute the compiled JAR
2. **Main Menu**: Select an operation from the available options:
   - **Add Employees**: Create new employee records
   - **Add Task**: Create simple or complex tasks
   - **Assign Task to Employee**: Assign tasks to existing employees
   - **View Employees and Their Tasks**: Display all assignments
   - **Modify Task Status**: Update task completion status
   - **Tie Tasks**: Create hierarchical task relationships

3. **Data Persistence**: All data is automatically saved when you close the application

## Key Implementation Details

### Task Hierarchy (Composite Pattern)
- **SimpleTask**: Calculates duration from time interval (endHour - startHour)
- **ComplexTask**: Calculates duration by summing all subtask durations recursively
- Supports unlimited nesting of tasks

### Validation
- Duplicate employee ID prevention
- Duplicate task ID prevention
- Task completion validation for workload calculation

### Data Storage
- Automatic serialization to `data.dat` on application shutdown
- Automatic deserialization on application startup
- Preserves all application state between sessions

## Example Usage Scenario

```
1. Create two employees: Alice (ID: 1) and Bob (ID: 2)
2. Create a simple task: "Code Review" (9:00-10:00) = 1 hour
3. Create a complex project "Website Redesign" containing:
   - "Frontend Development" (8:00-12:00) = 4 hours
   - "Backend Development" (13:00-17:00) = 4 hours
   - Total = 8 hours
4. Assign "Code Review" to Alice and "Website Redesign" to Bob
5. Mark tasks as completed
6. Calculate Bob's total work: 8 hours
```

## Learning Outcomes

This project demonstrates:
- Object-Oriented Design (Inheritance, Polymorphism, Encapsulation)
- Design Patterns (Composite, MVC)
- Java Collections Framework
- GUI Development with Swing
- Serialization and Persistence
- Maven Project Management
- Clean Code Architecture

## License

This project is provided as-is for educational and portfolio purposes.

## Author

Created as a university assignment to demonstrate software engineering principles and design patterns.
