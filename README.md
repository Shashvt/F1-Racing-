# 🏎️ Formula 1 Database Management System

A relational database management project built using **Oracle SQL and PL/SQL** to manage and analyze Formula 1 racing data. The system maintains information about F1 teams, drivers, team principals, racing circuits, race schedules, and race-wise standings.

The project demonstrates database design, relational integrity, SQL queries, PL/SQL programming, stored procedures, functions, cursors, and database triggers.

---

## 📌 Project Overview

The Formula 1 Database Management System is designed to organize and manage important information related to Formula 1 racing.

It provides a structured database where information about teams, players (drivers), team principals, circuits, races, and race standings can be stored and retrieved efficiently.

The system also implements automated point calculations using database triggers, allowing player and team season points to be updated automatically whenever new race results are inserted.

## 🎯 Objectives

- Design a relational database for Formula 1 management.
- Store and manage team and driver information.
- Maintain team principal and circuit details.
- Manage race schedules and race-wise player standings.
- Implement primary key and foreign key constraints.
- Use SQL joins and nested queries to retrieve meaningful information.
- Implement PL/SQL procedures and functions.
- Automate season point updates using database triggers.
- Retrieve top-performing players and teams through database queries.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Oracle Database | Relational database management |
| Oracle SQL | Database creation and querying |
| PL/SQL | Procedural database programming |
| SQL Developer / SQL*Plus | Database development and execution |

## 🗄️ Database Schema

The database consists of six major tables:

### 1. Team
Stores Formula 1 team information.

- Team ID (Primary Key)
- Team Name
- Team Country
- Season Points

### 2. Player
Stores driver information and contract details.

- FIA Super License Number (Primary Key)
- First Name, Middle Name, Last Name
- Nationality
- Date of Birth
- Team ID (Foreign Key)
- Season Points
- Year of Joining
- Contract Value
- Contract Expiry Year

### 3. Team_Principal
Stores information about Formula 1 team principals.

- Principal ID (Primary Key)
- Nationality
- First Name, Middle Name, Last Name
- Team ID (Foreign Key)
- Year of Joining
- Salary

### 4. Circuit
Maintains information about Formula 1 racing circuits.

- Circuit ID (Primary Key)
- Circuit Name
- City

### 5. Race
Stores race-related information.

- Race ID (Primary Key)
- Circuit ID (Foreign Key)
- Race Date
- Race Distance

### 6. Standings
Maintains player performance and points earned in individual races.

- Player ID (Foreign Key)
- Race ID (Foreign Key)
- Player Points
- Composite Primary Key (Player ID, Race ID)

## 🔗 Database Relationships

- One team can have multiple players.
- A team is associated with its team principal.
- One circuit can host multiple races.
- A player can participate in multiple races.
- A race can contain results for multiple players.
- The Standings table connects players and races through a composite primary key.

## ⚙️ Key Features and PL/SQL Implementation

### 1. Stored Procedures

Implemented procedures include:

- `TeamNAME` – Retrieves the name of a team using its Team ID.
- `PlayerName` – Retrieves the complete player name using the FIA Super License Number.
- `POINTS` – Updates a player's season points using race-wise standings.
- `get_name_team` – Retrieves a team principal's name using the team name.
- `display_top_players` – Displays the top three players based on season points.

### 2. Functions

- `matchWon` – Returns the team having the maximum season points.
- `Max_Salary` – Returns the maximum player contract value or maximum team principal salary based on the input parameter.

### 3. Database Triggers

Two triggers are implemented to automate point calculations:

**update_season_points_player**

Automatically updates a player's season points whenever a new record is inserted into the Standings table.

**update_season_points_team**

Automatically updates the corresponding team's season points whenever a new race result is inserted.

These triggers help maintain consistency between race-wise standings and overall season statistics.

### 4. Cursor Implementation

The `display_top_players` procedure uses an explicit cursor to:

- Retrieve player names.
- Retrieve their corresponding team names.
- Fetch season points.
- Sort players by season points in descending order.
- Display the top three players.

### 5. SQL Concepts Implemented

- DDL (Data Definition Language)
- DML (Data Manipulation Language)
- Primary and Foreign Key Constraints
- Composite Primary Keys
- Joins
- Nested Queries and Subqueries
- Aggregate Functions (`MAX`)
- String Concatenation
- `NVL()` Function
- Conditional Statements
- Exception Handling
- Explicit Cursors
- Database Triggers

## 🚀 Getting Started

### Prerequisites

Before running the project, ensure you have:

- Oracle Database installed or access to an Oracle database instance.
- Oracle SQL Developer or SQL*Plus.
- Basic knowledge of SQL and PL/SQL.

### Installation and Execution

**Step 1: Clone the repository**

```bash
git clone <YOUR_REPOSITORY_URL>
```

**Step 2: Navigate to the project directory**

```bash
cd <PROJECT_DIRECTORY>
```

**Step 3: Open the SQL script**

Open the project's `.sql` file using Oracle SQL Developer or SQL*Plus.

**Step 4: Execute the SQL script**

Run the script to:

1. Create the database tables.
2. Establish primary and foreign key relationships.
3. Insert sample Formula 1 data.
4. Create stored procedures.
5. Create functions.
6. Create database triggers.
7. Execute sample PL/SQL blocks and queries.

**Step 5: Enable output**

For SQL*Plus or SQL Developer, execute:

```sql
SET SERVEROUTPUT ON;
```

This enables the display of output generated using `DBMS_OUTPUT.PUT_LINE`.

## 📊 Sample Operations

Some operations demonstrated in the project include:

**Retrieve a team name**

```sql
BEGIN
    TeamNAME(79);
END;
/
```

**Retrieve a player's name**

```sql
BEGIN
    PlayerName(5635);
END;
/
```

**Find the team with maximum season points**

```sql
BEGIN
    DBMS_OUTPUT.PUT_LINE(matchWon());
END;
/
```

**Display the top three players**

```sql
BEGIN
    display_top_players;
END;
/
```

**Retrieve the maximum player contract value**

```sql
BEGIN
    DBMS_OUTPUT.PUT_LINE(Max_Salary(0));
END;
/
```

## 📚 Learning Outcomes

Through this project, the following concepts were explored:

- Relational database design and normalization concepts.
- Establishing relationships between multiple database entities.
- Writing complex SQL queries.
- Implementing procedural logic using PL/SQL.
- Working with stored procedures and user-defined functions.
- Using explicit cursors for record processing.
- Implementing triggers for automatic database updates.
- Maintaining referential integrity and database consistency.

## 🔮 Future Enhancements

Potential improvements include:

- Developing a graphical user interface for database interaction.
- Adding race result management and driver performance dashboards.
- Implementing additional queries for championship statistics.
- Adding data validation and improved exception handling.
- Introducing views for frequently accessed statistics.
- Implementing more advanced reporting and analytics.

## 👨‍💻 Author

**Shashvt**

Computer Science Engineering Student  
Thapar Institute of Engineering and Technology, Patiala

---

⭐ If you find this project interesting, consider giving the repository a star!

**Note:** This is an academic database management project using sample Formula 1 data. The included records represent the dataset used during development and are not intended to provide live Formula 1 standings.
