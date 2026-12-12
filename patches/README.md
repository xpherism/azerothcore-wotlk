# PATCHES

- patches in the root `patches` folder are for AzerothCore playerbot branch.
- patches in the `patches` sub folders are for their respective submodules.

## Create patch for submodule (example)

```sh
cd $AC_CODE_DIR/modules/mod-multibot-bridge
git diff > $AC_CODE_DIR/patches/mod-multibot-bridge/HasSpellCooldown-fix.patch
```

## Apply patch for submodule (example)
```sh
cd $AC_CODE_DIR/modules/mod-multibot-bridge
# check first
git apply --stat $AC_CODE_DIR/patches/mod-multibot-bridge/HasSpellCooldown-fix.patch
# apply
git apply $AC_CODE_DIR/patches/mod-multibot-bridge/HasSpellCooldown-fix.patch
```