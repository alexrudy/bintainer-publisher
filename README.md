# bintainer-publisher

A GitHub Action that uploads binaries to a [bintainer](https://github.com/alexrudy/bintainer)
server. It uses trusted publishing through Bastion, so no secret is stored in the calling
repository.

```yaml
jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      # ... check out and build ...
      - uses: alexrudy/bintainer-publisher@v1
        with:
          bintainer-url: https://bintainer.example.com
          bastion-url: https://bastion.example.com
          client-id: my-ci-client
          platform: x86_64-unknown-linux-gnu
          binaries: |
            target/release/mytool
```

See `action.yml` for the optional inputs. The released client runs on Linux x86_64. On other
runners, set `cli-path`.

## Setting up a repository

1. Register the repository in bintainer.
2. In Bastion, add a trusted publisher for the repository on your client, allowing the
   `bintainer:publish` scope. Bastion must forward the `repository` and `ref` claims.
3. In bintainer's workload provider, whose `audience` is the client ID, add a rule:

```toml
[[auth.providers.bastion-ci.rules]]
match = { repository = "owner/mytool", ref = "refs/heads/main" }
grant = { repo = "owner/mytool", permissions = ["publish"] }
```
