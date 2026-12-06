# SAR - Saudi Arabia Railways Management System

## Project Overview

The SAR Railway Management System is a desktop application designed to simplify railway booking services and support railway management operations.

The system includes trip search, ticket booking, seat selection, simulated payments, booking management, car cargo reservations, employee management, and reporting.

## Connecting the Java System to the Database

1. Open MySQL Workbench and connect to your local MySQL instance.
2. Run the provided SQL files in the following order:
   - `railway_db.sql` – Creates and initializes the database.
   - `SAR_Passenger_Trips.sql` – Adds passenger train trips.
   - `SAR_Cargo_Trips.sql` – Adds car cargo trips.
3. Open `DatabaseAndUI.java` and update the MySQL connection credentials to match your local database configuration.

**Notes:**
- Each team member must use their own local MySQL credentials.
- Do not commit your actual MySQL password to GitHub.
- Run `railway_db.sql` only during the initial setup or when a complete database reset is required, as it deletes the existing database and its records.

## Running the Application

1. Open the project folder in VS Code.
2. Ensure that JDK 24 or a compatible newer version is installed.
3. Make sure MySQL is running and the database is configured correctly.
4. Open the `Main.java` file.
5. Click Run to launch the application.
6. Choose the Customer or Employee portal.