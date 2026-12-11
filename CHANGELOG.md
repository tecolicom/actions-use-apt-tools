## v1.10

- group command output in the log (#8 by @iloveitaly)

## v1.9

- use OS release (ID, VERSION_ID) and architecture instead of kernel
  information in the cache key hash, because hosted runners boot
  various kernels.  Existing caches are rebuilt once.
- show `uname -mrsv` output

## v1.8

- uses actions/cache@v6 (Node.js 24 runtime)

## v1.7

- include `path` parameter in the cache key hash seed

## v1.6

- introduce new `repos` parameter to specify additional repositories

## v1.5

- read dpkg output and archive only existing files,
  to accommodate the output of the dpkg command in ubuntu-24.04.

## v1.4

- call "apt-get update" before install

## v1.3

- uses actions/cache@v4

## v1.1

- Version 1.1

## v0.5

- use `$GITHUB_OUTPUT`
- use "method" parameter in hash seed

## v0.4

- install-and-{cache,archive} action takes run script

## v0.3

- Rename parameter "directory" to "path".

## v0.2

- Introduce **method** parameter and implement new **timestamp**
  method besides default **package** method.

## v0.1

- Version 0.1 release.
