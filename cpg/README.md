# Cryptology cpg

stub.

## Notes

Obectives
* Secure communication for AGW project
* Mitigate adversarial behaviour for AGW project

## Status
TODO
* <todo: consider, file verification sha md5 gpg for operating system iso images >
* <todo: consider, sha3 algo listing and gnu coreutils version supporting sha3 >


DONE
* <done: consider, intent to commit>
* <done: consider, which are cryptographically secure, this landscape must be changing very quickly with AI assisted decryption algorithems, >

## Libs

* GnuPG, foss implementation of OpenPGP standard
* Gnu, coreutils, foss 

## Output

### Ubuntu 24.04
* See if the hashing utilities are present.
* sha3 preferred over sha2

```
$ b2sum --version
b2sum (GNU coreutils) 9.4
Copyright (C) 2023 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Written by Pádraig Brady and Samuel Neves.

# not cryptogrphically secure
$ md5sum --version
md5sum (GNU coreutils) 9.4
Copyright (C) 2023 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Written by Ulrich Drepper, Scott Miller, and David Madore.

# not cryptogrphically secure
$ sum --version
sum (GNU coreutils) 9.4
Copyright (C) 2023 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Written by Kayvan Aghaiepour and David MacKenzie.

# the unified interface for computing checksums
# preferrd command, replacing standalone tools like sha256sum
# use of digest arguments to --algorithm -a flags `cksum --algorithm=sha256`
$ cksum --version
cksum (GNU coreutils) 9.4
Copyright (C) 2023 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Written by Pádraig Brady and Q. Frank Xia.

# not cryptogrphically secure
$ sha1sum --version
sha1sum (GNU coreutils) 9.4
Copyright (C) 2023 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Written by Ulrich Drepper, Scott Miller, and David Madore.

# cryptogrphically secure, approved; yes, depricated; yes, usage; avoid
# approved beyond 2030; no
$ sha224sum --version
sha224sum (GNU coreutils) 9.4
Copyright (C) 2023 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Written by Ulrich Drepper, Scott Miller, and David Madore.

# cryptogrphically secure, approved; yes, depricated; no
# approved beyond 2030; no
$ sha256sum --version
sha256sum (GNU coreutils) 9.4
Copyright (C) 2023 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Written by Ulrich Drepper, Scott Miller, and David Madore.

# cryptogrphically secure, approved; yes, depricated; no
# approved beyond 2030; yes
$ sha384sum --version
sha384sum (GNU coreutils) 9.4
Copyright (C) 2023 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Written by Ulrich Drepper, Scott Miller, and David Madore.

# cryptogrphically secure, approved; yes, depricated; no
# approved beyond 2030; yes
$ sha512sum --version
sha512sum (GNU coreutils) 9.4
Copyright (C) 2023 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Written by Ulrich Drepper, Scott Miller, and David Madore.

```

## References

* Security, 
* Trust, 
* Cryptology, [WP](https://en.wikipedia.org/wiki/Cryptography), 
* File verification, [WP](https://en.wikipedia.org/wiki/File_verification), 

Public key infrastructure
* Certification authority, centralized model, 
* Digital signature, [WP](https://en.wikipedia.org/wiki/Digital_signature), cryptographic scheme, 
* Public key infrastructure pki, 
* Public key cryptography, 
* Web of trust, alternative to centralized PKI model, gpg, pgp, peer to peer, users sign each others keys, 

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
* md5deep, verify an entire directory of files in a single action, 
* md5sum, [WP](https://en.wikipedia.org/wiki/Md5sum), not crytographically secure, MD5, 128 bit, 
* sum, not cryptographically secure
* cksum, [WP](https://en.wikipedia.org/wiki/Cksum), generate a checksum for a file or stream of data, cryptographically secure using sha-2 algorithem, `cksum --algorithm=sha2`
* sha1sum [WP](https://en.wikipedia.org/wiki/Sha1sum), SHA-1, legacy interface, not cryptographically secure, 
* sha224sum, SHA-2, cryptographic hash, 
* sha256sum, SHA-2, cryptographic hash, industry go to circa q4 2026 
* sha384sum, SHA-2, cryptographic hash, 
* sha512sum, SHA-2, cryptographic hash,
* b2sum, BLAKE2, cryptographic hash, 

Docs - Ubuntu
* Ubuntu security documentation, [WS](https://documentation.ubuntu.com/security/)
* How to verify your Ubuntu download, [WS](https://ubuntu.com/tutorials/how-to-verify-ubuntu#1-overview), tutorial

Regulation - directives, law
* eIDAS, EU, 
* ?, UK

News papers - digital signatures, gpg, pgp, 
* Is GPG a kind of digital signature? [WS](https://security.stackexchange.com/questions/204767/is-gpg-a-kind-of-digital-signature), information security, stackexchange,

## Apendix
Tools info

### GNU coreutils

Versions
```
# installed location
$ command -v cksum
/usr/bin/cksum

$ whereis cksum
cksum: /usr/bin/cksum /usr/share/man/man1/cksum.1.gz

# the latest available version, depending on the distro's package manager
# latest available from apt package manager for Ubuntu 24 Noble distro
$ apt-cache policy coreutils
coreutils:
  Installed: 9.4-3ubuntu6.3
  Candidate: 9.4-3ubuntu6.3
  Version table:
 *** 9.4-3ubuntu6.3 500
        500 http://gb.archive.ubuntu.com/ubuntu noble-updates/main amd64 Packages
        500 http://security.ubuntu.com/ubuntu noble-security/main amd64 Packages
        100 /var/lib/dpkg/status
     9.4-3ubuntu6 500
        500 http://gb.archive.ubuntu.com/ubuntu noble/main amd64 Packages

# the current installed version
$ cksum --version
cksum (GNU coreutils) 9.4
Copyright (C) 2023 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <https://gnu.org/licenses/gpl.html>.
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Written by Pádraig Brady and Q. Frank Xia.
```

Help commands line arguments and flags
```
$ cksum --help
Usage: cksum [OPTION]... [FILE]...
Print or verify checksums.
By default use the 32 bit CRC algorithm.

With no FILE, or when FILE is -, read standard input.

Mandatory arguments to long options are mandatory for short options too.
  -a, --algorithm=TYPE  select the digest type to use.  See DIGEST below.
      --base64          emit base64-encoded digests, not hexadecimal
  -c, --check           read checksums from the FILEs and check them
  -l, --length=BITS     digest length in bits; must not exceed the max for
                          the blake2 algorithm and must be a multiple of 8
      --raw             emit a raw binary digest, not hexadecimal
      --tag             create a BSD-style checksum (the default)
      --untagged        create a reversed style checksum, without digest type
  -z, --zero            end each output line with NUL, not newline,
                          and disable file name escaping

The following five options are useful only when verifying checksums:
      --ignore-missing  don't fail or report status for missing files
      --quiet           don't print OK for each successfully verified file
      --status          don't output anything, status code shows success
      --strict          exit non-zero for improperly formatted checksum lines
  -w, --warn            warn about improperly formatted checksum lines

      --debug           indicate which implementation used
      --help        display this help and exit
      --version     output version information and exit

DIGEST determines the digest algorithm and default output format:
  sysv      (equivalent to sum -s)
  bsd       (equivalent to sum -r)
  crc       (equivalent to cksum)
  md5       (equivalent to md5sum)
  sha1      (equivalent to sha1sum)
  sha224    (equivalent to sha224sum)
  sha256    (equivalent to sha256sum)
  sha384    (equivalent to sha384sum)
  sha512    (equivalent to sha512sum)
  blake2b   (equivalent to b2sum)
  sm3       (only available through cksum)

When checking, the input should be a former output of this program,
or equivalent standalone program.

GNU coreutils online help: <https://www.gnu.org/software/coreutils/>
Full documentation <https://www.gnu.org/software/coreutils/cksum>
or available locally via: info '(coreutils) cksum invocation'
```

### OpenSSL
Can be used for hashing e.g. `openssl dgst --sha256` <todo: consider, confirm use of dgst flag and options>

Versions
```
# Installed location
$ command -v openssl
/usr/bin/openssl

$ whereis openssl
openssl: /usr/bin/openssl /usr/share/man/man1/openssl.1ssl.gz


```

Help
```
$ openssl --help
help:

Standard commands
asn1parse         ca                ciphers           cmp               
cms               crl               crl2pkcs7         dgst              
dhparam           dsa               dsaparam          ec                
ecparam           enc               engine            errstr            
fipsinstall       gendsa            genpkey           genrsa            
help              info              kdf               list              
mac               nseq              ocsp              passwd            
pkcs12            pkcs7             pkcs8             pkey              
pkeyparam         pkeyutl           prime             rand              
rehash            req               rsa               rsautl            
s_client          s_server          s_time            sess_id           
smime             speed             spkac             srp               
storeutl          ts                verify            version           
x509              

Message Digest commands (see the `dgst' command for more details)
blake2b512        blake2s256        md4               md5               
rmd160            sha1              sha224            sha256            
sha3-224          sha3-256          sha3-384          sha3-512          
sha384            sha512            sha512-224        sha512-256        
shake128          shake256          sm3               

Cipher commands (see the `enc' command for more details)
aes-128-cbc       aes-128-ecb       aes-192-cbc       aes-192-ecb       
aes-256-cbc       aes-256-ecb       aria-128-cbc      aria-128-cfb      
aria-128-cfb1     aria-128-cfb8     aria-128-ctr      aria-128-ecb      
aria-128-ofb      aria-192-cbc      aria-192-cfb      aria-192-cfb1     
aria-192-cfb8     aria-192-ctr      aria-192-ecb      aria-192-ofb      
aria-256-cbc      aria-256-cfb      aria-256-cfb1     aria-256-cfb8     
aria-256-ctr      aria-256-ecb      aria-256-ofb      base64            
bf                bf-cbc            bf-cfb            bf-ecb            
bf-ofb            camellia-128-cbc  camellia-128-ecb  camellia-192-cbc  
camellia-192-ecb  camellia-256-cbc  camellia-256-ecb  cast              
cast-cbc          cast5-cbc         cast5-cfb         cast5-ecb         
cast5-ofb         des               des-cbc           des-cfb           
des-ecb           des-ede           des-ede-cbc       des-ede-cfb       
des-ede-ofb       des-ede3          des-ede3-cbc      des-ede3-cfb      
des-ede3-ofb      des-ofb           des3              desx              
rc2               rc2-40-cbc        rc2-64-cbc        rc2-cbc           
rc2-cfb           rc2-ecb           rc2-ofb           rc4               
rc4-40            seed              seed-cbc          seed-cfb          
seed-ecb          seed-ofb          sm4-cbc           sm4-cfb           
sm4-ctr           sm4-ecb           sm4-ofb           
```

