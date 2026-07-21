# CRACI setup action

Configure compute resources and the runtime environment for a CRACI job.

```yaml
jobs:
  build:
    runs-on: craci
    steps:
      - uses: cracicorp/setup@v1
        with:
          size: "4"
          image: default
      - uses: actions/checkout@v4
```

Learn more in the [CRACI runner workflow documentation](https://docs.craci.com/guides/runner-workflows/).

Experimental options are documented in
[Control network access from jobs](https://docs.craci.com/guides/setup-action-experimental/).
