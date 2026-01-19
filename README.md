Custom ELT Project

This is my custom Extract, Load, Transform (ELT) project using Docker and PostgreSQL. I built it to demonstrate a simple ELT workflow where data is moved from a source database to a destination database automatically.

Project Structure

Here’s how I organized the project:

custom_elt/
├─ docker-compose.yaml        # Docker Compose setup for all containers
├─ elt_script/
│  ├─ Dockerfile              # Sets up Python environment and ELT script
│  └─ elt_script.py           # Python script to move data from source to destination
├─ source_db_init/
│  └─ init.sql                # Initializes source database with tables and sample data


Services in docker-compose.yaml:

source_postgres – source database with sample data

destination_postgres – destination database for transformed data

elt_script – runs my Python ELT script to move data

How It Works

Docker Compose
Running docker-compose up starts three containers:

The source PostgreSQL database with sample data

The destination PostgreSQL database

The Python ELT container

ELT Process
My Python script (elt_script.py) works like this:

Waits for the source database to be ready

Uses pg_dump to export all data from the source database

Uses psql to load the data into the destination database

Database Initialization
The init.sql script sets up the source database tables and inserts sample data:

users

films

film_category

actors

film_actors

Getting Started

Follow these steps to run the project:

Make sure Docker and Docker Compose are installed on your system.

Clone the repository:

git clone <repository-url>
cd custom_elt


Start the containers:

docker-compose up


The ELT script runs automatically. Once finished:

Source database is available on port 5433

Destination database is available on port 5434
