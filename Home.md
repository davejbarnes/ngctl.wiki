# ngctl
ngctl is a bash script designed to make it easy to perform some common commands on a Nagios instance from the command line, rather than through the web interface or in the case of automation, writing your own implementation of writing the commands to the Nagios command socket.
## What it can do
There are various modes ngctl can issue commands in:
* down - add a host or service downtime
* ack - acknowledge host or service problems
* dn - Disable host or service notifications
* en - Enable host or service notifications
* dc - Disable host or service checks
* ec - Enable host or service checks
* query - Uses the ngctlq.conf file to query Nagios via Livestatus

## Why a bash script?
It started as a couple of simple scripts to add a downtime on a host, or a service on a host when I got annoyed at receiving too many notifications for something which was expected but not already downtimed.  Essentially commands to do "just be quiet" as quickly as possible.

Over time I added more to the script, such as being able to specify the start and end times of downtimes so that it would be easy to script and so automate the downtiming of expected problems in advance.

As it grew the script got messy, so I rewrote it from scratch (yes in bash) in what is hopefully a more understandable way for anyone who can use or adapt what I've done so far.