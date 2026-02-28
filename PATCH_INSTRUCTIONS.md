# Patch Instructions

## Problem
The project fails to build with GCC 13+ due to `-Werror=maybe-uninitialized` errors. The compiler incorrectly reports that variables may be used uninitialized in `packet.c` and `ikev2_parent.c` when using LTO (Link Time Optimization).

## Solution
Apply the provided patch to `PKGBUILD` to add `-Wno-error=maybe-uninitialized` to the compiler flags.

## How to Apply the Patch

### Option 1: Using `git apply`
```bash
git apply 0001-fix-gcc13-maybe-uninitialized-error.patch
```

### Option 2: Using `patch` command
```bash
patch -p1 < 0001-fix-gcc13-maybe-uninitialized-error.patch
```

### Option 3: Manual application
If the above methods fail, manually edit `PKGBUILD`:

1. Open `PKGBUILD` in a text editor
2. Find the `build()` function (around line 83)
3. Add `-Wno-error=maybe-uninitialized` to the `_cf` array

The modified section should look like:
```bash
build() {
  set -u
  cd "${_srcdir}"

  # Disable preprocessor warnings, because the build failed with GCC 13.2
  # Disable maybe-uninitialized errors (false positives with LTO)
  local _cf=(
    -Wp,-w
    -Wno-error=maybe-uninitialized
  )

  CFLAGS="${CFLAGS} ${_cf[*]}" \
  nice make -s "${_bargs[@]}" programs
  set +u
}
```

## Build After Patching
```bash
makepkg -si
```

## Verification
The build should complete successfully without `maybe-uninitialized` errors.
