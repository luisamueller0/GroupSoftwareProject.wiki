# Project Setup Guide

This page provides information on how to get the project up and running.

---

## Setting Up the Database

### Basics

To establish a connection to the database, a Docker container must be started. The provided `docker-compose.yml` file should handle the initialization process.  
**Note**: Instead of the default port, we are using port `50000`.

Additional container configuration details:

- **Port mapping**: `50000:5432`
- **Image used**: `postgres:15.2-alpine`
- **Postgres username**: `admin`
- **Postgres password**: `CHOOSE_A_PASSWORD`

---

### Running Without Test Data (Default)

By running the `docker-compose.yml` file in its original state, only the included `init.sql` script will be executed.  
This script initializes the database tables and fills them with minimal data.

Apart from the provided Mainau Island data (events and attractions), the database will initially be empty.  
This is the default and **recommended** setup for the project.

---

### Running With Test Data

In the `database/scripts` directory, there's an additional file named `data.sql` alongside `init.sql`.  
This file contains convenient test data to populate the database. It includes:

- A user: `ben@schneider.de` with password `12345678`
- Two tickets to past (reviewable) events for `ben@schneider.de`
- Six additional users (all with password `12345678`)
- Numerous tickets/orders for these users
- Six reviews for the event “Orchideen-Dinner 2023”
- Many helpful/not helpful ratings for those reviews

To enable execution of `data.sql`, you need to edit the `docker-compose.yml` file as follows:

- Uncomment the line:  
  ```yaml
  #- ./scripts/data.sql:/docker-entrypoint-initdb.d/2data.sql
  ```

Then rebuild the database by running:

```bash
docker-compose down
docker-compose up
```

The additional test data should now be available in the application.

**Note on test data**:  
Starting the application with test data does not represent real-world behavior.  
IDs of various objects are hardcoded and not generated via `DEFAULT`.  
This can lead to issues (e.g., if over 1000 users or 10,000 orders are created), which would not occur in the actual application.  
Test data is only intended for convenient feature testing.  
The application is designed to start with an **empty** database.

---

## Running the Project

To start the project, run both the backend and frontend using:

```bash
npm start
```

Before that, make sure to run:

```bash
npm install
```

in both directories to install required libraries.

To run backend tests:

```bash
npm test
```

---

## Usage & Display Mode

As agreed, the application is designed to be used in **mobile view** on **Google Chrome**.  
We recommend using the **"iPhone XR"** device model in Chrome's developer tools.