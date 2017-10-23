When you download and install things for the very first time, you are certainly eager to get things running. This is easiest with a plain HTTP connection. But as soon as you're done with your experiments and getting productive, you should secure the system!

In a secure setup, every intellihouse node has its own OpenPGP-key-pair and all communication is both encrypted and signed. So here, we describe how to set up intellihouse with OpenPGP:


## Create OpenPGP-key-pair on openHAB-server

TBD

## Create OpenPGP-key-pair on Raspberry Pi

TBD

## Copy public key from openHAB-server to Raspberry Pi and sign it

TBD

## Copy public key from Raspberry Pi to openHAB-server and sign it

TBD

## Configure the openHAB-intellihouse-plug-in

Create the file `${openhab}/conf/services/RpcServlet.cfg` with the following contents:

```
#org.openhab.binding.intellihouse.servlet.RpcServlet:transportProvider=house.intelli.core.rpc.HttpRpcServerTransportProvider

org.openhab.binding.intellihouse.servlet.RpcServlet:transportProvider=house.intelli.pgp.rpc.PgpHttpRpcServerTransportProvider
org.openhab.binding.intellihouse.servlet.RpcServlet:localHostId=white-tower-openhab
org.openhab.binding.intellihouse.servlet.RpcServlet:pgpPassphrase=xxxGEHEIMxxx
```

The `HttpRpcServerTransportProvider` (without "Pgp") is the default -- and fine for a first test. But in a productive system, you really should always use OpenPGP!!!


## Configure the `rpcClientTransportProvider` bean on all raspis

Declare the bean with id `rpcClientTransportProvider` to be of type `house.intelli.pgp.rpc.PgpHttpRpcClientTransportProvider` and provide its properties.

TBD

## Apache2 for HTTPS and authentication

https://community.openhab.org/t/apache2-reverse-proxy-with-ldap-authentication-https-and-url-path-prefix/25867