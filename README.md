# facilities

Builds three pinned container images for the prx pod:

- `dolt-image`: `prx-dolt`
- `keeperd-image`: `prx-keeperd`
- `beadsd-image`: `prx-beadsd`

```sh
nix build github:bounded-systems/facilities#dolt-image
```

The images are for ARM64 (aarch64) Linux. On an Apple Silicon Mac, Nix needs a Linux builder; `nix run github:bounded-systems/facilities#linux-builder` starts one.

## Licence

[MIT](./LICENSE)
