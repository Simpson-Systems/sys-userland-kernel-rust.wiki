 # When you take a reference to something the original is not able to be dropped. 
```rust


fn main() {
  let s = String::from("Hello world");
  let s_ref = &s;
  drop(s);
  println!("{}", s_ref);
}


```

s loses it's ability to drop because it would invalidate the reference that s_ref is pointing to. 