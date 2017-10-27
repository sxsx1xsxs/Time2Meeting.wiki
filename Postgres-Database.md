How to drop a database in postgres.

first terminate all the connection to the database you want to delete

$psql postgres

=# SELECT pg_terminate_backend(pg_stat_activity.pid)

FROM pg_stat_activity

WHERE pg_stat_activity.datname = 'TARGET_DB';

$psql -U postgres -c "drop database NAME_OF_THE_DATABASE_TO_DELETE"


create database:

$psql postgres -U [username]

postgres=> CREATE DATABASE super_awesome_application;