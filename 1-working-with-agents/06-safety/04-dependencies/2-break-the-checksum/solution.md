```
shasum: WARNING: 1 computed checksum did NOT match
```

The script stops with exit status 1 (because of `set -e`), and `lib/` contains only `postgresql-42.7.15.jar.part`.

The `.part` file is the important design choice. `build.sh` skips the download whenever `lib/postgresql-42.7.15.jar` exists. If it downloaded straight to that name, a failed check would leave the unverified file in place, and the *next* build would skip both the download and the check and use it. Downloading to a temporary name and renaming only after the check passes means the final file name always refers to a verified file.

That's worth looking for whenever an agent writes a download step: does a failed check leave something behind that a later run trusts? It's an easy mistake to make; an earlier draft of this very script had it.
