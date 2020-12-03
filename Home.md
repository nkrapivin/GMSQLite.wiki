# Welcome to the GMSQLite wiki!

## Basic Usage

First, you need to open a database, use `gmsqlite_open` for this:
```gml
queryret = "";
query = -1;
db = gmsqlite_open("data.db");
if (db < 0) {
    // couldn't open the database for some reason?
}
```
If the file doesn't exist, a new database will be created.

Then, you're free to execute any SQL queries:

(they must be semicolon-separated)
```gml
var str; str = "";
// construct an SQL query list.
str += "CREATE TABLE foo (name TEXT, description TEXT); ";
str += "INSERT INTO foo (name, description) VALUES (\"bar_name\", \"bar_description\"); ";
str += "SELECT * FROM foo; ";
query = gmsqlite_exec(db, str);
if (query < 0) {
    show_debug_message("Query error: " + gmsqlite_exec_errmsg()); // uh oh.
}
```

If the returned value is less than zero, then a negated SQLite error code is returned, and the whole query list is not executed.

You can use the `gmsqlite_exec_errmsg` function to get the error message.

If the query string contains any queries that return data (e.g. SELECT), then an Async - Social event will be executed:

```gml
if (async_load[? "event_type"] == "gmsqlite_exec_result") {
	// properly mark our result ds map.
	// you don't *have* to call this function, but if you use json_encode or something like that, you should!
	// blame GM for not providing a "mark as map" function sort of thing.
	if (!gmsqlite_async_start()) {
		show_error("GMSQLite Error in async event:\nFailed to properly mark the result map, it's malformed? o_o", false);
		exit;
	}
	
	// set queryret, and loop through the results.
	queryret = "SQL Query result (id:" + string(async_load[? "gmsqlite_exec_id"]) + ", count:" + string(async_load[? "gmsqlite_exec_argc"]) + "): \n";
	var _r = async_load[? "gmsqlite_exec_result"];
	for (var k = ds_map_find_first(_r); ds_map_exists(_r, k); k = ds_map_find_next(_r, k)) {
		var v = _r[? k];
		queryret += k + "|" + v + "\n";
	}
	show_debug_message(queryret);
	// the inner map *should* be freed automatically, since we marked it as a map thx to the async_start function.
	// but if you don't use that function, you must free the result map yourself!
}
else {
	// event from an another extension (webcam, discord, etc)?
	show_debug_message("!!!@@@ Unknown Async - Social event:");
	show_debug_message(json_encode(async_load));
}
```

Here the `queryret` string is being constructed from the query result, and outputted to the console.

If you have multiple queries that return data, multiple async events will be executed with the same `gmsqlite_exec_id`.

That's it really, don't forget to close the database:
```gml
var _ret = gmsqlite_close(db);
if (_ret != SQLITE_OK) {
	show_error("GMSQLite Error when closing the database:\n" + gmsqlite_macro_reflection(_ret), false);
}
```

`gmsqlite_macro_reflection` tries to turn an SQLite error code into a string.

`gmsqlite_close` returns `SQLITE_OK` if the database was closed, and an error code if something's wrong.

## Functions

### gmsqlite_check

Returns: String (`GMSQLite`)

Arguments:

The only reliable way to make sure that the DLL has been loaded correctly, is to return a string.

This function only returns the string `GMSQLite`, if it's an empty string, or an undefined, or whatever, then the DLL has not been loaded correctly.

### gmsqlite_open

Returns: database handle

Arguments: String (filename)

This function will open a database file and return a handle to it.

If the file doesn't exist, a new database will be created.

If there was an error, the function will return a value less than zero, which will be the SQLite error code.

Then you can use the `gmsqlite_errmsg` function to get the exact error message.

### gmsqlite_close

Returns: `SQLITE_` result.

Arguments: Double (database handle)

This function will close an existing database.

If all went fine, the function will return `SQLITE_OK`, if there was an error, an SQLite error code will be returned.

### gmsqlite_errmsg

Returns: String (error message)

Arguments: Double (database handle)

This function will return the error message why the database couldn't be opened.

### gmsqlite_exec

Returns: Double (async id or an error code)

Arguments: Double (database handle), String (a list of SQL queries)

This function will execute a series of semicolon-separated SQL queries.

If at least one of the queries is supposed to return data (e.g. `SELECT`), then a Social Async event will be executed.

If there was an error, the function will return a value less than zero, which will be the SQLite error code, and nothing will be done to the database.

After the error, you can use the `gmsqlite_exec_errmsg` function to get the last error message.

### gmsqlite_exec_errmsg

Returns: String (last query error message)

Arguments: 

This function will return the last `gmsqlite_exec` error message as a string.

### gmsqlite_macro_reflection

Returns: String (macro as a string)

Arguments: Double (SQLite error code)

This function is very useful if you want to log errors, it will turn an SQLite error code number into a string.

### gmsqlite_async_start

Returns: true or false

Arguments: 

This function properly marks the result DS Map and returns true.

If the result map is not present, or it's not the GMSQLite event, it will return false.

### gmsqlite_config

Returns: Double (SQLite result)

Arguments: Double (property), Double (value)

This function must not be used unless you know exactly what you're doing.

You can use it to enable the SQLite URI handling mode in `gmsqlite_open`:
```gml
// Enable URIs instead of file names:
gmsqlite_config(SQLITE_CONFIG_URI, true);
```

(see SQLite documentation for more information about URIs)

## Social Asynchronous event

async_load:

`event_type` - always equal to `gmsqlite_exec_result`.

`gmsqlite_exec_id` - should be the value returned by `gmsqlite_exec`.

`gmsqlite_exec_argc` - how many key|value pairs there are in the result.

`gmsqlite_exec_result` - the result ds map. If the value is undefined for some reason, the value will be a string `gmsqlite_<undefined>`.

Please use the `gmsqlite_async_start` to properly mark the result DS Map.





That's it!