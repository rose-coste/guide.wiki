![](media/image1.png)

**Guide to Managed Cloud Core Infrastructure**

March 2, 2015 draft

How to use this guide
=====================

We created this guide to help you get the most from your Rackspace
managed cloud and especially from its core infrastructure:

-   Cloud Servers

-   Cloud Networks

-   Cloud Images

-   Cloud Block Storage

The guide doesn't replace our detailed technical documentation, but we
hope it simplifies your startup process and gives you a clear picture of
what, after getting started, you can do in the managed cloud.

-   

<!-- -->

-   Introducing the Rackspace managed cloud explains how our offering
    differs from other kinds of hosting, describes user experiences to
    illustrate some possibilities, and provides a high-level overview of
    our core infrastructure.

<!-- -->

-   Touring the managed cloud, service by service introduces a list of
    services available to you as a managed cloud customer, beginning
    with those we consider our core infrastructure.

-   Interacting with the managed cloud suggests several ways of
    controlling your configuration, including the GUI-based Cloud
    Control Panel and several CLIs, APIs, and SDKs.

-   Establishing your managed cloud configuration, focusing on the core
    infrastructure, provides facts and suggestions to help you quickly
    establish a useful and manageable cloud configuration.

-   Preparing for productivity specifies pre-production steps you should
    take to harden your Cloud Server and make it ready for work.

-   **Succeeding in the managed cloud** identifies ongoing
    responsibilities and suggests special-interest topics that may
    interest you after you are established in the managed cloud.

**Assumptions**
---------------

We wrote this guide for you, imagining "you" as someone who

-   is already a Rackspace customer\
    *We want to help you understand what's available to you in the
    Rackspace managed cloud; you may already be familiar with other
    Rackspace products and services.\
    *

-   knows quite a lot about your own application

    *We want to show you how your new managed cloud configuration can
    give you new ways to get your work done; you've already decided what
    that work is.\
    *

-   works confidently with computing outside the cloud\
    *We haven't written an introduction to computing; if we use a term
    and don't define it, that's because we're using it in an
    industry-standard way that we imagine is clear to you. For a few key
    ideas that we aren't sure every version of "you" has met before,
    we've included definitions at* Terminology*.*

-   knows a little about cloud computing and now wants to know a lot
    about cloud computing at Rackspace\
    *We'll explain key ideas and how they relate to each other; your
    situation is unique, and we want to help you recognize topics to
    investigate and options to pursue and as you move your work into the
    Rackspace managed cloud.\
    *

-   is willing to follow links from this brief guide to more detailed
    Rackspace resources\
    *We'll point you toward case studies, step-by-step tutorials, API
    references, community discussions, and more; as you get started in
    the Rackspace managed cloud, learning to use supporting information
    will help you become confident and successful.*

Alternatives and additional information
---------------------------------------

If you aren't the "you" we imagined in writing this guide, you may find
other Rackspace resources more suited to your needs. Here are some
starting points:

-   To become a Rackspace customer, start at
    <https://cart.rackspace.com/cloud/>.

-   To learn the basics of cloud computing, start at
    <http://cloudu.rackspace.com/>.

-   To manage your account through the Cloud Control Panel, login at
    <https://mycloud.rackspace.com/>. Learn more about how the Cloud
    Control Panel works in the Knowledge Center,
    <http://www.rackspace.com/knowledge_center/>.

-   To develop your own software to interact with cloud services, start
    at <https://developer.rackspace.com/>.

-   To talk with Rackers and Rackspace customers, start at
    <https://community.rackspace.com/>. <span id="_Ref285789454"
    class="anchor"></span>

**Introducing the Rackspace managed cloud**
===========================================

Before you invest too much of your time in learning about our managed
cloud, we want to help you confirm that working with Rackspace, home of
the \#1 managed cloud, is the best way to get your work done.
Transparency is one of our [core
values](http://www.rackspace.com/talent/blog/2013/11/17/core-values/);
we're committed to making sure you always know what to expect from us.

Five customer stories
---------------------

You have big ideas of your own, but thinking about what other customers
have accomplished in the Rackspace managed cloud may give you some new
ideas. To learn about customers who have used the cloud to help them
meet some of the same challenges you are facing, start at
<http://stories.rackspace.com/customers>. Other good places to find
customer stories include:

-   [*http://www.rackspace.com/knowledge\_center/case-studies-white-papers*](http://www.rackspace.com/knowledge_center/case-studies-white-papers)

-   [*http://www.rackspace.com/blog/channels/partner-and-customer-updates/*](http://www.rackspace.com/blog/channels/partner-and-customer-updates/) 

-   [*https://developer.rackspace.com/blog/*](https://developer.rackspace.com/blog/)

-   <https://community.rackspace.com/products/f/25>

We've mentioned a few specific customer stories here to start you
thinking about how to run your business on the Rackspace managed cloud
core infrastructure.

### Customer story: focus on Cloud Servers

[Chartio](https://chartio.com/) is building the best visualization
interface for data, letting users communicate business intelligence in a
more compelling way. Visualization is a compute-intensive effort; Cloud
Servers make it possible, flexible, and fast.

-   Read more of Chartio's story at
    <http://stories.rackspace.com/customers/chartio/>.

-   Read more about Cloud Servers at Cloud Servers: flexible computing
    power.

### Customer story: focus on Cloud Images

xxxxxxxx

describe someone who creates and destroys servers frequently, using
Cloud Images to maintain consistency and save time

-   Read more at Cloud Images: reusable configurations for Cloud
    Servers.

### Customer story: focus on Cloud Networks

xxxxxxxx

describe someone who uses Cloud Networks to manage and coordinate a
complex servers configuration

-   Read more at Cloud Networks: internal-use connections for Cloud
    Servers.

### Customer story: focus on Cloud Block Storage 

xxxxxxxx

describe someone who uses block storage to preserve data

-   Read more at Cloud Block Storage: persistent storage for Cloud
    Servers.

### Customer story: focus beyond the core infrastructure

xxxxxxxx

describe someone with a complex, useful, and beautiful configuration

-   Read more at xxxxxxxx

The managed cloud in context
----------------------------

The Rackspace managed cloud, our public cloud, is built to comply with
the open-source [OpenStack](http://www.openstack.org/) specification.
We're a founder of OpenStack and we continue to contribute to its
ongoing development. When your workload runs in our managed cloud, it's
managed and supported by Rackers on Rackspace infrastructure in
Rackspace data centers. The flexibility of OpenStack backed by the
support of Rackspace is a unique and powerful combination; as a user of
our managed cloud, you can expect to benefit from that synergy.

If someday you choose to work with OpenStack but prefer not to do so
within the Rackspace managed cloud, you can expect that transition to be
easy.

-   You can use our [Managed Private
    Cloud](http://www.rackspace.com/cloud/private) product to create and
    operate your own cloud on infrastructure managed by Rackspace.

-   You can install OpenStack yourself, on your own equipment, and
    manage your own cloud on your own infrastructure.

-   You can find another provider and use their OpenStack-compliant
    public cloud.

Managed cloud core infrastructure at a glance
---------------------------------------------

Your managed cloud configuration is backed by the physical
infrastructure in our data centers; read more about Rackspace data
centers at <http://www.rackspace.com/about/datacenters>.

The virtual infrastructure of the managed cloud is provided by
infrastructure-as-a-service (IaaS) software services that perform some
of the same functions as hardware devices in our data centers:

-   Cloud Servers provides computing power.

-   Cloud Networks creates an internal network of Cloud Servers.

-   Cloud Block Storage emulates a removable disk, which can be
    transferred from one Cloud Server to another.

-   Cloud Images preserves a consistent starting point for new Cloud
    Server instances.

-   Additional services enable specific activities such as user
    authentication, load balancing, and event monitoring.

*art from*
[*http://www.rackspace.co.uk/cloud/servers*](http://www.rackspace.co.uk/cloud/servers)

*looking for something primarily visual, of about this scope & size,
explicitly foregrounding the core infrastructure (servers + images +
networks + block storage)*

![](media/image2.png)

<span id="_Ref285789498" class="anchor"></span>**\
**

<span id="_Ref286848422" class="anchor"><span id="_Toc286909214" class="anchor"></span></span>**Touring the managed cloud,** **service by service**
===================================================================================================================================================

The managed cloud is more than a virtualized representation of physical
computing resources, but thinking of it that way may help you understand
how so many different services combine to support your workload. Just as
if you had a fixed configuration of physical computing equipment, the
services that provide you with flexible computing in the cloud must
deliver processing power (Cloud Servers) in reusable patterns (Cloud
Images), connectable as an internal network (Cloud Networks) and
expandable to large storage sizes (Cloud Block Storage). We consider
these four services to be the core infrastructure of our managed cloud;
the core infrastructure is the focus of this guide.

Other services provide additional functions such as authentication
(Cloud Identity), recoverability (Cloud Backup), long-term storage
(Cloud Files) and databases (Cloud Databases, Cloud Big Data, Object
Rocket), connections to public-facing networks (Cloud CDN, Cloud DNS,
Cloud Load Balancers) and dedicated hardware (RackConnect), observation
of activity (Cloud Monitoring, Cloud Metrics, Cloud Feeds), and
automated installation (Cloud Orchestration) and reconfiguration (Auto
Scale). These services work well with the core infrastructure and with
each other. They are not the primary focus of this guide, but we'll
mention them when they are relevant.

Core infrastructure services
----------------------------

### <span id="_Ref285790278" class="anchor"><span id="_Toc286909216" class="anchor"></span></span>Cloud Servers at a glance

★ core infrastructure: more at Cloud Servers: flexible computing power

 open-source roots: OpenStack Nova

 product overview: <http://www.rackspace.com/cloud/servers>

\$ PAY only for what you use

xxxxxxx

get details from

<https://one.rackspace.com/display/productweb/Virtual+Cloud+Servers>

get details from
<https://one.rackspace.com/display/productweb/OnMetal+Cloud+Servers>

<span id="_Ref285790402" class="anchor"></span>

### Cloud Networks at a glance

Cloud Networks enables customers to create and manage secure, isolated
networks in the cloud.  These networks are fully single tenant, and
customers have complete control over the network topology, IP addressing
(IPv4 or IPv6), and which Cloud Servers are connected to the network.

#### Typical use cases

**Security**

Get fully isolated, single-tenant Layer 2 networks designed to securely
transfer sensitive information between Cloud Servers located in the same
region.

**Flexibility and Control**

Control IP addressing (IPv4 or IPv6) and topology to create networks
that suit your workload—for example, create one network between web and
app servers, and another between app and database servers.

**High Availability**

Because multiple Cloud Servers can share the same IP address, you can
use fast IP address failover to enable high availability without making
a separate API call.

#### Customer benefits

  **Isolates your servers**         Create Cloud Servers without Public or Private (ServiceNet) network interfaces, and make them accessible only through Cloud Networks.
  --------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Supports Clustering**           Includes full support for broadcasting and multicasting required for some clustering technologies.
  **Simple Network Changes**        Easily make networking changes to existing deployments without having to rebuild your Cloud Server.
  **API Accessible**                Use programmatic access to automatically create networks and attach/detach Cloud Servers based on workload requirements.
  **Supports Complex Topologies**   Combine with [Brocade Vyatta Routers](http://www.rackspace.com/cloud/servers/vrouter/) to create complex topologies that route traffic between Cloud Networks or to external data centers over VPN.
  **High Scalable**                 Customers may have up to 10 Cloud Networks per region. Up to 250 Cloud Servers can be attached to a single Cloud network.

#### Pricing

FREE with every cloud account<span id="_Ref285790328"
class="anchor"></span>

#### Additional information

-   open-source roots: [OpenStack
    Neutron](https://wiki.openstack.org/wiki/Neutron)

-   product overview: <http://www.rackspace.com/cloud/networks>

-   Cloud Networks: internal-use connections for Cloud Servers

### Cloud Images at a glance

★ core infrastructure: more in this guide at

 open-source roots: OpenStack Glance

 product overview: <http://www.rackspace.com/cloud/images>

\$ PAY only for what you use

xxxxxxx

get details from

### <span id="_Ref285790437" class="anchor"><span id="_Toc286909219" class="anchor"></span></span>Cloud Block Storage at a glance

★ core infrastructure: more in this guide at

 open-source roots: OpenStack Cinder

 product overview: <http://www.rackspace.com/cloud/block-storage>

\$ PAY only for what you use

xxxxxxx

get details from
<https://one.rackspace.com/display/productweb/Cloud+Block+Storage>

Network services
----------------

### Cloud DNS at a glance

 product overview: <http://www.rackspace.com/cloud/dns>

 FREE with every cloud account

xxxxxxx

get details from
<https://one.rackspace.com/display/productweb/Cloud+DNS>

### <span id="_Ref285966981" class="anchor"><span id="_Toc286909222" class="anchor"></span></span>Cloud Load Balancers at a glance

 product overview: <http://www.rackspace.com/cloud/load-balancing>

\$ PAY only for what you use

xxxxxxx

get details from
<https://one.rackspace.com/display/productweb/Cloud+Load+Balancers>

### RackConnect at a glance

 product overview: <http://www.rackspace.com/cloud/hybrid/rackconnect>

\$ PAY only for what you use

xxxxxxx

get details from
<https://one.rackspace.com/display/productweb/RackConnect+3>

Storage & content delivery services
-----------------------------------

### <span id="_Ref285963468" class="anchor"><span id="_Toc286909225" class="anchor"></span></span>Cloud Backup at a glance

 product overview: <http://www.rackspace.com/cloud/backup>

\$ PAY only for what you use

xxxxxxx

get details from
<https://one.rackspace.com/display/productweb/Cloud+Backup>

### Cloud CDN at a glance

 product overview:
<http://www.rackspace.com/cloud/cdn-content-delivery-network>

\$ PAY only for what you use

xxxxxxx

get details from
<https://one.rackspace.com/display/productweb/Rackspace+CDN>

### Cloud Files at a glance

 open-source roots: OpenStack Swift

 product overview: <http://www.rackspace.com/cloud/files>

\$ PAY only for what you use

xxxxxxx

get details from
<https://one.rackspace.com/display/productweb/Cloud+Files>

Data services
-------------

### Cloud Big Data at a glance

 product overview: <http://www.rackspace.com/cloud/big-data>

x

\$ PAY only for what you use

Hadoop

xxxxxxx

get details from

### <span id="_Ref285965315" class="anchor"><span id="_Toc286909230" class="anchor"></span></span>Cloud Databases at a glance

 product overview: <http://www.rackspace.com/cloud/databases>

\$ PAY only for what you use

MySQL, Percona Server, MariaDB

xxxxxxx

get details from

### Object Rocket at a glance

 open-source roots: Object Rocket

 product overview: <http://objectrocket.com/>

\$ PAY only for what you use

MongoDB, Redis

xxxxxxx

get details from

Application services
--------------------

### <span id="_Ref285965912" class="anchor"><span id="_Toc286909233" class="anchor"></span></span>Auto Scale at a glance

 open-source roots: Otter

 product overview: <http://www.rackspace.com/cloud/auto-scale>

 FREE with every cloud account

xxxxxxx

get details from

### Cloud Metrics at a glance

 product overview:

xxxxxxx

get details from

### <span id="_Ref285965053" class="anchor"><span id="_Toc286909235" class="anchor"></span></span>Cloud Monitoring at a glance

 open-source roots: Virgo

 product overview: <http://www.rackspace.com/cloud/monitoring>

 FREE with every cloud account

xxxxxxx

get details from
<https://one.rackspace.com/display/productweb/Cloud+Monitoring>

### Cloud Orchestration at a glance

 open-source roots: OpenStack Heat

 product overview: <http://www.rackspace.com/cloud/orchestration>

 FREE with every cloud account

xxxxxxx

get details from
<https://one.rackspace.com/display/productweb/Cloud+Orchestration>

Security & supporting services
------------------------------

### Cloud Feeds at a glance

 open-source roots: Atom Hopper

 product overview:

xxxxxxx

get details from
<https://one.rackspace.com/display/productweb/Cloud+Feeds>

### Cloud Identity at a glance

 open-source roots: OpenStack Keystone

 product overview:

 FREE with every cloud account

xxxxxxx

get details from
<https://one.rackspace.com/display/productweb/Cloud+Identity>

<span id="_Ref286848527" class="anchor"><span id="_Toc286909240" class="anchor"></span></span>Interacting with the managed cloud
================================================================================================================================

One of the benefits of having a cloud based on open standards, designed
for consistency and ease of use, is that there are multiple ways to
interact with and manage your cloud resources.

Depending on your needs, you may prefer a web-based control panel,
software integration with your current applications and workflows, or
shell scripting. In almost all cases, the functionality available is
going to be similar, so it comes down to a personal choice or business
needs.

The Rackspace Cloud provides OpenStack-based Application Programming
Interfaces (APIs) for all of its management functionality. These APIs
are actually what power the Cloud Control Panel, the Command Line
Interfaces (CLIs), and Software Development Kits (SDKs), as well as
providing powerful raw API access. Each of these interfaces takes the
OpenStack APIs and provides the best user or developer experience for
each situation.

### GUI: Rackspace Cloud Control Panel

The Rackspace Cloud Control Panel at <https://mycloud.rackspace.com> is
the easiest way to get started with provisioning cloud resources.

The Cloud Control Panel provides a simple, unified web based interface
that works in all major browsers. After signing up for a Cloud account
at rackspace.com, the Cloud Control panel is the first place you will
generally visit to get an overview of products and services available,
create your first servers and resources, or view more information about
your Rackspace account.

The Cloud Control Panel is also where you can complete some important
first tasks:

-   obtain your API keys for use with SDKs, Command Line Interfaces
    (CLI) and direct API usage

-   create additional account users and give them permissions if needed

-   view and change resource limits

The Cloud Control Panel may be the only interface needed by many users,
especially if you don’t need to heavily automate the management of your
cloud resources.

### CLI: service-specific command-line interfaces and tools

As the Rackspace Cloud is based on OpenStack, there are a rich set of
open source command line interfaces (CLIs) available for users that want
to manage their cloud via shell scripts, manual commands, and more.

#### CLI for Cloud Servers: OpenStack novaclient

The OpenStack tool primarily used for managing Cloud Servers is written
in Python and called “nova” (or more formally “novaclient” or
“python-novaclient”).

Rackspace provides some additional functionality on top of the base
OpenStack environment through OpenStack extensions. In order to have the
best experience when using the *novaclient* with Rackspace, you should
install the “rackspace- novaclient” package. It will conveniently
install not only the required novaclient componenents, but also any
necessary or useful extensions/plugins that are applicable to the
Rackspace Cloud.

The rackspace-novaclient package can be found at:
<https://github.com/rackerlabs/rackspace-novaclient>

However, it is recommended that you use the Python Package Index (PyPi)
to install the client, as it will handle installing dependencies and
required packages for you.

A more detailed set of instructions, including how to install the client
on most popular operating systems, is located at:
<http://docs.rackspace.com/servers/api/v2/cs-gettingstarted/content/section_gs_install_nova.html>.

Once you have the client installed, you will need to set up your
environment so you can properly authenticate to Rackspace and use the
tools.

If you work with multiple Rackspace regions, you may find another tool
called *supernova* to be useful. *supernova* provides a way for you to
provide credentials and connection information for multiple Rackspace
regions, so you can quickly interact with them without changing
environment variables or configurations as you may need to do with
*novaclient*.

While *supernova* is not officially supported by Rackspace, it is
heavily used and generally found to be stable and useful. You can
install *supernova* via PyPi, or locate it at:
<http://supernova.readthedocs.org/en/latest/>.

#### CLI for other services

Other clients can help you work with Cloud Images (glanceclient), Cloud
Files (swiftclient), and other services. Which clients you need will
depend on what Rackspace services you are using. All are installed and
managed in a similar fashion.

### API & SDK: Developer and DevOps tools

If you write applications that are tightly integrated with the Rackspace
Cloud you may find that the Control Panel and CLIs are not ideal for
your purposes. Those developing or distributing applications for their
customers, or doing heavy automation of their infrastructure on the
Rackspace Cloud, will often find it best to use either direct API access
or one of the many available Software Development Kits.

#### Software Development Kits (SDKs)

Software development kits take the powerful OpenStack APIs and provide
easy to use, language specific interfaces for accessing and integrating
them into your applications and workflows. Often these libraries also
abstract the functionality required to support your applications and
workloads across multiple cloud endpoints or providers.

Rackspace supports SDKs for the following languages:

-   Go

-   Java

-   .Net

-   Node.js

-   PHP

-   Python

-   Ruby

You can find links to all of the Rackspace-supported SDKs, with
installation instructions, guidance, tutorials and more for each, at
<https://developer.rackspace.com/sdks/>.

#### Direct API access

Each of our cloud services exposes an API which can be leveraged for
low-level integration with the service. The OpenStack API is a
“[REST](http://en.wikipedia.org/wiki/Representational_state_transfer)”
(“Representational State Transfer”) API, meaning it is logically
structured, stateless, and scalable (among other properties).

For most use cases, we recommend leveraging one of our supported SDKs
versus integrating directly with the APIs. We have documented basic
functions for many APIs in many popular programming languages in
quickstart guides for developers at
<https://developer.rackspace.com/docs/>. However, knowing the API
structure, and being able to make direct, manual calls to the API is a
powerful tool for understanding and managing the Rackspace Cloud
infrastructure.

The API Developer Guide for each service is available at
<http://docs.rackspace.com/>; the same API operations are also listed
together at <http://api.rackspace.com/>.

While there are many ways to directly use the APIs, some of the most
common are:

-   command line tools like cURL

-   browser extensions like Postman for Chrome

-   utilities for your specific operating system are often available;
    check your app store or directory for “REST clients” and you’re sure
    to find one to your liking

The [API Developer Guides](http://docs.rackspace.com) provide examples
and tutorials on accessing the APIs with cURL and other tools, as well
as sample calls and responses.

#### DevOps tools

If you use popular DevOps tools such as Knife, Vagrant, Ansible, and
Salt, you may be interested in plugins (official or unofficial) for
these automation frameworks. Sources of more information about these
plugins include:

-   Knife: <https://github.com/opscode/knife-rackspace>

-   Vagrant: <https://github.com/mitchellh/vagrant-rackspace>

-   Ansible: <http://docs.ansible.com/guide_rax.html>

-   Salt:
    <http://docs.saltstack.com/en/latest/topics/cloud/rackspace.html>

<span id="_Ref285789530" class="anchor"><span id="_Toc286909244" class="anchor"></span></span>**Establishing your managed cloud configuration**
===============================================================================================================================================

Use our core infrastructure services--Cloud Servers, Cloud Networks,
Cloud Images, Cloud Block Storage--to create the core of your cloud
configuration. After you've done that, take action to make your cloud
configuration secure, recoverable, and manageable.

Computing
---------

Everything in the managed cloud begins with the computing power of Cloud
Servers. After you create one or several Cloud Servers, you may need to
add other services to create a configuration that is ideal for your
workload.

### <span id="_Ref286036149" class="anchor"><span id="_Ref286867393" class="anchor"><span id="_Toc286909246" class="anchor"></span></span></span>Cloud Servers: flexible computing power

Create one or many Cloud Servers to give yourself computing power in the
Rackspace managed cloud.

If you create a Cloud Server and decide that it doesn't meet your needs
(for example, if an application you want to install is not compatible
with the operating system), simply delete that Cloud Server and create a
different one.

You can create Cloud Servers of two types:

-   virtual servers

-   OnMetal™ servers

This is an architectural overview of virtual servers:

![](media/image3.png)

This is an architectural overview of OnMetal™ servers:

![](media/image4.png)

You can create either kind of Cloud Server rapidly through the Rackspace
Cloud Control Panel or APIs.

#### Using flavors to configure a new Cloud Server

When you create a Cloud Server, you choose its basic configuration by
selecting from the available *flavors*; similar flavors are grouped as
*flavor classes*.

A flavor is the definition of the characteristics and resources that are
assigned to a Cloud Server when it is created.

For example, you can create a 1GB Cloud Server by selecting the
**General** **Purpose** flavor class and the **1 GB General Purpose v1**
flavor. By making one choice of a flavor, you create a server with the
following characteristics:

  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  name                       details
  -------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  ID                         This is the unique identifier for the flavor, and used in the API to specify a desired flavor. For example, “**general1-1**”.
                             
                             Flavor IDs are returned by the List Flavors API operation, described at <http://docs.rackspace.com/servers/api/v2/cs-devguide/content/List_Flavors-d1e4188.html>.

  Description                The “friendly” name for the flavor. For example, “**1 GB General Purpose v1**”

  Memory\_MB                 The amount of RAM, specified in megabytes; for example, 1GB of available RAM.

  Disk / System Disk         Sometimes also called “boot disk”, this is simply the size of the first disk the server will attempt to access and boot from, much like the first physical hard drive plugged into a normal computer. For example, a **general1-1** server has a 20GB system disk.

  Ephemeral / Data Disk(s)   Data disk space, versus the “System disk” described above, is additional disk space, spread across one or more virtual disks, available to use for your application data, caching, or other scenarios.
                             
                             Not all flavors have data disks assigned to them. For example, **general1-1** does not.
                             
                             In addition, there are some important things to be aware of when using data disks:
                             
                             They will not be captured when a snapshot/image of your server is created; only the system disk is captured. Using a backup solution such as Rackspace Cloud Backup or other technology is highly recommended if using the data disks to store critical data.
                             
                             Data disks may need to be formatted, partitioned, or grouped into a software RAID group, depending on your needs. The data disks are provided as empty or raw disks in some cases to allow you maximum flexibility in how you use them.

  Swap                       Swap is the size of an additional partition provided to your instance that would generally be used by Linux for swap memory space. As of early 2014, a swap partition is not provided for most flavors, as it can degrade performance or hide memory usage issues. Rackspace recommends choosing a server flavor that will have enough RAM to support your application without the use of swap.
                             
                             

  vCPUs                      The number of virtual CPU cores that will be available. This is important when planning and deploying applications that are multi-threaded or CPU constrained. For example, the **general1-1** flavor has 1 vCPU assigned.
                             
                             Depending on the flavor, vCPUs may be provided exclusively to your instance, or may be shared in a time-slicing fashion with other virtual machines.

  RXTX Factor                The amount of aggregate outbound bandwidth across all attached networks on your Cloud Server (PublicNet, ServiceNet, Cloud Networks). For more information on the different networks available to your Cloud Server, see Working with networked Cloud Servers.
                             
                             Maximum outbound public bandwidth is limited to 40% of the aggregate, while inbound traffic is not limited. In the case of **general1-1**, aggregate bandwidth of 200Mb/s (Megabits per second) means that you would be able to generate 80Mb/s of outbound traffic.
  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

#### Changing the characteristics of a Cloud Server

When you create a Cloud Server with a certain flavor, the resources
assigned with the flavor are fixed; you cannot create a server and then
change the amount of RAM or disk or CPU available to it. If you need a
Cloud Server with a different set of resources, create a new Cloud
Server and migrate your applications and data to the new server.

#### Understanding flavor classes

A flavor class is a grouping of flavors based on similar
characteristics. Flavor classes streamline the process of choosing among
available resources or pricing models.

##### Flavor classes for virtual servers

To create your Cloud Server as a virtual server, open the Virtual Server
tab from the Cloud Control Panel.

![](media/image5.png)

You can choose Virtual Server flavor classes optimized for compute, I/O,
memory, general purpose, or standard resources:

-   **Compute** is optimized for web servers, application servers and
    other CPU-intensive workloads. Storage is entirely backed by Cloud
    Block Storage, for maximum flexibility.

-   **I/O** is optimized for applications demanding high disk I/O and
    consistent performance, such as large relational databases and NoSQL
    data stores. Storage is RAID 10-protected SSD.\
    *Replaces Performance 2*.

-   **Memory** is optimized for applications demanding low-latency
    access to large amounts of RAM, like caching servers, in-memory
    analytics and search indexes. Storage is entirely backed by Cloud
    Block Storage, for maximum flexibility.

-   **General Purpose** is great for web servers, batch processing,
    network appliances, small databases, and most general purpose
    computing workloads. Storage is high-performance, RAID 10-protected
    SSD.\
    *Replaces Performance 1*.

-   **Standard** scales resources like CPU, memory, and storage
    depending on your needs. All storage is located on RAID 10-protected
    SATA hard disk drives.

##### Flavor classes for OnMetal servers

To create your Cloud Server as an OnMetal™ server, open the OnMetal™
Server tab from the Cloud Control Panel.

![](media/image6.png)

You can choose OnMetal™ Server flavor classes optimized for I/O, memory,
or compute resources:

-   **OnMetal I/O** is optimized for databases. OnMetal I/O servers are
    designed to support low-latency and extreme throughput to local
    storage, using a pair of the fastest PCIe flash cards that money can
    buy.

-   **OnMetal Memory** is optimized for caching. OnMetal Memory servers
    are designed for memory-intensive workloads such as Memcached or
    Redis. 512 GB servers and low-latency 10 Gb / s network enable
    modern architectures with the entire working set in RAM.

-   **OnMetal Compute** is optimized for web servers. OnMetal Compute
    servers are designed for connection handling and CPU-heavy workloads
    such as web serving. With high speeds, plenty of cores and a low
    latency 10 Gb / s network, OnMetal Compute is perfect for rendering
    web pages or pushing packets.

#### Choosing a flavor class

Flavor classes and flavors are often defined and grouped such that they
provide meaningful guidance in selecting the right choice for your
workload or application. The process of choosing the right flavor class
and flavor is generally analogous to choosing the resources and
specifications you would for physical hardware. Ultimately, choosing a
flavor class and flavor comes down to understanding your application
needs (both now and in the future), and balancing that against the
amount and type of resources it will need.

Some flavor classes are particularly well suited for specific workloads
such as web servers and database servers.

##### Web servers and other horizontally scaling application tiers

As web servers, such as Apache or Nginx, typically derive their
performance from network bandwidth, and to a lesser extent CPU and RAM,
versus disk space, choosing a **General Purpose** flavor can often be
the right decisions It has ample network bandwidth, and CPU and RAM
allocations that often match today’s highly optimized web server
applications.

##### Database servers

These servers, whether SQL or NoSQL, often benefit from very fast disk,
and moderate to substantial amounts of RAM and CPU resources. While
these servers can be both vertically and horizontally scaled in
different scenarios, the application resources needed can often remain
significant. In these cases, an **I/O** flavor might be a good choice.

##### OnMetal servers

**OnMetal**™ flavors are ideal for a rapidly growing internet company.
OnMetal Cloud Servers are highly optimized for the following workloads:

-   **OnMetal Compute**: high traffic web servers, application servers,
    load balancers, queue processing

-   **OnMetal Memory**: large scale caches, index searches, in-memory
    analytics

-   **OnMetal I/O**: large relational databases and noSQL data stores,
    Online Transaction Processing (OLTP) applications

#### Checking for regional availability of flavor classes

Rackspace Cloud Servers are available to be created and consumed in
multiple regions. However, not all flavor classes and flavors may be
available in all regions. When choosing a flavor class and flavor, be
sure to check the available flavors for your region via the Cloud
Servers API, the Cloud Control Panel, or information on Rackspace.com.

#### Creating a Cloud Server in a region

When you plan to build a Cloud Server, you may be interested in the
geographical region of its physical host. Choosing the right region can
optimize network delivery speed for local users. For example, if you
expect most of the Cloud Server’s workload to originate in Australia,
you may prefer it to be hosted in our SYD region rather than in our DFW
region.

Beyond a general preference for a region, though, working in the cloud
means that you need not be concerned with selecting among the hundreds
or thousands of physical servers available in that region.

When you request creation of a new Cloud Server, your request describes
the initial resources you want to make available to that Cloud Server.
We use that description to choose an appropriate physical host for your
Cloud Server.

-   If you use the Cloud Control Panel to create your new Cloud Server,
    you describe your requirements by choosing a region, an image, and a
    flavor class, and then moving the slider up toward the maximum or
    down toward the minimum resource levels for that class.

-   If you use an SDK, you begin describing your new Cloud Server by
    authenticating at an API endpoint (which identifies a region), and
    then choosing an image and a flavor, as shown at
    <https://developer.rackspace.com/docs/cloud-servers/getting-started/>

No matter how you submit your request to create a Cloud Server, the
resources described in the request determine the placement of your Cloud
Server on a physical host capable of providing those resources. For
example, the three figures below demonstrate using the Cloud Control
Panel to describe the resources needed for a 1 GB standard instance of a
cloud server in the standard flavor class, running Ubuntu in the DFW
region.

***Step 1: Server Details***

Choose a region that is near many of your users, reducing their network
transfer time.

![](media/image7.png)

***Step 2: Image***

Choose an image that supports the applications you intend to run.

![](media/image8.png)

***Step 3: Flavor***

Choose a flavor that offers adequate capacity and the price you want to
pay. Moving the blue slider up and down changes initial resource sizes;
hovering over the green circle pops up an explanation of pricing.

![](media/image9.png)

After you submit your request, Nova-scheduler, the component responsible
for appropriately assigning a new Cloud Server to a physical host,
compares two sources of information:

-   your detailed server-creation request

-   details describing the current capacity of physical hosts available
    in the region you selected

Nova-scheduler then places your server on a physical host capable of
providing the resources you described.

By default, the nova-scheduler does not place multiple Cloud Servers
belonging to the same account on the same physical host. However, it is
possible to override this default in some circumstances. Every Cloud
Server has a *Host ID*, identifying its physical host; by examining the
*Host ID* for each Cloud Server, you can determine whether any of your
Cloud Servers have been placed on the same physical host.

#### Describing a Cloud Server with metadata

You can set and retrieve custom descriptive fields on your Cloud Server
instances by using metadata.

Metadata are key/value pairs that can be assigned to a Cloud Server
during creation, or at any point during the lifetime of the server. Both
the key field (sometimes called “name”) and the value field can be up to
255 characters in length.

This can be useful for adding descriptive tags to your Cloud Servers,
storing information about their configuration, and more.

Metadata stored on your Cloud Server is visible only to your account
members that would normally be able to see the Cloud Server details, and
to Rackspace Support. We suggest you follow normal information security
best practices and don’t store sensitive information such as passwords,
API keys, or confidential company information in metadata.

Metadata can also be created and stored on Cloud Images (such as
snapshots of your Cloud Server). For more information on working with
Cloud Images metadata (also known as “image properties”), see Image
properties.

Currently, the OpenStack command line nova utility or API must be used
to view, set, or delete metadata on a Cloud Server. For more information
on using the API to work with Cloud Server, metadata see
<http://docs.rackspace.com/servers/api/v2/cs-devguide/content/MetadataSection.html>.

#### Showing metadata

To view the metadata on a Cloud Server, use the *nova show* command with
the desired Cloud Server ID:

xxxxxx insert screenshot here of using commmand and output and highlight
the metadata fields

Some metadata are set by Rackspace and not available to be changed by
the user; generally these fields are used by automation and
orchestration systems needed to properly build and maintainer your Cloud
Server.

The metadata that are attached to your server are also stored if you
create a snapshot/image from the server, and restored when a server is
built from that image. The key names are prefixed with *instance\_*:

xxxxxxx show an example of the image metadata being viewed and the
instance\_

#### Setting and updating metadata

To set or change metadata on a Cloud Server, use the *nova meta* command
with the action *set*, and provide the Cloud Server ID and key/value
pair you want to set or update:

xxxxxx insert screenshot here setting a sample field like
my\_server\_role=webserver or something similar.

In general, you can use any metadata key you need, as long as it doesn’t
conflict with existing metadata placed on the Cloud Server by Rackspace,
and doesn’t exceed 255 characters.

To delete a metadata key from a Cloud Server, use the *nova meta*
command with the action *delete*, and provide the Cloud Server ID and
the key you want to remove:

xxxxxxxx insert screenshot of deleting a metadata field, possibly the
one we used earlier as an example.

After a metadata field is deleted, it cannot be recovered, unless you
have a stored image of the server. If you have a stored image of the
server, you may be able to

-   rebuild the server from the image and retrieve the metadata field

-   view the image properties of the image and look for fields prefixed
    with instance\_

#### Controlling boot behavior with personality

Personality allows user-specified files to be injected into a server’s
file system at boot. Personality only supports text files that are
Base64 encoded and does not support binary or zip files. A file path on
the remote server is required as well as a path to the local file. The
maximum file path is 255 bytes. Up to 5 different file/path content
pairs may be included.

If you specify a file for injection that already exists on the remote
server, the pre-existing file will be renamed with a *.bak* extension
and a timestamp appended, such as *.bak.1246036261.5785*. The *.bak*
file will be owned by the root user and a member of the root group.

The maximum size for each pair cannot exceed 1000 decoded (versus
encoded) bytes. If a larger file size limit is required, we suggest
using a config drive instead.

#### Controlling boot behavior with a config Drive

A config drive is a read-only, un-partitioned, 64 MB block device that
is attached to a server during build; the device is formatted to comply
with ISO 9960. By default this drive contains server-specific metadata
such as networking at launch. User-specified files can be added to this
drive for the purpose of injecting data into the server.

The config drive must be mounted in order for the contents to be
accessed. If the operating system supports accessing disk by label, the
config drive is labeled **config-2**.

The config drive is used primarily as a data source for cloud-init. If
cloud-init or cloudbase-init is present, the config drive is
automatically mounted.

#### Controlling boot behavior with Cloud-init

Cloud-init is a multi-distribution open source package developed by
Canonical that handles the early initialization of a server running
Linux. Cloud-init’s behavior can be configured via customer-supplied
user data. User data is supplied via a config file written in
cloud-config specific syntax that contains directives on how cloud-init
should behave.

More information about cloud-init is available at
<http://cloudinit.readthedocs.org/en/latest/>.

In the Rackspace managed cloud, cloud-init is responsible for handling
some of the server setup actions traditionally preformed by the
nova-agent. This varies from image to image, but currently cloud-init
handles the disk expansion and partitioning for Linux PVHVM images.

#### Operating a Cloud Server with nova-agent

One of the key differences between a Cloud Server and a non-cloud
virtual machine (VM) is the presence of nova-agent on the Cloud Server.

When you create a Cloud Server for any flavor of Linux or Windows,
nova-agent is installed on the Cloud Server, along with nova-agent’s
prerequisites (xe-guest-utilities, for Linux).

Normal operation of a Cloud Server requires nova-agent to remain active.
Disabling or removing nova-agent can have unforeseen consequences to the
operation of a server and it is not recommended.

When a Cloud Server is initialized, nova-agent performs startup
functions such as configuring the server’s network, establishing its
hostname, and setting its root or admin passwords.

While a Cloud Server is operational, nova-agent provides a means of
interacting with the server through the API or the Cloud Control Panel.
Nova-agent enables components outside the Cloud Server to control the
Cloud Server by sending messages through the Xenstore file system. For
example, when an authorized user of the Cloud Control Panel sends the
Cloud Server a request to reset its password, the Cloud Control Panel
writes the request to Xenstore; nova-agent reads from Xenstore and
informs the Cloud Server. The hypervisor also reads Xenstore, enabling
the hypervisor and the Cloud Server to maintain consistency where
necessary.

Nova-agent is documented as part of the OpenStack Nova project. The
following are some sources of nova-agent documentation provided by
OpenStack:

-   GuestAgent,\
    <https://wiki.openstack.org/wiki/GuestAgent>

-   GuestAgent Xenstore Communication,
    <https://wiki.openstack.org/wiki/GuestAgentXenStoreCommunication>

-   OpenStack Unix Guest Agent,\
    <https://github.com/rackerlabs/openstack-guest-agents-unix>

-   OpenStack Windows Guest Agent for Xenserver,
    <https://github.com/rackerlabs/openstack-guest-agents-windows-xenserver>

#### Managing access with SSH Keys

SSH keys allow a user to manage and assign RSA keys for the root user to
a server at build from the API or the control panel.

Key names are associated with a public and private key pair in the API
and the control panel. A key pair may be created or an existing public
key uploaded and associated with a key name. If a new key pair is
created the private key will be saved as a *.pem* suffixed file.

SSH keys are stored per region. For example, a key stored in DFW will
not be usable in IAD unless it is also added there. SSH keys may be
listed, viewed, and deleted via the API or the control panel.

Note: SSH keys only work in conjunction with a server running Linux and
are not compatible with Windows. Although the API will allow a Windows
server to be built with a key, the key will be non-functional.

#### Configuring disks for a Cloud Server

When you create a Cloud Server, it is provisioned on a physical server
in a RAID 10 configuration. This provides a level of underlying
redundancy without requiring you to invest extra configuration effort.

##### Persistent and ephemeral disks

The type and number of disks presented to a flavor can vary from class
to class. Local disks can be persistent, or a mix of persistent and
ephemeral. Both kinds of disks are protected from failure of the
underlying hardware by RAID 10. If a Cloud Server fails, the data on its
ephemeral disk persists.

Persistent disks persist through user-initiated actions against a
server; ephemeral disks do not. For example if the snapshot action is
initiated against a Cloud Server it copies the persistent disk but any
data on an ephemeral disk is not copied.

Depending on the interface used, persistent and ephemeral disks are
labeled differently:

-   The Cloud Servers API labels persistent disk as ‘Disk’ and ephemeral
    disk as ‘Ephemeral’.

-   The Cloud Control Panel labels persistent disk as ‘System Disk’ and
    ephemeral disk as ‘Data Disk’.

##### Presentation of disks to the operating system

A flavor may have zero or multiple individual disks presented to it.
Additional disks are supplied unformatted and without a partition. Some
behavior varies with the operating system:

-   Linux labels the system disk ‘/dev/xvda’. Subsequent disks are
    labeled starting at ‘/dev/xvde’ and proceeding through the alphabet
    for each additional local disk or attached Cloud Block Storage
    volume.

-   Windows requires that the disk is brought online, a drive letter
    assigned to it, and the disk is formatted.

##### Manual and automated disk configuration

Linux PVHVM images use cloud-init to format and expand the system disk’s
root partition to fill the entire available drive space at boot. All
other Linux images use the additional **Disk Configuration** setting to
control this behavior:

-   **Auto** - The additional drive space is formatted and the root
    partition is expanded to fill the entire system disk. This is the
    default option.

-   **Manual** - The root partition is left unchanged and any additional
    space on the system disk is left unformatted and un-partitioned.

The manual setting results in a faster boot time for the server, as
formatting adds additional time to the boot process. It also allows a
higher degree of customization of the disk.

This option is not available for Windows.

#### Handling host-related issues

A Cloud Server is a virtual server; it resides on a physical host. The
physical host is designed with redundancies for power, network, and disk
to prevent failures to the underlying virtual servers. It may sometimes
be necessary to restart a physical host for maintenance or other issues.
When it is practical to do so, virtual servers are not disrupted when
their physical host is restarted

In many cases, a virtual server can be live-migrated away from its
current physical host to a new one. Live migration to a new physical
host is transparent to the running virtual server and transparent to
users of the running virtual server. If a physical host is in a state
where the virtual servers are down and live migration cannot be used,
Rackspace sends regular communication until the virtual server in
question is up and running.

#### Associating your Cloud Server with a domain name

When you create a Cloud Server it is assigned an IP address. You can
access the server by its IP address, but you may prefer to associate the
IP address with a domain name such as www.example.com and access the
server by that name. You can connect and IP address and a domain name in
two ways:

-   Use forward DNS to match a domain name to an IP address.

-   Use reverse DNS to map an IP address to a domain name.

##### Forward DNS

Most DNS lookups are forward DNS lookups, in which a search is based on
the DNS name of another computer as it is stored in a host (A) resource
record. For example, when you ask your web browser to display
www.example.com, you are asking for a forward DNS lookup. To enable
users to locate your Cloud Server by forward DNS lookup, register a
domain name, using the registrar of your choice. Then associate the
domain name with the Cloud Server's IP address. You can use Cloud DNS to
associate a domain name with a Cloud Server. In the Cloud Control Panel,
select Networking \> Cloud DNS \> Create Domain:

![](media/image10.png)

[For more about using the Cloud Control Panel to manage DNS information,
read
http://www.rackspace.com/knowledge\_center/article/creating-dns-records-for-cloud-servers-with-the-control-panel](http://www.rackspace.com/knowledge_center/article/creating-dns-records-for-cloud-servers-with-the-control-panel).

You can also use the Cloud DNS API to manage DNS information
programmatically. Begin reading about that in the Cloud DNS API Getting
Started Guide at
<http://docs.rackspace.com/cdns/api/v1.0/cdns-getting-started/>.

##### Reverse DNS

For each Cloud Server you create, you can assign a Reverse DNS record. A
Reverse DNS record is also known as a “PTR record”, and is used to
assist in the resolution of a specific IP to a fully-qualified domain
name (FQDN) such as mail.example.com.

###### How Reverse DNS works

When you enter a domain name into your browser, the DNS system finds the
IP address of the server the domain is associated with.

A reverse DNS lookup works in the opposite direction. It establishes
what domain is associated with the IP address.

###### Reverse DNS importance with hosted mail servers

Reverse DNS is especially important if you are running an application
like a mail server on your Cloud Server, as many recipient servers
reject, or mark as spam, all email that originates from an
“unauthenticated” server.

This basically means that after the sending IP address is checked, if
the reverse DNS does not match the sending domain, then it is classed as
“unauthenticated”.

Note: We put ”unauthenticated” in quotes because having a reverse DNS
record attached to your domain does not automatically guarantee
acceptance of email originating from your domain by the recipient’s
email server. Having a reverse DNS record for your domain can prevent
email originating from your domain from being immediately rejected.
Non-matching or generic reverse DNS lookup settings are often rejected
out of hand, but rejection can occur for other reasons.

###### Creating a Reverse DNS record for your Cloud Server

You can easily set up reverse DNS through the Rackspace Cloud Control
Panel. Just perform these steps:

1.  Log in to your Rackspace account.

2.  On the Servers tab, click the link for your Cloud Server from your
    Servers List.

3.  On the Server Details screen, click Add Record next to the Reverse
    DNS option.

![](media/image11.png)

4.  In the resulting window:

-   Enter your domain name (for example “mail.example.com”) in the
    Hostname field.

-   Set the Time to Live (TTL) for the record.

-   Click *Save Record*.

After you have done this, on the Server Details screen, you will see 1
Record listed next to the Reverse DNS option. Clicking this link
displays the details for the reverse DNS you just added.

![](media/image12.png)

###### Troubleshooting your reverse DNS record

If you need to verify or troubleshoot your reverse DNS record, you can
use a tool called *dig*. You can learn more about *dig* at
<http://www.rackspace.com/knowledge_center/article/rackspace-cloud-essentials-using-dig-for-dns-verification-and-troubleshooting>.

#### Synchronizing time with NTP

During boot, Linux sets the Cloud Server's system clock to the same time
as the physical server’s hardware clock. After this initial
synchronization, Linux maintains the Cloud Server's clock separately
from the hardware clock. If the hardware clock is incorrect, then this
can cause issues with anything that relies on having the correct time.

Network time protocol (NTP) is an open-source Linux package that allows
a server to synchronize its system clock with a pool of authoritative
NTP servers. You can see a list of public NTP servers at
<http://www.ntp.org>; using NTP, you can synchronize the time on your
Cloud Server with any of the servers on the list.

To install NTP, use the package manager appropriate for your Linux
distribution. When you start NTP, NTP will synchronize the Cloud Server
with either a default NTP server or an NTP server you specify. To
specify a different server or set of servers to synchronize with, edit
your NTP config file directly.

On a virtual server such as a Cloud Server, the clock is initially
synchronized with the Xen hypervisor. This means you must start an
independent clock for NTP to use. Use this command:

echo 1 \> /proc/sys/xen/independent\_wallclock

To make the independent clock persist through restarts, add the
following to */etc/sysctl.conf*:

\#Set independent wall clock time

xen.independent\_wallclock=1

In each region, Rackspace maintains internal NTP servers that Cloud
Servers can synchronize with:

  **Region**   **Hostname**               **Timezone**
  ------------ -------------------------- -----------------
  DFW          time.dfw1.rackspace.com    CST (UTC-06:00)
  DFW          time2.dfw1.rackspace.com   CST (UTC-06:00)
  ORD          time.ord1.rackspace.com    CST (UTC-06:00)
  ORD          time2.ord1.rackspace.com   CST (UTC-06:00)
  IAD          time.iad1.rackspace.com    CST (UTC-06:00)
  IAD          time2.iad1.rackspace.com   CST (UTC-06:00)
  LON          time.lon1.rackspace.com    GMT (UTC+00:00)
  LON          time2.lon1.rackspace.com   GMT (UTC+00:00)
  HKG          time.hkg1.rackspace.com    HKT (UTC+08:00)
  HKG          time2.hkg1.rackspace.com   HKT (UTC+08:00)
  SYD          time.syd1.rackspace.com    AET (UTC+10:00)
  SYD          time2.syd1.rackspace.com   AET (UTC+10:00)

#### Monitoring events on your Cloud Server

Automated monitoring of your Cloud Server configuration and its entire
infrastructure stack enables you to know how your system is being used
and respond to changes quickly and flexibly.

Monitoring operates on two levels:

-   remote monitoring, managed by Rackspace and based in our global data
    centers

-   agent-based monitoring, available for you to configure on your Cloud
    Servers

Cloud Monitoring is included at no charge with every cloud account.

You can customize your monitoring configuration in several ways:

-   choose which servers to monitor (you may not wish to be bothered
    when a test-only system fails)

-   choose which regions to monitor (you may be particularly concerned
    about a new project based in HKG)

-   describe what kind of activity or inactivity is cause for alarm (you
    may wish to know when a monitored resource takes longer than 50
    milliseconds to respond to a ping)

-   identify whom to notify and how to notify them (you may wish to send
    email to your DevOps team list when a resource reaches a warning
    state, then a pager message to your Customer Support team when the
    resource reaches a failed state)

Because Rackspace Cloud Monitoring is closely integrated with Rackspace
Auto Scale, your monitoring configuration can become the basis of your
autoscaling configuration. Used in combination, Cloud Monitoring can
report an event (for example, a workload spike on a Cloud Server) and
Auto Scale can respond to that report (for example, by adding a Cloud
Server to share the workload within a Cloud Load Balancer group).

You can interact with Cloud Monitoring and Auto Scale using the same
methods you use to interact with Cloud Servers:

-   the [Cloud Control Panel](https://mycloud.rackspace.com/), as
    explained in the [Knowledge
    Center](http://www.rackspace.com/knowledge_center/)

-   the raxmon Command Line Interface

-   [Software Development Kits](https://developer.rackspace.com/)

-   [Application Programming Interfaces](http://docs.rackspace.com/)

#### Actions for Cloud Servers

The following actions can be performed against an active, running server
in the Control Panel and the API.

Note: Depending on your user’s specific permissions, you may be unable
to access all of these actions.

##### Rebuild

This action rebuilds a server on the same physical host with a selected
base image or saved snapshot. The image you select must be within the
same operating system family (Windows or Linux). You will retain your
public and ServiceNet IP addresses. All data and disk formatting is
lost.

##### Resize

Note: This action is not available for all flavor classes. Due to the
presentation of the disks the option may be limited to up only or
disallowed entirely.

The resize action allows a server to sized up or down within the same
flavor class. The server is offline during the resize. A new server on a
different physical host is reserved and data is then copied from the
source to the destination. Once all of the data has been transferred and
the public and private IPs have been remapped the newly sized server is
brought online. You are then asked to confirm the resize within the next
24 hours by checking to make sure your server is working as intended.
Confirming destroys the original source server; reverting moves you back
to it. After 24 hours, your resize will be automatically confirmed.

##### Rescue mode

Rescue mode builds a new server using the current server’s image. If the
system is unable to access the current server’s image then it will use
the base image that server was built from. For example, if you have a
server running a CentOS 6.5 snapshot with changes you have created it
will attempt to use that snapshot. If that snapshot is no longer
available it will use the base CentOS 6.5 image.

Upon entering rescue mode, a temporary password will be issued to login
to the server. At this point you can access the file system to recover
or troubleshoot any issues. The exact process varies based on the
operating system.

You can exit rescue mode at any time, returning your VM to its original
state with any changes made. Rescue mode will be automatically exited
after 24 hours.

##### Reboot

This action performs a soft or hard reboot of the server.

##### Soft reboot

A soft reboot is a graceful shutdown and restart of the server’s
operating system.

##### Hard reboot

A hard reboot power cycles your server, which performs an immediate
shutdown and restart.

##### Console

This action opens a Java web terminal emulator window with a login
prompt to the server over a secure HTTPS connection. This allows access
to the server when access from SSH or RDP might be inhibited due to the
server’s configuration or an error state. It might be necessary to
install or update Java on the web browser used to access the console or
to switch web browsers to ensure proper operation. The console is a
backup means to access a server and should not be the primary method of
access.

##### Rename

This action changes the label for how a server is named in the Control
Panel and via the API. This does not actually change the hostname on the
server itself.

##### Delete

This action permanently deletes a server. Latent data is not recoverable
from the disk of a deleted server.

<span id="_Ref286036117" class="anchor"></span>

### <span id="_Ref286905916" class="anchor"><span id="_Toc286909247" class="anchor"></span></span>Cloud Images: reusable configurations for Cloud Servers

A virtual machine image (“image”, for short) is a single file that
contains a virtual disk that has a bootable operating system on it.
Images come in various formats. In the Rackspace Managed Cloud, we use
images in the Virtual Hard Disk (VHD) format. The VHD format was
developed by Microsoft and is used by the Microsoft Hyper-V and Citrix
XenServer hypervisors, among others.

#### Image properties

When we talk about images in the Rackspace Cloud, what we’re really
referring to is an *image record* with which the image data file (for
example, a VHD) is associated. An image record consists of a set of
*image properties* (also known as *image metadata*) that describes the
image.

Image properties have several functions:

-   They are used by the image owner to catalog the image. For example,
    public images provided by Rackspace have the
    **com.rackspace\_\_1\_\_release\_id** property which you can use to
    locate all available versions of a particular image. For images that
    you own, you may add your own cataloging properties so that you can
    efficiently search through your set of images.

-   They are used by the Compute API to determine whether a request to
    boot a server from a particular image/flavor combination makes
    sense. For example, if the **min\_ram** property of an image is 512,
    then the specified flavor must provide at least 512 MB of RAM or the
    boot request will be rejected.

-   They are used by the Compute Scheduler to locate a host for a
    server. For example, the **hypervisor\_version\_requires** property
    specifies what version of XenServer the image expects to find when
    it is booted.

-   They are used by the hypervisor during the process of booting a
    server from an image. For example, the **auto\_disk\_config**
    property indicates whether the hypervisor should expand the disk
    partition and filesystem found on the image to fit the server’s
    system disk.

-   They are used by Cloud Images in its handling of images. For
    example, if the **visibility** property indicates that an image is
    public, the image will be included in each user’s image list.

A set of image properties are maintained by Cloud Images itself. Users
(and in some cases, even system administrators) cannot modify these
properties. Among these properties are:

-   **checksum**: the MD5 sum of the image data file

-   **status**: the current state of the image. An image must be in
    **active** status in order to be used to boot a server.

-   **owner**: indicates who owns the image

-   **id**: a universally unique identifier (UUID) assigned to this
    image

#### Data immutability

An important aspect of how Cloud Images treats images is that *image
data is immutable*. Hence, once the image data has been uploaded and the
checksum and location are set, the image data *may not be modified*.
Thus you are guaranteed that whenever you boot a server from the image
with id da455637-9ff1-43e9-bb81-0f9e5498a913, you will always receive
the exact same set of bits (and hence, the exact same operating system
kernal and configuration) every single time.

This is an important thing to keep in mind if you plan to create your
own set of custom images. If you create an image and then discover, for
example, that it’s missing a security update so important that you don’t
want anyone to use the original image, you can’t simply swap out the
image data. Instead, you must delete the original image and create a new
one. The new image, of course, will be assigned a different UUID. Thus,
if you are writing scripts to use an image containing the SuperOS
operating system, it’s a good idea *not* to use the image UUID in your
script. Instead, you should use some custom image property to identify
an image as containing the SuperOS operating system, and then program
your script to use the filtering abilities of the Cloud Images API to
locate the image you want.

#### Virtualization modes: PV and PVHVM

You can choose between two virtualization modes to be used by the
hypervisor that runs your Cloud Server:

-   paravirtualized (PV), in which the guest operating system is aware
    of the virtual environment

-   hardware virtualized with paravirtualized drivers (PVHVM), in which
    the guest operating system includes paravirtualized drivers and
    works with hardware virtualization

In general, PVHVM offers better performance than PV, especially for disk
and network IO, but is not well supported in Linux operating systems
with a kernel version earlier than 2.6.36. The availability of PV and
PVHVM images in the Rackspace Cloud is determined by the effectiveness
of each virtualization mode for that particular operating system.

If both PV and PVHVM options are available for the operating system that
you choose to use, consider the following factors when choosing between
them:

##### Performance

-   Network and disk IO are faster with PVHVM images because QEMU
    emulation is bypassed.

-   PVHVM requires a bit more memory overhead than PV. If your
    application is memory intensive, or if it is optimized for PV Memory
    Management Units, PV might be a better choice.

-   If you are striving for performance optimization, test both options
    to determine which one performs better for your application.

##### File system

-   Ext3 is used for all PV Linux images.

-   Ext4 is used for all Arch, Fedora, Gentoo, and Ubuntu PVHVM images.

##### Boot loader

-   PV images boot via pygrub.

-   PVHVM images boot via the boot loader in the master boot record of
    the operating system.

##### Disk config

-   Automatic disk configuration can be used with PV images but fails
    with PVHVM images. The error message looks as follows: ERROR:
    Requested image \$UUID has automatic disk resize disabled. (HTTP
    400)

#### Base images lifecycle

To provide the best experience for our customers, we carefully maintain
the list of images displayed when building a new cloud server. This
means that older versions of an operating system may sometimes be
removed from the default list, usually shortly after a newer version is
released. Images that have been published are never deleted, so even if
they’re removed from the default list they will still be buildable via
image ID using the Cloud Servers API. Older images that have been
removed from the default list are no longer maintained and may not
contain the most recent patches or package updates.

#### Patching base images

Software patches are applied to base images as appropriate to each
operating system:

-   Windows images are usually updated once per month, consistently with
    Microsoft’s patch release cycle.

-   Linux images are updated on an as-needed basis which varies from
    distribution to distribution.

Regardless of which operating system they use, critical patches are
applied to base images as soon as possible even if the change falls
outside of our usual update schedule.

#### Default base image configurations

How we manage the default configuration for base images is different for
different kinds of accounts.

-   For Managed Infrastructure accounts, we keep the base configuration
    as close as we can to distribution defaults. Some changes are
    necessary in order for us to properly support the operating system
    in our environment. We try to keep these changes to a minimum so
    users know exactly what behavior to expect.

-   For Managed Operations accounts, post-build automation runs to
    configure the operating system according to Rackspace best
    practices.

-   For RackConnect accounts, default networking configurations are
    changed as needed.

#### Sharing images

Cloud Images can be created as snapshots of a Cloud Server. They can
also be imported using the Cloud Images Import feature.

No matter how you create a Cloud Image, you can share it from one
Rackspace Cloud account to another, on an on-demand basis. This can be
useful for many scenarios:

-   Share an image of a new server you have created or customized to a
    colleague for testing and comments.

-   If you have multiple cloud accounts at Rackspace, for example to
    support different internal organizations or company branches, you
    can create a single central image and then share it with other
    accounts so they don’t have to create one themselves.

An image producer is also called an image owner. An image owner can
share an image with one or more image consumers.

An image consumer is also called an image member.

A shared image is an image that an image owner has made available to one
or more image members.

#####  “1 to 1” sharing

When you share an image, what you are doing is creating a relationship
between you and one or more additional users that gives those users
rights to see and use the image. Those users become “members” of that
relationship.

This model is known as “1 to 1” sharing because, even though you can
share an image to multiple people, you are actually creating one
relationship for each user. For example, if Producer A shares an image
to Consumer A and Consumer B, the relationships that are created are:

-   Producer A –\> shared image –\> Consumer A

-   Producer A –\> shared image –\> Consumer B

This means that:

-   You can revoke the rights to the shared image from one consumer
    without affecting its availability to other users.

-   The image is available only to the specific consumer to whom you’ve
    shared it. It is not a “1 to many” sharing where you are able to
    share an image to ALL other Cloud users.

##### Handshaking

Sharing an image was designed with a “handshake” process model, to
ensure that users involved in a sharing request have both awareness and
control throughout.

![](media/image13.png)

1.  The image producer identifies the desired image, and the consumers
    to whom the image will be shared.

2.  The image producer issues one or more requests to add those
    consumers as “members” to the image.

3.  Each of the consumers can choose to “accept” or “reject” the image
    sharing request. This is known as their “member status”. The member
    status controls whether image appears in the consumer’s image list.

Image members can have any of the following statuses:

-   **accepted**: The consumer accepts the invitation to potentially use
    the offered image, and the image appears in the consumer’s image
    list. The producer knows that the consumer made an active decision
    about the image.

-   **rejected**: The consumer declines the invitation to potentially
    use the offered image, and the image does not appears in the
    consumer’s image list. The producer knows that the consumer made an
    active decision about the image. Note: The consumer can still use
    the image, but must know the image ID, since the image is not in the
    image list.

-   **pending**: The consumer neither accepts nor declines the
    invitation to potentially use the offered image, and may not have
    even noticed the offer. The producer might elect to send a reminder
    that the image is available, but this is outside the scope of the
    Cloud Images API. Note: The consumer can still use the image, but
    must know the image ID, since the image is not in the image list.

##### Considerations before sharing or using shared images

Although it is easy to share a Cloud Image, it is not always
appropriate. Consider carefully before creating an image-sharing
relationship.

###### Security & legal considerations

Before sharing an image to another user, consider whether your image
includes any confidential or other content you should not share with
other users. For example, removing any stored passwords, source code, or
personal information are all good practices before creating and sharing
an image.

You should also consider whether there is any content in the image that
could be considered to have legal implications once it is shared to
another user. Examples can be licensed software, any unintended malware
or suspicious software, or any copyright-infringing content.

If you believe an image has been shared to you in error, or with
malicious intent, please contact Rackspace at
[cloudimageshelp@rackspace.com](mailto:cloudimageshelp%40rackspace.com).

###### Creating Cloud Servers from shared images

Once an image is shared to a user, they are free to create Cloud Servers
from the shared image; they appear in the user’s image list, just like
any of their own saved snapshots. After a Cloud Server is created from a
shared image, any subsequent snapshots that are taken of these new Cloud
Servers will be available only to that user, not the user that
originally shared the image.

Any Cloud Servers or images created from the shared image will still be
available to the consumer, even if the shared image is revoked.

###### Image sharing and regions

Images can only be shared to consumers in the same Rackspace Cloud
region.

###### Costs incurred with shared images

Only the image producer is charged for the cost of the original shared
image (the cost to store the image in Cloud Files). Consumers of the
images do not incur a cost for either the sharing process, or using the
shared image until they:

-   create a Cloud Server from the shared image, at which point normal
    Cloud Server pricing applies

-   take an image of a Cloud Server created from the shared image, at
    which point the normal Cloud Files pricing to store the image
    applies

###### Exporting shared images

If a consumer has created a Cloud Server image/snapshot from a shared
image, they should consider the following concerns if they choose to
export that image:

-   The image should not contain software not intended to be distributed
    beyond the image producer and consumer.

-   The image will be subject to any limitations on image export that
    already exist within Rackspace (for example, Windows Server images
    may not be able to be exported).

###### API or CLI access

Sharing an image is accomplished using the Cloud Images API or OpenStack
command line tools. Support for Image Sharing in the Cloud Control Panel
will be released in the future.

##### Preparing to share an image

Before you can share an image to one (or more) users, you will need to
complete some preparatory steps:

1.  Create a snapshot of a Cloud Server, or import an image that you
    will be sharing.

2.  Note the UUID (also known as “image ID”) of the image that you will
    be sharing. The UUID can be gathered from the API or Cloud Control
    Panel.

3.  Gather the tenant ID(s) (also known as “DDI” or “customer number”)
    of the consumer(s) to whom you will be sharing. This is a numeric ID
    that the consumer can find in their Control Panel or using their
    API. Note: The target consumer must provide their tenant ID to you;
    you are not able to search, browse, or otherwise discover their
    unique ID.

##### Offering to share an image

Once the image producer has the proper information, the sharing process
is very straightforward.

1.  The image producer uses the API or tools to issue the image share
    request to one or more image consumers.

2.  The image consumer uses the API or tools to either accept or reject
    the image, determining whether it will be available in their image
    list (their “member status”).

The image producer repeats this process for each additional image, and
for each additional consumer that needs to be added as a member to each
image.

##### Removing members from a shared image

An image can have some or all of its members removed using the API or
tools. The image producer has complete control over this action, and is
the only one that can delete members from the image.

Any members that *rejected* the share request are technically still
members, even though they will not have visibility or access to the
image. The image producer can and should delete these members from the
image if they no longer have reason to be included.

##### Getting support for shared images

Rackspace supports the images we offer as base images.

In almost all cases, an image that is shared from a producer to
consumers is one that has been modified from a base Rackspace image or
is a custom image that has been imported.

This means that providing detailed support for modifications or
applications in the shared image may be beyond the scope of Rackspace
support (in either Managed Infrastructure or Managed Operations).
Rackspace will generally offer best-effort support to verify whether any
Cloud Servers created from the images have problems booting or other
issues, but detailed troubleshooting of any specific additional
functionality may be the responsibility of the image producer.

#### Importing and exporting images

The Rackspace Cloud proudly runs on OpenStack, open-source software that
can and does run in many data centers in addition to Rackspace data
centers. In addition to running on open-source software, our cloud is
open in the following ways:

-   You can export a virtual machine image that you own out of the
    Rackspace Cloud. You might want to do this, for example, if you’d
    like to store an image in a non-Rackspace location.

-   You can import a properly-prepared virtual machine image into the
    Rackspace Cloud. You might want to do this if you want to move a
    workload into the Rackspace Cloud from another cloud provider, or if
    you prefer to prepare your virtual machine images on your own
    hardware.

You can find more information concerning image import and export in the
[Cloud Images
FAQ](http://www.rackspace.com/knowledge_center/article/cloud-images-frequently-asked-questions).

##### Exporting an image

When you tell Rackspace Cloud Images to export one of your virtual
machine images, the service will retrieve the image from its Cloud
Images storage location, prepare the image for export, and place the
image in your personal Rackspace Cloud Files account. You can download
it from Cloud Files for whatever purpose you wanted to export your
image.

Not all images can be exported. Rackspace may have licensing agreements
with some providers of Rackspace public images that prohibit us from
exporting any images of servers created from these public images. For
example, Windows server images cannot be exported.

Additionally, you cannot export an image that you do not own. So, for
example, you cannot export a Rackspace public image or an image that has
been shared with you.

##### Importing an image

When you use Rackspace Cloud Images to import a virtual machine image,
Cloud Images stores your image data in a special location and creates an
image record so that your image can be used to boot servers in the
Rackspace Cloud. Thus, to import an image, you must do the following:

-   Upload your image data to your Cloud Files account

-   Create a Cloud Images import task

There are some restrictions on image import. An image must consist of a
single file in the VHD format. Additionally, it cannot have an actual
(or virtual) size greater than 40 GB. 40GB is the maximum size of a
Performance flavor system disk.

##### Export-import asymmetry

While you can export a virtual machine image that you own (subject to
licensing restrictions), you may not be able to import that image back
into the Rackspace public cloud. That’s because some of the standard
flavors have system disks that exceed 40 GB. 40GB is the maximum size of
a Performance flavor system disk.

#### Creating custom images from servers

The first time you boot a Cloud Server, you’ll probably use an image
supplied by Rackspace. We supply images of many different operating
systems, all configured to run optimally in the Rackspace Cloud.

Since the images supplied by Rackspace need to appeal to a wide range of
customers with varying use cases, you’ll probably find that there are
some packages your apps require that you have to install yourself and
you may have unique configuration needs. For example, you may prefer to
run httpd on port 8080 instead of its default port 80. If you only have
one server, this is not a big deal, but if you’re using the cloud,
there’s a good chance that your applications are the type that you may
need to scale horizontally by creating more servers of the same kind.

There are two general approaches you can take for this task:
“bootstrapping” or “baking”.

-   ***Bootstrapping***: Whenever you need a new server, use a Rackspace
    base image to boot your server and then use a configuration
    management tool such as Chef or Puppet to install the extra packages
    and make the appropriate configuration changes.

-   ***Baking***: Use a Rackspace base image to boot your first server.
    Then install your packages on the server, make the appropriate
    configuration changes, and when you’re sure that everything is set
    up properly, create an image of the server. Then when you need to
    scale horizontally, you use the image to boot the new servers, and
    each of them comes up with all your changes already baked in.

There are advantages and disadvantages to each of these approaches.
Which you pick really depends on your application and workflow needs.

-   With bootstrapping, your Cloud Server is likely to boot quickly;
    since so many users utilize the Rackspace base images, they tend to
    be cached close to most hypervisors, and download quickly. After the
    Cloud Server initializes, you need to run your configuration
    management tool to install the software and modify the server before
    it is ready for your application.

-   With baking, as soon as your Cloud Server initializes, everything is
    installed and configured, so your application should be ready to go.
    Since you’re using your own private virtual machine image, however,
    it’s unlikely that the image will be cached anywhere, and it will
    may longer to download your image from Cloud Images to the host
    machine where your server will be built.

It’s also possible to combine the two approaches. Many people use
bootstrapping to prepare and QE a server, and then after everything has
been verified they bake an image of that server to use for deployments.
One advantage to the combined approach is that you can benefit from
updates Rackspace makes to its base images. For example, when a base
image is updated to address a security vulnerability, you can use your
bootstrapping tools to prepare an updated image of your particular
application server.

##### On-demand images

When you use the Cloud Control Panel or the Cloud Servers API to create
an image of one of your Cloud Servers, you get a copy of your Cloud
Server’s system disk. The image does not include any server state stored
in memory, and for flavors containing more than one disk, it will not
include the data disk(s). Thus an on-demand image is not really a server
backup. It’s more of a template that you can use to stamp out other
Cloud Servers just like the one you're already using.

When you create an on-demand image of your server, you need to be sure
that any running applications have their states saved to disk before you
create the snapshot. Otherwise, these applications may not start
correctly when you boot a server from the image. The time such
applications should be quiesced is fairly brief and can be monitored by
observing your Cloud Server’s task state. See [Using Task States With
Server
Imaging](http://www.rackspace.com/knowledge_center/article/using-task-states-with-server-imaging)
in the Rackspace Knowledge Center for details.

##### Scheduled images

In addition to on-demand images, you have the ability to enable
scheduled images on any servers for which the service is appropriate.
The scheduled images service will automatically create a daily or weekly
image of the server. Remember that a virtual machine image is not really
a backup of a server, so whether scheduled images are an appropriate
solution for you depends entirely on your use case. See the [Scheduled
Images
FAQ](http://www.rackspace.com/knowledge_center/article/scheduled-images-faq)
in the Rackspace Knowledge Center for details.

Networking and security 
------------------------

Your Cloud Server configuration can include several kinds of networks,
as appropriate for your needs.

### <span id="_Ref286905815" class="anchor"><span id="_Ref286907820" class="anchor"><span id="_Toc286909249" class="anchor"></span></span></span>Cloud Networks: internal-use connections for Cloud Servers

Cloud Networks are user-defined L2 networks that are fully isolated,
single-tenant, and offer users a means to securely connect their
application servers.

Cloud Networks are provided at no charge.

Cloud Networks can be provisioned as either IPv4 or IPv6.

Cloud Networks are recommended for all inter-server communication. Even
though ServiceNet can also be used for server east-west (backend)
connectivity, ServiceNet is not recommended for that purpose since,
unlike Cloud Networks, ServiceNet is multi-tenant.

Up to 10 cloud networks are supported per region with 250 hosts/network.
Cloud Networks can be attached and detached from live servers, making it
possible to change the network while rebuilding Cloud Servers. Cloud
Networks also includes full support for broadcasting and multicasting
required for some clustering technologies.

Aggregate outbound bandwidth limits across all attached network
interfaces (PublicNet, ServiceNet, Cloud Networks) are shown here:

-   Performance1:

    -   Performance1-1: 200Mbps

    -   Performance1-2: 400Mbps

    -   Performance1-4: 800Mbps

    -   Performance1-8: 1,600Mbps

-   Performance2:

    -   Performance2-15: 1.250Mbps

    -   Performance2-30 2,500Mbps

    -   Performance2-60: 5,000Mbps

    -   Performance2-90: 7,500Mbps

    -   Performance2-120: 10,000Mbps

### <span id="_Ref286898889" class="anchor"><span id="_Toc286909250" class="anchor"></span></span>Working with networked Cloud Servers

As with physical servers, networked Cloud Servers are subject to
relevant limitations and requirements.

#### Network limits

Outbound PublicNet bandwidth is limited to 50% of the aggregate limit.

No such limits are applicable to ServiceNet or Cloud Networks.

Inbound PublicNet traffic is not limited.

Host networking on Cloud Servers is redundant, with bandwidth delivered
over two separate bonded interfaces, each able to carry 50% of the
aggregate limit.

Rackspace recommends using multiple Layer 4 connections to maximize
throughput.

#### Attaching or detaching networks from a server

You can attach or detach networks from a Cloud Server through
the [Rackspace Cloud Control Panel](https://mycloud.rackspace.com/) or
an API.

Attaching or detaching any single network from a live server results in
a full reset of networking on the server. This causes a brief disruption
in network connectivity on all network interfaces on the server and
should be used with caution.

For OnMetal servers, attaching and detaching networks is not supported.

#### Building servers without PublicNet or ServiceNet

If a server is built without PublicNet or ServiceNet, it cannot access
certain Rackspace products and services.

As shown in the figure below, PublicNet and ServiceNet are essential to
a fully-functional cloud configuration. PublicNet provides a Cloud
Server with access to the Web as well as Cloud Monitoring, Cloud Backup,
Managed Cloud Support, and operating system updates. ServiceNet provides
a Cloud Server with access to Cloud Databases, Cloud Load Balancers,
Cloud Files, Cloud Backup, RackConnect, and Windows activation.

![](media/image14.png)

#### Adding IPv4 addresses to Cloud Servers

Rackspace offers the ability to add IPv4 addresses to Cloud Servers for
a fee.

Due to the global shortage of IPv4 address space, Rackspace only offers
additional IPv4 addresses for the following purposes:

-   SSL (Secure Sockets Layer) on Cloud Servers

-   NAT (Network Address Translation) on a Brocade Vyatta vRouter

If you wish to obtain an additional IPv4 address for your server, please
open a ticket through the Support section of the [Rackspace Cloud
Control Panel](https://mycloud.rackspace.com/) to get policy details and
request approval.

After you are approved for an additional IPv4 address to support SSL on
a Cloud Server, we will ask you to provide the following information:

-   The name of the server for which you would like to add the IP
    address.

-   Permission to restart the network service so that Rackspace Support
    can configure the IP address. We may also ask you to indicate an
    acceptable maintenance window during which we can perform the
    change.

-   The SSL certificate. The certificate must have been signed by a
    valid Certificate Authority; self-signed certificates are not
    accepted.

After you are approved for an additional IPv4 address to support NAT on
a Brocade Vyatta Router, we will ask you to provide the following
information:

-   Confirmation that you intend to use the additional IPV4 address for
    the purpose of NAT.

-   Permission to restart the network service so that Rackspace Support
    can configure the IP address. We may also ask you to indicate an
    acceptable maintenance window during which we can perform the
    change.

We cannot allocate more than 4 additional IPv4 addresses to a single
Cloud Server or to a Brocade Vyatta vRouter. This gives each Cloud
Server or Brocade Vyatta vRouter a maximum capacity of five (5) IPv4
addresses, including the originally-assigned public IP address.

### Networking considerations for OnMetal servers

OnMetal servers are provisioned with redundant 10 GigE connections. This
enables them to run high-bandwidth applications without data throughput
issues.

### Networking considerations for RackConnect

RackConnect^®^ refers to the technology (F5 Big-IP Load Balancer, Cisco
ASA firewall, Private Network) used to connect the cloud and Managed
network segments. In a hybrid enterprise configuration such as the one
shown below, RackConnect^®^ enables cloud-based and physical resources
to cooperate behind the same load balancers and firewalls.

![](media/image15.jpg)

### PublicNet in the cloud

Rackspace PublicNet connects cloud infrastructure components (Cloud
Servers, Cloud Load Balancers, network appliances) to the internet.
PublicNet is optimized for north-south traffic (traffic flowing to and
from the internet). It follows a direct addressing model, so that all
Public IP addresses are directly configured on the servers without being
Network Address Translated (NAT’ed).

PublicNet is dual-stacked for IPv4 and IPv6. When you create a server
with PublicNet, your server receives an IPv4 and an IPv6 address by
default.

### ServiceNet in the cloud

ServiceNet is an internal, IPv4-only multi-tenant network within each
Rackspace Cloud region. ServiceNet is optimized to carry east-west
traffic. It provides servers access to regional services such as Cloud
Files, Cloud Load Balancers, Cloud Databases, and Cloud Backup at no
cost.

You can configure a Cloud Server without ServiceNet, but Rackspace
recommends that all servers be connected to ServiceNet so that they can
access the aforementioned services.

ServiceNet is required for Windows Cloud Server activation.

The networks 10.176.0.0/12 and 10.208.0.0/12 are reserved for
ServiceNet. Any servers that have ServiceNet connectivity will be
provisioned with an IP address from one of these networks.

<span id="_Ref286035930" class="anchor"><span id="_Ref286035961"
class="anchor"></span></span>

Storage and backups
-------------------

When you create a Cloud Server, storage of several kinds is allocated to
that server based on the choices you make.

### System and data disks for Cloud Servers

Different flavors of Cloud Servers are allocated different sizes and
numbers of system and data disks.

To see what disk configuration is associated with each flavor, use the
Cloud Control Panel to display the options available to you when you
create a server.

For example, compare the disk configuration offered for a Cloud Server
with 60GB RAM in two different flavor classes:

-   In the *I/O* flavor class, the configuration for this Cloud Server
    includes 40 GB system disk and 600 GB data disk (addressable as two
    disks).

-   In the *Compute* flavor class, the configuration for this Cloud
    Server includes 50 GB system disk and no data disk.

#### System disk

The system disk, also called “boot disk”, is the first disk the server
will attempt to access and boot from, much like the first physical hard
drive plugged into a physical computer. Operating systems are installed
on this disk by default. Data can be stored on a system disk, although
it may have less capacity than any attached data disks.

**Note**

To make a backup copy of a *system* disk, use Cloud Images to create a
bootable backup.

#### Data disks

Data disk space is in addition to the system disk. Some Cloud Server
flavors do not have data disks assigned to them. If your Cloud Server
has a data disk, it is available to use for your application data,
caching, or other purposes.

Data disks are provided as empty or raw disks in some cases, to allow
you maximum flexibility in how you use them. Before you can use a data
disk, you may need to format it, partition it, or group it into a
software RAID group.

To prepare a data disk for use on a Cloud Server, follow the steps
appropriate for that Cloud Server’s the operating system:

-   For Linux,
    see <http://www.rackspace.com/knowledge_center/article/preparing-data-disks-on-linux-cloud-servers>.

-   For Windows,
    see <http://www.rackspace.com/knowledge_center/article/preparing-data-disks-on-windows-cloud-servers>.

**Note**

To make a backup copy of a *data* disk, use:

-   Cloud Backup for incremental backups, such as for disaster recovery

-   Cloud Block Storage for portable backups, such as for relocation to
    > new servers

### Local storage for Cloud Servers

Cloud Servers are generally created with a given amount of local storage
available to them in the form of one or more virtual hard disks. To best
utilize this local storage, you should understand the different types of
storage that are available.

#### Local storage technologies & terminology

The virtual hard disks allocated to a Cloud Server are backed by one of
several different physical technologies, depending upon how you choose
to configure your Cloud Server. Each storage technology has specific
performance and cost characteristics.

Here is a high-level comparison of the technologies:

  **Server Type**                   **Speed**   **Cost (relative)**   **IOPS (maximum)**
  --------------------------------- ----------- --------------------- --------------------
  SATA (Standard Cloud Servers)     Average     Lowest                ??
  SSD (Performance Cloud Servers)   Fast        Medium                ??
  PCI (OnMetal)                     Fastest     Highest               ??

#### Measuring local storage performance - IOPS

There are many ways to capture the performance metrics of storage,
including the common measurement “IOPS”. IOPS stands for Input/Output
Operations per Second, and captures how many operations per second the
storage can handle. (An operation is typically a read or write of data.)

A number of factors can cause the effective measured IOPS capability of
a storage medium to fluctuate, including system load, background
operations, or traffic from other virtual machines residing on the same
physical disks. Because of this, we list the IOPS capabilities of each
local storage option as an “up-to” number: i.e. the highest possible
IOPS that the device can process. This gives a picture of the
performance characteristics, but it is important to note that, as
mentioned, many factors can affect the IOPS rate during operation.

#### Local storage types associated with Cloud Server flavors

Choosing a flavor class for your Cloud Server also means choosing what
kind of local storage is available to that Cloud Server.

-   In Compute and Memory flavor classes, storage is entirely backed by
    Cloud Block Storage.

-   In I/O and General Purpose flavor classes, storage is RAID 10 SSD.

-   In Standard flavor classes, storage is RAID 10 SATA hard disk
    drives.

##### SATA local storage

Also known as “spinning disk”, Serial Advanced Technology Attachment
(SATA) are the traditional hard drives with physical platters with which
most people are familiar. Due to efficiencies in engineering and
manufacturing over time, they can provide large capacities at relatively
low prices. However, due to the physical spinning platters and moving
write heads of SATA disks, they are slower than newer technologies like
SSD in many situations.

##### SSD local storage

SSD stands for Solid State Disk. Instead of the platters and write heads
of SATA, SSD uses persistent RAM technology to store data. Because SSD
has no moving parts, locating and reading any given bit of data from the
disk is extremely fast. This speed comes at a cost, literally, as SSD
components are more expensive and thus are priced higher relative to
SATA/spinning disks.

#### Local storage types associated with OnMetal flavors

OnMetal Cloud Servers are backed by storage that complies with the
Peripheral Component Interconnect (PCI) local bus standard.

OnMetal Cloud Servers offer the benefits of two kinds of configuration:

-   the elasticity of cloud computing

<!-- -->

-   the consistent performance of colocated hosting

When you create a Cloud Server, if you make it an OnMetal Cloud Server,
you can choose one of three flavor classes designed to support specific
workloads:

-   OnMetal I/O, optimized for databases

-   OnMetal Memory, optimized for caching

-   OnMetal Compute, optimized for CPU-intensive workloads

Every OnMetal flavor class provides 32GB for system disk. The OnMetal
I/O flavor class also provides Dual 1.6 TB PCIe flash cards for data
disk.

You can learn more about OnMetal in the Cloud Control Panel and at

-   <http://www.rackspace.com/cloud/servers/onmetal/>

-   <http://www.rackspace.com/blog/onmetal-the-right-way-to-scale/>

-   <http://www.rackspace.com/knowledge_center/article/what-is-new-with-onmetal-cloud-servers>

-   <http://www.rackspace.com/knowledge_center/article/creating-onmetal-cloud-servers>

#### Protecting local storage

The virtual storage presented to your Cloud Server is backed by physical
hardware in RAID 10 configurations. RAID 10 means that multiple physical
disks in the same physical host would have to fail before there would be
a chance of data loss on your Cloud Server. Extensive hardware failure
of this nature is extremely unlikely, especially within the protective
environment of Rackspace data centers, but you may still be at risk for
data loss caused by human errors or human malice.

Rackspace **strongly recommends** that you use one or more of the
methods below to create and manage backup copies of your system and data
disks, providing an extra layer of protection and recoverability for
your Cloud Servers.

##### Backup method: snapshots

Snapshots (also known as “saved images” or “server images”) can be
created using the API or Control Panel, and will save a complete copy of
your system disk. The image will be saved in your account and you will
be able to build a new Cloud Server from the image should the need
arise.

**Data disks are not captured when creating snapshots**. Only the system
disk is captured. You should use additional forms of backup if your data
disks hold critical data that must be protected.

##### Backup method: Cloud Backup

Cloud Backup is a file-based backup application that lets you choose
which files and folders to backup from your Cloud Server. If you have
created a backup copy of your data, you can choose to restore all your
folders and files from the backup, or you can restore individual files
or folders from a given date, or restore to an entirely different Cloud
Server. For more about Cloud Backup, begin at
<http://www.rackspace.com/knowledge_center/article/rackspace-cloud-backup-overview>.

##### Backup method: Cloud Block Storage

You can use Cloud Block Storage to create and manage disk images that
are portable among your Cloud Servers. Cloud Block storage is part of
our core infrastructure; learn more about it at Cloud Block Storage:
persistent storage for Cloud Servers.

##### Backup methods: custom

You can establish a custom backup process using a utility such as
[rsync](https://rsync.samba.org/), an open-source utility that provides
fast incremental file transfer.

Storage-related offerings from Rackspace partners are listed at
<https://marketplace.rackspace.com/>. You may find one or more of these
that directly addresses your specific needs.

### <span id="_Ref286046972" class="anchor"><span id="_Ref286853813" class="anchor"><span id="_Toc286909258" class="anchor"></span></span></span>Cloud Block Storage: persistent storage for Cloud Servers

Cloud Block Storage (CBS) provides persistent block-level storage
volumes for use with Rackspace Standard and Performance Cloud Servers.
CBS allows customers to scale their storage independently of their
compute resources. Using CBS, you can add disk space to your Cloud
Servers by attaching storage volumes.

Cloud Block Storage offers volumes in two flavors:

-   Standard (spinning hard disk)

-   High-performance (SSD)

Standard volumes are suitable for customers who need traditional
high-capacity storage at a low price point. SSD volumes are suitable for
customers who intend to run databases or other highly-transactional or
high-I/O applications in the cloud.

Cloud Block Storage is based on OpenStack Cinder and leverages
open-source software and commodity hardware components to provide a
low-cost alternative to traditional third-party SAN (storage area
network) vendors. The underlying hardware consists of individual storage
nodes which provide either standard or SSD disks in a protected RAID10
configuration. The distributed storage node system of CBS makes it
horizontally scalable and free from monolithic failure scenarios.

Cloud Block Storage volumes can be provisioned in 1 GB increments,
ranging from 100 GB to 1 TB in size. You can attach up to 10 CBS volumes
per Cloud Server. Volumes are exposed to the hypervisor via iSCSI over a
logical network and are presented to Cloud Servers as virtual devices
(local disks). After a volume is attached to a Cloud Server, you must
prepare the volume for use by partitioning, formatting, and mounting it
through the Cloud Server operating system.

Most Cloud Servers can boot from a network-attached Cloud Block Storage
volume. You can create a bootable CBS volume and launch a server
instance from that volume. Booting from a CBS volume enables disk-less
servers, new server configurations such as high RAM/low storage, and
staging of common server images in CBS.

**Note**

For instructions on using CBS boot-from-volume, see
<http://www.rackspace.com/knowledge_center/article/boot-a-server-from-a-cloud-block-storage-volume>.

The Rackspace Knowledge Center provides many more details about Cloud
Block Storage. Begin exploring
at <http://www.rackspace.com/knowledge_center/product-page/cloud-block-storage>.

#### Software RAID for CBS

A redundant array of independent disks (RAID) enables expansion of
storage capacity by combining many small disks rather than few large
disks. RAID is generally not necessary for baseline performance and
availability, but it may provide advantages in configurations that
require extreme protection of in-flight data.

RAID can be implemented by hardware, software, or a hybrid of both.
Software RAID uses a server’s operating system to virtualize and manage
the RAID array. With Cloud Servers and Cloud Block Storage, you can
create and use a cloud-based software RAID array.

RAID arrays can be configured in several ways, each prioritizing
different features. RAID levels 0, 1, and 10 are widely used and are
summarized in the table below. Other RAID levels exist and may be
appropriate in specialized circumstances.

  **Features**                   **RAID 0 (striping)**   **RAID 1 (mirroring)**   **RAID 10 (mirroring + striping)**
  ------------------------------ ----------------------- ------------------------ ------------------------------------
  Minimum drives                 2                       2                        4
  Data protection                High                    High                     High
  Read performance               High                    High                     High
  Write performance              High                    Medium                   Medium
  Read performance (degraded)    None                    Medium                   High
  Write performance (degraded)   None                    High                     High
  Capacity utilization           100%                    50%                      50%
  Typical applications           transitory data         transaction databases    application servers

Cloud Block Storage back-end storage volumes use RAID level 10.

##### Software RAID for Linux

To learn how to set up software RAID on a cloud server running Linux,
read
<http://www.rackspace.com/knowledge_center/article/configuring-a-software-raid-on-a-linux-general-purpose-cloud-server>.

##### Software RAID for Windows

Windows tools for RAID have different names in different versions of
Windows.

Windows Server 2012 named its RAID capability “Storage Spaces”. You can
read about Storage Spaces
at <http://technet.microsoft.com/en-us/library/hh831739.aspx>.

Windows Server 2008 provides two ways to interact with RAID devices:

-   GUI via Diskmgmt.msc

-   CLI via Diskpart.exe

You can read about both Diskmgmt and Diskpart
at <http://msdn.microsoft.com/en-us/library/dd163558.aspx>.

#### Actions for Cloud Block Storage

You can use Cloud Block Storage to perform the following actions, via
either the Rackspace Control Panel or the Cloud Block Storage API:

##### ***Create a volume ***

Instructs the Cinder API to provision a volume on a CBS storage node. As
part of the volume creation call, you can specify

-   volume name

-   description

-   storage type (SATA or SSD)

-   volume size

Immediately after a volume is created, it cannot have any data written
to it. To make the volume available for further operations, attach it to
a Cloud Server.

##### ***Attach a volume to a Cloud Server ***

Instructs the Nova API to create an iSCSI connection between the storage
node on which the CBS volume resides and the hypervisor of the Cloud
Server specified in the attachment call.

After attaching the volume to a Cloud Server, you must partition,
format, and mount it prior to use. A volume can only be attached to a
Cloud Server that resides in the same region as the volume.

##### ***Detach a volume from a Cloud Server***

Instructs the Nova API to

-   release the iSCSI connection between the CBS storage node and the
    Cloud Server hypervisor

-   logically remove the volume as a usable disk for the Cloud Server

The detach call can succeed only if the volume is

-   unmounted

-   not in use by the host operating system

Detaching a volume does not affect data on the volume. User data stored
on Cloud Block Storage volumes is persistent and remains on the volume
even after the volume has been detached from the server.

##### ***Create a snapshot of a volume ***

Instructs the Linux Logical Volume Manager (LVM) Copy on Write (CoW)
mechanism to create consistent point in time snapshots of CBS volumes.

Snapshots are stored redundantly (3 copies) as objects in a backend
master Cloud Files account. Snapshots utilize data deduplication at the
volume level, so that only the data blocks that have changed since the
last snapshot are uploaded the next time the volume snapshot is taken.

Although not required, it is recommended that a volume be detached prior
to snapshot creation to avoid losing any in-flight data while the
snapshot is being created.

Creating a snapshot of a CBS volume is a two-step process:

1.  Create the LVM snapshot on the local storage node.

2.  Upload that snapshot to Cloud Files.

After you receive an HTTP 200 status from the snapshot create call, you
can safely reattach the volume and continue normal operation. It is not
necessary to keep the volume detached while the snapshot is being
uploaded to Cloud Files.

##### ***Create a volume from a snapshot***

New volumes can be created using existing snapshots as the source data.
Upon creation of a volume from a snapshot, you can switch the storage
type (SATA or SSD) and increase the volume size. If you increase the
volume size, you must also resize the Cloud Server filesystem (if
supported).

Volumes can only be created from snapshots that reside in the same
region as the volume.

##### ***Delete a snapshot of a volume***

Deleting a snapshot of a volume removes the objects associated with that
snapshot from Cloud Files.

This action is unrecoverable; a snapshot cannot be un-deleted.

##### ***Clone a volume***

Volume cloning enables you to create a new CBS volume using an existing
volume as the source data. While similar to volume snapshotting in some
aspects since both utilize LVM CoW, volume cloning removes Cloud Files
as the intermediary and copies volumes directly between storage nodes.
This provides the ability make faster copies of volumes. Additionally,
clones are attachable volumes and thus are immediately usable upon
creation. Clones differ from snapshots in this way, since a snapshot
must be restored to a volume before it can be attached to a Cloud Server
for use.

##### ***Delete a volume***

Instructs the Cinder API to deprovision a volume and delete the
resulting data from the backend storage node. After a volume has been
deleted, the volume receives a single-pass wipe with zeros before the
blocks are returned to the storage pool and made available for other
customers to use.

A volume cannot be deleted if it is currently attached to a Cloud Server
or has a dependent snapshot.

<span id="_Ref286853256" class="anchor"><span id="_Toc286909259" class="anchor"></span></span>Preparing for productivity
========================================================================================================================

<span id="_Ref286035992" class="anchor"></span>Before you begin
performing useful work on a Cloud Server or any server, your first
activities on that Cloud Server should make sure it is secure, running
necessary software, and regularly backed up. These are good practices in
or out of the cloud. Because you probably chose to use cloud computing
to deal with a rapidly-changing workload, and because billing for cloud
services is usage-based, it's especially important for you to begin two
additional good practices now to prepare you to recognize and respond to
usage peaks: establish a monitoring protocol to alert you to unusual
events; establish auto scaling policies to enable your configuration to
grow instantly.

Tightening security
-------------------

Every time you create a server, whether in the cloud or in your data
center, begin by configuring it to disable abuse and enable your
legitimate work. You may have to do some research to identify the
specific steps required to secure your configuration, but the steps
should be similar to those shown in

<http://www.rackspace.com/knowledge_center/article/basic-cloud-server-security>,
which demonstrates the process of securing a Cloud Server running
Ubuntu. For that Cloud Server, the steps are:

-   Edit the SSH known\_hosts file and remove entries that point to your
    Cloud Server's IP address.

-   Change your root password.

-   Add an admin user.

-   Give the admin user sudo privileges.

-   Establish a public/private key.

-   Set permissions for the key.

-   Disable unused ports.

-   Establish a firewall.

-   Set rules for the firewall.

-   Create a script to active the firewall after every restart.

Similar steps for securing Cloud Servers running Debian-based and RedHat
Package Manager (RPM) -based operating systems are described at
<https://launch.rackspace.com/guides/securing-server>.

Because security configuration can be time-consuming, it's a good idea
to save a copy of a clean, securely-configured Cloud Server that works
well for your purpose. You can use

#### Additional information

-   open-source roots: OpenStack Neutron

-   product overview: http://www.rackspace.com/cloud/networks

-   Cloud Networks: internal-use connections for Cloud Servers

Cloud Images to maintain a consistent starting point for future Cloud
Servers you create.

Security-related offerings from Rackspace partners are listed at
[https://marketplace.rackspace.com/](https://marketplace.rackspace.com/home#!category/41).
You may find one or more of these that directly addresses your specific
needs.

Installing a software stack
---------------------------

When you create a Cloud Server, unless you begin from an existing

#### Additional information

-   open-source roots: OpenStack Neutron

-   product overview: http://www.rackspace.com/cloud/networks

-   Cloud Networks: internal-use connections for Cloud Servers

Cloud Images configuration, only an operating system is installed. You
can then install any additional software that is compatible with the
Cloud Server's configuration.

You can install software manually, following the software provider's
instructions. Before you can run some software, you'll have to install a
set of enabling software; for example, if you want to publish a blog
using the WordPress content management system, you'll have to provide
WordPress with a Linux+Apache+MySQL+PHP environment (LAMP stack). To see
this multi-step process, watch the videos at
<https://launch.rackspace.com/guides/wordpress>.

For many popular software packages and their enabling stacks, Rackspace
offers an easier way. When you create a Cloud Server, you can choose to
install specific software in addition to the operating system. To do
that through the Cloud Control Panel, choose "Create Stack" rather than
"Create Server", then choose a template describing the software you want
to install. We frequently expand the list of templates; as of February
19, 2015, these templates are available:

• Ansible Tower

• ASP .Net

• Cassandra

• Chef Server

• Django

• DNN

• Docker

• Drone.io

• Drupal

• Elasticsearch

• Ghost

• GitLab

• Graphite

• IPython Notebook

• JabbR

• Jenkins

• LAMP

• Magento

• memcached

• Minecraft

• MongoDB

• MySQL

• Node.js

• ownCloud

• PHP

• Rails

• Redis

• SaltStack

• StrongLoop

• Umbraco

• Vesta

• WebPageTest

• WordPress

If you've written your own automation to create Cloud Servers, you can
use the Cloud Orchestration API to create a server from one of our
templates. You can also use the API to create your own templates and
then use one of your own templates to create your own Cloud Servers. You
can learn about the Cloud Orchestration API at
<http://docs.rackspace.com/>.

Because installing and customizing software can be time-consuming, it's
a good idea to save a copy of a Cloud Server that already has the
software you need, configured just the way you like it. You can use

#### Additional information

-   open-source roots: OpenStack Neutron

-   product overview: http://www.rackspace.com/cloud/networks

-   Cloud Networks: internal-use connections for Cloud Servers

Cloud Images to maintain a consistent starting point for future Cloud
Servers you create.

Establishing backups
--------------------

Rackspace data centers are secure and reliable, but you may still find
reasons to restore your data or your operating system to an earlier
time.

Use

#### Additional information

-   open-source roots: OpenStack Neutron

-   product overview: http://www.rackspace.com/cloud/networks

-   Cloud Networks: internal-use connections for Cloud Servers

<!-- -->

-   Cloud Images to be sure you can quickly create a new Cloud Server
    configured just like this one.

-   Use Cloud Backup to create incremental backups of a single Cloud
    Server

-   Use Cloud Block Storage to create data on a portable drive image,
    moveable from one Cloud Server to another.

For best practices regarding Cloud Backup and Cloud Block Storage, see
<http://www.rackspace.com/knowledge_center/article/best-practices-for-backing-up-your-data-cloud-block-storage-versus-cloud-backup>.

Observing activity
------------------

The Rackspace managed cloud infrastructure is meant to operate smoothly,
handling workload peaks with no human intervention. When unexpected
events happen, part of ensuring continued smooth operation is to make
sure a responsible human knows what's going on and can decide whether to
get involved. Before any surprises can happen, set yourself up for
success by using Cloud Monitoring to identify what events you want to
know about and how you want to be told.

If you are using Cloud Databases or are signed up for the Managed
Infrastructure service level, some Cloud Monitoring is already in place
for you. To investigate other options, start at
<http://www.rackspace.com/cloud/monitoring/resources/>.

Automating growth 
------------------

The cloud gives you room to grow. Before growth surprises you, you can
establish some policies for handling it, using Auto Scale to add new
Cloud Servers when they're needed. Auto scaling policies are easy to
change as you become more familiar with the peaks and patterns in your
workload.

Auto Scale relies on Cloud Monitoring and Cloud Load Balancers. To learn
how to use Auto Scale through the Cloud Control Panel or the Cloud
Monitoring API, start at
<http://www.rackspace.com/knowledge_center/article/rackspace-auto-scale-overview>.

<span id="_Ref285789600" class="anchor"><span id="_Toc286909265" class="anchor"></span></span>Succeeding in the managed cloud
=============================================================================================================================

Creating a Cloud Servers configuration and equipping it with appropriate
security, backup, application software, monitoring, and auto scaling can
be a one-time experience, if you like what you build the first time and
want to stick with it.

Beyond the setup process, you should expect to interact with Rackspace,
probably by logging into your [Cloud Control
Panel](https://mycloud.rackspace.com/), to maintain your contact
information, to assign specific roles to specific users, to see or
change your billing options, and to enable services in addition to the
core infrastructure. To learn about some of the the activities you may
need to perform, start at
<http://www.rackspace.com/knowledge_center/getting-started/cloud-servers>.

Managing your Rackspace account
-------------------------------

When you log into your [Cloud Control
Panel](https://mycloud.rackspace.com/), you can examine and change your
managed cloud configuration. For example, you can create a Cloud Server
or create a block storage volume. You can also examine and change your
account itself in several areas:

-   **Billing and Payments** gives you access to your current balance,
    billing history, billing address, and credit card information.

-   **Usage Overview** shows you today's usage-based billing for the
    current billing cycle, service by service. For Cloud Servers, you
    can see separate subtotals for hourly usage, image storage, and
    outgoing bandwidth.

-   **Account Settings** lets you change the account password, establish
    a security question, enable two-factor authentication, reset your
    API key, and maintain your contact information.

-   **User Management** lets you define users of your account and give
    them specific access, so that some can have full access to the
    account and some can have per-product limitations.

-   **Resource Limits** compares current activity to the limits
    established for your account and provides a method of requesting an
    increase of those limits.

-   **Support Tickets** shows all the open and closed tickets associated
    with your account and provides a method of creating a new ticket.

-   **Upgrade Service Level** identifies the support service level
    currently in effect for your account, compares it to other available
    service levels, and provides a method of requesting more information
    prior to making a change.

### Managing role-based access to services

Using role-based access control
([RBAC](http://www.rackspace.com/knowledge_center/article/overview-role-based-access-control-rbac)),
you can divide responsibilities among members of your team, so for
example you can enable a database administrator to schedule database
backups and enable a network administrator to expand a load balancing
group. The roles that make sense for your team are likely to change as
your workload grows, your team grows, and you add more services to your
configuration. You can see suggested role configurations at
<http://www.rackspace.com/knowledge_center/article/managing-role-based-access-control-rbac>.

### Managing expenses

Enforcing limits on some activities makes it easier to control costs.
Because you pay for only what you use in the Rackspace managed cloud,
limits mean you won’t be surprised by a sudden spike in billable
activity. Limits can also protect you from workloads beyond the capacity
of your configuration.

Limits on your account’s activity are initially set by Rackspace. You
can change some limits yourself to suit your workload; to change other
limits, contact Rackspace.

#### Absolute limits

Absolute limits control the total number of the limited item that the
user can possess simultaneously.

For example, an absolute limit controls the amount of RAM that can be
assigned in a Cloud Servers configuration.

#### Rate limits

Rate limits control the frequency at which the user can issue specific
requests. Rate limits are reset after a certain amount of time passes.

For example, a rate limit controls the number of GET requests that can
be processed during a one-minute period.

#### Limits for specific services

This table shows some examples of limits, with links to API
documentation for more examples and complete details.

  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Service**           **Absolute limit example**                                                                                          **Rate limit example**
                                                                                                                                            
                        > **(click to see more)**                                                                                           > **(click to see more)**
  --------------------- ------------------------------------------------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------
  Cloud Block Storage   [10 TB in config](http://docs.rackspace.com/cbs/api/v1.0/cbs-devguide/content/Absolute_Limits-d1e1397.html)         no limits

  Cloud Servers         [100 servers in config](http://docs.rackspace.com/servers/api/v2/cs-devguide/content/Absolute_Limits-d1e994.html)   [100 POSTs per minute](http://docs.rackspace.com/servers/api/v2/cs-devguide/content/Rate_Limits-d1e862.html)

  Cloud Images          no limits                                                                                                           no limits

  Cloud Networks        no limits                                                                                                           no limits
  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

The services mentioned here are not the only ones with absolute limits
or rate limits. Some services have no limits. We publish the limits
relevant to any service in that service’s API documentation. You can
find those details by going to <http://docs.rackspace.com/> and
searching for “limits”.

You can also avoid surprises in your usage-based billing with the help
of several tools:

-   In the [Cloud Control Panel](https://mycloud.rackspace.com/), check
    current usage frequently.

-   Combine Cloud Monitoring and [Cloud
    Intelligence](https://intelligence.rackspace.com/) to help you
    recognize extreme usage peaks.

-   Use Auto Scale to increase resources only when needed.

### Adding services

x

Getting support
---------------

x

support.rackspace.com

status.rackspace.com

The Rackspace Community, <https://community.rackspace.com/>

documentation primarily focused on the Control Panel,
<http://www.rackspace.com/knowledge_center/>

documentation primarily focused on software developer using Software
Development Kits, <https://developer.rackspace.com/sdks/>, and APIs,
<http://docs.rackspace.com/>

Support Rackers

Follow links from <http://www.rackspace.com/> to contact support by
telephone or to open a live chat session.

Depending on what support tier you chose when creating your account, you
may also have direct access to a specific account support team.

Exploring more of the managed cloud
-----------------------------------

x

### Best practices

As you learn about the many options available to you, remember these as
tried-and-true best practices:

-   Sending a high volume of email from your Cloud Server can downgrade
    its IP reputation; use Mailgun instead.

-   Use config drive and cloud-init to bootstrap.

-   Use base images rather than snapshots for build-time performance.

-   Use SSH keys rather than passwords for Linux.

-   Use ServiceNet for Cloud Files and Cloud Databases; use Cloud
    Networks for server to server communication.

-   For Cloud Networks, use RFC 1918 less the two ServiceNet blocks.

-   Recommendations for image use:

-   Use UUID for complete consistency

    -   Use ??? to get latest and greatest of same minor version (CentOS
        5.1)

    -   Use ??? to get latest and greatest of same major version (CentOS
        5.x)

    -   Use ??? to get latest and greatest of same OS (latest CentOS)

### Keeping up with change

Rackspace is growing and we frequently announce new features, new
products, new prices, and other important changes. Here are two good
ways to keep up with the news:

-   Watch for email sent from Rackspace to the email contact associated
    with your Rackspace account.

-   Read Rackspace blogs at <https://www.rackspace.com/blog/> and
    <https://developer.rackspace.com/blog/>.

-   Monitor development of your favorite ideas at
    <https://feedback.rackspace.com/>.

-   Follow the Rackspace twitter feed at
    <https://twitter.com/rackspace>.

<span id="_Ref285974991" class="anchor"><span id="_Toc286909274" class="anchor"></span></span>Terminology
---------------------------------------------------------------------------------------------------------

xxxxxxxx

*section may not be necessary*
