---
title: "Service"
linkTitle: "Service"
weight: 5
description: >
  Configure the services to monitor and what to notify/action when a new release is found.
---

config.yml
```yaml
service:
  ...
  # As many of these (below) as you like, just ensure they have unique IDs
  EXAMPLE_GITHUB_SERVICE:
    name: 'Argus'                                 # Optional display name (defaults to the ID above)
    comment: 'something about the service maybe?' # Optional comment about the service
    options:
      active: true               # Disable the service without removing it from config
      interval: 30m              # Interval between both `latest_version` and `deployed_version` queries
      semantic_versioning: true  # Repo follow semantic MAJOR.MINOR.PATCH versioning
    latest_version:                      # Where and how to track the latest version of the service
      type: github
      url: release-argus/Argus           # Monitor this github repo
      access_token: GITHUB_ACCESS_TOKEN  # Useful when you want to exceed the public rate-limit, or want to query a private repo
      use_prerelease: false              # Whether a 'prerelease' tag can be used
      url_commands:
        - type: regex           # This searches the tag_names. The '$' is used to ensure the tag name
          regex: ^v?([0-9.]+)$  # ends in this RegEx and doesn't just omit a '-beta' or similar details
      require:
        regex_content: 'argus-{{ version }}.linux-amd64'        # Ensure the linux binary has been released before we
                                                                # are alerted about the new version
        regex_version: ^[0-9.]+[0-9]$                           # Version must match this RegEx
        command: ["bash", "check_version.sh", "{{ version }}"]  # Require this command to exit successfully
        docker:                                                 # Require this docker image:tag
          type: hub                   # Docker registry (ecr/ghcr/hub/quay)
          image: releaseargus/argus   # Docker image
          tag: '{{ version }}'        # Tag to look for
          auth:
            username: USERNAME        # Username
            token: dckr_pat_TOKEN     # Token
    deployed_version:                   # Get the `current_version` from a deployed service
      method: GET                       # HTTP Method (GET/POST)
      url: https://example.com/version  # URL to use
      allow_invalid_certs: false        # Accept invalid HTTPS certs/not
      basic_auth:                       # Credentials for BasicAuth
        username: user
        password: 123
      headers:                          # Headers to send to the URL (Usually an API Key)
        - key: Authorization
          value: 'Bearer <API_KEY>'
#     body: ""                          # Only available with POST deployed_version's
      json: data.version                # Use the value of this JSON key as the `current_version`
                                        # (Full path to the key, e.g. `data.version`, not `version`)
      regex: 'v?([0-9.]+)'              # Regex to apply to the data retrieved. Will run after the
                                        # JSON value fetch, or alone (if no JSON)
    notify:                             # Notifiers for this Service
      EXAMPLE_GOTIFY_ID:
        message: 'overriding template'
      EXAMPLE_SLACK_ID:
        message: 'overriding template'
    command:                         # Commands for this Service
      - ["COMMAND", "ARG1", "ARG2"]
    webhook:                               # Webhooks for this Service
      EXAMPLE_WEBHOOK_ID:
        secret: 'service-specific secret'
    dashboard:
      auto_approve: false                           # Whether approval is required for new versions in the Web UI.
      web_url: 'https://example.com/{{ version }}'  # Overrides URL in the Web UI and can be used in the notifiers
      icon: https://example.com/icon.png            # Icon to use on the Web UI
      icon_link_to: https://service.com             # Make the Web UI icon a clickable link to this
      tags: [monitoring, home]                      # Tags to group the service by
```
{{% alert title="Note" %}}
the number of `notify`/`webhook`'s you give the Service can be any number (you can even omit the var altogether).
For these vars, if you provide a var with the same ID as in the globals for that var, the options provided in the service will override those globals. e.g. if you have `slack.main` defined in the `config.yml` with all the required fields, but would like to override the message on some services for example, you can simply set `slack.main.message` inside the service, and it will use that var in messages for this service.
{{% /alert %}}

## Options

```yaml
service:
  example:
    ...
    options:
      active: false              # Disable a service without removing it from the config
      interval: 1h5m             # Query for a version change every 65 minutes
                                 # y=years, w=weeks, d=days, h=hours, m=minutes, s=seconds
      semantic_versioning: true  # Whether to enforce semantic versioning on versions queried
                                 # (`url_commands` can potentially be used to format versions semantically - https://semver.org)
```

## Latest Version

Source to query for the latest version - `forgejo`, `github` or `url`. A lookup without a `type` uses [`defaults.service.latest_version.type`](/docs/config/defaults) (`github` unless set), and follows it if that default changes.

{{% alert title="Note" %}}
Environment variables in the format '${ENV_VAR}' can be used in the `url`, `host`, `access_token`, `headers.*.key`, `headers.*.value`, `require.docker.image`, `require.docker.tag`, `require.docker.auth.token` and `require.docker.auth.username` fields.
{{% /alert %}}

{{< tabpane text=true right=true >}}
  {{% tab header="**types**:" disabled=true /%}}
  {{% tab header="forgejo" %}}

This monitors a repository on a [Forgejo](https://forgejo.org) instance - [Codeberg](https://codeberg.org), or one you host yourself.

This will monitor the most recent 'tag_name' that matches both your `regex_content` and `regex_version` at
https://HOST/api/v1/repos/OWNER/REPO/releases.

It will go through each item in that list and try 'tag_name' as the version. It will run the `url_commands` on each version, check it with `regex_version` and then check the assets against `regex_content`. If all of these pass, that version will be used.

```yaml
service:
  example:
    ...
    latest_version:
      type: forgejo               # The type of service to monitor
      host: https://codeberg.org  # The instance to query - a URL, or the name of a `defaults` entry
      url: OWNER/REPO             # The repo on that instance to monitor
      access_token: TOKEN         # Useful when you want to exceed the instance's rate-limit, or want to query a private repo
      allow_invalid_certs: false  # Whether invalid HTTPS certificates on the instance are allowed
      use_prerelease: false       # Whether a 'prerelease' tag can be used
      url_commands:
        - type: regex           # Since the above `type` is 'forgejo', this searches the tag_names, so the '$' is used to ensure
          regex: ^v?([0-9.]+)$  # the tag name ends in this RegEx and doesn't omit a '-beta' or similar details
      require:
        regex_content: 'example-{{ version }}-amd64'  # Release assets of a tag must match this RegEx for the new version to be
                                                      # considered valid (meaning alerts will fire). This RegEx runs against the
                                                      # version assets `name` and `browser_download_url`
        regex_version: ^[0-9.]+[0-9]$                 # Version found must match this RegEx to be considered valid
        docker:                    # Require a docker image:tag for this version to be considered valid
          type: hub                # Docker registry (ecr/ghcr/hub/quay)
          image: OWNER/REPO        # Docker image
          tag: '{{ version }}'     # Tag to look for
          auth:
            username: USERNAME     # Username
            token: dckr_pat_TOKEN  # Token
```

`host` is looked up as the name of an entry under [`defaults.service.latest_version.forgejo.host`](/docs/config/defaults) first, and only used as an address when no entry is found. As an address it is the instance itself: `https://codeberg.org`, or `git.example.com:8443/forge` where it is not served from the root. `https://` is assumed when no scheme is given.

  {{% /tab %}}
  {{% tab header="github" %}}

This will monitor the most recent 'tag_name' that matches both your `regex_content` and `regex_version` at
https://api.github.com/repos/OWNER/REPO/releases.

It will go through each item in that list and try 'tag_name' as the version. It will run the `url_commands` on each version, check it with `regex_version` and then check the assets against `regex_content`. If all of these pass, that version will be used.

```yaml
service:
  example:
    ...
    latest_version:
      type: github                       # The type of service to monitor
      url: OWNER/REPO                    # The GitHub repo to monitor
      access_token: GITHUB_ACCESS_TOKEN  # Useful when you want to exceed the public rate-limit, or want to query a private repo
      use_prerelease: false              # Whether a 'prerelease' tag can be used
      url_commands:
        - type: regex           # Since the above `type` is 'github', this searches the tag_names, so the '$' is used to ensure
          regex: ^v?([0-9.]+)$  # the tag name ends in this RegEx and doesn't omit a '-beta' or similar details
      require:
        regex_content: 'example-{{ version }}-amd64'  # Release assets of a tag much match this RegEx for the new version to be
                                                      # considered valid (meaning alerts will fire). This RegEx runs against the
                                                      # version assets `name` and `browser_download_url`
        regex_version: ^[0-9.]+[0-9]$                 # Version found must match this RegEx to be considered valid
        docker:                    # Require a docker image:tag for this version to be considered valid
          type: hub                # Docker registry (ecr/ghcr/hub/quay)
          image: OWNER/REPO        # Docker image
          tag: '{{ version }}'     # Tag to look for
          auth:
            username: USERNAME     # Username
            token: dckr_pat_TOKEN  # Token
```

  {{% /tab %}}
  {{% tab header="url" %}}
The following is how you'd define a service to be monitored without using the GitHub API. (The key difference is that `type` is 'url' and `url` is a full HTTP(S) address with `url_commands` to scrape the version).

```yaml
service:
  example:
    ...
    latest_version:
      type: url                       # Regular URL, not GitHub API
      url: https://golang.org/dl/     # URL to monitor
      allow_invalid_certs: false      # Whether invalid HTTPS certificates on the query site are allowed
      headers:                        # Headers to send to the URL (Usually an API Key)
        - key: Authorization
          value: 'Bearer <API_KEY>'
      url_commands:                   # Commands to grab the latest version number
        - type: regex                             # RegEx type
          regex: go([0-9.]+[0-9]+)\.src\.tar\.gz  # RegEx to find the version. The most recent version download  is linked first
      require:
        regex_content: 'example-{{ version }}-amd64'  # URL queried must contain content with this RegEx for any new version
                                                      # to be considered valid (meaning alerts will fire)
        regex_version: ^[0-9.]+[0-9]$                 # Version found must match this RegEx to be considered valid
```
  {{% /tab %}}
{{% /tabpane %}}

The `forgejo` and `github` types share two behaviours:

- Where the repo publishes no releases at all, its tags are used instead - `/tags` rather than `/releases`. Setting `require.regex_content` prevents this, as a tag carries no assets to match against.
- A release counts as a pre-release when the forge has flagged it as one, **or** when the version carries a semantic-version pre-release identifier - `1.2.3-beta1`. `use_prerelease: false` skips it either way.

### Filters

#### url_commands
`url_commands` are defined in a YAML list, with them being executed in order starting from the top.
There are (currently) three different types of url_command that can be performed:

{{% alert title="Note" %}}
For a service of `type` 'github', `url_commands` will run against every release 'tag_name' until a version is found that matches no `url_command` fails on and both `regex_version` and `regex_content` pass. (`regex_content` acts on every assets 'name' and 'browser_download_url')
{{% /alert %}}

{{< tabpane text=true right=true >}}
  {{% tab header="**types**:" disabled=true /%}}
  {{% tab header="regex" %}}
```yaml
latest_version:
  ...
  url_commands:
    - type: regex
      regex: v([0-9.]+)$
```

This RegEx will return the submatch (the match in the bracket), so `regex` of 'v([0-9])' and text of 'v1 v2 v3...' would return 1 (`index` defaults to 0). To get the 2, you could either use an `index` of 1, or of -2 (second last match). The above RegEx is useful in places where they use the `v` prefix in their versions. Removing that helps in the majority of cases to make it follow semantic versioning.

---
Templating with RegEx
```yaml
latest_version:
  ...
  url_commands:
    - type: regex
      regex: ([\d-]+)T(\d+)-(\d+)-(\d+)
      template: $1T$2:$3:$4Z
```
This RegEx will template the submatches (the matches within the brackets) into the `template` string. For example, if the input text is '2024-01-02T03-04-05Z', the above expression would convert it to '2024-01-02T03:04:05Z'. This functionality is useful in cases where the format of the deployed version differs from the format of the latest version. This ensures that Argus doesn't treat them as distinct versions.
  {{% /tab %}}
  {{% tab header="replace" %}}
```yaml
latest_version:
  ...
  url_commands:
    - type: replace
      old: v
      new: ''
```
This command replaces `old` with `new`. e.g. the above would remove `v`
  {{% /tab %}}
  {{% tab header="split" %}}
```yaml
latest_version:
  ...
  url_commands:
    - type: split
      text: test
      index: 0

```
This command will split on `text` and return `index` of that split. e.g. running this command
on '1.2.3test' with the above vars would return `1.2.3`
  {{% /tab %}}
{{% /tabpane %}}

#### Require

##### regex_content

URL queried must contain content with this RegEx for any new version to be considered valid (meaning alerts will fire)
```yaml
latest_version:
  ...
  require:
    regex_content: 'example-{{ version }}-amd64'
```

##### regex_version

Version found must match this RegEx to be considered valid

```yaml
latest_version:
  ...
  require:
    regex_version: ^[0-9.]+[0-9]$
```

##### command

To run a command before considering a version valid, provide a require.command. This is in the same style as a command you can give to a Service ([here](#command-1)). (`{{ version }}` will be converted to the latest known version)

e.g.
```yaml
latest_version:
  ...
  require:
    command: ["bash", "check_version.sh", "{{ version }}"]
```

##### docker

To require a docker tag to exist before a version is considered valid, provide a `require.docker`. Tags of images on the [Amazon ECR Public Gallery](https://gallery.ecr.aws/, [Docker Hub](https://hub.docker.com/), GHCR, and [Quay](https://quay.io/) can be checked.

{{< tabpane text=true right=true >}}
  {{% tab header="**types**:" disabled=true /%}}
  {{% tab header="ecr" %}}
The [Amazon ECR Public Gallery](https://gallery.ecr.aws/) is queried anonymously - no authentication is required or supported, so there is no `auth` block. The `image` is the gallery `namespace/repository` (e.g. `gravitational/teleport-distroless`).
```yaml
latest_version:
  ...
  require:
    docker:
      type: ecr
      image: NAMESPACE/REPO
      tag: '{{ version }}'
```
  {{% /tab %}}
  {{% tab header="ghcr" %}}
For Github's container registry simply create a personal access token ([here](https://github.com/settings/tokens)) with `read:packages`.
```yaml
latest_version:
  ...
  require:
    docker:
      type: ghcr
      image: OWNER/REPO
      tag: '{{ version }}'
      auth:
        token: ghp_TOKEN
```
  {{% /tab %}}
  {{% tab header="hub" %}}
The [Docker Hub](https://hub.docker.com/) API allows access to public repos without auth up to a [rate-limit](https://docs.docker.com/docker-hub/download-rate-limit/). If you want to query more frequently, or need access to private repos, you'll need to provide a username and token. A token can be optioned by going to settings->[security](https://hub.docker.com/settings/security) and creating a new access token.

```yaml
latest_version:
  ...
  require:
    docker:
      type: hub
      image: OWNER/REPO
      tag: '{{ version }}'
      auth:
        username: USERNAME
        token: dckr_pat_TOKEN
```
  {{% /tab %}}
  {{% tab header="quay" %}}
The [Quay](https://quay.io/) API allows access to public repos without auth up to a rate-limit. If you want access to private repos, you'll need to provide a token. A token can be optioned by [creating an Organization](https://quay.io/organizations/new/), going to its Applications and creating a new application. Go into that app and 'Generate Token'.
```yaml
latest_version:
  ...
  require:
    docker:
      type: quay
      image: OWNER/REPO
      tag: '{{ version }}'
      auth:
        token: v5ACkd33ynxq52dEFd9t3m943w59c2phzz37mrFx
```
  {{% /tab %}}
{{% /tabpane %}}

## Deployed Version

Track the version you have deployed and compare it to the latest_version. The lookup type is `file`, `manual` or `url`. A lookup without a `type` uses [`defaults.service.deployed_version.type`](/docs/config/defaults) (`url` unless set), and follows it if that default changes. The `file` and `url` lookups also take their unset fields from [`defaults.service.deployed_version.file` and `.url`](/docs/config/defaults).

{{% alert title="Note" %}}
Environment variables in the format '${ENV_VAR}' can be used in the `path` field of a `file` lookup, and the `basic_auth.password`, `basic_auth.username`, `headers.*.key`, `headers.*.value` and `url` fields of a `url` lookup.
{{% /alert %}}

{{< tabpane text=true right=true >}}
  {{< default-tab "url" >}}
  {{% tab header="**types**:" disabled=true /%}}
  {{% tab header="file" %}}
The following is how you'd track the version from a file on the machine running Argus (e.g. a `VERSION` file). The file must be in one of the [`settings.data.file_read_paths`](/docs/config/settings/#file_read_paths).
```yaml
service:
  example:
    ...
    deployed_version:
      type: file
      path: /opt/app/VERSION          # Absolute path to the file
      regex: 'version=([0-9.]+)'      # Regex to apply to the file contents
                                      # (without one, the whole file, trimmed, is the version)
      regex_template: '$1'            # Template with the RegEx above to change the format of the
                                      # version tracked ($1 = first submatch, $2 = second, etc...)
```

The file must be a regular file of at most 1 MiB, and the version found must be at most 1 KiB. `regex` runs on the contents as they are, without trimming, and is limited in complexity (e.g. a large repeat like `(.){1000}` is rejected). Without a `regex_template`, the version is the last submatch of the first match, or the whole match if `regex` has no brackets. `$0` in a `regex_template` is the whole match. A `regex_template` needs a `regex`.

When Argus runs in Docker, mount the file into the container and use its path inside the container, both here and in `file_read_paths`.
  {{% /tab %}}
  {{% tab header="manual" %}}
The following is how you'd manually track the version of a deployment.

```yaml
service:
  example:
    ...
    deployed_version:
      type: manual
      version: "1.2.3"  # Optional version to apply on startup (removed from the YAML on next save)
```
  {{% /tab %}}
  {{% tab header="url" %}}
The following is how you'd automatically track the version of a deployment.
```yaml
service:
  example:
    ...
    deployed_version:
      type: url
      method: GET                            # HTTP Method (GET/POST)
      url: https://example.com/version       # URL to use
      allow_invalid_certs: false             # Accept invalid HTTPS certs/not
      basic_auth:                            # Credentials for BasicAuth
        username: user
        password: 123
      headers:                               # Headers to send to the URL (Usually an API Key)
        - key: Authorization
          value: 'Bearer <API_KEY>'
#     body: ""                               # Only available with POST deployed_version's
#     target_header: ""                      # Only available with GET. Retrieve the version from this header
                                             # rather than the response body
      json: data.version                     # Use the value of this JSON key as the `current_version`
                                             # (Full path to the key, e.g. `data.version`, not `version`)
      regex: 'v?([0-9]+)-([0-9]+)-([0-9]+)'  # Regex to apply to the data retrieved. Will run after the
                                             # JSON value fetch, or alone (if no JSON)
      regex_template: '$1.$2.$3'             # Template with the RegEx above to change the format of the
                                             # version tracked ($1 = first submatch, $2 = second, etc...)
```


### Methods

Deployed version queries support both GET (default) and POST methods.

With `method: POST`, you may give a `body: str` to be sent with the request.

With `method: GET`, you may give a `target_header: str` to target a header rather than the response body.
  {{% /tab %}}
{{% /tabpane %}}


## Command
Under `command`, you can give a list of commands (with or without arguments) to approve and run when a new release is found.
The formatting of `command` is as a list of lists, for example:
```yaml
command:
  - ["COMMAND", "ARG1", "ARG2"...]
  - ["bash", "/opt/script.sh", "foo"]
  - ["bash", "/opt/other.sh", "bar"]
```

## Dashboard options

```yaml
service:
  example:
    ...
    dashboard:
      auto_approve: false                           # Whether approval is required for new versions in the Web UI, or whether
                                                    # Webhooks are automatically sent (required for their delay to be used)
      web_url: 'https://example.com/{{ version }}'  # Overrides URL in the Web UI and can be used in the notifiers
      icon: https://example.com/icon.png            # Icon to use on the Web UI
      icon_link_to: https://service.com             # Make the Web UI icon a clickable link to this
      tags: [monitoring, home]                      # Tags to group the service by
```

### tags
`tags` group services on the dashboard, and can be given either as a list or as a single string:
```yaml
service:
  example:
    dashboard:
      tags:
        - monitoring
        - home
  other:
    dashboard:
      tags: monitoring
```
With [`settings.auth`](/docs/config/settings/#auth) enabled, they can also be the target of a `service_tag`-scoped [permission](/docs/help/authentication/#permissions).

### web_url
Without defining this var, the Web UI will link to `url`, but when this var has a value, the Web UI will link to that value.
You could, for example use [message templating](/docs/help/templating), to use all/some variation of the version in this URL and make it link to the service's changelog (which you could also link to in your update notifiers).
