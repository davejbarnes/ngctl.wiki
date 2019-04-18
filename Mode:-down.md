# Using ngctl in 'down' mode
## Downtime entries
A downtime entry in Nagios can be applied to a host, or a service on a host. A downtime entry for a host effectively downtimes all the host's service as well, but does not add individual downtime entries for the services.

A downtime entry also requires a time frame, a beginning and an end.  A comment is also needed, as is the user creating the downtime entry.  The user running ngctl is used for the user parameter, but all other parameters need to be specified.

### Specifying the hostname(s)
There are 4 ways to specify hostnames (methods 1 and 2 can be combined however you like)

1. Specify a hostname using the -h parameter.  You can specify this multiple time, or specify multiple hostnames by quoting a space delimtered list. eg:

> `-h=prodapiserver01`
>
> `-h=prodapiserver01 -h=prodapiserver02 -h=prodapiserver03`
>
> `-h='prodapiserver01 prodapiserver02 prodapiserver03'`

2. Specify a Nagios hostgroup using the -H parameter.  You can specify this multiple time, or specify multiple hostgroups by quoting a space delimtered list. eg:
    
`    -H=redhat-servers`

`    -H=redhat-servers -H=centos-servers`

`    -H='redhat-servers centos-servers'`
    
3. Specify a hostname template.  A hostname template makes two assumptions: first a hostname begins with one of certain strings defined in the script, and second that each server ends with a number.  Use the -h parameter and a range of numbers to append to the template.  You may only specify 1 hostname template and 1 range.  eg:

`    -h=prodwebserver -x=1 -y=10` generates: `prodwebserver01 prodwebserver02 prodwebserver03 ... prodwebserver10`

`    -h=prodwebserver -x=1 -y=10 -p=odd` generates: `prodwebserver01 prodwebserver03 prodwebserver05 ... prodwebserver09`

`    -h=prodwebserver -x=1 -y=10 -p=even` generates : `prodwebserver02 prodwebserver04 prodwebserver06 ... prodwebserver10`

\*this assumes the naming convention of servers requires hostname to end in a 2 or more digit number (currently a requirement #todolist)

You can mix -h with -H as many times as you like as long as you aren't trying to use the template/range method. If you're using the template/range method you can only specify each parameter once.

You can't...
    -h=prodapiserver01 -h=prodwebserver -x=1 -y=10
    This is not currently supported as it tries to use a specific hostname as well as a template and range

    -H=redhat-servers -h=prodwebserver -x=1 -y=10
    This is not currently supported as it tries to use a hostgroup as well as a template and range

    -h=prodwebserver -h=prodapiserver -x=1 -y=10
    This is not currently supported as it tries to use more than 1 template

You can...
    -h='prodapiserver01 prodapiserver02' -H=prod-webservers


ngctl will remove duplicate hostnames from the list of hostnames, so if you're mixing hostgroups and hostnames only 1 downtime will be created for each host.