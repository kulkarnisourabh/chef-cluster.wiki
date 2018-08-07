# Postgresql Cluster 
This documentation aims at being the easiest way to setup PostgreSQL cluster with master and slave node and PGpool middleware. As we are using chef to deploy PostgreSQL nodes (master/slave). You can use following repo to deploy nodes,

Link: https://github.com/kulkarnisourabh/chef-postgres-cluster

Following repo contains all necessary documentation like,

- How to deploy master and slave nodes?
- How to setup replication using PostgreSQL replication manager?
- And also Configuration that is required to setup PGpool middleware. 

## Description
  Our ADA backend now uses PGpool middleware to connect to PostgreSQL database. PGpool is middleware/load balancer or proxy to manage all read and write traffic to the database. We are currently running master-slave replication for database cluster using PostgreSQL replication manager. As PGpool is only responsible for load balancing middleware, that means it diverts all read (select, get) traffic through the slave node and all write (insert, update, delete) traffic through the master node.  If in case Slave node goes down PGpool detects the status and diverts the traffic to the available healthy master node. In case if a master goes down replication manager demote the current master and pramotes slave as a master and PGpool diverts all traffic to the healthy current master node.
  Using PCP commands you can able to attach and detach nodes so that you can manage multiple nodes at a time. For PCP commands you can visit following,

LINK: http://www.pgpool.net/docs/latest/en/html/pcp-commands.html

- Some basic SQL commands to get Cluster status,
i. Get node status
```
psql -U <user> --dbname=postgres --host 0.0.0.0 -p 5433 -c "show pool_nodes"
Result:
 node_id |   hostname   | port | status | lb_weight |  role   | select_cnt | load_balance_node | replication_delay 
---------+--------------+------+--------+-----------+---------+------------+-------------------+-------------------
 0       | 0.0.0.0      | 5432 | up     | 0.500000  | primary | 22299      | true              | 0
 1       | 128.199.0.2  | 5432 | up     | 0.500000  | standby | 64185      | false             | 0
(2 rows)
```
ii. Get Pool Connection Details
```
psql -U deploy --dbname=postgres --host <pgpool_host> -p <pgpool_port> -c "show pool_pools"
Result:
 pool_pid |     start_time      | pool_id | backend_id |       database       | username |     create_time     | majorversion | minorversion | pool_counter | pool_backendpid | pool_connected 
----------+---------------------+---------+------------+----------------------+----------+---------------------+--------------+--------------+--------------+-----------------+----------------
 31213    | 2018-08-06 08:29:31 | 0       | 0          |    test_db            | deploy   | 2018-08-06 08:34:04 | 3            | 0            | 1            | 1728            | 1
 31213    | 2018-08-06 08:29:31 | 0       | 1          |    test_db            | deploy   | 2018-08-06 08:34:04 | 3            | 0            | 1            | 22090           | 1
 31213    | 2018-08-06 08:29:31 | 1       | 0          |                      |          |                     | 0            | 0            | 0            | 0               | 0
 31213    | 2018-08-06 08:29:31 | 1       | 1          |                      |          |                     | 0            | 0            | 0            | 0               | 0
 31213    | 2018-08-06 08:29:31 | 2       | 0          |                      |          |                     | 0            | 0            | 0            | 0               | 0
 31213    | 2018-08-06 08:29:31 | 2       | 1          |                      |          |                     | 0            | 0            | 0            | 0               | 0
```
You can check more commands on following page,

LINK: http://www.pgpool.net/docs/pgpool-II-3.7.1/en/html/sql-commands.html

- Some basic PCP commands to maintain cluster

i. Get node Info
```
pcp_node_info -h /var/run/postgresql/ -p <port> -w -n 1
Result:
128.199.0.2 5432 2 0.500000 up standby
```
ii. PCP Attach Node
```
pcp_attach_node -h <pcp_socket_dir> -p <pcp_port> -w -n <node_id>
```
iii. PCP Detach Node
```
pcp_detach_node -h <pcp_socket_dir> -p <pcp_port> -w -n <node_id>
```
You can check more commands on following page,

LINK: http://www.pgpool.net/docs/pgpool-II-3.7.1/en/html/pcp-commands.html
