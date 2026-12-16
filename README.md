# libmimalloc-sys, with mimalloc 3.7.2

This is `libmimalloc-sys` 0.1.49 as published on crates.io, with its bundled mimalloc 3.x sources (`c_src/mimalloc/v3`) replaced by [mimalloc v3.7.2](https://github.com/microsoft/mimalloc/releases/tag/v3.7.2). The crate's Rust code and build script are unchanged.

The crate bundles mimalloc 3.3.2, which has two faults that 3.7.2 fixes:

- **A thread's first call can crash.** In 3.3.0 to 3.3.2, a thread mimalloc did not see start (one a host runtime such as a JVM or .NET made, calling into a library built on mimalloc) can crash in `_mi_subproc` with a null thread record on its first allocation ([microsoft/mimalloc#1287](https://github.com/microsoft/mimalloc/issues/1287), [#1288](https://github.com/microsoft/mimalloc/issues/1288)). Fixed in 3.5.3.
- **Large heaps abort.** 3.3.2 refuses the 16 GiB arenas it asks for once a process's heap passes about 120 GiB. It then falls back to one memory mapping per 64 KiB, and the process aborts when it reaches the kernel's mapping limit. [Fixed](https://github.com/microsoft/mimalloc/commit/566fbc1f4d936f197b285f0356bab056f499fe14) in 3.4.0.

To see the change against the published crate:

```sh
curl -sL https://static.crates.io/crates/libmimalloc-sys/libmimalloc-sys-0.1.49.crate | tar xz -C /tmp
git clone https://github.com/infino-ai/libmimalloc-sys /tmp/libmimalloc-sys-fixed
diff -r -x .git -x README.md /tmp/libmimalloc-sys-0.1.49 /tmp/libmimalloc-sys-fixed
```

This repository goes away once a `libmimalloc-sys` release bundles mimalloc 3.5.3 or later.
