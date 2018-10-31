# Creating a API with Mysql and GraphQl

### Creating folder structure for the project

```
$ mkdir project_folder
$ npm init -y
```
 

### Installing dependencies

```
$ npm --save install express express-graphql graphql graphql-tools knex mysql
$ sudo npm install -g knex
```

### Create SRC folder knex files

```
$ mkdir src && cd src
$ knex init
```

### Creating and editing migration file

* at src folder
```
$ knex migrate: create <create_user_table>
```

Edit file with the table definitions and use the command bellow to execute the migration file

```
$ knex migrate:latest
```

### Create a config file into src

'''
$ mkdir config
$ touch config/database
'''

### Create a file to put password

* This file will contain user and password for database

'''
$ touch src/.env
'''
