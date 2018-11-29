Welcome to the *libratbag* wiki!

*libratbag* provides a daemon to configure gaming mice with hardware profiles. It consists of a few of components but the only real user-visible component is **ratbagd**, a DBus daemon that provides the API applications can use to configure the mice.

Please pick from any of the topics below to get started:

* [[installation from system packages|Installation]] or [[installation from source|Building-from-source]]
* [[running ratbagd|Usage]]
* [[some information for developers|Developers]]
* [[how to contribute|Contributing]]
* [[FAQ]]


## Why "libratbag"?

The name "libratbag" is a leftover from history, this project originally provided a shared library. Eventually it was merged with the only user of that library, "ratbagd" (the ratbag daemon) and now this daemon is the only visible binary. For the purpose of this project, "libratbag" and "ratbagd" are interchangeable and the difference only matters to those hacking on the code.

