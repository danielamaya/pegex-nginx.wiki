# Nginx Directives

## key / value

auth_basic:
  -values: string | off;
  -context:  http, server, location, limit_except

auth_basic_user_file: 
  - values: file
  - context:  http, server, location, limit_except

auth_request 
  - values uri | off
  - context: http, server, location


accept_mutex
 - values: on | off
 - context: events

accept_mutex_delay
  - values: time (500ms)
  - context: events

daemon
  - values: on | off
  - context: main

add_before_body: 
  - values: uri
  - context: http, server, location

add_after_body: 
  - values: uri
  - context: http, server, location

allow:
  - values: address (ipv4/ipv6) | CIDR | unix | all
  - context: http, server, location, limit_except

deny:
  - values: address (ipv4/ipv6) | CIDR | unix | all
  - context: http, server, location, limit_except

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

xml_entities:
  - values: path
  - context: http, server, location

xslt_last_modified:
  - values: on | off
  - context: http, server, location

autoindex:
  - values: on | off
  - context: http, server, location

autoindex_exact_size: 
  - values: on | off
  - context: http, server, location

autoindex_format:
  - values: html | xml | json | jsonp
  - context: http, server, location

autoindex_localtime:
  - values: on | off
  - context: http, server, location

ancient_browser_value
  - values: string
  - context: http, server, location

modern_browser_value
  - values: string
  - context: http, server, location

charset:
  - values: charset | off
  - context: http, server, location, if in location

override_charset: 
  - value: on | off
  - context: http, server, location, if in location

source_charset:
  - values: charset
  - context: http, server, location, if in location

## key / values

av_access:
  - values: users:permissions ...;
  - context: http, server, location

charset_map: 
  values: charset1 charset2 ...
  context: http

charset_types: 
  - values: mime-type
  - context: http, server, location

modern_browser: 
  - values: browser version | unlisted
  - context: http, server, location


ancient_browser
  - values: string ...
  - context: http, server, location

error_log:
  - values: file | stderr | syslog:server=address[,parameter=value] | memory:size [debug | info | notice | warn | error | crit | alert | emerg]
  - context: main, http, stream, server, location

user:
  - values: user [group]
  - context: main

worker_cpu_affinity
  - values: cpumask (10001 1001 2200)
  - context: main

xslt_types:
  - values: mime-type
  - context: http, server, location

addition_types: 
  - values: mime-type
  - context: http, server, location


## key / key / value

xslt_param:
  - values: param value
  - context: http, server, location

xslt_string_param:
  - values: param value
  - context: http, server, location

auth_request_set 
  - values: variable value
  - context: http, server, location

## key / key / values

thread_pool:
  - syntax: name threads=number [max_queue=number]
  - context: main
  - comment: name is the key, threads and max_queue are the values

