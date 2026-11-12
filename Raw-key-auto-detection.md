# Raw Key Auto-Detection

A device first set up by a build that used raw encryption keys stores those keys at a fixed byte length. When a later
build changes the fstab to hardware-wrapped keys, vold tries to unwrap the stored raw key and fails. The device cannot
decrypt `/data` after the update.

The `rawkey_autodetect_length` fstab flag solves this. Vold checks the byte length of the first stored key of each
encryption layer (the system DE key for file encryption, the metadata key for metadata encryption). When that key has
exactly the length the flag specifies, vold uses raw keys for that layer. A freshly formatted device has no stored key,
so vold generates a key of the type the fstab names (for example `wrappedkey_v0`). Existing installs keep raw keys and
new installs get wrapped keys.

## How it works

1. Vold reads the fstab entry for `/data` and finds the `rawkey_autodetect_length=<N>` flag.
2. Vold retrieves or generates the first key of each encryption layer.
3. If the key already existed on disk and has exactly N bytes, vold sets the key type to raw for that whole layer.
4. If the key did not exist (fresh install), vold generates a key of the type the encryption options specify and the
   flag has no effect.

## Commits

**fs_mgr** -- fstab flag parsing:
https://github.com/halogenOS/android_system_fs_fs_mgr/commit/bd9e255b430fbe77ae3215819a97a1633c1698ac

**vold** -- key type detection at mount time:
https://github.com/halogenOS/android_system_vold/commit/a7b79389024ea6d6ed25508891b03925c6b045ff

The vold commit depends on the hardware-wrapped key support already present in vold. A tree that does not have the
wrapped key changes in `system/vold` (the `KeyType::kHwWrappedV0` and `KeyType::kHwWrapped` paths in `KeyUtil.cpp` and
`MetadataCrypt.cpp`) must bring those in first.

## Device tree

Add `rawkey_autodetect_length=<N>` to the fs_mgr flags column of every `/data` line in the device fstab. N is the byte
length of the raw key the device stored. For an AES-256-XTS key that length is 64 bytes. Verify the length on the
target device before choosing a value.

```
/dev/block/...    /data    f2fs    ...,rawkey_autodetect_length=<N>    ...
```

The flag sits alongside the existing encryption flags. It does not replace them.
