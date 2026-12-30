# DBMS & Microservices MCQs

### 1. A Common Table Expression (CTE) is defined using:

- a) WITH
- b) HAVING
- c) DECLARE 
- d) DEFINE

**Answer: a) WITH**

### 2. Which function joins two or more strings?

- a) SUBSTRING
- b) TRIM
- c) LENGTH
- d) CONCAT

**Answer: d) CONCAT**

### 3. Which Node.js package is commonly used to connect to PostgreSQL?

- a) mongoose
- b) express
- c) nodemon
- d) pg

**Answer: d) pg**

### 4. Which keyword removes duplicate rows from a query result?

- a) UNIQUE
- b) REMOVE
- c) DISTINCT
- d) LIMIT

**Answer: c) DISTINCT**

### 5. Which window function gives tied rows the same rank without leaving gaps?

- a) ROW_NUMBER()
- b) RANK()
- c) DENSE_RANK()
- d) NTILE()

**Answer: c) DENSE_RANK()**

### 6. Which practice helps prevent SQL injection in a Node.js application?

- a) Parameterized queries
- b) String concatenation
- c) Disabling indexes
- d) Using SELECT *

**Answer: a) Parameterized queries**

### 7. Which of the following is a DCL command?

- a) INSERT
- b) GRANT
- c) COMMIT
- d) TRUNCATE

**Answer: b) GRANT**

### 8. The default port number of PostgreSQL is:

- a) 5432
- b) 3306
- c) 27017
- d) 8080

**Answer: a) 5432**

### 9. Which PostgreSQL type is used for an auto-incrementing integer column?

- a) INTEGER
- b) UUID
- c) SERIAL
- d) NUMERIC

**Answer: c) SERIAL**

### 10. Microservices should interact with each other mainly through:

- a) Direct access to each other's tables
- b) Well-defined APIs or messages
- c) Shared global variables
- d) Manual file copying

**Answer: b) Well-defined APIs or messages**

### 11. Which PostgreSQL command displays a query's execution plan?

- a) SHOW PLAN
- b) EXPLAIN
- c) DESCRIBE
- d) TRACE

**Answer: b) EXPLAIN**

### 12. Adding more servers to handle increased load is called:

- a) Vertical scaling
- b) Horizontal scaling
- c) Normalization
- d) Indexing

**Answer: b) Horizontal scaling**

### 13. The Isolation property of ACID ensures that:

- a) Data is stored permanently
- b) Concurrent transactions do not interfere with each other
- c) A transaction is all-or-nothing
- d) Data follows all constraints

**Answer: b) Concurrent transactions do not interfere with each other**

### 14. The default index type in PostgreSQL is:

- a) Hash
- b) GIN
- c) B-tree
- d) BRIN

**Answer: c) B-tree**

### 15. In an ER diagram, a weak entity is represented by:

- a) A single rectangle
- b) A double rectangle
- c) A diamond
- d) An oval

**Answer: b) A double rectangle**

### 16. Which join returns all rows from the left table and matching rows from the right table?

- a) LEFT JOIN
- b) INNER JOIN
- c) RIGHT JOIN
- d) CROSS JOIN

**Answer: a) LEFT JOIN**

### 17. In a three-tier architecture, the middle tier is the:

- a) Presentation layer
- b) Database server
- c) Application server
- d) Client browser

**Answer: c) Application server**

### 18. A monolithic application is:

- a) Many independent services
- b) A single deployable unit
- c) A type of database
- d) A message broker

**Answer: b) A single deployable unit**

### 19. Removing partial dependencies from a relation gives:

- a) 1NF
- b) 2NF
- c) 3NF
- d) BCNF

**Answer: b) 2NF**

### 20. A key advantage of microservices is that:

- a) There is no network communication
- b) All modules share one codebase
- c) Services can be deployed and scaled independently
- d) Testing is never required

**Answer: c) Services can be deployed and scaled independently**

### 21. Which partitioning method is most suitable for splitting data by date periods?

- a) Hash
- b) List
- c) Range
- d) Vertical

**Answer: c) Range**

### 22. In Two-Phase Locking, the first phase is the:

- a) Shrinking phase
- b) Commit phase
- c) Validation phase
- d) Growing phase

**Answer: d) Growing phase**

### 23. The first step in query processing is:

- a) Parsing
- b) Execution
- c) Optimization
- d) Returning results

**Answer: a) Parsing**

### 24. Which set operator combines two query results and keeps duplicates?

- a) UNION
- b) UNION ALL
- c) INTERSECT
- d) EXCEPT

**Answer: b) UNION ALL**

### 25. Reading the uncommitted data of another transaction is called a:

- a) Phantom read
- b) Non-repeatable read
- c) Dirty read
- d) Lost update

**Answer: c) Dirty read**

### 26. Which of the following is a DML command?

- a) CREATE
- b) UPDATE
- c) DROP
- d) ALTER

**Answer: b) UPDATE**

### 27. Adding an index to a table generally:

- a) Speeds up both reads and writes
- b) Speeds up reads but adds overhead to writes
- c) Reduces storage used
- d) Removes duplicate rows

**Answer: b) Speeds up reads but adds overhead to writes**

### 28. The ability to change the conceptual schema without changing application programs is called:

- a) Logical data independence
- b) Physical data independence
- c) Data redundancy
- d) Data integrity

**Answer: a) Logical data independence**

### 29. The Durability property of ACID ensures that:

- a) Transactions run one at a time
- b) Partial changes are saved
- c) Committed data survives system failures
- d) Data is never duplicated

**Answer: c) Committed data survives system failures**

### 30. Which constraint ensures that column values satisfy a given condition?

- a) UNIQUE
- b) CHECK
- c) DEFAULT
- d) NOT NULL

**Answer: b) CHECK**

### 31. Sharding is best described as:

- a) Vertical scaling of one server
- b) Horizontal partitioning of data across multiple servers
- c) Compressing tables
- d) Taking backups

**Answer: b) Horizontal partitioning of data across multiple servers**

### 32. Which PostgreSQL data type stores JSON in a binary, indexable form?

- a) JSON
- b) TEXT
- c) JSONB
- d) XML

**Answer: c) JSONB**

### 33. The main purpose of database clustering is:

- a) Reducing the number of columns
- b) High availability and scalability
- c) Removing indexes
- d) Encrypting data

**Answer: b) High availability and scalability**

### 34. Which PostgreSQL command reclaims space held by dead tuples?

- a) CLUSTER
- b) VACUUM
- c) TRUNCATE
- d) DROP

**Answer: b) VACUUM**

### 35. Which technique helps a database ensure atomicity and durability?

- a) Normalization
- b) Denormalization
- c) Hashing
- d) Write-Ahead Logging

**Answer: d) Write-Ahead Logging**

### 36. A relation is in First Normal Form (1NF) when:

- a) It has no partial dependency
- b) All attributes hold atomic values
- c) It has no transitive dependency
- d) Every determinant is a candidate key

**Answer: b) All attributes hold atomic values**

### 37. Which normal form requires every determinant to be a candidate key?

- a) 2NF
- b) BCNF
- c) 1NF
- d) 3NF

**Answer: b) BCNF**

### 38. Which command makes the changes of a transaction permanent?

- a) ROLLBACK
- b) SAVEPOINT
- c) COMMIT
- d) SET

**Answer: c) COMMIT**

### 39. A minimal super key is called a:

- a) Foreign key
- b) Composite key
- c) Surrogate key
- d) Candidate key

**Answer: d) Candidate key**

### 40. Which of the following is an advantage of a DBMS over a file system?

- a) Increased data redundancy
- b) Reduced data redundancy
- c) No concurrent access
- d) No security

**Answer: b) Reduced data redundancy**

### 41. A subquery that refers to a column of the outer query is called a:

- a) Scalar subquery
- b) Nested view
- c) Correlated subquery
- d) Independent subquery

**Answer: c) Correlated subquery**

### 42. The recommended data pattern in microservices is:

- a) One shared database for all services
- b) Database per service
- c) No database
- d) Only file storage

**Answer: b) Database per service**

### 43. A consumer acknowledgement in RabbitMQ:

- a) Confirms the message was processed
- b) Creates a new queue
- c) Encrypts the message
- d) Restarts the broker

**Answer: a) Confirms the message was processed**

### 44. An M:N relationship is converted into tables by:

- a) Adding a foreign key to only one entity
- b) Merging both entities into one table
- c) Creating a junction table with both keys
- d) Ignoring the relationship

**Answer: c) Creating a junction table with both keys**

### 45. PostgreSQL is best classified as a(n):

- a) Object-relational database
- b) Key-value store
- c) Graph database
- d) Flat-file system

**Answer: a) Object-relational database**

### 46. Which clause is used to filter groups after aggregation?

- a) WHERE
- b) HAVING
- c) GROUP BY
- d) ORDER BY

**Answer: b) HAVING**

### 47. Which PostgreSQL index type is best suited for full-text search and JSONB data?

- a) B-tree
- b) GIN
- c) Hash
- d) BRIN

**Answer: b) GIN**

### 48. The Saga pattern is used in microservices to manage:

- a) UI rendering
- b) Distributed transactions
- c) Caching only
- d) Compilation

**Answer: b) Distributed transactions**

### 49. A deadlock occurs when:

- a) Transactions wait for each other's locks
- b) A query has a syntax error
- c) A table has no index
- d) A transaction commits early

**Answer: a) Transactions wait for each other's locks**

### 50. A relation is in 3NF when it is in 2NF and:

- a) Has no transitive dependency
- b) Has no atomic values
- c) Has no primary key
- d) Has no foreign key

**Answer: a) Has no transitive dependency**

### 51. In RabbitMQ, a producer normally publishes messages to:

- a) A consumer
- b) A table
- c) An API gateway
- d) An exchange

**Answer: d) An exchange**

### 52. Read replicas are mainly used to:

- a) Encrypt data
- b) Reduce table columns
- c) Replace backups
- d) Distribute read traffic

**Answer: d) Distribute read traffic**

### 53. Which function returns the current date and time in PostgreSQL?

- a) TODAY()
- b) GETDATE()
- c) SYSDATE()
- d) NOW()

**Answer: d) NOW()**

### 54. PostgreSQL handles concurrent reads and writes without heavy read locking using:

- a) MVCC
- b) Only table-level locks
- c) Single-user mode
- d) Cooperative threads

**Answer: a) MVCC**

### 55. The role of an API gateway in microservices is to:

- a) Store data
- b) Act as a single entry point and route requests to services
- c) Compile code
- d) Replace all databases

**Answer: b) Act as a single entry point and route requests to services**

### 56. A multivalued attribute in an ER diagram is represented by:

- a) A dashed oval
- b) A double oval
- c) A rectangle
- d) A diamond

**Answer: b) A double oval**

### 57. Which of the following is asynchronous communication between microservices?

- a) REST call
- b) gRPC call
- c) Message broker (e.g., Kafka)
- d) HTTP GET

**Answer: c) Message broker (e.g., Kafka)**

### 58. In PostgreSQL, a stored procedure is invoked using:

- a) SELECT
- b) CALL
- c) RUN
- d) OPEN

**Answer: b) CALL**

### 59. Which key is used to enforce referential integrity?

- a) Foreign key
- b) Primary key
- c) Unique key
- d) Super key

**Answer: a) Foreign key**

### 60. A view in SQL is:

- a) A physical copy of a table
- b) A type of index
- c) A backup file
- d) A virtual table based on a query

**Answer: d) A virtual table based on a query**
