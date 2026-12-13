> _**"Growing as a programmer is making an escalating series of increasingly sophisticated mistakes until it's called a distributed system."**_
> 
> _Joachim Viide_ [https://jviide.iki.fi](https://jviide.iki.fi)
>
>  [https://bsky.app/profile/jviide.iki.fi/post/3n27l3mouxc2p](Bluesky)

So here's my contribution to the pantheon of increasingly sophisticated mistakes: a suite of Linux system management 
and web application deployment and hosting tools architected as a distributed system, 
written almost entirely in PHP/Laravel - with a dash of bash for seasoning, Inertia/Vue3 for flavouring 
and Ansible, Docker and RabbitMQ as fundamental ingredients. Think Laravel Cloud, but it's not that at all.

# EventStack

EventStack is in active early development towards a PoC scheduled for early 2027. 
In the meantime, most repos are marked as private whilst development happens apace.

## eventstack-common

A composer package with common classes used across other codebases.

[repo](https://github.com/m-a-t-t-h/eventstack-common)

## eventstack-frontend

The responsive frontend UI written in Laravel, Inertia and Vue3.

Not much going on this repo at the moment, but the fundamentals are there with dispatching requests to the supervisor
queue along with web socket updates for toast popups of job status and completion. Drone nodes are displayed in real
time as they join the collective, with heartbeat monitoring at 10 second intervals updating current vital stats. 

[repo](https://github.com/m-a-t-t-h/eventstack-frontend)

## eventstack-ansible

A number of Ansible playbooks and tasks to coordinate provisioning, deployment and updates of the core eventstack
software across the fleet of drone nodes. Ansible manages the core `cron.d` job that drives it all on each drone node,
and long lived processes managed by `supervisord` using config templates created on-the-fly by Ansible. 

## eventstack-supervisor

The system monitor and command executor which runs on each drone node in the collective and runs a number of long-lived 
`artisan` process managed under `supervisord`. 

Listens to a number of RabbitMq streams for commands destined for its host drone node and to respond
to discovery requests when its host node joins the collective. In this very early stage, `eventstack-supervisor` currently 
supports commands include managing `systemd` services, performing `apt` updates and a simple Laravel application deployment pipeline. 

Also provides the `eventstack:setup:rabbitmq` command to set up the required RabbitMQ exchanges, streams and queues. @todo Move this elsewhere.

[repo](https://github.com/m-a-t-t-h/eventstack-supervisor)

## eventstack-listener-heartbeats

Long-lived artisan process to listen on the broadcast stream as each drone node sends regular heartbeats along with vital system stats. 
Once a heartbeat is received, an internal job is dispatched to update the main database record of the drone host's heartbeat
and to broadcast web socket updates to the frontend.

If the originator is a drone node just joined to the collective and sending its very first heartbeat, messages are sent on the
broadcast stream for that drone to report back a more detailed inventory of `systemd` services, `apt` packages, etc. 

This is a system service and can be deployed on any drone in the collective. Placement is managed by the Ansible
update playbook, which dynamically creates or removes the `supervisord` configuration specific to this service.

## eventstack-listener-inventory

Long-lived artisan process running on each drone node to listen for and respond to requests to report back its 
system inventory.  This is invoked during the provisioning of the drone node when its heartbeat is first detected
and on a 24 hour schedule thereafter.

## eventstack-feed-zabbix

Feeds Zabbix alerts and events into a RabbitMQ exchange. Basic mechanism in place, more features and refinements
to follow in my copious free time.

[repo](https://github.com/m-a-t-t-h/eventstack-feed-zabbix)

## eventstack-feed-bsky

Feeds filtered Bluesky posts and notifications into a RabbitMQ exchange. Basic mechanism in place, more features and refinements
to follow - and, perhaps, a use case?

[repo](https://github.com/m-a-t-t-h/eventstack-feed-bsky)

---

EventStack is the product of a single human's skill, knowledge, experience and ingenuity. Not a single line of code has been written by AI.
