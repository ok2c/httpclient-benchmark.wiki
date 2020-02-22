### Benchmark Results

#### Execution parameters

* Git revision: 4377a0e
* JVM: SE Runtime Environment 18.9 (build 11.0.3+12-LTS)
* OS: Linux 4.15.0-51-generic amd64 (64-bit)
* CPU: Intel® Core™ i5-8250U CPU @ 1.60GHz × 8
* Mem: 7.6 GiB 

```
=================================
HTTP agent: JRE HTTP 11.0.3
=================================
warming up...
---------------------------------
500000 GET requests
---------------------------------
Document URI:           http://localhost:8888/rnd?c=2000
Document Length:        2000 bytes

Concurrency level:      50
Time taken for tests:   70.401 seconds
Complete requests:      479056
Failed requests:        20944
Content transferred:    958112000 bytes
Requests per second:    6804.676 [#/sec] (mean)
=================================
HTTP agent: Apache HttpClient 3.1
=================================
warming up...
---------------------------------
500000 GET requests
---------------------------------
Document URI:           http://localhost:8888/rnd?c=2000
Document Length:        2000 bytes

Concurrency level:      50
Time taken for tests:   18.032 seconds
Complete requests:      500000
Failed requests:        0
Content transferred:    1000000000 bytes
Requests per second:    27728.482 [#/sec] (mean)
=================================
HTTP agent: Apache HttpClient (ver: 4.5.11)
=================================
warming up...
---------------------------------
500000 GET requests
---------------------------------
Document URI:           http://localhost:8888/rnd?c=2000
Document Length:        2000 bytes

Concurrency level:      50
Time taken for tests:   14.965 seconds
Complete requests:      500000
Failed requests:        0
Content transferred:    1000000000 bytes
Requests per second:    33411.293 [#/sec] (mean)
=================================
HTTP agent: Apache HttpClient (ver: 5.0)
=================================
warming up...
---------------------------------
500000 GET requests
---------------------------------
Document URI:           http://localhost:8888/rnd?c=2000
Document Length:        2000 bytes

Concurrency level:      50
Time taken for tests:   15.089 seconds
Complete requests:      500000
Failed requests:        0
Content transferred:    1000000000 bytes
Requests per second:    33136.723 [#/sec] (mean)
=================================
HTTP agent: Jetty 9.4.19.v20190610
=================================
warming up...
---------------------------------
500000 GET requests
---------------------------------
Document URI:           http://localhost:8888/rnd?c=2000
Document Length:        2000 bytes

Concurrency level:      50
Time taken for tests:   33.803 seconds
Complete requests:      500000
Failed requests:        0
Content transferred:    1000000000 bytes
Requests per second:    14791.586 [#/sec] (mean)
=================================
HTTP agent: Apache HttpAsyncClient (ver: 4.1.4)
=================================
warming up...
---------------------------------
500000 GET requests
---------------------------------
Document URI:           http://localhost:8888/rnd?c=2000
Document Length:        2000 bytes

Concurrency level:      50
Time taken for tests:   15.33 seconds
Complete requests:      500000
Failed requests:        0
Content transferred:    1000000000 bytes
Requests per second:    32615.787 [#/sec] (mean)
=================================
HTTP agent: Apache HttpAsyncClient (ver: 5.0)
=================================
warming up...
---------------------------------
500000 GET requests
---------------------------------
Document URI:           http://localhost:8888/rnd?c=2000
Document Length:        2000 bytes

Concurrency level:      50
Time taken for tests:   15.745 seconds
Complete requests:      500000
Failed requests:        0
Content transferred:    1000000000 bytes
Requests per second:    31756.113 [#/sec] (mean)

```