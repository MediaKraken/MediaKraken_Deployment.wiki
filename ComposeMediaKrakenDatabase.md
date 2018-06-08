*    Standard PostgreSQL server containing all metadata, media local, etc.
*    https://github.com/docker-library/postgres/blob/master/10/alpine/Dockerfile
*    alpine:3.7
**    PG_VERSION 10.4
***        Contains sql dump file for creation of new DB
**        TODO: drop --with-openssl as it'll be docker network encryped
*    image: mediakraken/mkdatabase