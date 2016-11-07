The Classic BlockDB format is relatively simple, with the format just consisting of a sequence of 16 byte blocks.<br/>
The blocks are in the order: _BlockDB header_, then a variable number of _BlockDB entry_.

##### BlockDB header block
```
8  | Format identifier "CBDB_MCGb"
2  | Format version, currently '1'
2  | Width of the map
2  | Height of the map (vertical)
2  | Length of the map
```

##### BlockDB entry block
```
4  | Player ID
4  | Packed index (x + width * (z + y * length))
4  | Time delta in seconds from reference point (first second of year 2000)
1  | Old raw block ID
1  | New raw block ID
2  | Flags
```

#### BlockDB entry flags
```
Bit 0  | Block was manually placed
Bit 1  | Block was painted
Bit 2  | Block was drawn
Bit 3  | Block was replaced
Bit 4  | Block was pasted
Bit 5  | Block was cut
Bit 6  | Block was filled
Bit 7  | Block was restored
Bit 8  | Block was undo of other
Bit 9  | Block was undo of self
Bit 10 | Block was redo of self
Bit 11 | Unused (physics change?)
Bit 12 | Unused
Bit 13 | Unused
Bit 14 | Old block is a custom block id
Bit 15 | New block is a custom block id 
```