<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)"
            srcset="docs/images/logo-dark.svg">
    <img src="docs/images/logo.svg" alt="teleport-engine" width="437">
  </picture>
</p>

<p align="center">
  Walk through a doorway and come out on the other side of the map.
</p>

<p align="center">
  <a href="#build-and-run">
    <img src="docs/images/badge-cpp.svg" alt="C++"></a>
  <a href="#build-and-run">
    <img src="docs/images/badge-sfml.svg" alt="SFML 2"></a>
  <a href="#license">
    <img src="docs/images/badge-license.svg" alt="GPL-2.0"></a>
</p>

<p align="center">
  <a href="#build-and-run">Build</a> ·
  <a href="#controls">Controls</a> ·
  <a href="#how-portals-work">Portals</a> ·
  <a href="#license">License</a>
</p>

teleport-engine is a C++ software renderer with a small world to
explore. A doorway can open onto a neighboring room or a corridor at
the far end of the map. Either way, you can see through it before you
step across.

Try following the tunnel back to where you started. Then look at the
coordinates in the [map definition][map] to see how far apart the two
ends really are.

![First-person view inside the demo map](docs/images/preview.png)

<p align="center">
  <em>The renderer draws the view through each open portal.</em>
</p>

## Build and run

With Nix and flakes enabled, run the demo from the checkout.
The flake pins the required SFML 2 dependency.

```sh
git clone https://github.com/keyclicker/teleport-engine.git
cd teleport-engine
nix run
```

On Linux outside NixOS, you may need [nixGL][nixgl] for access to
your system's OpenGL driver.

<details>
<summary>Build with Make instead</summary>

Use a C++20 compiler, Make, `pkg-config` and SFML 2.5 or newer in
the 2.x series. SFML 3 has a different API. On macOS, install SFML 2
with Homebrew and point `pkg-config` to it.

```sh
brew install sfml@2 pkg-config
export PKG_CONFIG_PATH="$(brew --prefix sfml@2)/lib/pkgconfig"
```

From the repository root, run `make run`. Run `nix develop` to
get a shell with the pinned dependencies if you use Nix.

</details>

## Controls

| Keys | Action |
| --- | --- |
| `W` `A` `S` `D` | Move |
| `Q` `E` or `←` `→` | Turn left or right |
| `Z` `X` | Raise or lower eye height |
| `[` `]` | Slow down or speed up time |

## How portals work

A sector is a room with its own floor, ceiling and wall segments.
A portal links one segment to another. The [renderer][renderer] looks
through that link to draw the destination. When you cross the segment,
the [movement code][movement] shifts your position by the offset
between the two ends.

## License

[GPL-2.0][license].

[map]: Game/main.cpp
[renderer]: Engine/Renderer.cpp
[movement]: Engine/Game.cpp
[license]: LICENSE
[nixgl]: https://github.com/nix-community/nixGL
