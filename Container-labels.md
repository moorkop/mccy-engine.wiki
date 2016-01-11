## Notes

* The `mccy` prefix below is actually shorthand for the qualified label prefix `me.itzg.mccy`.
* The code that computes the labels is the `buildLabels` method of [ContainersService](https://github.com/itzg/minecraft-container-yard/blob/master/src/main/java/me/itzg/mccy/services/ContainersService.java)

## In use

* mccy : if present, indicates this container is managed by MCCY
* mccy.owner=authenticated username
* mccy.public : if present, declares container to be visible to even non-authenticated users
* mccy.modpack-url=... : when present, advertises the URL where the associated modpack (zip of jars) can be downloaded

## Planned

