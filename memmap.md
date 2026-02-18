# Memorymap

Code: ~/code/rust/memmap/src/raw.rs

//use gf to get back to the file that you we're using


you must have references that are aligned, so if you try to read an unaligned value
such as from a struct


$$
\forall page \in page\_table \Rightarrow page \text{ is mapped}
$$

```rust
#[repr(C, packed)]
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct RawEntry {
    pub size: u32,      // payload size (MB1: >= 20, excludes this size field)
    pub base_addr: u64, // start
    pub length: u64,    // len
    pub typ: u32,       // kind
}

```


and then you create a struct

```rust
let e = RawEntry {
    size: 20,
    base_addr: 0x0000,
    length: 0002,
    typ:  1
}
```


the reference to the fields inside are not valid because it causes unaligned memory access


this is the error that rust gives you




![Rust_error_code_doc](https://doc.rust-lang.org/error_codes/E0793.html)


basically only u64's can be at addresses divisbile by 8 when the struct is packed
that means that the compiler does not insert padding to ensure that each field is at
the correct memory address for example u16 is not at an address divisble by 2;

![E0793 diagram](./images/0793.svg)

