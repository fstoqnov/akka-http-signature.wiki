## Introduction

The Akka-http-signature library is one, designed to provide access control and a secure web environment. It is programmed in Scala and is designed to be best used in the [Ammonite shell](http://ammonite.io/). The library uses RSA keys to encrypt messages sent between a client and a server. RSA is one of the oldest encryption algorithm first described in 1977 
by Ron Rivest, Adi Shamir and Leonard Adleman. 

It is one of the most widely-used public key cryptography algorithm in the world. It can be used to encrypt a message without the need to exchange a private key externally. 

The algorithm works like so: The client can send an encrypted message to the server without any prior exchange of secret keys. Said client just uses that server's public key to encrypt the message and it decrypts it using the private key, which is only known to the server. 

One's public key is visible to everyone and it is used as an address to send to. 
The private key is known only to the user who owns it and is used to decrypt all messages sent to that user. 

## Prerequisites

In order to use the akka-http Library one must first have a server running. This requires a version of SBT on their system. This can be downloaded from the [Scala-sbt site](http://www.scala-sbt.org/download.html)

The user must also ensure that they have [Ammonite](http://ammonite.io/) on their machine. For an in-depth guide on how to use the Ammonite shell in order to make scala scripts refer to [Scripting with Ammonite](https://github.com/banana-rdf/banana-rdf/wiki/Scripting-with-Ammonite). 

## Libraries and Methodologies used

Before getting started with the Akka-http-signature library, it is recommended that one should study the well-documented [Akka library](http://akka.io/).

It is also recommended that one takes a look at the [IETF tracker of HTTP-signature](https://datatracker.ietf.org/doc/draft-cavage-http-signatures/) and the [Http-signatures GitHub repository](https://github.com/w3c-dvcg/http-signatures).

It is also strongly recommended to study the way the [RSA public/private Key Algorithm works](https://www.di-mgt.com.au/rsa_alg.html)