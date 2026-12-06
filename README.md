### Connecting the Java System to the Database

1. Open MySQL Workbench and connect to your local MySQL instance.
2. Run the provided SQL files in the following order:
   - `railway_db.sql` – Creates and initializes the database.
   - `SAR_Passenger_Trips.sql` – Adds passenger train trips.
   - `SAR_Cargo_Trips.sql` – Adds car cargo trips.
3. Open `DatabaseAndUI.java` and update the MySQL connection credentials to match your local database configuration.
4. Run the Java application.

**Notes:**
- Each team member must use their own local MySQL credentials.
- Do not commit your actual MySQL password to GitHub.
- Run `railway_db.sql` only during the initial setup or when a complete database reset is required, as it deletes the existing database and its records.