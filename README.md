# LaserIO for Marrow

An unofficial port of [LaserIO](https://github.com/Direwolf20-MC/LaserIO) to [Marrow](https://github.com/MarrowMC/marrow), written in Blood, for Minecraft 26.4.1. It is not made or supported by the authors of LaserIO.

The mod was developed inside Marrow. Its full history from there, 59 commits, is on the branch [`marrow-history`](https://github.com/MarrowMC/laserio/tree/marrow-history).

## Build and test

You need a Marrow checkout next to this one and its `marrow` command on your path.

```sh
marrow test . --sdk ../marrow
marrow pack . -o dist --sdk ../marrow
MARROW_SDK=../marrow marrow fuse --compile . --mc 26.4.1 -o laserio.clot
```

Both `marrow pack` and `marrow fuse` automatically export the standalone procedural blockstates, models, textures, `en_us.json`, loot tables, tags, and recipes from `build_laserio_mcnt_clot`. Pass `--assets-from <dir>` to `marrow fuse` with an upstream MIT LaserIO archive to override the procedural fallbacks with upstream artwork via `import.bcfg`.

## License

The original is MIT. See [`LICENSE`](LICENSE), [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
