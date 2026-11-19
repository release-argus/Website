---
title: "Defaults"
linkTitle: "Defaults"
weight: 2
description: >
  Defaults to give each service/notify/webhook.
---

You can define defaults for [service](/docs/config/service), [notify](/docs/config/notify) and [webhook](/docs/config/webhook) in the `config.yml`. These defaults can also be set with environment variables in the format of `ARGUS_<YAML_PATH_UNDER_DEFAULTS>`. For example, `ARGUS_SERVICE_OPTIONS_INTERVAL=10m` would set the default interval to 10 minutes (`defaults.service.options.interval`). The YAML config format is as follows:


#### **service** portion
```yaml
defaults:
  ...
  service:
    options:
      interval: 10m              # How often to query for new releases
      semantic_versioning: true  # Whether to enforce semantic versioning (required to not alert on new patches for old versions)
    latest_version:
      type: github  # Default lookup type for new services (forgejo/github/url)
      common:
        require:
          docker:
            type: hub                # Default registry to use (ecr/ghcr/hub/quay)
            tag: '{{ version }}'     # Default tag template (note: `image` cannot be defaulted)
            registry:                # Per-registry auth defaults
              ghcr:
                auth:
                  token: ghp_TOKEN
              hub:
                auth:
                  username: USERNAME
                  token: dckr_pat_TOKEN
              quay:
                auth:
                  token: TOKEN
      forgejo:
        common:
          use_prerelease: false         # Whether 'prerelease' releases are matched
        host:                           # Instances that a service's `latest_version.host` can name
          codeberg:                     # Name to address the instance by
            url: https://codeberg.org   # Instance to query (required)
            access_token: ''            # Access token to increase your rate-limit and/or access private repos
            allow_invalid_certs: false  # Whether invalid HTTPS certs are allowed in queries
      github:
        access_token: ''       # Access token to increase your rate-limit and/or access private repos
                               # https://github.com/settings/tokens - w/ repo.public_repo/repo for public/private
        use_prerelease: false  # Whether 'prerelease' releases are matched
      url:
        allow_invalid_certs: false  # Whether invalid HTTPS certs are allowed in queries
    deployed_version:             # Get the `current_version` from a deployed service
      type: url                   # Default lookup type for new services (url/file/manual)
      allow_invalid_certs: false  # Accept invalid HTTPS certs/not
    dashboard:
      auto_approve: false  # Whether approval is required on the web UI for sending the new release Webhooks
```

{{% alert title="Note" %}}
Docker registry defaults are **auth-only**: each registry under `registry.*` only carries authentication (`auth.token`, and `auth.username` for Docker Hub). The `image` of a `require.docker` is never inherited from defaults - only `type` and `tag` can be defaulted.

The Amazon ECR Public Gallery (`ecr`) uses anonymous auth, so it has no `registry.ecr` entry - but it can still be set as the default `type`.
{{% /alert %}}

{{% alert title="Note" %}}
A `forgejo` instance can also be named by environment variable - the name sits inside the variable, between `HOST` and the field it sets, so `ARGUS_SERVICE_LATEST_VERSION_FORGEJO_HOST_CODEBERG_ACCESS_TOKEN=TOKEN` sets `host.codeberg.access_token` and creates the `codeberg` entry if the `config.yml` does not already have one. Names are matched case-insensitively, and one named only by environment variable is stored lower-cased.
{{% /alert %}}

#### **notify** portion
Defaults can be defined for each `notify` type. Details about the vars for each type can be found [here](/docs/config/notify).

```yaml
defaults:
  ...
  notify:
    bark:
    discord:
    generic:
    googlechat:
    gotify:
    homeassistant:
    ifttt:
    join:
    lark:
    matrix:
    mattermost:
    mqtt:
    notifiarr:
    ntfy:
    opsgenie:
    pagerduty:
    pushbullet:
    pushover:
    rocketchat:
    shoutrrr:
    signal:
    signalgrid:
    slack:
    smtp:
    teams:
    telegram:
    twilio:
    wecom:
    xmpp:
    zulip:
```


#### **webhook** portion
```yaml
defaults:
  ...
  webhook:
    delay: 0s                   # Delay before sending the webhooks when a new release is found
                                # (only used when auto_approve is true for the service)
    max_tries: 3                # Maximum number of tries at sending each webhook
    allow_invalid_certs: false  # Whether invalid HTTPS certs are allowed in this webhook
    desired_status_code: 201    # Status code to use indicating a success. Using 0 will accept any 2XX status code
    silent_fails: false         # Whether to notify the service's notifiers if max_tries fails occur
```
