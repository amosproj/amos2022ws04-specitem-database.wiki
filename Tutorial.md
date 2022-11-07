# How to set up the database

1. [Install](https://www.postgresql.org/download/) PostgreSQL.
2. Choose a password for PostgreSQL authentification.
3. Open the `application.properties` file in `code/src/main/resources` and fill in the `spring.datasource.username=`and `spring.datasource.password=` fields, e.g. `spring.datasource.username=postgres` and `spring.datasource.password=123456`.