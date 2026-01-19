My Custom ELT Project

This is my custom Extract, Load, Transform (ELT) project using Docker and PostgreSQL to demonstrate a simple ELT workflow.

How I Organized the Project

docker-compose.yaml: I use this to spin up all my containers. It defines three services:

source_postgres: the source database.

destination_postgres: the target database where transformed data goes.

elt_script: a container that runs my Python ELT script.

elt_script/Dockerfile: This sets up a Python environment, installs PostgreSQL client tools, and copies in my ELT script so it runs automatically when the container starts.

elt_script/elt_script.py: This is my ELT script. It waits for the source database to be ready, dumps its data into a SQL file, and then loads that data into the destination database.

source_db_init/init.sql: I use this to populate the source database with sample tables and data — users, films, film categories, actors, and film_actors.

How It Works

Docker Compose: When I run docker-compose up, it brings up three containers:

Source PostgreSQL with sample data.

Destination PostgreSQL to load the data into.

My Python ELT container to move the data from source to destination.

ELT Flow: The Python script waits for the source to be ready, then uses pg_dump to export the data. It then uses psql to import that SQL into the destination database.

Database Setup: The init.sql script creates all the tables I need and populates them with sample data so I can test the ELT flow.

Getting Started

Make sure Docker and Docker Compose are installed.

Clone this repository.

Go into the project folder and run:

docker-compose up


Once all containers are running, my ELT script starts automatically.

After it finishes, the source and destination databases are ready at ports 5433 and 5434.
