# HW6 · Toy filesystem

CISC 3320 Operating Systems

Use Python 3.10 or newer. No third-party packages are required.

```sh
python3 -m unittest -v test_toyfs
python3 toyfs.py --image hw6.img
```

Try `mkdir /docs`, `write /docs/note hello`, `ls /docs`, `cat /docs/note`,
`stat /docs/note`, `fsstat`, `check`, `save` and `exit`. Run the same program
again to open the image at startup. `load` discards the current in-memory changes
and reloads the last saved image. `rm` removes a file or an empty directory.
`write` creates or replaces a file. All toy paths start with `/`.

The bytearray contains a little-endian superblock, block and inode bitmaps,
64-byte inodes, directory records and data blocks. The inode's ten direct
256-byte blocks hold up to 2,560 bytes. One single indirect block holds another
64 block addresses, giving a 18,944-byte limit. First-fit searches from the
lowest data block. A failed update restores the disk bytes, and the checker
compares root-reachable inodes and block references with their allocation bits.
