# Nginx Directives

## key / value

accept_mutex
 - values: on | off
 - context: events

accept_mutex_delay
  - values: time (500ms)
  - context: events

daemon
  - values: on | off
  - context: main

debug_connection:
  - values: address (ipv4/ipv6) | CIDR | unix
  - context: events

debug_points:
  - values: abort | stop
  - context: main

env:
  - values: variable[=value]
  - context: main

include:
  - values: file | mask
  - context: any

lock_file:
  - values: file
  - context: main

master_process
  - values: on | off
  - context: main

multi_accept:
  - values: on | off
  - context: events

pcre_jit:
  - values: on | off
  - context: main

pid:
  - values: file
  - context: main

ssl_engine:
  - values: device
  - context: main

time_resolution:
  - values: interval (e.g., 500ms)
  - context: main

use:
  - values: method
  - context: events

worker_aio_requests:
  - values: integer
  - context: events

worker_connections:
  - values: integer
  - context: events

worker_priority:
  - values: integer
  - context: main

worker_processes:
  - values: integer | auto
  - context: main

worker_rlimit_core:
  - values: size
  - context: main

worker_rlimit_nofile:
  - values: integer
  - context: main

working_directory:
  - values: directory
  - context: main

## key / values
error_log:
  - values: file | stderr | syslog:server=address[,parameter=value] | memory:size [debug | info | notice | warn | error | crit | alert | emerg]
  - context: main, http, stream, server, location

user:
  - values: user [group]
  - context: main

worker_cpu_affinity
  - values: cpumask (10001 1001 2200)
  - context: main

## keys / value

## key / key / values
thread_pool:
  - syntax: name threads=number [max_queue=number]
  - context: main
  - comment: name is the key, threads and max_queue are the values