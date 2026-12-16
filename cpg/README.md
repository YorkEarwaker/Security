# Cryptology cpg

stub.

## Notes

Obectives
* Secure communication for AGW project
* Mitigate adversarial behaviour for AGW project

## Status
TODO
* <todo: consider, file verification sha md5 gpg for operating system iso images >

DONE
* <done: consider, intent to commit>

## Libs

* GnuPG, foss implementation of OpenPGP standard
* Gnu, coreutils, foss 

## Output

### Ubuntu 24.04
* See if the hashing utilities are present.
* <todo: consider, which are cryptographically secure, this landscape must be changing very quickly with AI assisted decryption algorithems, >

```
$ b2sum --version
b2sum (GNU coreutils) 9.4
Copyright (C) 2023 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Written by Pádraig Brady and Samuel Neves.

$ md5sum --version
md5sum (GNU coreutils) 9.4
Copyright (C) 2023 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Written by Ulrich Drepper, Scott Miller, and David Madore.

$ sum --version
sum (GNU coreutils) 9.4
Copyright (C) 2023 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Written by Kayvan Aghaiepour and David MacKenzie.

$ cksum --version
cksum (GNU coreutils) 9.4
Copyright (C) 2023 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Written by Pádraig Brady and Q. Frank Xia.

$ sha1sum --version
sha1sum (GNU coreutils) 9.4
Copyright (C) 2023 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Written by Ulrich Drepper, Scott Miller, and David Madore.

$ sha224sum --version
sha224sum (GNU coreutils) 9.4
Copyright (C) 2023 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Written by Ulrich Drepper, Scott Miller, and David Madore.

$ sha256sum --version
sha256sum (GNU coreutils) 9.4
Copyright (C) 2023 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Written by Ulrich Drepper, Scott Miller, and David Madore.

$ sha384sum --version
sha384sum (GNU coreutils) 9.4
Copyright (C) 2023 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Written by Ulrich Drepper, Scott Miller, and David Madore.

$ sha512sum --version
sha512sum (GNU coreutils) 9.4
Copyright (C) 2023 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Written by Ulrich Drepper, Scott Miller, and David Madore.

```

## References

* Cryptology, [WP](https://en.wikipedia.org/wiki/Cryptography), 
* File verification, [WP](https://en.wikipedia.org/wiki/File_verification), 

Hashing
* Hash, [WP](https://en.wikipedia.org/wiki/Checksum), aka: hash value, checksum, digest, fingerprint, fixed length output produced by a hash function. 
* Hash algorithm, implementation of a has function, sha256, md5, 
* Hash collision, [WP](https://en.wikipedia.org/wiki/Hash_collision), aka hash clash, error, a has table has the same hash value for two distinct pieces of data, 
* Hash function, mathematical function, map or arbitrary sized input to fixed sized output, 
* Hash function, cryptographic, 
* Hash function, non cryptographic, aka: hash table, count schetch, 
* Hash table, data structure, used by hash functions for fast key value lookups, 
* List of hash functions, [WP](https://en.wikipedia.org/wiki/List_of_hash_functions), 

Unix
* hash, [WP](https://en.wikipedia.org/wiki/Hash_(Unix)) cli, hash table, non cryptographic,  
* md5sum, [WP](https://en.wikipedia.org/wiki/Md5sum), not crytographically secure, MD5, 128 bit, 
* sum, not cryptographically secure
* cksum, [WP](https://en.wikipedia.org/wiki/Cksum), generate a checksum for a file or stream of data, not cryptographically secure
* sha1sum [WP](https://en.wikipedia.org/wiki/Sha1sum), SHA-2, cryptographic hash, 
* sha224sum, SHA-2, cryptographic hash, 
* sha256sum, SHA-2, cryptographic hash, go to
* sha384sum, SHA-2, cryptographic hash, 
* sha512sum, SHA-2, cryptographic hash,
* b2sum, BLAKE2, cryptographic hash, 

Docs - Ubuntu
* Ubuntu security documentation, [WS](https://documentation.ubuntu.com/security/)
* How to verify your Ubuntu download, [WS](https://ubuntu.com/tutorials/how-to-verify-ubuntu#1-overview), tutorial

