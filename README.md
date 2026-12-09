# Unity Asset Studio (iOS)

A dependency-free SwiftUI app that opens Unity asset dumps (`.txt` / `.json`) and
UnityFS archives (`.bundle` / `.assets`) on iPhone, lists their objects, and
edits `bindPoses` `Matrix4x4f` values (`e00` … `e33`) with apply / export /
import / save-copy-with-compression.

No third-party packages — 29 Swift files, only Apple frameworks
(SwiftUI, UIKit, Compression, UniformTypeIdentifiers).

---

## File architecture

```
UnityAssetStudio/
├─ UnityAssetStudio.xcodeproj/          # target + shared scheme
│  └─ xcshareddata/xcschemes/UnityAssetStudio.xcscheme
├─ .github/workflows/build.yml          # CI job: builds an unsigned .ipa on macOS
├─ README.md
└─ UnityAssetStudio/
   ├─ Info.plist                        # file sharing + "Open in place" enabled
   ├─ App/
   │  ├─ UnityAssetStudioApp.swift      # @main, injects AssetStore
   │  └─ RootView.swift                 # TabView: Files / Recents / Search
   ├─ Models/
   │  ├─ Matrix4x4f.swift               # row-major 4x4, e00…e33 labels, parsing
   │  ├─ BindPoseEntry.swift            # one bindPoses[i]: matrix + original + byte offsets
   │  ├─ UnityObjectEntry.swift         # name / Path ID / size / kind / rig-target flag
   │  ├─ DumpDocument.swift             # open document + edit + merge state
   │  └─ AssetStore.swift               # app state: open, import, save, recents
   ├─ Parsers/
   │  ├─ DumpParser.swift               # format detection (container / UnityFS / txt / json)
   │  ├─ DumpTextParser.swift           # tolerant line parser + bindPoses extraction
   │  └─ DumpJSONParser.swift           # recursive walk, alias-aware
   ├─ Services/
   │  ├─ MatrixPatchService.swift       # float32 LE read/write into payload bytes
   │  ├─ DumpExporter.swift             # re-export .txt / .json (round-trippable)
   │  ├─ SaveCopyService.swift          # "Save copy" pipeline (dump + archive repack)
   │  ├─ UnityFSBundle.swift            # UnityFS header/block/node parse + rebuild
   │  ├─ CompressedContainer.swift      # .zakdump container (magic/version/algo/size)
   │  └─ RecentFilesStore.swift         # security-scoped bookmarks
   ├─ Compression/
   │  ├─ CompressionChoice.swift        # none / LZ4 / LZ4HC / LZMA (+ Unity flags)
   │  ├─ LZ4Codec.swift                 # pure Swift LZ4 block encoder/decoder
   │  └─ LZMACodec.swift                # Apple Compression framework wrapper
   ├─ Support/
   │  ├─ AppError.swift                 # user-facing errors
   │  └─ ByteReader.swift               # big-endian reader + writer
   └─ Views/
      ├─ FileBrowserView.swift          # On My iPhone browser + UIDocumentPicker
      ├─ RecentFilesView.swift          # recent files via bookmarks
      ├─ SearchView.swift               # search objects / path IDs / files
      ├─ ObjectListView.swift           # object list, rigs pinned + highlighted
      ├─ MeshBindPoseView.swift         # bindPoses list, export/import/save actions
      ├─ MatrixEditorView.swift         # 4x4 grid, Apply edition, revert, copy
      ├─ SaveCopyView.swift             # compression picker + share sheet
      └─ Components.swift               # badges, size formatter, status pill
```

## Reading a dump

`DumpParser.load(url:)` sniffs the file and dispatches:

1. `ZAKD` magic → unwrap the compressed container first.
2. `UnityFS` magic → `UnityFSBundle.parse` (blocks decompressed, nodes listed as objects).
3. First non-space char `{` or `[` → `DumpJSONParser`, falling back to the text parser.
4. Otherwise `DumpTextParser`.

The text parser accepts objects declared as key/value:

```
Name: BaseBoneMale_Mesh
Path ID: -1234567
Size: 4096
Type: Mesh
```

or as rows (`name | pathID | size`, `name  pathID  size`), plus banner headers
(`--- BaseBoneMale_Mesh ---`). Matrices are read from the first
`bindPoses` / `m_BindPose` section in the object's block: 16 floats per matrix,
either labelled (`e00: 1  e01: 0 …`), plain rows, or bracketed
(`[[…],[…],[…],[…]]`). A `offset=0x…` annotation on a matrix line is stored so
edits can be written back into the binary later.

## Editing and writing back

`MatrixEditorView` keeps a 16-cell draft, validates every cell as a number, then
calls `AssetStore.applyMatrix` → `DumpDocument.updatePose`. Edits never touch the
file until you save.

"Save copy" (`SaveCopyService`) can produce two independent outputs:

- **Dump** — `.txt` or `.json`; with LZ4 / LZ4HC / LZMA it is wrapped in a
  `.zakdump` container (the app reopens it transparently).
- **Archive** — if the loaded file was a UnityFS bundle, edited matrices are
  patched into the payload at their recorded offsets and the whole archive is
  rebuilt block by block with the chosen compression (header, block table, node
  table and total size all recomputed). The payload length must be unchanged —
  it always is when you only rewrite float values.

## Compression

| Option | Dump | Archive |
|---|---|---|
| No compression | plain file | blocks stored raw (flag 0) |
| LZ4 | LZ4 block in `.zakdump` | block flag 2 |
| LZ4HC | deeper hash-chain search, same block format | block flag 3 |
| LZMA | `COMPRESSION_LZMA` in `.zakdump` | block flag 1 |

`LZ4Codec` is a from-scratch block-format implementation (token / literal run /
16-bit offset / match length, `MFLIMIT = 12`, last 5 bytes always literals) so
there is no external dependency and no `liblz4` bridging.

## Build

### Xcode (local)

```bash
open UnityAssetStudio.xcodeproj
# select your team in Signing & Capabilities, plug in a device, Run
```

Command line (unsigned, device build):

```bash
xcodebuild -project UnityAssetStudio.xcodeproj -scheme UnityAssetStudio \
  -configuration Release -sdk iphoneos -derivedDataPath build \
  CODE_SIGNING_ALLOWED=NO build

mkdir -p Payload && cp -R build/Build/Products/Release-iphoneos/UnityAssetStudio.app Payload/
zip -qry UnityAssetStudio-unsigned.ipa Payload
```

### GitHub Actions (no Mac required)

Push the repo, run the **Build unsigned IPA** workflow. It produces
`UnityAssetStudio-unsigned.ipa` as an artifact. Install it with any signing tool
you already use (the same way you re-sign other IPAs) — the app itself carries no
entitlements beyond the defaults.

## Known limits

- Xcode 14+/SDK 16+ required; deployment target is iOS 16.0.
- No asset catalog → no app icon. Add `Assets.xcassets` + `AppIcon` before shipping.
- LZMA relies on Apple's `COMPRESSION_LZMA`, which writes raw LZMA1 without the
  13-byte `.lzma` header — the same shape Unity stores. If a third-party decoder
  expects the header, prepend it.
- Rebuilding an archive keeps the original 16-byte info hash; Unity itself does
  not verify it at load time.
- Editing works on the numbers; it does not re-encode meshes, so vertex/index
  data is untouched.
