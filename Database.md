
# Main service DB

## Relational Database

- Use MySQL
- Use MyBatis as SQL Mapper
- Use Public RDB (MySQL) for dev environment & Secrets Manager based JDBC connection for prd environment

## Connection Pool Library

### c3p0
 : Adopted due to resilience and stableness comparing to classic JDBC connection pooling.      
 : Tested long time.      

- Issues
1. Connection Pooling delay when it connects to database for the first time
2. Connection Pooling stableness during application works long
3. Connection Timeout issue for given connection

- Issue Detail.      
`
Cause: com.mysql.cj.jdbc.exceptions.CommunicationsException: The last packet successfully received from the server was 555,509,800 milliseconds ago. The last packet sent successfully to the server was 555,509,801 milliseconds ago. is longer than the server configured value of 'wait_timeout'. You should consider either expiring and/or testing connection validity before use in your application, increasing the server configured values for client timeouts, or using the Connector/J connection property 'autoReconnect=true' to avoid this problem.\n; 
`

### HikaryCP
 : Converted from c3p0 -> HikaryCP at (https://github.com/jinspark-lab/jinspark-lab/pull/73/commits/c95294d2e964823d408b810060f78c64390982a3).        
 : Tested and got better benchmark performance.        
 : No connection pooling delay when application comes up for the first time.        
> For now we are using HikaryCP rather than c3p0

## Transaction Executor Type

1. SIMPLE
 : Do not use Preprocessed statement and query new statement everytime.

Pros:      
- Can get each transaction ID from query

Cons:        
- Need more codes when design bulk insert / update

2. BATCH

Pros:        
- Can easily implement bulk insert / update

Cons:        
- Cannot get each transaction ID from query

> For now, keep BATCH executor. Because it is not necessary to gain transaction ID from queries.

Refer to : https://topic.alibabacloud.com/a/two-ways-to-bulk-insert-in-mybatis-insert-efficiently-_java_8_8_20134817.html 

## DB Access Pattern

### Sharing Strategy

Basically the project defines user_id as sharing key.


