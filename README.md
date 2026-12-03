
# Library Management System | C#

## Project Overview

The Library Management System is a C# console-based application developed to automate and simplify library operations. It provides functionality for managing library items, registering members, handling borrowing and returning processes, and maintaining borrowing history.

The system was developed using Object-Oriented Programming (OOP) principles to ensure structured, reusable, and maintainable code.

This project was completed as part of an academic software development assignment.

## Objectives

- Automate basic library management operations.
- Organize and manage different types of library items.
- Simplify book borrowing and returning processes.
- Maintain member borrowing records and history.
- Apply Object-Oriented Programming concepts in practical software development.

## Key Features

- Member login and logout.
- Add and remove library items.
- Register library members.
- Search for books.
- Borrow and return library items.
- View currently borrowed items.
- Access borrowing history.
- Calculate borrowing costs.
- Update book details.

## Technologies Used

- **Programming Language:** C#
- **Development Environment:** Microsoft Visual Studio
- **Programming Concepts:** Object-Oriented Programming (OOP)
- **System Design:** UML Diagrams
- **Testing:** Unit Testing

## Object-Oriented Design

The application was structured using multiple classes, each responsible for specific functionalities.

### Main Classes

| Class | Responsibility |
|---|---|
| LibraryItem | Stores common library item details such as title, author, year, and ISBN. |
| Book | Extends library item details with the number of pages. |
| ReferenceBook | Includes additional information about reference book restrictions. |
| Magazine | Stores magazine-specific information, including issue number. |
| Library | Manages the main library operations. |
| Program | Contains the Main() method and executes the application. |

## UML Diagram

The UML diagram illustrates the system structure, classes, attributes, and relationships between the different components.

![Library Management System UML Diagram](diagrams/UML_Diagram.png)

## Testing

Unit testing was conducted to verify the functionality and expected behaviour of the application.

### Test Results

| Test ID | Functionality | Result |
|---|---|---|
| Test001 | Member Login | Pass |
| Test002 | Borrow a Book | Pass |
| Test003 | Return a Book | Pass |
| Test004 | View Borrowing History | Pass |
| Test005 | View Currently Borrowed Items | Pass |
| Test006 | Calculate Borrowing Cost | Pass |
| Test007 | Member Logout | Pass |
| Test008 | Exit Application | Pass |

All eight documented test cases passed during testing.

## Project Structure

The project follows an object-oriented structure, separating library items, library management operations, and application execution into dedicated classes.

## Learning Outcomes

Through this project, I gained practical experience in:

- Developing software applications using C#.
- Applying Object-Oriented Programming principles.
- Designing class structures and UML diagrams.
- Implementing library management functionalities.
- Performing unit testing and validating application behaviour.
- Understanding software development and system requirements.

## Future Improvements

Potential enhancements include:

- Developing a graphical user interface (GUI).
- Integrating persistent database storage.
- Implementing advanced search functionality.
- Improving authentication and user management.

## Project Information

- **Project Name:** Library Management System
- **Programming Language:** C#
- **IDE:** Visual Studio
- **Module:** Software Development
- **Project Type:** Academic Assignment

## Author

**Shehana Rizmi Lanthra**

---

*An academic software development project demonstrating C# programming, object-oriented design, UML modelling, and software testing.*
