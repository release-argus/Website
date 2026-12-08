---
title: "FAQ"
linkTitle: "FAQ"
weight: 6
description: >
  Frequently Asked Questions
---

#### Can I change the time between Command/Webhook resend availability

- **TLDR:** Change the Interval of the Service (See [options.interval](../Config/service/#options)). The minimum time between successful action repeats is `2*Interval`.

When a Command/Webhook is triggered, no resends are attempted for at least an hour, or until
  a) the Command has finished,
  b) the Webhook was received, or
  c) the Webhook wasn't received after `max_tries` sends.

This has been done to prevent multiple attempts of the same version upgrade from being tried at once.

If the Command/Webhook failed, the time until a resend is possible is `15s`.

If the Command/Webhook succeeded, the time until a resend is possible is `2*Interval` (of the parent Service).

This time is not configurable beyond setting the interval of service and has been chosen to help ensure the upgrade has had time to complete and will be noticed by a `deployed_version` check (if it has one) before a resend is possible.


#### What config vars support environment variables?

Environment variables in the format `${ENV_VAR}` (e.g. 'abc ${AUTH_TOKEN}'  or just '${ENV_VAR}') can be used in the following fields:

* settings.data.file_read_paths
* settings.web.basic_auth.password
* settings.web.basic_auth.username
* deployed_version.basic_auth.password
* deployed_version.basic_auth.username
* deployed_version.headers.\*.key
* deployed_version.headers.\*.value
* deployed_version.path
* deployed_version.url
* latest_version.access_token
* latest_version.headers.\*.key
* latest_version.headers.\*.value
* latest_version.host
* latest_version.require.docker.auth.token
* latest_version.require.docker.auth.username
* latest_version.require.docker.image
* latest_version.require.docker.tag
* latest_version.url
* notify.\*.options.\*
* notify.\*.params.\*
* notify.\*.url_fields.\*
* webhook.\*.headers.\*.key
* webhook.\*.headers.\*.value
* webhook.\*.secret
* webhook.\*.url


#### Why does a query fail with "response body is larger than the 50 MiB limit"

A response that big is refused rather than cut short, so a `latest_version`/`deployed_version` query against it fails with that error instead of silently searching a partial page.

Point the `url` at something smaller - an API endpoint or a downloads list rather than a whole site. `url_commands`/`regex` will not help here, as they filter the response after it has been read.
