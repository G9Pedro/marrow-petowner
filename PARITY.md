# Parity with Pet Owner

Upstream: [PotatoPresident/PetOwner](https://github.com/PotatoPresident/PetOwner), commit
`ecff78f012a42dd54189de82c56baf995fff1fa8`, MIT.

## Features

| Upstream | Here |
|---|---|
| "Owner: name" under the name tag of the pet you look at | same, in the same colours |
| Always show, up to name tag distance | same, at most 32 pets; new pets are found within half a second |
| Hidden with the HUD, and on the animal you ride | same |
| Key to hide, toggle or hold, with messages; unbound by default | same |
| Upstream's translations | same files |

## Differences

| Upstream | Here | Why |
|---|---|---|
| Looks the owner's name up with Mojang by id, so it works for anyone | **only owners on the tab list** (online, near or far), by the name shown there | the id comes from `entity_owner_uuid`; the mod has no web access |
| "Waiting..." and "Something went wrong" while or when the lookup fails | nothing | with the rule above, that text would stand under most pets |
| Trusted players of foxes | not shown | foxes' trusted list is not readable |
| Line drawn with Minecraft's name tag renderer | world text just under the name tag; does not dim when you sneak | |

Minecraft does not tell the client who owns a horse, donkey or mule, so none is shown.

## Better than the original

| What | Proof |
|---|---|
| No web requests | upstream `PetOwnerClient` calls `sessionService().fetchProfile`; this mod has no network capability |
| No error text under pets | test `your own pet shows your name, an offline owner or none shows nothing` |
| A frame with no label allocates nothing | test `a frame with no label allocates nothing` |
