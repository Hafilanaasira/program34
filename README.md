# program34
import sqlite3

try:
    # Disk database (not really used here)
    sqlite_Connection = sqlite3.connect('temp.db')

    # In-memory database
    conn = sqlite3.connect(':memory:')
    print("\nMemory database created and connected to SQLite.")

    sqlite_select_Query = "select sqlite_version();"
    cursor = conn.cursor()
    cursor.execute(sqlite_select_Query)

    record = cursor.fetchone()
    print("\nSQLite Database Version is:", record)

    conn.close()

except sqlite3.Error as error:
    print("\nError while connecting to sqlite", error)

finally:
    if sqlite_Connection:
        sqlite_Connection.close()
        print("\nThe SQLite connection is closed.")

output:Memory database created and connected to SQLite.
