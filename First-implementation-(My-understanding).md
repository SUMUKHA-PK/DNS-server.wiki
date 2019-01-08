# DNS Server based on known logic

First I will implement what I understand currently of how a DNS server works: 
* The records are simple -> Just the host to IP mapping
* The records are stores in a MySQL database(initially there is not DB, if records are more it will be changed)
* The query is sent to the root DNS server, which parses the IP being received and forwards it to subsequent servers, finally reaching the authoritative servers. I will be providing both implementations of recursive or non-recursive queries, but use only the recursive one. 
* The authoritative server talks back to the root via the path taken and the result of the query is taken by the client.
* The servers are hosted in multiple subnets of ```127.0``` 
* Each server communicates the IP to be resolved by sending it through a TCP connection but also has a record with each of them about all the servers that exist in their DNS server network.
* The server has data only related to its reach/domain which makes removing invalid queries easier.
* Implementation of above is completed on 08-01-2019 (DDMMYYYY). Next is to progress in testing and second stage of implementation.
