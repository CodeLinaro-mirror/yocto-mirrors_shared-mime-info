# Minecraft region filenames

Run in an empty directory with Bash 5 and GNU coreutils (`head`):

```bash
for file in r.{0.1,-12.0,0.-12,-12.-34}.{mcr,mca}; do
    head -c 8192 /dev/zero > "$file"
done
printf 'macroScript Demo (print "Hello")\n' > macro.mcr
printf 'MADP\005\000' > audio.mca
cp macro.mcr r.-x.0.mcr
cp audio.mca r.-.-.mca
```

Both [Region](https://minecraft.wiki/w/Region_file_format) and
[Anvil](https://minecraft.wiki/w/Anvil_file_format) use a 4096-byte location
table followed by 4096 bytes of timestamps. With no chunks, both tables are
zero. The identical bytes test all four sign combinations for each suffix.
There is no distinguishing signature.

The other two samples are a synthetic MAXScript macro and the first six
bytes of a synthetic [Capcom MADP header](https://github.com/vgmstream/vgmstream/blob/master/src/meta/madp.c)
(version 5, little-endian), not playable audio. Neither suffix alone identifies
a region. The renamed copies check that a minus sign followed by a letter
or by no digit at all does not start a coordinate.
