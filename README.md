# FlameWill checkout

`actions/checkout`, with a checkout cache on [FlameWill](https://flamewill.com) runners. Everywhere else it is exactly `actions/checkout`.

```yaml
steps:
  - uses: flamewill/checkout@v1   # was: actions/checkout@v4
```

Nothing else to add: no permissions, no secrets. Every `actions/checkout` input works (this release wraps `actions/checkout` v7.0.1).

## What you get

- A large repository checks out in seconds.
- Shallow, partial and sparse checkouts all work as they do with `actions/checkout`.
- Only jobs on the default branch update the cache, so a pull request or any other branch can never change it.

## Inputs

All of `actions/checkout`'s, plus:

| input | default | |
|---|---|---|
| `dissociate` | `false` | Copy the objects the checkout reads from the cache into the repository itself, for later steps that run in a container. |
