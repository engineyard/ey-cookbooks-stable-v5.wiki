### haproxy_ebuild_version

### monit_ebuild_version

### nginx_ebuild_version

### nginx_https_port

Metadata level: Environment

### nodejs_version

Metadata level: Environment

Example:

```
  "nodejs_version" : "4.2.1-r1"
```

NOTE:

* The selected version should also be set in the application's package.json file
* The selected version should be available for the stack. Run `eix net-libs/nodejs-bin` to see the available versions.


### openssl_ebuild_version

### passenger_grace_time

_Applicable only to Passenger environments_

Metadata level: Application

Default: 60 (seconds)

### ruby_version

Metadata level: Environment

NOTE:

* The selected version should be available for the stack. Run `eix dev-lang/ruby` to see the available versions.

### worker_memory_size

Metadata level: Application

Example:

```
  "worker_memory_size" : "450"
```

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
        "cycles" : 8
      }
    ],
    "kill" : [
      {
        "cycles" : 16
      }
    ]
  }
```

The above example will generate these rules in the unicorn monitrc:

```
  if mem > 255.0 MB for 2 cycles then exec "/bin/bash -c '/bin/kill -QUIT `cat /var/run/engineyard/unicorn_worker_todo_12.pid` && sleep 1'"
  if mem > 255.0 MB for 8 cycles then exec "/bin/bash -c '/bin/kill -TERM `cat /var/run/engineyard/unicorn_worker_todo_12.pid` && sleep 1'"
  if mem > 255.0 MB for 16 cycles then exec "/bin/bash -c '/bin/kill -KILL `cat /var/run/engineyard/unicorn_worker_todo_12.pid` && sleep 1'"
```