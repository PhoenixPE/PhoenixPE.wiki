# ApplyBitMask

Apply a bitmask to a hex value in a binary string.

## Syntax

```pebakery
ApplyBitMask,<BitArray>,<BitGroup>,<BitMask>[,BitSize]
```

### Arguments

| Argument | Description |
| --- | --- |
| BitArray | A comma separated string of bits in hex format. |
| BitGroup | The specific group of bits to manipulate. This is determined by the 1-based index of the bit group supplied by _BitArray_. **Example:** In order to apply a mask to the value `DB` in `01,DB,1A,4C` we would specify a _BitGroup_ of `2`. |
| BitMask | The hexadecimal bitmask to apply to the specified _BitGroup_. Ex. 0x000020 |
| BitSize | (Optional) Specify the bitsize (8,16,32,64) used. **Default is 32.** |

## Return Codes

| Variable | Description |
| --- | --- |
| #r | Returns _BitArray_ with the specified bitmask applied. |

## Remarks

None.

## Related

[BitClear](./BitClear.md), [BitSet](./BitSet.md), [BitToggle](./BitToggle.md)

## Examples

### Example 1



```pebakery
[Main]
Title=ApplyBitMask Example
Description=Show usage of the ApplyBitMask Command
Author=Homes32
Level=5
Version=1

[Process]
ApplyBitMask,%PrefMask%,6,0x000001,8

```

