## Queuing
* Queuing is for async usage. In general, queuing helps putting the work in other pipeline.
* Decoupled system: expand the system by adding new event listeners

### Kafka
* replicate messages among multiple machines  
* every partition has a leader. Client is connected to the leader to write updates.(Reference: Project 5)

### Zookeeper
* the goal is achieving consensus. Raft algorithm is famous for solving this sort of problems.
* Zookeeper need to know how many machines, how many votes and what is the next message to read 
 




 