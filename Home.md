## Getting Started

Deploying _SerialKiller_ is easy:

1) Download the latest version of the [SerialKiller's Jar](https://github.com/ikkisoft/SerialKiller/releases/). Alternatively, it is also available on [Maven Central](http://search.maven.org/#search%7Cga%7C1%7Cserialkiller)

2) Import SerialKiller's Jar in your project

3) Replace all initializations of *ObjectInputStream* with *SerialKiller*

_Before_ 

```ObjectInputStream ois = new ObjectInputStream(is);```
 
_After_
 
```ObjectInputStream ois = new SerialKiller(is, "/etc/serialkiller.conf");```

4) Tune the configuration file, based on your application requirements

## A step-by-step example for whitelisting classes

As illustrated in this [presentation](http://www.slideshare.net/ikkisoft/defending-against-java-deserialization-vulnerabilities), _whitelisting_ is the safest approach to protect your application if you really need to use Java serialization in your application. 

The following example illustrates how to setup SerialKiller for profiling and whitelisting. This tutorial assumes that 

 