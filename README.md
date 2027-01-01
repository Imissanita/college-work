# BIM Java Labs

Java lab work and small programs from the Bachelor of Information Management (BIM) degree in Nepal. They cover the basics of Java GUIs, database access with JDBC, object-oriented design, design patterns and computer graphics algorithms.

## What's inside

### BIM 5th semester: Java programming

| Folder | Topic |
| --- | --- |
| `Applet` | A small applet that adds and subtracts two numbers |
| `Database` | JDBC with MySQL: insert, update, delete and display records, stored procedures, and using a PreparedStatement to prevent SQL injection |
| `EventHandling` | Buttons, menus, list boxes, tables, key and mouse events, inner and anonymous classes |
| `JavaBeans` | A simple `Student` bean |
| `Swing` | Window layouts: Border, Flow, Grid, GridBag, combined layouts and absolute positioning |

### BIM 7th semester: object-oriented design and patterns

| Folder | Topic |
| --- | --- |
| `AdapterDesignPatten` | Adapter pattern |
| `Factory` | Factory method pattern with shapes |
| `ObserverPatten` | Observer pattern (the separate classes, plus `obv1.java` with everything in one file) |
| `Singleton` | Singleton pattern, including a single shared database connection |
| `Object Oriented Design and Analysis` | Modelling a computer with a monitor and projector |
| `Lab Works` | Labs 1 to 7: classes, inheritance, interfaces, abstract classes and generics |

### Algorithms: computer graphics

| File | Topic |
| --- | --- |
| `BLA.java` | Bresenham's line algorithm |
| `DDA.java` | Digital Differential Analyzer line drawing |
| `MidPoint.java` | Midpoint circle algorithm |
| `Surface.java` | Drawing on a Swing panel |

## How to run

You need a JDK (version 8 or newer). Each folder is a Java package, so compile from the semester folder and run the class with its package name. For example, a Swing layout demo:

```bash
cd "BIM 5th(JAVA) projects"
javac -d out Swing/*.java
java -cp out Swing.UsingBorderLayout
```

Notes:

- **Database programs** need a local MySQL server and the MySQL JDBC driver (`mysql-connector-j`) on the classpath. The database names (`bim5b`, `bim7b`, `college_db`) and the username and password are set at the top of each file.
- **Applets** (`Applet` and most of `Algorithms`) no longer run in web browsers. Use an IDE that still supports `Applet`, or copy the drawing code into a `JFrame`, as `Surface.java` does.
- These are desktop programs, so there is no live web version.

Labs during BIM degree

## Author

**Anita Dhanuk** | [GitHub](https://github.com/Imissanita)

