# Testing methods 

## Unit testing :
  Each module will be testing for desirable outputs. Say, authoritative servers will be queries and checked for appropriate responsed.
* For each authoritative server, direct contact, expect IP address resolution or ```INVALID QUERY``` based on correctness.
* For each dotin, dotcom etc.. servers, expect the appropriate resolution.

## Integration testing :
  Check how each of the authoritative servers work with the servers above them, similar to functionality of dotin, dotcom etc.
* Done for all servers with a link below including the root server.

## Performance testing : 
  Scale the server with multiple queries with multiple clients.

## Stress testing : 
  Scale server beyond limits possible and check max performance. 
