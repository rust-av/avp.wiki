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

The [gentoo](https://gentoo.org) users may have to issue:
```
export LIBCLANG_PATH="/usr/lib/llvm/5/lib64"
```

or similar.


[1]: https://www.webmproject.org/
[2]: https://opus-codec.org
[3]: https://libsdl.org
[4]: http://clang.llvm.org/