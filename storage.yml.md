# Storage Configuration

This file contains the configuration settings for the storage system used by the VelocityReport plugin. The storage system can be configured to use either SQLite or MySQL.

## Configuration Options

### `type`
Specifies the type of database to use. Possible values are:
- `SQLite`
- `MySQL`

### `mysql`
Configuration settings for MySQL database. These settings are only used if `type` is set to `MySQL`.

#### `address`
The address of the MySQL server. Default is `localhost`.

#### `port`
The port number on which the MySQL server is running. Default is `3306`.

#### `database`
The name of the MySQL database to use. Default is `velocityreport`.

#### `username`
The username to use when connecting to the MySQL database. Default is `root`.

#### `password`
The password to use when connecting to the MySQL database. Default is an empty string.

#### `ssl`
Specifies whether to use SSL for the MySQL connection. Possible values are:
- `true`
- `false` (default)

#### `pooling_size`
The size of the connection pool for the MySQL database. Default is `5`.

## Example Configuration

```yaml
type: SQLite
mysql:
    address: localhost
    port: 3306
    database: velocityreport
    username: root
    password: ""
    ssl: false
    pooling_size: 5
```