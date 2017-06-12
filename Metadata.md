### haproxy_ebuild_version

### monit_ebuild_version

### nginx_ebuild_version

### nginx_https_port

Metadata level: Environment

### nodejs_version

Metadata level: Environment

### openssl_ebuild_version

### passenger_grace_time

Metadata level: Application

Default: 60 (seconds)

### worker_memory_size

### worker_termination_conditions

Can be used to set rules like: 

```
if worker_memory > 300MB for 2 cycles then kill -QUIT
if worker_memory > 300MB for 8 cycles then kill -TERM
if worker_memory > 500MB for 16 cycles then kill -KILL
```

_Applicable only to Unicorn environments_

Metadata level: Application

Default: `{'quit' => [{}], 'term' => [{'cycles' => 8}]}`

Example entry:

```
 "worker_termination_conditions" : {
    "quit" : [
      {}
    ],
    "term" : [
      {
        "cycles" : 4
      },
      {
        "cycles" : 2,
        "memory" : "500"
      }
    ],
    "kill" : [
      {
        "cycles" : 2,
        "memory" : 700
      },
      {
        "cycles" : 4,
        "memory" : 500
      }
    ]
  }
```