# About busactd..
## Why busactd is needed?
If a process wants to exit on idle and subscribe some of DBus signals then busactd is needed. Generlly, DBus signal is emitted without destination. So DBus activation is not available for DBus signal. But busactd help this.

## Precondition
The origin listener should support DBus auto activation. DBus service file has to be installed to DBus daemon service files load path.

 - /usr/share/dbus-1/system-services
 - /usr/share/dbus-1/services

## What is busactd doing? 
busactd subscribe DBus signal instead of originally who want to subscribe the signal. it a kind of DBus subscribing proxy service. And if the signal was emitted by some process, then busactd sends again same signal(actually not same. busactd adds destination field to message.) to registered listener (who interests for the signal).

----------

# Config Files
The config files name must ends with .conf
The file name does not need to be the {BusName}.conf. But if BusName= option was not given in config file, busactd will get the busname from the file name.

## Config files load directories 
* /usr/lib/busactd/system
* /etc/busactd/system

## Config files format 
`/usr/lib/busactd/system/{BusName}.conf`
```ini
[BusAct]
BusName={BusName}
Subscribe=sender={Signal Sender} path={Signal Path} interface={Signal Interface} member={Signal Member} arg={Signal Arg_0}
```

<example>
`/usr/lib/busactd/system/org.system.listener.conf`
```ini
[BusAct]
BusName=org.system.listener
Subscribe=path=/org/freedesktop/systemd1 interface=org.freedesktop.systemd1.Manager member=StartupFinished
```

***

# FAQ

Q: If a listener registers config file and the listener is running, are the signals emitted to the listener? One is origin and the other is by busactd.

A: No, busactd checks the listener's busname. If listener's busname is on active, busactd does not subscribe the signal. And if the listener's busname is going to inactive, busactd subscribes the signal again.

