# FiiO JM21 EDL Loader

Firehose loader for the FiiO JM21 (Qualcomm SM6225 / Snapdragon 680).
Tested on a JM21: Sahara upload, Firehose communication and eMMC partition table reading.

**[Download loader](fiio-jm21-firehose.bin?raw=true)**

Read the partition table with [bkerler/edl](https://github.com/bkerler/edl):

```sh
edl printgpt --memory=emmc --loader=fiio-jm21-firehose.bin
```

Source: [RenateUSB’s SM6225 loader](https://github.com/bkerler/Loaders/issues/97#issuecomment-2228815680), renamed for the JM21. Original binary preserved. SHA-256: [SHA256SUMS](SHA256SUMS).
