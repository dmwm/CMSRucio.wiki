# Oracle configuration tests

Some intro ...
## List of parameters:

client:  request_retries

server: 


Configuration scenarios:
On Rucio side: 
1. Initial configuration with DRCP disabled
2. Initial configuration with DRCP enabled
3. Reduce pool_timeout 600 -> 30 
4. Reduce number of servers to 1 rucio, and 1 auth .
On Oracle side: 

4. Franck changed pooled_max_think_time to 1200
   https://docs.oracle.com/database/121/ARPLS/d_connection_pool.htm#ARPLS65622
  Run 30 client-perf tests.
5
. Re re-create cluster with three servers , same settings. Run 30 client-perf tests.

6. Same cluster and settings, run sync  (two sync jobs in the beginning). Monitor sessions. 

7. Add client performance test

## References:

* https://github.com/rucio/rucio/blob/master/lib/rucio/client/baseclient.py - Rucio code handling authentication
* https://www.oracle.com/database/technologies/appdev/oracle-net-services.html - Oracle performance resources 
