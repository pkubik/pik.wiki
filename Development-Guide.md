# Development Guide

## Local deployment details
The service uses remote PostgreSQL server on Heroku. Heroku web GUI provides only generic DATABASE_URL variable which cannot be used directly from within Spring, however appropriate JDBC_DATABASE_URL is also generated at runtime. You can use Heroku Toolbelt to retrieve it's value. Type following command in the application context:
```
heroku run 'echo $JDBC_DATABASE_URL'
```
(or ask other developers)

You should place this variable in your working environment. You can:
- Export this variable in your shell: `export JDBC_DATABASE_URL=xyz`
- Use your IDE settings