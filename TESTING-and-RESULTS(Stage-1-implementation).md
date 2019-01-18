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



# Results : 

## Unit testing : 
  All test cases were easily passed by the server. All relevant test cases were put in a list along with results and the server was queried in a continuous loop. (13 queries)

## Performance testing : 
  Unit testing was performed here but multiple times. Best results obtained were 9880 off 13000(13 tests run 1000 times) passed with one client querying the server continuously. 

## Stress testing : 
 The code used to run performance testing was run parallelly in another terminal and best obtained results are around 4000 in the first connection and 5000 in the second connection.


## Takeaway : 
   I learnt that the sockets persist their connection after some time in Go and don't allow a new connection to establish which crashes the server. I will constantly find ways to tackle this problem.

Testing ended on 18/01/2019(DDMMYYYY). Proceeding with Phase 2 of the project!