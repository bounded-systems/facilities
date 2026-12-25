# facilities

Builds three pinned container images for the prx pod:

- `dolt-image`: `prx-dolt`
- `keeperd-image`: `prx-keeperd`
- `beadsd-image`: `prx-beadsd`

```sh
nix build github:bounded-systems/facilities#dolt-image
```

The images are for Linux. On macOS, Nix needs a Linux builder.

## Licence

[MIT](./LICENSE)
