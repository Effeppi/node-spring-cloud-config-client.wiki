* [PCCC_BASE_URI](#pccc_base_uri)
* [PCCC_APPLICATION_NAME](#PCCC_APPLICATION_NAME)
* [PCCC_PROFILE](#PCCC_PROFILE)
* [PCCC_LABEL](#PCCC_LABEL)
* [PCCC_FAIL_FAST](#PCCC_FAIL_FAST)
* [PCCC_MAX_RETRY_ATTEMPTS](#PCCC_MAX_RETRY_ATTEMPTS_MS)
* [PCCC_SCALING_DURATION](#PCCC_SCALING_DURATION)
* [PCCC_LOGGER_ENABLED](#PCCC_LOGGER_ENABLED)
* [PCCC_LOGGER_LEVEL](#PCCC_LOGGER_LEVEL)

### PCCC_BASE_URI
This property specify the entrypoint of target config server that node js need to call to get properties. ( [Example target config server](#example-target-config-server) )
* Default: http://localhost:8888
* Type: string


### PCCC_APPLICATION_NAME
This property specify the name of node js server that use this library. *PCCC_APPLICATION_NAME* will be use during get properties from the target config server. ( [Example target config server](#example-target-config-server) )
* Default: application
* Type: string


### PCCC_PROFILE
This property specify the profile that you decide to use for your node js server. In this way you can start in "develop" or "production" mode. ( [Example target config server](#example-target-config-server) )
* Default: default
* Type: string



### PCCC_LABEL
This property specify the label for your properties file on config server. ( [Example target config server](#example-target-config-server) )
* Default: no default provided
* Type: string


### PCCC_FAIL_FAST
This property speficy if you want the node js server immediatelly breackdown (or not) if get properties from config server fails.

In particular, if *PCCC_FAIL_FAST* set to "false", the node js server continue to is up and running despite the get properties from config server fails. Otherwhise if *PCCC_FAIL_FAST* set to "true" it will be applied the retry strategy provided in *PCCC_MAX_RETRY_ATTEMPTS* and *PCCC_SCALING_DURATION_MS*. If the fails continue, your server breack down. ( [Config client retry](#config-client-retry) )
* Default: false
* Type: true
* NB: Only accept true/false. Otherwise automatically set to default.


### PCCC_MAX_RETRY_ATTEMPTS
This property specify how much times the node js server retry to get properties from config server after the first fail. ( [Config client retry](#config-client-retry) )
* Default: 6
* Type: number
* NB: This property is active only if *PCCC_FAIL_FAST* set to true.


### PCCC_SCALING_DURATION_MS
This property specify how much delay beatween two retry.

The delay is expressed in milliseconds.

The duration is calculated by PCCC_SCALING_DURATION_MS multiplied by attempts number. ( [Config client retry](#config-client-retry) )
* Default: 1000
* Type: number
* NB: This property is active only if *PCCC_FAIL_FAST* set to true.


### PCCC_LOGGER_ENABLED
You can turn on/off the log with property PCCC_LOGGER_ENABLED. 
* Default: false
* Type: true
* NB: Only accept true/false. Otherwise automatically set to default.

### PCCC_LOGGER_LEVEL
You can specify level log with property PCCC_LOGGER_LEVEL.
* Default: error
* Type: string
* NB: 
    * Only accept error/info/debug. Otherwise automatically set to default;
    * This property is active only if *PCCC_LOGGER_ENABLED* set to true.