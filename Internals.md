# Naming Conventions

* All mailfilter functions and variables are written in (lower) _snake case_.
* JavaScript functions follow the general function naming convention, but begin with `js_`. This distinguishes them from library JavaScript functions (which begin with `JS_`, followed by upper _camel case_).

# Logging

* All logging is done through the logging functions/macros provided by libjsmisc. By default, libjsmisc logs to `stderr`.
* The `Engine.openlog()` JS function causes mailfilter to switch to syslog. Upon successful completion, it will also switch the libjsmisc logging handler, causing all subsequent logging to go to syslog.