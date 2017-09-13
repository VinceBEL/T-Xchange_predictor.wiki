# Apollo message broker

## How to install Apollo message broker

See the [official website](https://activemq.apache.org/apollo/index.html).

Download [the distribution](http://www.apache.org/dyn/closer.cgi?path=activemq/activemq-apollo/1.7.1/apache-apollo-1.7.1-windows-distro.zip).
Extract the files

## How to create your message broker

Follow the [Getting started guide](https://activemq.apache.org/apollo/documentation/getting-started.html) if you want.

Otherwise:
* Go in the distribution directory
* Type in a command line: distribution_directory/bin/apollo create mybroker
* where mybroker is the name of your broker

The path to this broker is refered as %mybroker%

## Start the broker

* Go to %mybroker%\bin directory
* Start a command line in this directory
* Type %mybroker%\bin\apollo-broker run
* You can also use a shortcut

## Stop the broker

* Go in the command line were you started the broker
* Press Crtl+C
* Terminate batch job by pressing y.
