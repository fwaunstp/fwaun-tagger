# Implementation plan: common edit references

Base branch: `main`. Feature branch: `feat/edit-reference`.

This plan implements `docs/superpowers/specs/2026-11-28-edit-reference-design.md`.
Do not start graph edits until Task 1 has verified the external node schema.
The feature must land as one core/comfyui/cli/example/README/CHANGELOG commit,
with an earlier planning-document commit if these documents are committed
separately.

## File Structure

| File | Responsibility |
|---|---|
| `crates/core/src/config.rs` | Add ordered `EditorProfile.reference`, defaults, round-trip assertions, and example-field coverage fixture. |
| `crates/core/fwaun-tools.toml.example` | Add `reference = []` to the full-coverage `[editor.custom]` profile and add a commented costume-oriented example under `[editor.minimax]` without changing existing no-reference prompts. |
| `crates/comfyui/src/edit.rs` | Validate/prepare references, upload once, normalize Gemini channels, and build both reference-aware built-in graphs. |
| `crates/cli/src/main.rs` | Add repeatable `--reference`, extract and test profile-override semantics, prepare only real runs, print references including dry-run, and test dry-run zero-HTTP end-to-end. |
| `README.md` | Add the CLI flag and concise shared-reference usage/Picture ordering documentation. |
| `README.ja.md` | Japanese equivalent of the user-facing documentation. |
| `CHANGELOG.md` | Add one `[Unreleased]` `Added` entry. |
| `docs/superpowers/specs/2026-11-28-edit-reference-design.md` | Approved design and external verification gate. |
| `docs/superpowers/plans/2026-11-28-edit-reference-plan.md` | This execution plan. |

No GUI or workflow-template parser changes are planned.

## Task 1 — Pin and verify ComfyUI schemas

**Files:** implementation report only; no product files.

Run from the repository root with network access:

```sh
git switch -c feat/edit-reference
curl -fsSL https://api.github.com/repos/Comfy-Org/ComfyUI/commits/master \
  -o /tmp/fwaun-comfy-master.json
COMMIT=$(python3 -c 'import json; print(json.load(open("/tmp/fwaun-comfy-master.json"))["sha"])')
printf '%s\n' "$COMMIT"
curl -fsSL "https://api.github.com/repos/Comfy-Org/ComfyUI/git/trees/$COMMIT?recursive=1" \
  -o /tmp/fwaun-comfy-tree.json
python3 - <<'PY'
import json
for x in json.load(open('/tmp/fwaun-comfy-tree.json'))['tree']:
    p=x['path']
    if p.endswith('.py') and any(k in p for k in ('gemini','minimax','image','nodes')):
        print(p)
PY
```

Fetch the located source files using
`https://raw.githubusercontent.com/Comfy-Org/ComfyUI/$COMMIT/<path>` and inspect
their class definitions, `INPUT_TYPES`, dynamic-slot code, and image tensor
handling. Confirm:

1. `BatchImagesNode` slot names are `images.image0`, `images.image1`, … and
   it rejects unequal H/W/C.
2. `ResizeAndPadImage` exact class and input keys/defaults; verify black
   `padding_color` and the exact accepted Lanczos enum string.
3. Gemini maximum total image count is 14.
4. MiniMax total slots and 0/1-based indexing; determine whether H3 resizes
   reference images internally without requiring subject dimensions.
5. `LoadImage` output channels/mask handling.

Record the commit SHA, paths, and relevant quoted lines in the implementer
report. Expected result: exact schema strings replace every “expected” value
in the design. If the graph cannot preserve Picture order/native subject with
those actual nodes, stop and return the discrepancy rather than improvising.

Commit point: none unless the design needs a narrowly scoped factual correction;
then commit that documentation correction as `docs: verify edit reference node schemas`.

## Task 2 — Core profile and example coverage

**Files:**

- `crates/core/src/config.rs`
- `crates/core/fwaun-tools.toml.example`

Add this field beside `prompt` in `EditorProfile`:

```rust
    /// Shared reference images uploaded once and supplied to every edit.
    /// Element 0 is `<Picture 2>`; the dataset image is `<Picture 1>`.
    /// Only the built-in Gemini and MiniMax H3 graphs support this field.
    #[serde(default)]
    pub reference: Vec<PathBuf>,
```

Add `reference: Vec::new(),` to `EditorProfile::default`, and
`reference: vec![PathBuf::from("front.png"), PathBuf::from("back.png")],`
to `full_editor`. Add explicit tests adjacent to the other config tests:

```rust
#[test]
fn editor_reference_defaults_empty_and_preserves_order() {
    let p: EditorProfile = toml::from_str("prompt = \"p\"").unwrap();
    assert!(p.reference.is_empty());

    let p: EditorProfile = toml::from_str(
        "prompt = \"p\"\nreference = [\"front.png\", \"back.png\", \"side.png\"]",
    )
    .unwrap();
    assert_eq!(
        p.reference,
        vec![PathBuf::from("front.png"), PathBuf::from("back.png"), PathBuf::from("side.png")]
    );
    let encoded = toml::to_string(&p).unwrap();
    let round_trip: EditorProfile = toml::from_str(&encoded).unwrap();
    assert_eq!(round_trip.reference, p.reference);
}
```

In `crates/core/fwaun-tools.toml.example`:

1. Under `[editor.custom]` (the full-coverage `[editor.*]` profile required by
   `example_config_documents_every_supported_field`, which checks that a single
   `[editor.*]` table covers every non-`minimax_h3` `EditorProfile` key), add
   an uncommented `reference = []` (an empty list alongside `workflow_template`
   is allowed by spec §5) with a comment noting that a non-empty `reference`
   list is rejected when `workflow_template` is set:

   ```toml
   # Shared reference images (built-in graphs only; a non-empty list cannot be
   # combined with `workflow_template`).
   reference = []
   ```

2. Under `[editor.minimax]`, add a commented costume-LoRA example showing three
   ordered paths and `<Picture 2>`–`<Picture 4>` prompt wording:

   ```toml
   # Shared references (uploaded once per run): first entry is <Picture 2>,
   # second <Picture 3>, etc. The dataset image remains <Picture 1>.
   # reference = ["costume_front.png", "costume_back.png", "costume_side.png"]
   # For a costume pass, use a prompt such as:
   # "Dress the character in <Picture 1> in the costume shown by <Picture 2>,
   #  <Picture 3>, and <Picture 4>. Keep the original pose and composition."
   ```

Do not modify either existing built-in prompt.

Verify:

```sh
cargo test -p fwaun-tools-core editor_reference_defaults_empty_and_preserves_order
cargo test -p fwaun-tools-core example_config_documents_every_supported_field
```

Expected: both pass, with `[editor.custom]` covering every non-`minimax_h3`
`EditorProfile` field including `reference`. Commit as
`feat: add shared edit reference profile setting` only if committing tasks
individually; otherwise leave staged for the single feature commit. Record in
the Task 2 implementer report which convention was taken (committed individually
vs. left staged/unstaged for Task 6) so Task 6 neither double-adds nor misses
staged changes.

## Task 3 — Reference-aware ComfyUI editor

**File:** `crates/comfyui/src/edit.rs`

### Options and prepared state

Add to `Options`:

```rust
    /// Local shared reference files, ordered as Picture 2 onward.
    pub reference: Vec<PathBuf>,
```

Add private prepared state to `Workflow` or `Editor` using one concrete shape:
`Editor` owns `reference_files: Vec<PathBuf>` and
`prepared_references: std::cell::OnceCell<Vec<String>>`. `OnceCell` preserves
`&self` edit methods and makes `prepare()` idempotent. If borrow rules make
this awkward, use `RefCell<Option<Vec<String>>>`; do not introduce async or a
new mutex for this single-threaded batch path.

`Editor::new` performs all validation before constructing the workflow:

```rust
if opts.workflow_template.is_some() && !opts.reference.is_empty() {
    return Err(ComfyError::Config(
        "reference images cannot be combined with workflow_template; remove `reference` or `workflow_template`".into(),
    ));
}
```

Use verified constants:

```rust
const GEMINI_MAX_IMAGES: usize = 14;
const MINIMAX_MAX_IMAGES: usize = 9; // adjust only to verified source
```

Validate `opts.reference.len() + 1` against the selected built-in maximum.
Error strings must contain `reference`, the backend name, the maximum, and the
verified reference slot names. Validate every reference path with `fs::read`
and `image::load_from_memory`; attach the path to a `ComfyError::Config`.
Store the local paths for reporting.

Expose:

```rust
pub fn reference_files(&self) -> &[PathBuf] { &self.reference_files }
```

Add `pub fn prepare(&self) -> Result<()>`. If empty, return `Ok(())`. If the
cell is already initialized, return `Ok(())`. Otherwise upload in order and
store the returned strings. For Gemini, normalize decoded pixels to PNG bytes
matching `LoadImage`'s verified channel count — RGB8 by default (compositing
any alpha onto a black background, matching the resize padding), or RGBA8 if
Task 1 shows `LoadImage` emits a 4-channel tensor and strict `BatchImagesNode`
channel equality requires it — PNG-encoded into `Cursor<Vec<u8>>` before
`Client::upload_image`, using a `.png` name and unique names for duplicate
basenames. For MiniMax upload original bytes using `workflow::upload_file`. If
an upload fails, do not mark the cell prepared; a later call may retry.
`edit_file_with_prompt` calls `self.prepared_references.get()` and returns a
config error if references are non-empty and not prepared; no per-image upload
is allowed.

For CLI construction the sequence is `Editor::new` → print plan/reference files
→ dry-run exit/loop → `editor.prepare()` before the real image loop. Library
callers are responsible for `prepare()`; the error must explicitly mention it.

### Graph data

Store prepared uploaded strings in the built-in variants or pass them from
`Editor` to a private `build_graph_with_references(input, prompt, refs)`. Keep
the existing `Workflow::build_graph` test helper by delegating with an empty
slice. No-reference JSON must remain exactly current behavior.

Gemini with refs must create:

```text
1 LoadImage(subject)
4 GetImageSize(image = [1, 0])
10 LoadImage(ref 0), 11 ResizeAndPadImage(image = [10, 0], target_width = [4, 0], target_height = [4, 1], ...)
20 LoadImage(ref 1), 21 ResizeAndPadImage(...)
5 BatchImagesNode(images.image0 = [1, 0], images.image1 = [11, 0], ...)
2 GeminiImage2Node(images = [5, 0])
3 SaveImage unchanged
```

Use `serde_json::Map` insertion for dynamic `images.imageN` keys. Set exact
verified interpolation/padding values. Do not link subject through resize.

MiniMax with refs must add LoadImages with nonconflicting IDs (e.g. `20+`) and
insert `images.image_2`, `images.image_3`, … directly linked to `[ref_id, 0]`.
Keep `mm::SCALE` and `mm::SIZE` unchanged. Use the verified 0-based mapping if
required by Task 1.

### Tests

Extend `options()` and `builtin_with`/constructors for empty references, then
add tests that assert:

- no-reference graph snapshots/fixtures unchanged;
- two Gemini references produce exact slot names/order, size links, resize
  settings, and `2.images == ["5", 0]`;
- two MiniMax references produce direct native links and unchanged
  `images.image_1`, `width`, and `height`;
- 13 Gemini and 8 MiniMax refs are accepted by validation, and one more fails
  with the full limit/slot message;
- template+refs fails before reading/uploading;
- missing and corrupt local paths fail at `new()`;
- `prepare()` uploads once across repeated calls (use a tiny local HTTP test
  server or abstract the upload function under `#[cfg(test)]`);
- `editor_new_with_references_makes_zero_http_requests`: constructing an
  `Editor` with configured references performs zero HTTP requests against a
  local test server (or the `#[cfg(test)]` upload abstraction), versus
  `reference.len()` upload calls once `prepare()` is invoked;
- unprepared `edit_file*` fails without network;
- no-reference `prepare()` is offline and idempotent.

Run:

```sh
cargo fmt --all
cargo test -p fwaun-tools-comfyui edit
cargo clippy -p fwaun-tools-comfyui --all-targets -- -D warnings
```

Expected: all pass, with graph JSON assertions matching verified schemas.

## Task 4 — CLI flag, offline dry-run, and reporting

**File:** `crates/cli/src/main.rs`

Add to `EditArgs`:

```rust
    /// Shared reference image; repeat for Picture 2, Picture 3, ….
    /// Replaces the profile's reference list when supplied.
    #[arg(long)]
    reference: Vec<PathBuf>,
```

Extract `cmd_edit`'s inline profile-override block into a small pure helper
function, e.g. `apply_edit_overrides(profile: &mut EditorProfile, args: &EditArgs)`
(or taking the override fields directly), and call it from `cmd_edit`. Include
the `reference` override inside that helper:

```rust
if !reference.is_empty() {
    profile.reference = reference;
}
```

Pass `reference: profile.reference.clone(),` into `EditOptions`.

After the existing prompt banner, print the configured paths verbatim in
Picture order:

```rust
for (i, path) in editor.reference_files().iter().enumerate() {
    eprintln!("reference <Picture {}>: {}", i + 2, path.display());
}
```

This same output is visible for dry-run. Preserve the current no-network
contract: do not call `prepare()` when `dry_run` is true. For a real run, call
`editor.prepare().context("preparing shared edit reference images")?;` before
creating/iterating the progress loop. Existing `--limit`, skip/force, sidecar
copy, and output naming code remains untouched.

Add unit tests in `crates/cli/src/main.rs`:

1. Exercising `apply_edit_overrides` directly:
   - when CLI `reference` is empty, `profile.reference` is retained unchanged;
   - when CLI `reference` has one or more entries, `profile.reference` is
     replaced (not appended) with the CLI entries in order.
2. `cmd_edit_dry_run_makes_zero_http_requests`: end-to-end CLI-level test
   calling `cmd_edit` with `dry_run = true`, a temporary dataset directory
   containing at least one valid PNG image, temporary reference PNGs, and a
   `std::net::TcpListener::bind("127.0.0.1:0")` configured as the ComfyUI
   server URL; assert that `cmd_edit` returns `Ok(())` and that the listener
   receives zero incoming connections (pinning that the dry-run path skips
   `editor.prepare()` as well as per-image edits).

Check help and tests:

```sh
cargo run -p fwaun-tools-cli -- dataset edit --help
cargo test -p fwaun-tools-cli
```

Expected: help includes repeatable `--reference <REFERENCE>` with the
replacement/Picture-order description, and both the override tests and
`cmd_edit_dry_run_makes_zero_http_requests` pass. Missing references still fail
locally before the dry-run loop.

## Task 5 — User documentation and changelog

**Files:** `README.md`, `README.ja.md`, `CHANGELOG.md`.

Add `[--reference IMAGE]` to the edit command synopsis in both READMEs. Add a
short paragraph/example immediately after the MiniMax explanation:

```sh
fwaun-tools dataset edit ./dataset \
  --reference costume_front.png --reference costume_back.png \
  --reference costume_side.png --limit 3
```

Explain in English and Japanese that references are shared, uploaded once,
ordered as Picture 2 onward, supported by built-in Gemini/MiniMax only, and
rejected with custom templates. Mention Gemini fit/pad and MiniMax native
aspect. Keep billing/dry-run advice.

Add under `CHANGELOG.md` `[Unreleased]` / `Added`:

```markdown
- **`dataset edit`: shared reference images.** `reference = [...]` on an
  editor profile (or repeatable `--reference`) uploads common images once and
  supplies them to every built-in Gemini/MiniMax H3 edit as `<Picture 2>`,
  `<Picture 3>`, …; the dataset image remains `<Picture 1>`. References are
  validated before the batch, listed by dry-run, and rejected with custom
  workflow templates.
```

Run:

```sh
cargo fmt --all -- --check
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
git diff --check
```

Expected: all pass. Review the final diff for no-reference compatibility and
ensure no implementation report claims unverified external facts.

## Task 6 — Final acceptance and commit

Perform a local, non-paid smoke test where possible:

1. Start a current ComfyUI with the verified nodes.
2. Use three tiny references and two different subject dimensions.
3. Run MiniMax with `--limit 1`, then Gemini only if the operator explicitly
   authorizes its charge; otherwise inspect the queued JSON through a local
   mock and do not call the paid endpoint.
4. Confirm one upload per reference, correct Picture slots, native subject,
   and output/sidecar behavior.

Commit all product/docs changes on `feat/edit-reference`:

```sh
git add crates/core/src/config.rs crates/core/fwaun-tools.toml.example \
  crates/comfyui/src/edit.rs crates/cli/src/main.rs README.md README.ja.md \
  CHANGELOG.md docs/superpowers/specs/2026-11-28-edit-reference-design.md \
  docs/superpowers/plans/2026-11-28-edit-reference-plan.md
git commit -m "feat: share reference images across dataset edits"
```

Do not merge, push, or implement unrelated changes. The controller handles
review and integration.

## Planning environment note

The planner could not run git because shell access was unavailable. Commit the
two planning documents first when executing this plan, then proceed with Task
1. No product implementation was performed in this pass.
