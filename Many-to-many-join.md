insrcdata doesn't support natively many-to-many relationship between two tables.

You can solve the problem with a third table which maintain two one-to-many relationships with the previous tables.
 
The [nnjoin example](https://github.com/sebkeim/insrcdata/tree/main/examples/nnjoin)  maintain the many-to-many relationship between Client et Product with the Transaction table.

  