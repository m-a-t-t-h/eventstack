# EventStack

---

**A project by Matt Hoskison**

> _**"Growing as a programmer is making an escalating series of increasingly sophisticated mistakes until it's called a
distributed system."**_
>
> _Joachim Viide_ [https://jviide.iki.fi](https://jviide.iki.fi)
>
>  [https://bsky.app/profile/jviide.iki.fi/post/3n27l3mouxc2p](Bluesky)

So here's my contribution to the pantheon of increasingly sophisticated mistakes: a suite of Linux system management
and web application deployment and hosting tools architected as a distributed system,
written almost entirely in PHP/Laravel - with a dash of bash for seasoning, Inertia/Vue3 for flavouring
and Ansible, Docker and RabbitMQ as fundamental ingredients. Think Laravel Cloud, but it's not that at all.


EventStack is in active early development towards a PoC scheduled for early 2027.
In the meantime, most repos are marked as private whilst development happens apace.

## Component repos ##

* [eventstack](#eventstack)
* [eventstack-ansible](#eventstack-ansible)
* [eventstack-bridge-phonetrack](###eventstack-bridge-phonetrack)  
* [eventstack-bridge-websocketbroadcast](###eventstack-bridge-websocketbroadcast)  
* [eventstack-common](###eventstack-common)  
* [eventstack-feed-bsky](###eventstack-feed-bsky)  
* [eventstack-feed-github](###eventstack-feed-github)  
* [eventstack-feed-imap](###eventstack-feed-imap)  
* [eventstack-feed-zabbix](###eventstack-feed-zabbix) 
* [eventstack-frontend](###eventstack-frontend)                
* [eventstack-supervisor](###eventstack-supervisor)             
* [eventstack-system-deployservice](###eventstack-system-deployservice)  
* [eventstack-system-heartbeats](###eventstack-system-heartbeats)  

---

### [eventstack](https://github.com/m-a-t-t-h/eventstack)

This repo, currently just for documentation.

### [eventstack-ansible](https://github.com/m-a-t-t-h/eventstack-system-ansible)

A number of Ansible playbooks and tasks to coordinate provisioning, deployment and updates of the core eventstack
software across the fleet of drone nodes. Ansible manages the core `cron.d` job that drives it all on each drone node,
and long lived processes managed by `supervisord` using config templates created on-the-fly by Ansible.

### [eventstack-bridge-phonetrack](https://github.com/m-a-t-t-h/eventstack-bridge-phonetrack)

Listens for incoming HTTP messages at a configurable endpoint and forwards them to a RabbitMQ exchange.

This component was conceived to receive location update events from an Android phone running PhoneTrack
but should work as a bridge for any incoming HTTP traffic.

### [eventstack-bridge-websocketbroadcast](https://github.com/m-a-t-t-h/eventstack-bridge-websocketsbroadcast)

Listens for internal events and forwards them to a websocket client for realtime updates in the frontend UI.

### [eventstack-common](https://github.com/m-a-t-t-h/eventstack-common)

A composer package with common classes used across other eventstack components.

### [eventstack-feed-bsky](https://github.com/m-a-t-t-h/eventstack-feed-bsky)

Feeds filtered Bluesky posts and notifications into a RabbitMQ exchange. Basic mechanism in place, more features and
refinements to follow - and, perhaps, a use case?

### [eventstack-feed-github](https://github.com/m-a-t-t-h/eventstack-feed-github)

A composer package to listen for GitHub events and feeds them into a RabbitMQ exchange.

### [eventstack-feed-imap](https://github.com/m-a-t-t-h/eventstack-feed-imap)

A composer package to listen for message from an IMAP data provider and feeds them into a RabbitMQ exchange.


### [eventstack-feed-zabbix](https://github.com/m-a-t-t-h/eventstack-feed-zabbix)

A composer package to listen for alerts raised by Zabbix and feeds them into a RabbitMQ exchange.

Basic mechanism in place, more features and refinements to follow in my copious free time.

### [eventstack-frontend](https://github.com/m-a-t-t-h/eventstack-frontend)

The responsive frontend UI written in Laravel, Inertia and Vue3.

Not much going on this repo at the moment, but the fundamentals are there with dispatching requests to the supervisor
queue along with web socket updates for toast popups of job status and completion. Drone nodes are displayed in real
time as they join the collective, with heartbeat monitoring at 10 second intervals updating current vital stats.

### [eventstack-supervisor](https://github.com/m-a-t-t-h/eventstack-supervisor)

The system monitor and command executor which runs on each drone node in the collective and runs a number of long-lived
`artisan` process managed under `supervisord`.

Listens to a RabbitMq stream for commands destined for its host drone node and to respond
to discovery requests when its host node joins the collective. In this very early stage, `eventstack-supervisor`
currently supports commands include managing `systemd` services, performing `apt` updates and a simple Laravel application
deployment pipeline.

Also provides the `eventstack:setup:rabbitmq` command to set up the required RabbitMQ exchanges, streams and queues.
@todo Move this elsewhere.

### [eventstack-system-deployservice](https://github.com/m-a-t-t-h/eventstack-system-deployservice)

A composer package responsible for the placement of other services on drone nodes within an eventstack collective.

### [eventstack-system-heartbeats](https://github.com/m-a-t-t-h/eventstack-system-heartbeats)

Long-lived artisan process to listen on the broadcast stream as each drone node sends regular heartbeats along with
vital system stats. Once a heartbeat is received, an internal job is dispatched to update the main database record of 
the drone host's heartbeat and to broadcast web socket updates to the frontend.

If the originator is a drone node just joined to the collective and sending its very first heartbeat, messages are sent
on the broadcast stream for that drone to report back a more detailed inventory of `systemd` services, `apt` packages, etc.

### eventstack-listener-inventory

Long-lived artisan process running on each drone node to listen for and respond to requests to report back its
system inventory. This is invoked during the provisioning of the drone node when its heartbeat is first detected
and on a 24 hour schedule thereafter.

---

EventStack is the product of a single human's skill, knowledge, experience and ingenuity. Not a single line of code has
been written by AI.
