# embedded-jmxtrans-war
This is a simple Servlet web app that contains an embedded-jmxtrans instance optionally configured from a key-value store.
The idea is to have an autonomous application (a war file) to drop in servlet containers as a jmxtrans "agent" that can be started or stopped independently of the others. 
The embedded-jmxtrans instance is started on init(), stopped on destroy(). 
The configuration can be provided in the classic embedded-jmxtrans ways or retrieved from a remote etcd KV store structure.  

The KV store structure is accessed through the embedded-jmxtrans ConfigurationParser and it's refreshed at regular time intervals.

## Usage
There are two ways you can use this project:
* Configured in a classic embedded-jmxtrans way it's a ready to go "agent"
* Configured through an external etcd key value store it's a powerful centrally managed jmxtrans solution.

The reason to build this project in the first place was to build something that worked with the kv store, so that is the way you can get the most out of it (see below).

## KV store Architecture
The purpose of the KV store structure is to be able to manage in a central location the jmxtrans configurations for a lot of application servers.
In order to do that in a powerful and simple way, the configuration is built with one level of indirection.
We have a configuration key which contains the references to the various elements that once merged make up the final jmxtrans configuration. The references are absolute paths in the KV store.

The value of the configuration key is retrieved using a scan in depth first of the path provided. The first occurrence present is used.
```
Ex.:
 etcd://127.0.0.1:123/jdk7/tomcat/service1/customer1/family1/instance1/config
 etcd://127.0.0.1:123/jdk7/tomcat/service1/customer1/family1/config
 etcd://127.0.0.1:123/jdk7/tomcat/service1/customer1/config
 etc..
```

The idea is that the hierarchy is built from the most general down to the more specific. 
Every application server contains an instance of the embedded-jmxtrans-war and is given a specific config key based on the type and purpose of the container.
With this key the embedded-jmxtrans-war can retrieve the right configuration and we can tune it centrally at any level of the hierarchy.

A configuration key is a coma separated list of elements that should be merged to obtain the final JMXTrans configuration. 
For example a string like this:

```
"/elements/jdk7, /elements/tomcat6, /elements/output-statsd, /elements/interval10"
```

In the KV store we could have a subtree (in this case `/elements/`) containing all the elements that can be combined. The elements are JSON excerpt of embededd-jmxtrans configuration.

To manage the monitoring output we can change a configuration key, or we can create/delete one at a more specific level, or change the content of an element.

At a customizable time interval the configuration is refreshed and in case it was changed (down to the elements) the current embedded-jmxtrans is stopped, and a new one is restarted.

## Configuration

In order to configure the servlet you can define three system properties or web.xml init-params:

```
jmxtrans.config: "classic" embedded-jmxtrans file locations 
jmxtrans.kv.config: URI of the structure configuration key 
jmxtrans.kv.refresh: refresh time interval in milliseconds: default 120sec
```

The value of `jmxtrans.config`, `jmxtrans.kv.config` and `jmxtrans.kv.refresh` is also retrieved from the init-param of the servlet as defined in the web.xml file. The system property value overrides the init-param one.

The `jmxtrans.kv.config` variable take precedence over `jmxtrans.config`. If you define `jmxtrans.kv.config` the value of `jmxtrans.config` is ignored.

For `jmxtrans.config` the default value in the web.xml is `classpath:console-out.json, classpath:org/jmxtrans/embedded/config/jvm-sun-hotspot.json`. This produces the basic sun jvm metrics on console output.
You can use `file://..., classpatah://..., http://..., etcd://...` etc.

To specify a cluster of etcd servers you can use the syntax ```etcd://[127.0.0.1:4001,127.0.0.1:4002]/path```. Servers are used in failover mode in the exactly given order


```
Remote ex.:

-Djmxtrans.kv.config=etcd://192.168.10.100:4001/jmxtrans/config  -Djmxtrans.kv.refresh=300000
-Djmxtrans.kv.config=etcd://[192.168.10.100:4001,192.168.10.101:4001]/jmxtrans/config  -Djmxtrans.kv.refresh=100000
```

```
Classic ex.:

-Djmxtrans.config=file:///opt/jmxtrans/config.json,classpath://jmxtrans.json
-Djmxtrans.config=etcd://192.168.10.100:4001/jmxtrans/config,classpath://jmxtrans.json 

```