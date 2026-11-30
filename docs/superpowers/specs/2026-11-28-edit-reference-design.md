# Common reference images for batch editing

## Background & goals

`fwaun-tools dataset edit` applies one instruction to each dataset image. The
built-in Gemini graph currently sends only that image, and the MiniMax H3 graph
wires it as `images.image_1` (`<Picture 1>`). A costume LoRA needs the opposite
split: every character shot keeps its own composition as Picture 1, while the
same front/back/side costume sheets are supplied to every edit.

Add shared reference images to the existing CLI/profile path. The references
are uploaded once per `Editor`, not once per dataset image. The existing output
layout, sidecar copying, skip/force/limit behavior, and custom-template path
remain unchanged.

This feature is limited to the two built-in graphs. There is no GUI editor
configuration in scope and no per-image reference selection.

### Verified repository constraints

- `crates/comfyui/src/edit.rs` owns both built-in graphs and `Editor::new`.
- `workflow::upload_file` returns the string consumed by `LoadImage.image`;
  `Client::upload_image` uses `overwrite=true`.
- `crates/comfyui` already depends on the `image` crate, so local image
  validation/re-encoding needs no new dependency.
- `crates/core/src/config.rs::tests::example_config_documents_every_supported_field`
  requires one `[editor.*]` profile whose key set covers every non-`minimax_h3`
  `EditorProfile` field — currently `[editor.custom]` — so `reference` must be
  present on `[editor.custom]`.
- `cmd_edit` currently constructs `Editor` before its dry-run loop. Its dry-run
  contract is “without contacting ComfyUI”; reference upload must not break
  that guarantee.

### External verification gate

The node spellings below were researched for this design, but this planning
session has no usable network/shell tool and no ComfyUI checkout. They are
therefore **not claimed as independently verified against current ComfyUI
master**. Before changing graph code, the implementation must fetch the
current, commit-pinned ComfyUI sources and record the verified commit in the
implementation report. A discrepancy is an implementation blocker: adjust the
small node-schema constants — and, if `LoadImage` emits a 4-channel tensor
under strict `BatchImagesNode` channel equality, the Gemini reference
normalization channel count (RGB→RGBA) — only if the picture order and
native-subject requirements can still be met; otherwise stop and report the
discrepancy. Do not silently substitute a different resizing/batching
algorithm.

Expected sources to check:

- `BatchImagesNode`: dynamic inputs named `images.image0`,
  `images.image1`, …; strict height/width/channel equality.
- `ResizeAndPadImage`: `image`, `target_width`, `target_height`,
  `padding_color`, `interpolation`; black padding and Lanczos are the intended
  explicit values.
- `GeminiImage2Node`: one batched `images` input and at most 14 total images.
- `MiniMaxH3ImageConditioning`: dynamic slots `images.image_1` through
  `images.image_9`; `image_1` is the edited image, and reference slots preserve
  native aspect while H3 applies its own reference-size encoding. If master
  instead exposes `image_0` through `image_8`, use `image_0` for Picture 1 and
  `image_1` for the first reference, preserving contiguous Picture numbering.
- `LoadImage`: its mask/channel behavior and accepted formats.

These are schema facts, not new user-facing options. They do not justify
shipping guessed wiring.

## Requirements and design

### 1. Configuration and CLI

`EditorProfile` gains an ordered list with an empty serde/default value:

```toml
[editor.costume]
backend = "gemini"
reference = ["costume/front.png", "costume/back.png", "costume/side.png"]
prompt = "Dress the character in <Picture 1> in the costume shown in <Picture 2>, <Picture 3>, and <Picture 4>. Preserve the pose and composition of <Picture 1>."
```

The first reference is `<Picture 2>`, the second `<Picture 3>`, and so on. The
edited dataset image is always `<Picture 1>`; it is never placed in this list.
No automatic prompt text is added.

The CLI gains a repeatable flag:

```sh
fwaun-tools dataset edit ./dataset \
  --reference costume/front.png \
  --reference costume/back.png \
  --prompt 'Dress <Picture 1> in the costume from <Picture 2> and <Picture 3>.'
```

A non-empty CLI list replaces the profile list; it does not append. Absence of
the flag retains the profile list. There is no special clear flag. Relative
paths are resolved from the process working directory, consistently with the
existing `workflow_template` path. Order and duplicate entries are preserved.

The startup banner lists the local paths verbatim in Picture order (after
CLI-over-profile selection, without canonicalisation). Dry-run prints the same
reference list and per-image output plan without uploading or querying ComfyUI.
Missing/unsupported references are reported before any graph is queued or
billed.

### 2. Early validation and one-time preparation

`edit::Options` carries local `Vec<PathBuf>`, not pre-uploaded strings. This
keeps file validation and upload ownership in `Editor` and prevents callers
from accidentally treating a server-side value as a path.

Construction is split into pure option validation/resolution and an explicit
upload step:

1. `Editor::new(opts)` validates prompt/backend/template/reference compatibility,
   reference count, and every local reference file; it stores uploaded values
   as empty initially and performs no network I/O.
2. `Editor::prepare()` uploads references in list order exactly once and stores
   their `LoadImage.image` strings. It is idempotent. A preparation failure is
   returned before `cmd_edit` enters its image loop.
3. `edit_file*` requires prepared references when the list is non-empty and
   otherwise retains the current single-image behavior. The CLI calls
   `prepare()` only after the dry-run branch has been resolved. The public
   `reference_files()` accessor supplies the banner/dry-run paths.

All references are read and decoded locally at `new()`. For Gemini they are
normalized in memory to PNG bytes matching `LoadImage`'s verified channel count
before upload: RGB PNG bytes by default, compositing any alpha channel onto a
black background (matching the black resize padding), or RGBA if the external
verification gate shows `LoadImage` emits a 4-channel subject tensor and strict
`BatchImagesNode` channel equality requires it. This removes the
RGB-JPEG-subject/RGBA-PNG-reference channel mismatch at the batch node without
resizing the subject. The upload uses a `.png` filename (stem plus `.png`, with
a numeric suffix if needed to avoid colliding duplicate basenames). The
original local paths remain what the CLI reports. MiniMax references are
decoded for validation and uploaded in their original encoded form; H3 owns
reference scaling. Unsupported/corrupt images fail locally with the path in the
error. The subject remains decoded by ComfyUI as today, so no subject-side
image conversion or dataset-wide pre-scan is introduced.

Reference upload occurs before the first subject upload. A missing file,
invalid image, incompatible template, or excess count therefore fails before
any edit request is sent/billed. Upload transport errors are ordinary setup
errors, not per-image edit errors.

### 3. Built-in Gemini graph

With no references, emit the current graph byte-for-byte at the JSON-value
level: subject LoadImage `1` directly feeds Gemini node `2`, and SaveImage `3`
is unchanged.

With references, retain nodes `1`–`3` and add deterministic nodes:

- subject LoadImage `1` → GetImageSize `4`;
- each reference gets a LoadImage, then `ResizeAndPadImage`, with
  `target_width = ["4", 0]`, `target_height = ["4", 1]`, explicit black
  padding and Lanczos interpolation;
- `BatchImagesNode` receives subject first in `images.image0`, then each
  resized reference in `images.image1`, `images.image2`, …;
- Gemini node `2`.inputs.images links to the batch node output;
- the subject itself is never resized or padded.

Suggested IDs are reference LoadImages `10`, `20`, … and resize nodes `11`,
`21`, …, with batch node `5`. They are internal constants and must not depend
on a custom template (which is a separate, rejected combination).

The resize is aspect-preserving fit-plus-pad, not a crop. Reference aspect is
thus retained as far as the target canvas allows, while all batch tensors have
the subject’s exact runtime dimensions and normalized channels. Padding is part
of the reference presentation and is documented rather than hidden.

Gemini permits 13 references (14 including the subject). The configured
reference count is checked locally before upload. Excess produces a
`ComfyError::Config` message naming the limit and the actual batch slot
sequence; no partial graph is used.

### 4. Built-in MiniMax H3 graph

With no references, retain the existing graph exactly, including
`ImageScaleToTotalPixels` on Picture 1 and the existing conditioning fields.

With references, add one `LoadImage` per uploaded reference and wire it
straight to the next contiguous dynamic conditioning slot. Under the expected
1-based schema:

```text
images.image_1 = scaled subject       = Picture 1
images.image_2 = first reference      = Picture 2
images.image_3 = second reference     = Picture 3
...
images.image_9 = eighth reference     = Picture 9
```

References do not pass through `ImageScaleToTotalPixels`, `GetImageSize`, or
`ResizeAndPadImage`; their native aspect is retained and H3’s own reference
encoding applies. The subject’s scale/size/sampler behavior is unchanged.

MiniMax permits eight references (nine total images). Excess is a local config
error listing the available `images.image_2`…`images.image_9` slots (or the
verified 0-based equivalents). Do not infer a larger limit from Gemini.

### 5. Errors, compatibility, and tests

A non-empty reference list with `workflow_template` is always a clear
`ComfyError::Config`, regardless of which backend field is present. The custom
workflow keeps complete ownership of its graph and is not rewritten. Empty
references leave template behavior unchanged.

Errors identify the offending path/count and remediation. In particular:

- template + references: remove `reference` or `workflow_template`;
- missing/corrupt reference: path and local decode/read failure;
- too many references: backend maximum and accepted slot names;
- unprepared upload: prepare references before editing.

Tests cover:

- default config and TOML round-trip, ordered references, and the example
  coverage guard;
- CLI replacement semantics (profile retained with no flag, replaced with one
  or more flags);
- no-reference Gemini/MiniMax JSON equality with current fixtures;
- Gemini subject native-size link, channel normalization, reference order,
  resize/pad inputs, batch slot spelling, and Gemini input link;
- MiniMax direct native-aspect reference links, contiguous slots, and unchanged
  subject scaling;
- exact error messages for template+references and both count limits;
- local missing/corrupt reference errors before upload;
- preparation idempotence and dry-run’s zero HTTP calls (using a test server or
  the existing client test style);
- README/example prompts with no references still describe valid behavior.

No live paid API test is required. A local ComfyUI smoke test with one subject
and three references for each backend is the final manual acceptance check,
with node schemas verified first.

## Acceptance criteria

1. One profile or repeated CLI list supplies the same references to every image
   in one run, uploaded once per reference.
2. Picture numbering is stable and documented; the subject is Picture 1.
3. Gemini handles RGB/RGBA references safely and never resizes the subject;
   MiniMax references retain native aspect.
4. Invalid references, incompatible templates, and excess counts fail before a
   billable graph is queued. Dry-run remains offline and lists references.
5. Existing no-reference graphs, custom templates, output files, sidecars, and
   CLI resume/limit behavior are unchanged.
6. `cargo fmt --all -- --check`, `cargo test --workspace`, and
   `cargo clippy --workspace --all-targets -- -D warnings` pass; external node
   schema verification is recorded before the graph implementation is deemed
   complete.

## Risks and open questions

- The ComfyUI node API can change independently of this repository. The
  verification gate and graph tests are mandatory; no silent fallback to
  deprecated `ImageBatch` is allowed.
- Fit-plus-pad can add black borders to Gemini references. This is preferable
  to cropping or distorting a costume sheet, but users should choose clean,
  similarly composed views and inspect a limited run first.
- Local normalization changes reference encoding, not its visible RGB content;
  when normalizing to RGB, alpha is composited onto black (matching the resize
  padding). MiniMax uploads original files, so the two backends can differ
  slightly in color/alpha handling.
- The feature intentionally does not solve custom-template reference injection,
  per-image references, or GUI profile editing.

## Implementation note

This planning environment exposed neither a usable shell nor network access,
so the two documents could not be committed with git here. The controller
should commit them on `feat/edit-reference` before implementation. No product
code was changed by the planning pass.
