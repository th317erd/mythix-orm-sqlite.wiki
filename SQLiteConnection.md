# class `SQLiteConnection` extends [SQLConnectionBase](https://github.com/th317erd/mythix-orm-sql-base/wiki) [📜](https://github.com/th317erd/mythix-orm-sqlite/blob/main/lib/sqlite-connection.js#L16)

Mythix ORM connection driver for SQLite.

 This inherits from [SQLConnectionBase](https://github.com/th317erd/mythix-orm-sql-base/wiki)
 and so gets most of its SQL functionality from its parent class.


### **<a name="property-DefaultQueryGenerator"></a>static property `SQLiteConnection::DefaultQueryGenerator` = `SQLiteQueryGenerator`** [📜](https://github.com/th317erd/mythix-orm-sqlite/blob/main/lib/sqlite-connection.js#L19)



<br>

### **<a name="property-dialect"></a>static property `SQLiteConnection::dialect` = `"sqlite"`** [📜](https://github.com/th317erd/mythix-orm-sqlite/blob/main/lib/sqlite-connection.js#L17)



<br>

### **<a id="method-constructor"></a>method `SQLiteConnection::constructor`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `SQLiteConnection`** [📜](https://github.com/th317erd/mythix-orm-sqlite/blob/main/lib/sqlite-connection.js#L38)
Create a new `SQLiteConnection` instance.

 **Arguments**:
  * `options`?: `object`

       Options to provide to the connection. All options are optional, though `models`
            is required before the connection is used. If not provided here to the constructor,
            the application models can always be provided at a later time using the
            [Connection.registerModels](https://github.com/th317erd/mythix-orm/wiki/ConnectionBase#method-registerModels) method.
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `bindModels` | `boolean` | `true` | Bind the models provided to this connection (see the Mythix ORM [Connection Binding](https://github.com/th317erd/mythix-orm/wiki/ConnectionBinding) article for more information). |
       | `emulateBigIntAutoIncrement` | `boolean` | `false` | If `true`, auto-incrementing on `BIGINT` columns (which is not natively supported in SQLite) will be emulated by Mythix ORM itself. This emulation is simple, and might break during unsupported edge-cases, so think twice before using it in production code. It is primarily provided so the SQLite driver can be used seamlessly for unit testing. |
       | `filename` | `string` | `':memory:'` | The file to use for the SQLite DB. Defaults to an in-memory database. |
       | `foreignConstraints` | `boolean` | `true` | Enable or disable foreign key constraints. By default, foreign key constraints are not enabled in SQLite, so Mythix ORM will enable them by executing a `DB.pragma('foreign_keys = ON')` as soon as the connection is active. Setting this value to `false` will bypass this behavior, leaving SQLite with its default of not having foreign key constraints enabled. |
       | `logger` | Logger Interface | `undefined` | Assign a logger to the connection. If a logger is assigned, then every query (and every error) will be logged using this logger. |
       | `models` | `Array<Model>` | `undefined` | Models to register with the connection (these models will be bound to the connection if the `boundModels` option is `true`).
       | `queryGenerator` | [QueryGenerator](https://github.com/th317erd/mythix-orm/wiki/QueryGeneratorBase) | [SQLiteQueryGenerator](./SQLiteQueryGenerator) | Provide an alternate `QueryGenerator` interface for generating SQL statements for SQLite. This is not usually needed, as the `SQLiteConnection` itself will provide its own generator interface. However, if you want to customize the default query generator, or want to provide your own, you can do so using this option. |

 **Return value**: `SQLiteConnection`


<br>

### **<a id="method-enableForeignKeyConstraints"></a>method `SQLiteConnection::enableForeignKeyConstraints`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`enable`: `boolean`,<br>)** [📜](https://github.com/th317erd/mythix-orm-sqlite/blob/main/lib/sqlite-connection.js#L267)
Enable or disable foreign key constraints.

 This can be useful for example if you are truncating tables.

 **Arguments**:
  * `enable`: `boolean`

       If `true`, then foreign key constraints will be enabled, otherwise
            they will be disabled.


<br>

### **<a id="method-exec"></a>method `SQLiteConnection::exec`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`sql`: `string`,<br>): `any`** [📜](https://github.com/th317erd/mythix-orm-sqlite/blob/main/lib/sqlite-connection.js#L288)
Execute raw SQL, including multiple statements at once.

 Whereas [SQLiteConnection.query](./SQLiteConnection#user-content-method-query) can only execute
 a single statement at a time, this method can execute any
 arbitrary SQL statement(s), including multiple statements
 at the same time. The result of execution is always returned
 raw.

 **Arguments**:
  * `sql`: `string`

       The SQL statement(s) to execute.

 **Return value**: `any`

   The raw results from SQLite for the operation executed.


<br>

### **<a id="method-formatResultsResponse"></a>method `SQLiteConnection::formatResultsResponse`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`sql`: `string`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`columns`: `Array<object>`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`result`: `any`,<br>): `{ rows: Array<any>, columns: Array<string> }`** [📜](https://github.com/th317erd/mythix-orm-sqlite/blob/main/lib/sqlite-connection.js#L440)
Format the response from SQLite for a `SELECT`
 or `RETURNING` statement.

 **Arguments**:
  * `sql`: `string`

       The SQL statement that was executed.
  * `columns`: `Array<object>`

       The columns projected, as reported by SQLite itself.
  * `result`: `any`

       The response from SQLite.

 **Return value**: `{ rows: Array<any>, columns: Array<string> }`

   The formatted response, containing all the rows returned by the query, and all
   projected columns. The columns are converted to names only, so as to keep the
   query interface consistent across all database drivers Mythix ORM supports.


<br>

### **<a id="method-getDefaultOrder"></a>method `SQLiteConnection::getDefaultOrder`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `Map<string, { value: Field | Literal | string; direction: '+' | '-'; }>`** [📜](https://github.com/th317erd/mythix-orm-sqlite/blob/main/lib/sqlite-connection.js#L152)
Get the default `ORDER` clause for a `SELECT` operation
 if none is specified by the user. This defaults to `ORDER "rowid" ASC`.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The root model (aka "target model") for the `SELECT` operation.
  * `options`?: `object`

       Options, as provided to the `SELECT` operation itself. This connection
            type doesn't use these options. They are simply passed through by the
            engine, primarily in case the user wants to overload this method and
            needs them.

 **Return value**: `Map<string, { value: Field | Literal | string; direction: '+' | '-'; }>`

   A Map, containing all `ORDER BY` fields. The keys should be fully qualified field
   names for fields, and should be the fully expanded result for literals. `string`
   values are treated as literals. The `direction` option specifies the `ASC` (`'+'`)
   or `DESC` (`'-'`) direction of each field in the `ORDER BY` clause.


<br>

### **<a id="method-getEmulatedAutoIncrementID"></a>method `SQLiteConnection::getEmulatedAutoIncrementID`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>): `number`** [📜](https://github.com/th317erd/mythix-orm-sqlite/blob/main/lib/sqlite-connection.js#L81)
Return the next ID for auto-increment emulation
 for the given `Model` and `field`.

 **Notes**:
   * This is only used if the connection was created with the
   `emulateBigIntAutoIncrement: true` option.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model that owns the field specified by the `field` argument.
  * `field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       The field to generate the next auto-incrementing id for.

 **Return value**: `number`

   The next auto-incrementing id for this field.


<br>

### **<a id="method-pragma"></a>method `SQLiteConnection::pragma`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`sql`: `string`,<br>): `any`** [📜](https://github.com/th317erd/mythix-orm-sqlite/blob/main/lib/sqlite-connection.js#L252)
Execute a `PRAGMA` statement in SQLite.

 **Example**:
  * ```typescript
    await connection.pragma('foreign_keys = ON');
    ```

 **Arguments**:
  * `sql`: `string`

       The `PRAGMA` statement to execute. Don't prefix the statement with
            `PRAGMA`, as this method will do that automatically for you.

 **Return value**: `any`

   The raw result from the SQLite database for the `PRAGMA` statement executed.


<br>

### **<a id="method-query"></a>method `SQLiteConnection::query`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`sql`: `string`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `any`** [📜](https://github.com/th317erd/mythix-orm-sqlite/blob/main/lib/sqlite-connection.js#L317)
A raw query interface for the SQLite database.

 This method is used internally to execute all
 SQL statements generated against SQLite. For
 `SELECT` or `RETURNING` SQL statements, this will
 return the results in a formatted object: `{ rows: [ ... ], columns: [ ... ] }`.

 **Arguments**:
  * `sql`: `string`

       The fully formed SQL statement to execute.
  * `options`?: `object`

       Options for the operation.
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `logger` | Logger Interface | `undefined` | If provided, then the query and any errors encountered will be logged |
       | `logResponse` | `boolean` | `false` | If `true`, then the response from SQLite will be logged |
       | `parameters` | `Array` or `Object` | `undefined` | Parameters to bind for [better-sqlite3](https://github.com/WiseLibs/better-sqlite3/blob/HEAD/docs/api.md#binding-parameters) |

 **Return value**: `any`

   A `{ rows: [ ... ], columns: [ ... ] }` object if the statement is a
   `SELECT` statement, or a statement with a `RETURNING` clause. Otherwise
   the raw result from SQLite will be returned for the statement executed.


<br>

### **<a id="method-resetEmulatedAutoIncrementID"></a>method `SQLiteConnection::resetEmulatedAutoIncrementID`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field),<br>)** [📜](https://github.com/th317erd/mythix-orm-sqlite/blob/main/lib/sqlite-connection.js#L111)
Reset the emulated auto-incrementing id back
 to `1` for the specified `field`. This is called
 on table truncation operations.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model that owns the field specified by the `field` argument.
  * `field`: [Field](https://github.com/th317erd/mythix-orm/wiki/Field)

       The field to reset the auto-incrementing id for.


<br>

### **<a id="method-transaction"></a>method `SQLiteConnection::transaction`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`callback`: `(connection: SQLiteConnection) => any`,<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `any`** [📜](https://github.com/th317erd/mythix-orm-sqlite/blob/main/lib/sqlite-connection.js#L384)
This method will start a transaction, or, if a transaction
 is already active, will instead start a `SAVEPOINT`.

 If an error is thrown in the provided `callback`, then the
 transaction or `SAVEPOINT` will be automatically rolled back.
 If the `callback` provided returns successfully, then the
 transaction will be committed automatically for you.

 **Arguments**:
  * `callback`: `(connection: SQLiteConnection) => any`

       The transaction connection is passed to this callback as soon as
            the transaction or `SAVEPOINT` is started. This often isn't needed
            if the global [AsyncLocalStorage](https://github.com/th317erd/mythix-orm/wiki/AsyncStore) context is supported and in-use
            (the default). If the [AsyncLocalStorage](https://github.com/th317erd/mythix-orm/wiki/AsyncStore) context is not in-use,
            then this `connection` **must** be passed all the way through all
            database calls made inside this callback.
  * `options`?: `object`

       Options for the transaction operation. This includes the options listed below, as well as any
            options that can be passed to [SQLiteConnection.query](./SQLiteConnection#user-content-method-query). The `lock` options object has
            one SQLite specific sub-option named `mode`, that can be one of `EXCLUSIVE` (the default),
            `DEFERRED`, or `IMMEDIATE`. To understand what these do, refer to the [SQLite documentation](https://www.sqlite.org/lang_transaction.html).
       | Option | Type | Default Value | Description |
       | ------ | ---- | ------------- | ----------- |
       | `connection` | `SQLiteConnection` | `undefined` | The connection to use for the operation. This is generally only needed if you are already inside a transaction, and need to supply the transaction connection to start a sub-transaction (a `SAVEPOINT`). |
       | `lock | [Lock Mode](https://github.com/th317erd/mythix-orm/wiki/ConnectionBase#method-getLockMode) | `undefined` | Specify the lock mode for the transaction. See [ConnectionBase.getLockMode](https://github.com/th317erd/mythix-orm/wiki/ConnectionBase#method-getLockMode) for more information. |

 **Return value**: `any`

   Return the result of the provided `callback`.


<br>

### **<a id="method-truncate"></a>method `SQLiteConnection::truncate`(<br>&nbsp;&nbsp;&nbsp;&nbsp;`Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model),<br>&nbsp;&nbsp;&nbsp;&nbsp;`options`?: `object`,<br>): `number`** [📜](https://github.com/th317erd/mythix-orm-sqlite/blob/main/lib/sqlite-connection.js#L462)
Truncate a table. SQLite doesn't have a `TRUNCATE`
 statement, so instead this simply calls `DELETE FROM ...`
 to delete all rows from the table, truncating it. If
 BIGINT auto-increment emulation is enabled, then calling
 this will also reset all emulated BIGINT auto-increment
 counters for this table.

 **Arguments**:
  * `Model`: class [Model](https://github.com/th317erd/mythix-orm/wiki/Model)

       The model whose table we should truncate.
  * `options`?: `object`

       Any options to pass off to [ConnectionBase.destroy](https://github.com/th317erd/mythix-orm/wiki/ConnectionBase#method-destroy) and [SQLiteConnection.query](./SQLiteConnection#user-content-method-query).

 **Return value**: `number`

   The number of rows deleted from the table.


<br>



<br>



