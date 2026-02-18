# saturating_sub


## Summary
The gist of this saturating subtraction is that it prevents integer underflow, when using unsigned integers. If you don't care about the value becoming negative or not.
## Invariants
for example,
50 - 100 typically equals -50
this would wrap to 206 in an unsigned integer.
but with a saturating subtract.

it will always clamp to 0 to avoid underflow.
## Gotchas

## Links back to code
