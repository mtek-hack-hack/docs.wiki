Firmware images for Mediatek mobile ARM SoC use few formats, which are (tried to) discussed below.

# Physical level

On the physical level, a firmware, consisting of various components, is stored in some kind of non-volatile memory (ROM). Various ROM technologies are supported - NOR, NAND, Serial SPI, EMMC, each internal and external to SoC. A ROM is is essentially a flat array of bytes, so there should be means to structure it. Well-known way to do that is by using "partition table". And bigger, Android-targeted SoCs definitely do that, but smaller devices may happen not to (unconfirmed).

# GFH aka MMM

GFH is "General File Header" or something. It has a signature bytes of "MMM" to easily distinguish it. On a local level, GFH just allows to encode type, size, and version number of a particular (usually small) data structure, followed by its actual data. However, GFH is used for top-level partition of firmware, using a particular GFH structure:

## GFH_FILE_INFO

FILE_INFO is GFH with type 0, and data containing offset and size of "raw" data.

## Structure of a firmware component

```
GFH type=0 (FILE_INFO)
zero or more other GFHs
raw data content, as pointed by FILE_INFO
```

## Interpretation of GFHs

While the above scheme appears to be generic in-place partitioning scheme, various firmware code not necessarily interpret it in such generic manner. In many places, particular GFH types and their order is hardcoded (they are defined as C structures and accessed in such way).

