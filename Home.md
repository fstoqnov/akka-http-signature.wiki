## Introduction

The Akka-http-signature library is one, designed to provide access control and a secure web environment. It is programmed in Scala and is designed to be best used in the [Ammonite shell](http://ammonite.io/) 

## Prerequisites

In order to use the akka-http Library one must first have a server running. This requires a version of SBT on their system. This can be downloaded from the [Scala-sbt site](http://www.scala-sbt.org/download.html)

The user must also ensure that they have [Ammonite](http://ammonite.io/) on their machine. For an in-depth guide on how to use the Ammonite shell in order to make scala scripts refer to [Scripting with Ammonite](https://github.com/banana-rdf/banana-rdf/wiki/Scripting-with-Ammonite). 

## Libraries and Methodologies used

Before getting started with the Akka-http-signature library, it is recommended that one should study the well-documented [Akka library](http://akka.io/).

It is also recommended that one takes a look at the [IETF tracker of HTTP-signature](https://datatracker.ietf.org/doc/draft-cavage-http-signatures/) and the [Http-signatures GitHub repository](https://github.com/w3c-dvcg/http-signatures).

It is also strongly recommended to study the way the [RSA public/private Key Algorithm works](https://www.di-mgt.com.au/rsa_alg.html)