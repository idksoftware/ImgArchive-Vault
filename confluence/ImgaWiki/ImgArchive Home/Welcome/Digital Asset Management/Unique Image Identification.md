# Unique Image Identification

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1756397646/Unique+Image+Identification>

* * *

# ImgArchive unique image identification

## Executive summary

ImgArchive uniquely identifies every image during import. The identifier is used to prevent accidental duplicates, link image metadata to the correct file and detect accidental file corruption. The process uses SHA-256 as the primary image fingerprint and CRC32 as a fast secondary checksum and lookup value.

CRC32 is quick to calculate and useful for detecting accidental changes, but it is not strong enough to be the sole unique identifier for a large archive. SHA-256 provides a much larger identifier space and makes accidental collisions negligible in practice. ImgArchive is designed to guard against accidental duplication and corruption, not against a deliberate attacker attempting to create malicious collisions.

## Purpose

ImgArchive calculates image fingerprints during import for three main reasons:

* to prevent inadvertent duplication of images in the archive;
* to provide a stable identifier that links each image to its metadata;
* to detect accidental corruption of image files.

This approach can be thought of as file fingerprinting.

## How identification works

The primary identifier is generated with the SHA-256 algorithm. ImgArchive also calculates a CRC32 checksum as a secondary value. CRC32 is much faster to calculate, but it is far less collision-resistant than SHA-256 and is used mainly for efficient lookup and accidental corruption detection.

## CRC32 checksums

CRC32 is an error-detecting checksum commonly used in networks, storage systems and image formats to detect accidental changes to data. A short check value is calculated from the file contents and can be recalculated later to confirm whether the data has changed.

ImgArchive uses the same CRC32 variant used by the PNG image format. CRC32 is useful because it is fast, but it is not a cryptographic hash and should not be treated as a secure or globally unique identifier. A future 64-bit version of ImgArchive may use a 64-bit CRC to further reduce accidental checksum collisions.

## Cryptographic hash functions

Cryptographic hash functions are widely used in security systems, including digital signatures, message authentication codes and authentication protocols. In ImgArchive, SHA-256 is used for file fingerprinting: detecting duplicates, linking files to metadata and verifying integrity after accidental corruption.

### File and data identifiers

A hash can reliably identify a file because the same input always produces the same fixed-length output. Source control systems and peer-to-peer networks use hashes in this way to identify content. ImgArchive uses SHA-256 for the same general purpose, but its security goal is limited to identifying files and detecting accidental corruption rather than defending against malicious forgery.

## Why ImgArchive uses two values

CRC32 is fast and compact, so ImgArchive stores CRC values in the database for efficient lookup. Because CRC32 has only 32 bits, different image files can accidentally produce the same CRC value. For that reason, CRC32 is not used as the final unique identifier.

When CRC values match, ImgArchive compares the SHA-256 hashes. Images that share a CRC32 value are grouped together for lookup, but their SHA-256 hashes provide the unique image identification.

## Hash algorithm comparison

MD5: The fastest and shortest generated hash (16 bytes). The probability of just two hashes accidentally colliding is approximately: 1.47*10<sup>-29</sup>.

SHA1: Is generally 20% slower than md5, the generated hash is a bit longer than MD5 (20 bytes). The probability of just two hashes accidentally colliding is approximately: 1*10_<sup>-45</sup>_

SHA256: The slowest, usually 60% slower than md5, and the longest generated hash (32 bytes). The probability of just two hashes accidentally colliding is approximately: _4.3*10<sup>-60</sup>_.

### MD5

MD5 was designed by Ronald Rivest in 1991 to replace an earlier hash function, MD4, and was specified in 1992 as RFC 1321.

The MD5 algorithm is a widely used hash function producing a 128-bit hash value. Although MD5 was initially designed to be used as a cryptographic hash function, it has been found to suffer from extensive vulnerabilities. Collisions against MD5 can be calculated within seconds which makes the algorithm unsuitable for most use cases where a cryptographic hash is required. MD5 produces a digest of 128 bits (16 bytes).

#### The probability for the clash for the md5

The probability for the MD5 algorithm to generate the same number for different images is extremely low. You need to hash about 2^64 values to get a single collision among them, on average, if you don't try to deliberately create collisions. Hash collisions are very similar to the Birthday problem see below.

If you look at two arbitrary values, the collision probability is only 2^64 is 18,446,744,073,709,551,616. That's 17,179,869,184 gigabytes. If in seconds then 584,942,400,000 years from now.

The problem with MD5 is that it is possible to craft two different texts that hash to the same value. But this requires a deliberate attack, and doesn't happen accidentally. And even with a deliberate attack it's currently not feasible to get a plain text matching a given hash.

Resilient against intentional corruption ImgArchive is not designed to be resilient against intentional corruption. Like most hash functions, MD5 can be reversed by brute-force attack. However MD5 is used for digital certificates or identity certificates and to intentional attack a MD5 will take time and a knowledge of cryptographic cyphers.

### SHA-1

SHA-1 was developed as part of the U.S. Government's Capstone project. It was withdrawn by the NSA shortly after publication and was superseded by the revised version, published in 1995. Collisions against the full SHA-1 algorithm can be produced using the shattered attack and the hash function should be considered broken. SHA-1 produces a hash digest of 160 bits (20 bytes).

### SHA-256

SHA-256 is one of the successor hash functions to SHA-1 and is one of the strongest hash functions available. SHA-256 is one of a family of SHA-2 hash functions. SHA-256 is not much more complex to code than SHA-1, and has not yet been compromised in any way. It is defined in the NIST (National Institute of Standards and Technology) standard ‘FIPS 180-4’. NIST also provide a number of test vectors to verify correctness of implementation. SHA-256 and SHA-512 are novel hash functions computed with eight 32-bit and 64-bit words, respectively. They use different shift amounts and additive constants, but their structures are otherwise virtually identical, differing only in the number of rounds.

#### Is it safe to ignore the possibility of SHA collisions in practice?

The usual answer goes thus: what is the probability that a rogue asteroid crashes on Earth within the next second, obliterating civilization-as-we-know-it, and killing off a few billion people? It can be argued that any unlucky event with a probability lower than that is not actually very important.

For instance, if SHA-256 generates one billion messages then the probability is about _4.3*10<sup>-60</sup>_.

A rogue asteroid crash happens about once every 30 million years on average. This leads to a probability of such an event occurring in the next second to about _10<sup>-15</sup>_. That's **45** orders of magnitude more probable than the SHA-256 collision. Briefly stated, if you find SHA-256 collisions scary then your priorities are wrong.

In a security setup, where an attacker gets to choose the messages which will be hashed, then the attacker may use substantially more than a billion messages; however, you will find that the attacker's success probability will still be vanishingly small. **The whole point of using a hash function with a 256-bit output: so that risks of collision can be neglected.**

**The birthday problem**

In probability theory, the birthday problem or birthday paradox concerns the probability that, in a set of a number randomly chosen people, some pair of them will have the same birthday. By the pigeonhole principle, the probability reaches 100% when the number of people reaches 367 (since there are only 366 possible birthdays, including February 29). However, 99.9% probability is reached with just 70 people, and 50% probability with 23 people. These conclusions are based on the assumption that each day of the year (except February 29) is equally probable for a birthday.