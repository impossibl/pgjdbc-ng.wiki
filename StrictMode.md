# StrictMode

Certain frameworks and test suites assumes certain behaviour from a JDBC driver, and pgjdbc-ng implements that behaviour by running the driver in 'StrictMode'.

Changes in 'StrictMode' compared to normal operation includes

## ResultSet.getObject(int)

A byte array (```byte[]```) will always be returned even for fields that originally was created with ```setBinaryStream()```.

_Best Practice_: Always use the precise method to retrieve the desired value, f.ex. ```getBytes(int)``` and ```getBinaryStream(int)```.

## ResultSetMetaData.getColumnName(int)

The return value of this method will favour any column label defined (```AS label```).

_Best Practice_: Use ```getColumnLabel(int)``` if the label of the column is desired, and ```getColumnName(int)``` for the underlying column name.

## CallableStatement.getObject(int)

A byte array (```byte[]```) will always be returned even for fields that originally was created with ```setBinaryStream()```.

_Best Practice_: Always use the precise method to retrieve the desired value, f.ex. ```getBytes(int)``` and ```getBinaryStream(int)```.

A ```Float``` instance will be returned even if the underlying data type was ```Double``` if the registered ```sqlType``` was ```Types.REAL```.

_Best Practice_: Use ```getFloat(int)``` or ```getDouble(int)``` to retrieve the desired value type.