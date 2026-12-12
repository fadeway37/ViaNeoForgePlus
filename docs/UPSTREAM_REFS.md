# Upstream references

ViaNeoForgePlus tracks [ViaFabricPlus](https://github.com/ViaVersion/ViaFabricPlus) releases on the matching
`ver/<minecraft-version>` branch. The upstream release commit is the second parent of the port merge.
A merge records the source baseline; it does not establish that a NeoForge release was published or tested.

## Release provenance

| Version | NeoForge branch | Port merge | ViaFabricPlus release commit |
| --- | --- | --- | --- |
| 5.1.4 | `ver/26.3` | `14b5c764` | [bc7b79ba](https://github.com/ViaVersion/ViaFabricPlus/commit/bc7b79ba18db1486ccc3199f19adcbb9d4823d18) |
| 5.1.1 | `ver/26.3` | `b035de50` | [430c2520](https://github.com/ViaVersion/ViaFabricPlus/commit/430c2520d8d76e8e615b9a45ee1c6d87a3c442b3) |
| 5.0.1 | `ver/26.2` | `00770f91` | [707b0e0b](https://github.com/ViaVersion/ViaFabricPlus/commit/707b0e0b44fe33f78e5a2f89f37eefec861ec660) |

The [5.0.1 test report](TESTING-5.0.1.md) covers Minecraft 26.2 only. The
[Bedrock addon](https://github.com/fadeway37/viafabricplus-bedrock) has its own releases and dependencies.

## Fetch and verify a release

Use `origin` for [ViaNeoForgePlus](https://github.com/fadeway37/ViaNeoForgePlus) and `upstream` for ViaFabricPlus.
If the upstream remote is missing, add it once:

~~~sh
git remote add --no-tags upstream https://github.com/ViaVersion/ViaFabricPlus.git
~~~

Fetch the requested release into a separate namespace. For example, to verify the 5.1.4 merge:

~~~sh
git fetch --no-tags upstream refs/tags/5.1.4:refs/upstream/tags/5.1.4
git rev-parse 'refs/upstream/tags/5.1.4^{commit}'
git rev-parse '14b5c764^2'
~~~

The two hashes must match. Merge the exact release commit, even if `upstream/ver/26.3` has moved on.
Keep original Fabric tags under `refs/upstream/tags/*`. Create NeoForge release tags on the verified port
commit. Do not move published tags to match upstream. Some historical branches and tags mirror Fabric history;
matching names alone do not identify NeoForge builds.

## Recoverable old refs

The checkout used for the 5.0.1 alignment archived its previous heads and tags under
`refs/archive/neoforge/pre-5.0.1/`, including `heads/main` and `tags/4.6.2-neoforge.1`.
These local refs are not included in an ordinary clone. Inspect them in the original checkout with:

~~~sh
git for-each-ref --format='%(refname) %(objectname)' refs/archive/neoforge/pre-5.0.1
~~~
