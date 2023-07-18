```rust
  // TODO Add ABI Check iparent.get_ABI
  if(parent.get_abi () != Rust::ABI::C){
      rust_error_at(function.get_locus(), ErrorCode ("E0045"),
                    "C-variadic function must have C or cdecl calling convention");
  }
  printf("\n I am here, %s, %d\n", __FILE__, __LINE__);
  // prinitng value of flags
    printf("\n flags = %d\n", flags);
```