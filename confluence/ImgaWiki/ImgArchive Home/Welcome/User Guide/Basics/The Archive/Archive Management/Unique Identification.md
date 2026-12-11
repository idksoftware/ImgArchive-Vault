# Unique Identification

<https://idk-solutions.atlassian.net/spaces/ImgaWiki/pages/1731919884/Unique+Identification>

* * *

ImgArchive uses unique identifiers for each image. It recognises images in five ways; the reasons follow below.

The five types:

1. Indexes
2. Sequences
3. UUID
4. SHA‑256
5. CRC

These fall into three groups:

* A**rchive housekeeping**
* **Unique identification** outside this archive instance
* **Fingerprinting** the image

# A**rchive housekeeping**

An **index** is a database structure that helps the database find rows more quickly, much like the index at the back of a book helps you find a topic without reading every page. Indexes are commonly created on columns that are searched, filtered, joined, or sorted often.

A **sequence** is a database object that generates a series of unique numbers. Sequences are often used to create unique identifiers, such as primary key values, for new records.

* **Index:** improves read/query performance, but uses extra storage and can make inserts or updates slightly slower because the index must also be maintained.
* **Sequence:** provides the next number in order when requested, helping ensure new records get unique IDs.

In short, an index helps you **find existing data faster**, while a sequence helps you **generate new unique values**.

## Why are they important to ImgArchve

When an image is imported into the archive it receives a sequence number that serves as its unique ID within the archive. If the archive is regenerated, a new sequence number is assigned.

The sequence number is allocated based on the next available image number in the archive. In practice this follows time: each import receives the next sequence number.

This serves as both an index and a sequence number until images are deleted, which creates gaps in the sequence.

Gaps do not change sequence order but break index continuity. In Imgachive there is an index table used to look up the sequence numbers of current images in the archive. Sequence numbers of deleted images are maintained so, if a new import contains deleted images, the fingerprint of the image will optionally prevent it from being re‑included in the archive.

# **Unique identification - UUID**

A **UUID** is a 128-bit identifier standardised as RFC 4122. It is typically represented as a 32-character hexadecimal string split into five groups, e.g.:

`550e8400-e29b-41d4-a716-446655440000`

UUIDs are designed to be **globally unique without requiring a central authority** to coordinate assignment. They can be generated independently on any machine at any time with an extremely low probability of collision.

In the context of ImgArchive, a UUID would serve as a **stable, portable identifier** for an image that remains consistent across archive instances — unlike a sequence number, which is reassigned if the archive is regenerated. This makes it suitable for the "Unique identification outside this archive instance" group listed at the top of the page.

# **Fingerprinting**

ImgArchive fingerprints all images on import for three reasons: to prevent inadvertent duplication, to link metadata to image content, and to detect corrupted files.

The sections below define terms used for the unique identifier.

1. **To stop inadvertent duplication of images in the archive** — When an image is imported, ImgArchive computes its SHA-256 hash and a CRC as a quick pre-check, then compares them to the database. If the same hash exists, the import is rejected or flagged, preventing the same image from being stored twice even if renamed or re-exported.
2. **To uniquely identify an image so metadata can be associated with it** — Because the SHA-256 hash derives from the image's content (not its filename or path), it serves as a stable, content-based identifier. Metadata (captions, tags, dates, etc.) can link to this hash and remain associated with the correct image regardless of moves, renames, or re-exports.
3. **To identify a corrupted image file** — If a stored image is re-hashed and the result differs from the import value, the file has changed — due to storage decay, a failed transfer, or accidental overwrite. The CRC provides a fast first-pass check; the SHA-256 confirms corruption. The import hash is the reference fingerprint; any deviation signals corruption

## Why use two checksums

The primary identifier is the SHA-256 hash. A secondary identifier is a cyclic redundancy check (CRC), which is weaker than SHA-256 but faster to compute.

In practice, the CRC acts as a cheap gate: only when two files share a CRC does ImgArchive compare SHA-256 hashes, keeping deduplication efficient at scale. In practice this is extremely unlikely as can be seen below.

A CRC checksum is quick to calculate and in this implementation 64 bits. That means **9,223,372,036,854,775,807** combinations of checksums can be made. However the likelihood of having the same checksum for two different images files is to frequent when having a CRC as the only means of guaranteeing a unique identification. Something like a hash is more appropriate. However, only if a two CRC match does the hash need to be used. ImgArchive contains a database of CRCs to be used as a lookup of all images in the archive. Any image files with duplicates CRCs are stored together but will have a different hash for their unique identification.    

## Cyclic redundancy checksum (CRC)

CRC is an error-detecting code commonly used in digital networks and storage devices to detect accidental changes to raw data. Blocks of data entering these systems get a short check value (CRC) attached, based on the remainder of a polynomial division of their contents. On retrieval, the calculation is repeated and, in the event the check values do not match, corrective action can be taken against data corruption. The Cyclic redundancy checksum is strong checksum. The version used in ImgArchive is the same is the one used by the PNG image format. In the future ImgArchive will use a 64 bit CRC on the 64 bit versions of the software.

## Cryptographic Hash Functions

Cryptographic hash functions have many information security applications, such as digital signatures, message authentication codes (MACs), and other forms of authentication.

However ImgArchive uses hashing functions to be used as ordinary hash functions for fingerprinting, to detect duplicate data and uniquely identify files. Plus, as a checksum to detect accidental data corruption.

Most cryptographic hash functions are designed to take a block of data in this case an image file of any length as input and produce a fixed-length hash value.

A cryptographic hash function must be able to withstand all known [types of cryptanalytic attack](https://en.wikipedia.org/wiki/Cryptanalysis#Types_of_cryptanalytic_attack). In theoretical cryptography.

### File or data identifiers

A message hash can also serve as a means of reliably identifying a file; several source code management systems, including Git, Mercurial and Monotone, use the sha1 sum of various types of content to uniquely identify them. Hashes are additionly used to identify files on peer-to-peer file sharing networks

They tend to be used in contexts where it is necessary for users to protect themselves against the possibility of forgery by potentially malicious participants.

However this is not a requirement for the archive and it can still be used as a checksum to verify data integrity, but only against unintentional corruption.

## The 3 most used algorithms used for file hashing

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