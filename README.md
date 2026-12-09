# EventStack

A suite of Laravel applications supported by RabbitMQ to provide system administration and maintenance tools for Linux servers.

EventStack is in active early development towards a PoC scheduled for early 2027. In the meantime, most repos are marked as private whilst development happens apace.

## eventstack-frontend

The responsive frontend UI written in Laravel, Inertia and Vue3

[repo](https://github.com/m-a-t-t-h/eventstack-frontend)

## eventstack-supervisor

The system monitor and command executor which runs on each supervised host

[repo](https://github.com/m-a-t-t-h/eventstack-supervisor)

## eventstack-common

A composer package with common classes

[repo](https://github.com/m-a-t-t-h/eventstack-common)

## eventstack-feed-zabbix

Feeds Zabbix alerts and events into a RabbitMQ exchange

[repo](https://github.com/m-a-t-t-h/eventstack-feed-zabbix)

## eventstack-feed-bsky

Feeds filtered Bluesky posts and notifications into a RabbitMQ exchange

[repo](https://github.com/m-a-t-t-h/eventstack-feed-bsky)
