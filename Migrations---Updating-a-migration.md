A typical migration update setup from MySQL changes to SQLite would be :

1. Make the update to the desired database (_in this case MySQL_)

2. Using the updated database, run the command `.\bin\cake bake migration_diff [NameOfTheMigrations]` ([_found here_](https://book.cakephp.org/3.0/en/migrations.html#generating-a-diff-between-two-database-states))

3. Seed the data from the database that has been updated at step one using the command `.\bin\cake bake seed --data [table name]`. **NOTE** : you will need to do this command for every table that is in your database. _This step is optionnal if no data has been modified, but is recommended if you added columns to existing table. With that in mind, it would still be required if you added a new table to the database_

4. Delete the database to update (_in this case the SQLite database_)

5. Using the database to update, run the command to apply the migrations : `.\bin\cake migrations migrate` ([_found here_](https://book.cakephp.org/3.0/en/migrations.html#migrate-applying-migrations))

6. Seed the newly migrated database using the command `.\bin\cake migrations seed` ([_found here_](https://book.cakephp.org/3.0/en/migrations.html#seed-seeding-your-database))

---

## Check for problems that may arrises

### 1 :

It is possible (*95%*) that when updating a database, migrations adds code to change the columns of the previous migrations.

A problem exists in that automitic migrations tries to update the `id` column with code such as :
```php
$this->table('table_name')
->changeColumn('id', 'integer', [		
    'default' => null,		
    'limit' => 11,		
    'null' => false,		
])
```

#### THIS ACTUALLY REMOVES THE AUTO INCREMENT AND THE PRIMARY KEY OF THIS TABLE

Basically, simply removing the code above will fix this issue. Make sure no table has this code as unexpected values might go in your `id` column.

---

That's the only known problem that may arrise when **creating** a *successfull* migration. More will be put here if more are known.