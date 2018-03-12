Capa d'abstracció de BBDD del framework
**query **(per fer consultes preparades)

**bind** (per lligar paràmetres de consultes prepareades)  bind($param,$value,$type=null) 
Que el que fa és un bindValue($param,$value,$type), i depenent del tipus de valor li assigna la constant PDO::PARAM_INT, etc.

**execute**, executa la sentència ($stmt) i retorna el resultat.

**resultSet**, extreu l'array de resultats de la sentència executad

**single()**, és un result però amb una única incidència

**rowCount()** retorna el valor de fileres afectades després d'un INSERT, UPDATE. o DELETE.

**lastInsertId()** , retorna l'ultim ID com a string, de l'últim INSERT

**beginTransaction()** Fa un un start transaction.
**endTransaction()** Fa un Commit.
**cancelTransactio()** Fa un rollback;