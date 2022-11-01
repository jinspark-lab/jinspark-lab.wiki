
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

### HikaryCP
 : Converted from c3p0 -> HikaryCP at (https://github.com/jinspark-lab/jinspark-lab/pull/73/commits/c95294d2e964823d408b810060f78c64390982a3).        
 : Tested and got better benchmark performance.        
 : No connection pooling delay when application comes up for the first time.        
> For now we are using HikaryCP rather than c3p0

### Sharing Strategy

Basically the project defines user_id as sharing key.


