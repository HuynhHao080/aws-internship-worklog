---
title: "Week 7 Worklog"
menuTitle: "Week 7 Worklog"
date: 2026-08-16
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

- Review the structure of relational tables and how to read basic SQL statements.
- Learn how to configure RDS, back up data and connect an application within a VPC.
- Distinguish partition keys from sort keys in DynamoDB.

### Tasks for the Week:

| Day | Activity | Start Date | Planned Completion | Reference Material |
| --- | --- | --- | --- | --- |
| Tue | **Relational tables and SQL** <br> - Read the MySQL `CREATE TABLE` example to identify the columns and the primary key that identifies each row. <br> - Compare adding data with `INSERT INTO` and reading table data with `SELECT`. | 11/08/2026 | 11/08/2026 | [SQL example in the RDS lab](https://000005.awsfcaj.com/5-deploy-app/) |
| Wed | **DB instances, availability and backups** <br> - Review engine, DB instance class and storage choices in the example that creates a MySQL instance with gp3 storage. <br> - Distinguish Multi-AZ for availability from read replicas for read-heavy workloads. <br> - Review automated backups, snapshots and how a restore creates a DB instance with its own endpoint. | 12/08/2026 | 12/08/2026 | [Introduction to Amazon RDS](https://000005.awsfcaj.com/1-introduce/) <br> [Create an RDS DB instance](https://000005.awsfcaj.com/3-create-rds/) <br> [Backup and restore](https://000005.awsfcaj.com/6-backup/) |
| Thu | **Connecting an application to RDS within a VPC** <br> - Read how a DB subnet group selects subnets in two Availability Zones and why the guide recommends private subnets for databases. <br> - Review the security group selected in the RDS configuration and check the connection details the application needs, including the endpoint, MySQL port `3306` and database credentials. | 13/08/2026 | 13/08/2026 | [Create a DB subnet group](https://000005.awsfcaj.com/2-prerequiste/2.3-create-rds-subnet-group/) <br> [Configure RDS networking](https://000005.awsfcaj.com/3-create-rds/) <br> [MySQL connection in the lab](https://000005.awsfcaj.com/5-deploy-app/) |
| Fri | **DynamoDB data model and keys** <br> - Review how DynamoDB organizes data into tables, items and attributes. Compare a DynamoDB item with a row in a relational database. <br> - Distinguish a partition-key-only primary key from a composite partition and sort key. Check when multiple items can share a partition key. | 14/08/2026 | 14/08/2026 | [DynamoDB core components](https://000060.awsfcaj.com/1-introduce/1.1-corecomponentsofamazondynamodb/) <br> [DynamoDB primary keys](https://000060.awsfcaj.com/1-introduce/1.2-primarykey/) |

### Week 7 Achievements:

#### Tuesday (11/08/2026)

- Read a SQL example to distinguish tables, columns, and records.
- Compare MySQL statements for creating a structure, inserting data, and querying it.

#### Wednesday (12/08/2026)

- Relate DB instance class and storage choices to application requirements.
- Distinguish Multi-AZ for availability, read replicas for read workloads, and snapshots for recovery.

#### Thursday (13/08/2026)

- Identify the roles of a DB subnet group and security group in an RDS VPC deployment.
- Trace the application connection to the endpoint and MySQL port and check its permitted traffic source.

#### Friday (14/08/2026)

- Compare DynamoDB items and attributes with relational rows and columns.
- Explain when items share a partition key and need a sort key to distinguish them.
