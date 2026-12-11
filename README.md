# Java Lab Practicals

A collection of Java programming lab practicals covering multithreading,
JDBC, lambda expressions, functional interfaces, streams, collectors,
generics, and file handling.

## Repository Contents

This repository contains the following Java practical programs:

  Practicals   Program / Topic
  ------------ ---------------------------------------
  01--03       Student Record Manager
  04--06       Thread Creation
  07--09       Thread Control
  10--12       Thread Lifecycle
  13--15       Race Condition
  16--18       Synchronized Block
  19--21       Producer Consumer
  22--24       Executor Service
  25--27       Callable, Future, and Scheduled Tasks
  28--30       JDBC Basics
  31--33       JDBC Execute, Query, and Update
  34--36       Prepared Statement
  37--39       Menu-Driven JDBC CRUD
  40--42       ResultSet Object Mapping
  43--46       JDBC Metadata
  47--49       Transaction Handling
  50--51       Lambdas and Functional Interfaces
  52--55       Stream Operations
  56--57       Collectors Analytics
  58--60       Generics and File Handling

### Supporting Files

-   `DBUtil.java` --- database utility class.
-   `pom.xml` --- Maven project configuration.
-   `README.txt` --- original project notes.

## Technologies and Concepts

-   Java
-   Maven
-   Multithreading and concurrency
-   JDBC (Java Database Connectivity)
-   Lambda expressions and functional interfaces
-   Stream API and collectors
-   Generics and file handling

## Project Setup

1.  Clone or download this repository.

2.  Open the project in an IDE such as Eclipse, IntelliJ IDEA, or VS
    Code.

3.  Ensure Java and Maven are installed and configured.

4.  Open a terminal in the project directory and run:

    ``` bash
    mvn clean compile
    ```

5.  Run the required Java practical from your IDE.

> **Note:** The JDBC practicals may require a database server, a
> configured JDBC driver, and valid database connection settings. Check
> `DBUtil.java` and the relevant practical before running them. Do not
> upload database passwords or other secrets to a public repository.

## Repository Structure

For a standard Maven project, Java source files are usually placed
under:

``` text
src/
└── main/
    └── java/
        ├── DBUtil.java
        ├── Lab01_03_StudentRecordManager.java
        ├── Lab04_06_ThreadCreation.java
        └── ...
pom.xml
README.md
```

## Author

**HiteshChugh3530**

------------------------------------------------------------------------

This repository is intended for learning and practicing core and
advanced Java programming concepts.
