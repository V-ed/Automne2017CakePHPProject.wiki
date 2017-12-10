# Starting from the beginning :

1.  Change your `app.php` configuration to use your `mysql` database;
2. Verify your mysql database is fully made;
3. In your root folder, type this command : `bin/cake bake migration_snapshot Initial`;
4. Now seed your mysql data with the command `bin/cake bake seed --data [table name]`. **Note that you will have to do this step for every table in your database**. Seeding is the process of making files that will create the data in your future migration, by the way;
5. Once done, change your `app.php` configuration to use an `sqlite` database. *The database does not need to exist as it gets created when migrating*;
6. Enter the command `bin/cake migrations migrate` : the sqlite database should be created now, but is empty;
7. Seed your newly created `sqlite` database with the command `bin/cake migrations seed`. In the case where problems arrises while doing this step, you may seed the tables individually by doing the command `bin/cake migrations seed --seed [table name]`.

Doodly-dun.

Or... *is it?*

**FALSE**

---

## Check for problems that may arrises

### 1 :

For some reason, the migration tool adds two indexes when a table contains a `Unique` index.
You'll have to open the migration and remove the block that adds the second index.
Example of code generated automagically :
```php
->addIndex(
    [
        'user_id',
    ],
    ['unique' => true]
)
->addIndex(
    [
        'user_id',
    ]
)
```

Basically, you'll have to remove this block of code :
```php
->addIndex(
    [
        'user_id', // USELESS, GET OUTTA TOWN
    ]
)
```

---

That's the only known problem that may arrise when **creating** a *successfull* migration. More will be put here if more are known.

---

## Sources

[Generating migrations from an existing database](https://book.cakephp.org/3.0/en/migrations.html#generating-migrations-from-an-existing-database)