## Build instructions

- The dependencies of the player use some C libraries for now:
  - [libvpx][1]
  - [libopus][2]
- The player itself uses [sdl2][3] for the A/V output.
- In order to build the bindings you need to have a recent version of [clang][4]
- Currently everything is available only from git:
  ```
  # mkdir rust-av-tree
  # cd rust-av-tree
  # git clone git://github.com/rust-av/rust-av
  # git clone git://github.com/rust-av/vpx-rs
  # git clone git://github.com/rust-av/opus-rs
  # git clone git://github.com/rust-av/matroska
  # git clone git://github.com/rust-av/avp
  # cd avp
  # cargo run ../matroska/assets/bbb-vp9-opus.webm
  ```

### Gentoo

[Gentoo](https://gentoo.org) provides a mean to install multiple clang implementation, in order to tell `rust-bindgen` which one is the one to use the `LIBCLANG_PATH` has to be set:

```
# export LIBCLANG_PATH="/usr/lib/llvm/5/lib64"
```

#### Dependencies
Gentoo provides all the dependencies:
```
# emerge sdl2 opus libvpx clang
```

### Ubuntu
[Ubuntu](https://ubuntu.org) normally provides just a single `libclang.so` so `LIBCLANG_PATH` can remain unset.

#### Dependencies
```
apt install libsdl2-dev libopus-dev libvpx-dev clang
```

[1]: https://www.webmproject.org/
[2]: https://opus-codec.org
[3]: https://libsdl.org
[4]: http://clang.llvm.org/