This page shows the differences between the `DataTypes` schema collection returned by `MySqlConnection.GetSchema` for Connector/NET and MySqlConnector. A bolded cell means that the values are different between the two connectors; the MySqlConnector value is shown.

## Same Types in Both Connectors

| TypeName | ProviderDbType | ColumnSize | CreateFormat | CreateParameters | DataType | IsAutoincrementable | IsBestMatch | IsCaseSensitive | IsFixedLength | IsFixedPrecisionScale | IsLong | IsNullable | IsSearchable | IsSearchableWithLike | IsUnsigned | MaximumScale | MinimumScale | IsConcurrencyType | IsLiteralSupported | LiteralPrefix | LiteralSuffix | NativeDataType |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BIT | 16 | **0** | BIT | _null_ | System.UInt64 | False | **False** | False | False | True | False | True | True | False | False | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| BLOB | 252 | 65535 | **BLOB** | _null_ | System.Byte[] | False | True | False | False | False | True | True | False | False | **False** | _null_ | _null_ | _null_ | **True** | **_null_** | _null_ | _null_ |
| TINYBLOB | 249 | 255 | **TINYBLOB** | _null_ | System.Byte[] | False | **False** | False | False | False | False | True | False | False | **False** | _null_ | _null_ | _null_ | **True** | **_null_** | _null_ | _null_ |
| MEDIUMBLOB | 250 | 16777215 | **MEDIUMBLOB** | _null_ | System.Byte[] | False | **False** | False | False | False | True | True | False | False | **False** | _null_ | _null_ | _null_ | **True** | **_null_** | _null_ | _null_ |
| LONGBLOB | 251 | 4294967295 | **LONGBLOB** | _null_ | System.Byte[] | False | **False** | False | False | False | True | True | False | False | **False** | _null_ | _null_ | _null_ | **True** | **_null_** | _null_ | _null_ |
| BINARY | 600 | **0** | **BINARY({0})** | length | System.Byte[] | False | **False** | False | **False** | False | False | True | False | False | **False** | _null_ | _null_ | _null_ | **True** | **_null_** | _null_ | _null_ |
| VARBINARY | 601 | **0** | **VARBINARY({0})** | length | System.Byte[] | False | **False** | False | **False** | False | **False** | True | False | False | **False** | _null_ | _null_ | _null_ | **True** | **_null_** | _null_ | _null_ |
| DATE | 10 | 0 | DATE | _null_ | System.DateTime | False | **False** | False | True | True | False | True | True | False | False | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| DATETIME | 12 | 0 | DATETIME | _null_ | System.DateTime | False | True | False | True | True | False | True | True | False | False | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| TIMESTAMP | 7 | 0 | TIMESTAMP | _null_ | System.DateTime | False | **False** | False | True | True | False | True | True | False | False | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| TIME | 11 | 0 | TIME | _null_ | System.TimeSpan | False | True | False | True | True | False | True | True | False | False | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| CHAR | 254 | 0 | CHAR({0}) | size | System.String | False | **False** | False | False | **False** | False | True | True | True | False | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| VARCHAR | 253 | 0 | VARCHAR({0}) | size | System.String | False | True | False | False | **False** | False | True | True | True | False | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| SET | 248 | 0 | SET | _null_ | System.String | False | **False** | False | False | **False** | False | True | True | True | False | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| ENUM | 247 | 0 | ENUM | _null_ | System.String | False | **False** | False | False | **False** | False | True | True | True | False | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| TINYTEXT | 749 | **255** | TINYTEXT | _null_ | System.String | False | **False** | False | False | **False** | False | True | True | True | False | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| TEXT | 752 | **65535** | TEXT | _null_ | System.String | False | **False** | False | False | **False** | False | True | True | True | False | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| MEDIUMTEXT | 750 | **16777215** | MEDIUMTEXT | _null_ | System.String | False | **False** | False | False | **False** | False | True | True | True | False | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| LONGTEXT | 751 | **4294967295** | LONGTEXT | _null_ | System.String | False | **False** | False | False | **False** | False | True | True | True | False | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| DOUBLE | 5 | 0 | DOUBLE | _null_ | System.Double | False | True | False | True | True | False | True | True | False | False | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| FLOAT | 4 | 0 | FLOAT | _null_ | System.Single | False | True | False | True | True | False | True | True | False | False | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| TINYINT | 1 | 0 | TINYINT | _null_ | System.SByte | True | True | False | True | True | False | True | True | False | False | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| SMALLINT | 2 | 0 | SMALLINT | _null_ | System.Int16 | True | True | False | True | True | False | True | True | False | False | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| INT | 3 | 0 | INT | _null_ | System.Int32 | True | True | False | True | True | False | True | True | False | False | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| YEAR | 13 | 0 | YEAR | _null_ | System.Int32 | False | **False** | False | True | True | False | True | True | False | False | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| MEDIUMINT | 9 | 0 | MEDIUMINT | _null_ | System.Int32 | True | **False** | False | True | True | False | True | True | False | False | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| BIGINT | 8 | 0 | BIGINT | _null_ | System.Int64 | True | True | False | True | True | False | True | True | False | False | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| DECIMAL | 246 | 0 | DECIMAL({0},{1}) | precision,scale | System.Decimal | False | True | False | **False** | True | False | True | True | False | False | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| **TINYINT** | 501 | 0 | TINYINT UNSIGNED | _null_ | System.Byte | True | True | False | True | True | False | True | True | False | True | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| SMALLINT | 502 | 0 | SMALLINT UNSIGNED | _null_ | System.UInt16 | True | True | False | True | True | False | True | True | False | True | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| MEDIUMINT | 509 | 0 | MEDIUMINT UNSIGNED | _null_ | System.UInt32 | True | **False** | False | True | True | False | True | True | False | True | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| INT | 503 | 0 | INT UNSIGNED | _null_ | System.UInt32 | True | True | False | True | True | False | True | True | False | True | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |
| BIGINT | 508 | 0 | BIGINT UNSIGNED | _null_ | System.UInt64 | True | True | False | True | True | False | True | True | False | True | **_null_** | **_null_** | _null_ | **True** | _null_ | _null_ | _null_ |

## Only in Connector/NET

| TypeName | ProviderDbType | ColumnSize | CreateFormat | CreateParameters | DataType | IsAutoincrementable | IsBestMatch | IsCaseSensitive | IsFixedLength | IsFixedPrecisionScale | IsLong | IsNullable | IsSearchable | IsSearchableWithLike | IsUnsigned | MaximumScale | MinimumScale | IsConcurrencyType | IsLiteralSupported | LiteralPrefix | LiteralSuffix | NativeDataType |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| NCHAR | 254 | 0 | NCHAR({0}) | size | System.String | False | True | False | False | True | False | True | True | True | False | 0 | 0 | _null_ | False | _null_ | _null_ | _null_ |
| NVARCHAR | 253 | 0 | NVARCHAR({0}) | size | System.String | False | True | False | False | True | False | True | True | True | False | 0 | 0 | _null_ | False | _null_ | _null_ | _null_ |

## Only in MySqlConnector

| TypeName | ProviderDbType | ColumnSize | CreateFormat | CreateParameters | DataType | IsAutoincrementable | IsBestMatch | IsCaseSensitive | IsFixedLength | IsFixedPrecisionScale | IsLong | IsNullable | IsSearchable | IsSearchableWithLike | IsUnsigned | MaximumScale | MinimumScale | IsConcurrencyType | IsLiteralSupported | LiteralPrefix | LiteralSuffix | NativeDataType |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BOOL | -1 | 1 | BOOL | _null_ | System.Boolean | False | True | False | True | True | False | True | True | False | False | _null_ | _null_ | _null_ | True | _null_ | _null_ | _null_ |
| JSON | 245 | 0 | JSON | _null_ | System.String | False | False | False | False | False | False | True | True | True | False | _null_ | _null_ | _null_ | True | _null_ | _null_ | _null_ |
| GEOMETRY | 255 | 0 | GEOMETRY | _null_ | System.Byte[] | False | False | False | False | False | False | True | False | False | False | _null_ | _null_ | _null_ | True | _null_ | _null_ | _null_ |
| GUID | 800 | 0 | CHAR(36) | _null_ | System.Guid | False | True | False | True | True | False | True | True | False | False | _null_ | _null_ | _null_ | True | _null_ | _null_ | _null_ |
| POINT | 255 | 0 | POINT | _null_ | System.Byte[] | False | False | False | False | False | False | True | False | False | False | _null_ | _null_ | _null_ | True | _null_ | _null_ | _null_ |
| LINESTRING | 255 | 0 | LINESTRING | _null_ | System.Byte[] | False | False | False | False | False | False | True | False | False | False | _null_ | _null_ | _null_ | True | _null_ | _null_ | _null_ |
| POLYGON | 255 | 0 | POLYGON | _null_ | System.Byte[] | False | False | False | False | False | False | True | False | False | False | _null_ | _null_ | _null_ | True | _null_ | _null_ | _null_ |
| MULTIPOINT | 255 | 0 | MULTIPOINT | _null_ | System.Byte[] | False | False | False | False | False | False | True | False | False | False | _null_ | _null_ | _null_ | True | _null_ | _null_ | _null_ |
| MULTILINESTRING | 255 | 0 | MULTILINESTRING | _null_ | System.Byte[] | False | False | False | False | False | False | True | False | False | False | _null_ | _null_ | _null_ | True | _null_ | _null_ | _null_ |
| MULTIPOLYGON | 255 | 0 | MULTIPOLYGON | _null_ | System.Byte[] | False | False | False | False | False | False | True | False | False | False | _null_ | _null_ | _null_ | True | _null_ | _null_ | _null_ |
| GEOMETRYCOLLECTION | 255 | 0 | GEOMETRYCOLLECTION | _null_ | System.Byte[] | False | False | False | False | False | False | True | False | False | False | _null_ | _null_ | _null_ | True | _null_ | _null_ | _null_ |

