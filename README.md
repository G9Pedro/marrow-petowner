# Pet Owner (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Pet Owner in the game](./docs/cover.webp)

![offline](./docs/offline.webp)
<!-- /pictures -->

Shows who owns the pet you look at. For Minecraft `26.4.1` with [Marrow](https://marrowmc.com), written in
Blood. Client only: it works on any server.

> **Unofficial port:** This project is an independent, unofficial Marrow port of
> [PotatoPresident/PetOwner](https://github.com/PotatoPresident/PetOwner) (commit
> `ecff78f012a42dd54189de82c56baf995fff1fa8`, MIT). It is not made by, endorsed by, or affiliated with the upstream
> author or Mojang Studios. It was written new in Blood after the behaviour of the upstream mod.

## Read this first

**The owner is named while they are online**, near or far, by the name in the tab list. For an owner who is
offline, nothing is shown: the original looks such owners up with Mojang over the web, this one asks no web
service. Foxes show nothing.

## Settings

Upstream's three: toggle or hold, always show, and key messages. The key ("Hide Owner") starts unbound.

## Better than the original

- **Nothing is sent to Mojang.** No lookups while you play.
- **No "Waiting..." and no "Something went wrong" under pets.**

[`PARITY.md`](./PARITY.md) has the full comparison.

## Install

In the Marrow launcher, or `marrow add petowner`.

## Status

Tested with the Marrow test host and a short fuzz run. Its in-game test, [`tests/e2e/petowner.json`](./tests/e2e/petowner.json), passes in the real Minecraft 26.4.1.

```
marrow test .
```

## License

- Port code: MIT ([`LICENSE`](./LICENSE)).
- Upstream files: MIT ([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM), [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)).
