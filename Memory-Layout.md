# memlayout

## Summary
This is the memory layout for the vector
## Invariants
They have to go in a particular order, base_addr, length, and type
## Gotchas

## Links back to code


## Where I'm confused
I'm confused about how we're supposed to write the bytes, if we writing to a memory buffer of u8 then how do you know what to read?


Well now that I'm thinking about it, it is 64 bits so each fields just get's written to a 64 bit field regardless of it's size

I guess you do have to manually parse each one, like you have to be like, ohh this is the first field this is the second field then restart from anotehr memory address

actually no it consists of u8's and we have u64's and u32's