# libmimalloc-sys, with mimalloc's 16 GiB arena fix

This is `libmimalloc-sys` 0.1.49 exactly as published on crates.io, plus one mimalloc commit: [fix 16 GiB arena initialization](https://github.com/microsoft/mimalloc/commit/566fbc1f4d936f197b285f0356bab056f499fe14), first released in mimalloc 3.4.0.

The crate bundles mimalloc 3.3.2, which refuses the 16 GiB arenas it asks for once a process's heap passes about 120 GiB. It then falls back to one memory mapping per 64 KiB, and the process aborts when it reaches the kernel's mapping limit. The fix removes that refusal.

To see the change against the published crate:

```sh
curl -sL https://static.crates.io/crates/libmimalloc-sys/libmimalloc-sys-0.1.49.crate | tar xz -C /tmp
git clone https://github.com/infino-ai/libmimalloc-sys /tmp/libmimalloc-sys-fixed
diff -r -x .git -x README.md /tmp/libmimalloc-sys-0.1.49 /tmp/libmimalloc-sys-fixed
```

This repository goes away once a `libmimalloc-sys` release bundles mimalloc 3.4.0 or later.
