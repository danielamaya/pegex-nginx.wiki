# Nginx Directives

## Blocks

geo:
  - syntax geo [$address] $variable { ... }
  - context: http

## Boolean:

flv
  - context: location

empty_gif:
  - context: location

f4f:
  - context: location


## key / value

geoip_country:
  - values: file
  - context: http

geoip_city
  - values: file
  - context: http

geoip_org
  - values: file
  - context: http

geoip_proxy: 
  - values: address | CIDR;
  - context:  http

geoip_proxy_recursive
  - values: on | off
  - context: http

fastcgi_read_timeout
  - values: time
  - context: http, server, location

fastcgi_pass_request_body: 
  - values: on | off
  - context: http, server, location

fastcgi_pass_request_headers 
  - values: on | off
  - context:  http, server, location

fastcgi_request_buffering:
  - values: on | off
  - context:  http, server, location

fastcgi_send_lowat 
  - values: size
  - context:  http, server, location

fastcgi_send_timeout
  - values: time
  - context:  http, server, location

fastcgi_split_path_info:
  - values: regex;
  - context: location

fastcgi_store: 
  - values: on | off | string
  - context:  http, server, location


fastcgi_pass
  - values: address
  - context:  location, if in location

fastcgi_pass_header 
  - values: field
  - context:  http, server, location

fastcgi_catch_stderr 
  - values: string
  - context: http, server, location

fastcgi_connect_timeout
  - values: time
  - context: http, server, location

fastcgi_cache_revalidate: 
  - values: on | off
  - context: http, server, location

fastcgi_force_ranges
  - values: on | off;
  - context:  http, server, location

fastcgi_hide_header:
  - values: field;
  - context:  http, server, location

fastcgi_ignore_client_abort: 
  - values: on | off
  - context: http, server, location

fastcgi_index
  - values: name
  - context: http, server, location
 
fastcgi_intercept_errors: 
  - values: on | off
  - context: http, server, location

fastcgi_keep_conn: 
  - values: on | off
  - context: http, server, location

fastcgi_limit_rate 
  - values: rate
  - context: http, server, location

fastcgi_max_temp_file_size
  - values: size
  - context: http, server, location

fastcgi_bind:
  - values: address | off
  - context:  http, server, location

fastcgi_buffer_size 
  - values: size
  - context: http, server, location

fastcgi_buffering: 
  - values: on | off
  - context: http, server, location


f4f_buffer_size:
  - values: size
  - context: http, server, location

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

create_full_put_path: 
  - values: on | off
  - context: http, server, location

min_delete_depth: 
  - values: number
  - context: http, server, location

fastcgi_busy_buffers_size: 
  - values: size
  - context: http, server, location

fastcgi_cache:
  - values: zone | off
  - context: http, server, location

fastcgi_cache_key
  - values: string
  - context: http, server, location

fastcgi_cache_lock: 
  - values: on | off
  - context: http, server, location

fastcgi_cache_lock_age
  - values: time
  - context: http, server, location

fastcgi_cache_lock_timeout
  - values: time
  - context: http, server, location

fastcgi_cache_min_uses: 
  - values: number
  - context: http, server, location

fastcgi_next_upstream_timeout
  - values: time
  - context: http, server, location

fastcgi_next_upstream_tries: 
  - values: number
  - context:  http, server, location

## key / values

fastcgi_store_access:
  - values: users:permissions ...;
  - context:  http, server, location

fastcgi_temp_file_write_size size;


fastcgi_no_cache 
  - values: string ...
  - context:  http, server, location

fastcgi_next_upstream: 
  - values: error | timeout | invalid_header | http_500 | http_503 | http_403 | http_404 | off ...;
  - context: http, server, location

fastcgi_cache_use_stale:
  - values: error | timeout | invalid_header | updating | http_500 | http_503 | http_403 | http_404 | off;
  - context:  http, server, location

fastcgi_cache_valid: 
  - values: [code ...] time;
  - context: http, server, location

fastcgi_cache_methods: 
  - values: GET | HEAD | POST ...
  - context: http, server, location

fastcgi_cache_bypass: 
  - values: string ...
  - context: http, server, location

fastcgi_buffers: 
  - values: number size
  - context: http, server, location


dav_methods:
  - values: off | method ...
  - context: http, server, location

fastcgi_cache_purge: 
  - values: string ...
  - context: http, server, location

dav_access:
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

fastcgi_param
  - values: parameter value [if_not_empty]
  - context: http, server, location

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

fastcgi_temp_path: 
  - values: path [level1 [level2 [level3]]];
  - context:  http, server, location

thread_pool:
  - syntax: name threads=number [max_queue=number]
  - context: main
  - comment: name is the key, threads and max_queue are the values

## key / value, key / value
fastcgi_cache_path: 
  values: path [levels=levels] [use_temp_path=on|off] keys_zone=name:size [inactive=time] [max_size=size] [loader_files=number] [loader_sleep=time] [loader_threshold=time]
  context: http