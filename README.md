# AOT tools

Two Dart command-line tools prepare patches for different runtime formats.
Use `open_aot_patch_tools` to package and reconstruct snapshots or bytecode.
Use `ios_linker` to find ARM64 code a patch can reuse from an iOS release
and write a binary link table. The two `link` commands produce different files.

This is an independent implementation from the Tony Cloud Shorebird forks.
It includes no proprietary Shorebird binaries. Compatibility with the
commercial tools or service is unverified.

## Run the tests

Use a current stable Dart 3 SDK. The patch package declares Dart ^3.9.0.
Run these commands from the repository root in a POSIX shell.

```sh
dart pub get
(cd packages/open_aot_patch_tools && dart test)
(cd tools/ios_linker && dart pub get && dart test/dd_select_packages_test.dart)
```

Only the patch package uses the root pub workspace. Run its tests from the
package directory so they can read the frozen, public development fixture in
`packages/shorebird_code_push_protocol/test/fixtures`. The linker is a separate
Dart package with no external dependencies. Its `test/runtime` programs are
inputs for compiler and runtime integration tests in the original workspace.

## Reconstruct a patch

Try a round trip with small sample files. The example checks the packaging
format without a compiler, Flutter installation or device.

```sh
(
  set -eu
  cd packages/open_aot_patch_tools
  tmp=$(mktemp -d)
  trap 'rm -rf "$tmp"' EXIT
  printf 'release' > "$tmp/base"
  printf 'update' > "$tmp/patch"
  dart run open_aot_patch_tools link \
    --base="$tmp/base" --patch="$tmp/patch" --output="$tmp/artifact.json" \
    --app-id=example --app-build-id=1 --flavor-id=demo --license-type=free \
    --sdk-hash=example --target-os=linux --target-arch=x64
  dart run open_aot_patch_tools dump-blobs \
    --input="$tmp/artifact.json" --base="$tmp/base" --output="$tmp/result"
  cmp "$tmp/patch" "$tmp/result"
)
```

For a real patch, supply the release and patch bytes and the corresponding
build, SDK, target and flavor metadata. The `native-aot` mode selects an empty
payload, a binary diff or the full snapshot. The `dart-bytecode-interpreter`
mode always stores the full bytecode payload. iOS requires an explicit
`--runtime-mode`. Native snapshot replacement on iOS is for development only.

Run `dart run open_aot_patch_tools --help` in the package directory for
`compile-patch`, `encrypt` and `verify` options. Compilation requires a compatible
external `gen_snapshot` and kernel file. Encryption wraps the payload and
authenticates metadata with AES-256-GCM. Use a fresh nonce for each encryption
with the same key. Pass `--base` to `verify` to check the reconstructed patch
hash. The application must handle publisher authentication and key provisioning.

## Link an iOS release and patch

The linker needs a release Mach-O or ELF, a patch ELF and a matching pair of
`#osb-link-info 2` sidecars from a compatible `gen_snapshot` with
`--print_link_info_to`. Supply your own files in place of the example names.
Run the commands from `tools/ios_linker`.

```sh
dart bin/ios_linker.dart info --base App.framework/App --link App.link
dart bin/ios_linker.dart link \
  --base App.framework/App --base-link App.link \
  --patch-elf patch.elf --patch-link patch.link \
  --out patch.vmcode --report report.json
dart bin/ios_linker.dart check \
  --base App.framework/App --base-link App.link \
  --patch-elf patch.elf --patch-link patch.link --vmcode patch.vmcode
```

The release and patch sidecars must agree on the compiler snapshot hash and
features. The linker compares ARM64 instructions and branch destinations,
then writes a [v1 container](tools/ios_linker/lib/src/vmcode.dart) with a
128-byte header, a table of reusable code ranges and the complete patch ELF
aligned to 16 KiB. The header binds the release text and patch ELF by SHA-256.
Use `--gate-count` with both `link` and `check` if your runtime's gate capacity
differs from the default of 131072.

The `ios-aot-link` runtime executes linked code from the release and simulates
the remaining ARM64 instructions. It requires a matching engine and compiler.
This repository ships neither. The standalone tests do not establish device
behavior or App Store acceptance.

## Sources and licenses

- `tony-cloud/shorebird` at `8ba1276f`, a fork of
  [shorebirdtech/shorebird](https://github.com/shorebirdtech/shorebird),
  supplied `packages/open_aot_patch_tools` and the public test fixture from
  `packages/shorebird_code_push_protocol/test/fixtures/selection-v3/content`.
- `tony-cloud/shorebird-workspace` at `fa504dd` supplied `tools/ios_linker`
  and its Dart fixtures. Workspace-specific Python scripts are omitted.

The [patch design](packages/open_aot_patch_tools/doc/open_aot_patch_design.md)
retains the original workspace-relative paths. Its references to
`shorebird/OPEN_SOURCE_REPLACEMENTS.md`,
`dart-sdk/docs/shorebird-structural-patching.md` (SDK revision `adc517ba05e`)
and `docs/PLATFORM_TESTING.md` refer to files outside this repository.

The source is licensed under [MIT](LICENSE-MIT) or
[Apache 2.0](LICENSE-APACHE), at your option. Third-party dependencies
retain their own licenses.
