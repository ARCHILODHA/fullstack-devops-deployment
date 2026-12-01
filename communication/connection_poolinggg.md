
---

# 5. `connection_pooling.md`

```markdown
# Connection Pooling

## 1. Introduction

Connection Pooling is a technique in which a collection of reusable connections is maintained and shared by an application.

Instead of creating a new connection every time a request is made, the application reuses existing connections.

It is commonly used in database communication and network applications.

## 2. Why Connection Pooling Is Needed

Creating a database connection repeatedly involves several operations:

- Establishing a network connection.
- Authenticating with the database.
- Allocating resources.
- Initializing communication.

These operations consume time and system resources.

Connection pooling reduces this overhead by reusing existing connections.

## 3. How Connection Pooling Works

1. The application starts.
2. A connection pool creates a predefined number of database connections.
3. When a request needs database access, it borrows an available connection.
4. The application executes database queries.
5. After completing the operation, the connection is returned to the pool.
6. Another request can reuse the same connection.

## 4. Important Connection Pool Parameters

### Minimum Pool Size

The minimum number of connections maintained in the pool.

### Maximum Pool Size

The maximum number of connections that can exist in the pool.

### Connection Timeout

The maximum time an application waits to obtain a connection.

### Idle Timeout

The time after which an unused connection may be removed.

### Maximum Lifetime

The maximum duration a connection can remain in the pool before being replaced.

## 5. Benefits

- Reduces connection creation overhead.
- Improves database performance.
- Reduces resource consumption.
- Supports multiple concurrent requests.
- Improves application scalability.

## 6. Disadvantages

- Requires proper configuration.
- Too many connections can overload the database.
- Connection leaks can reduce available connections.
- Idle connections may consume resources.

## 7. Popular Connection Pooling Tools

### Java

- HikariCP
- Apache Commons DBCP
- C3P0

### Other Technologies

- SQLAlchemy Connection Pool
- ADO.NET Connection Pooling
- Node.js database connection pools

## 8. Connection Pooling in Java

Example using JDBC:

```java
Connection connection = null;

try {
    connection = dataSource.getConnection();

    PreparedStatement statement =
        connection.prepareStatement(
            "SELECT * FROM employees"
        );

    ResultSet resultSet = statement.executeQuery();

    while (resultSet.next()) {
        System.out.println(
            resultSet.getString("name")
        );
    }

} catch (SQLException e) {
    e.printStackTrace();

} finally {
    if (connection != null) {
        try {
            connection.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
}
