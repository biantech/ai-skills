---
name: cross-repo-git-patch
description: Export Git changes as a verified patch for another checkout with independent commit history. Use for requests to package commits by author, time window, or revision range for git apply, including KMS transfers to an internal repository.
---

# Cross-repository Git patch

## Choose the source changes

- Follow the source repository's setup instructions. In KMS, run `./harness/tools/cli.sh current-user` first and use the returned Git identity to match “my commits.”
- Inspect the current branch, status, and commit graph. Use the requested branch or the current checkout by default. Resolve relative dates in the user's timezone. Show commit dates with `%cI` and use the committer timestamp for time-window selection unless the user specifies author dates. Use author identity by default for “my commits,” checking author email or committer identity if attribution is ambiguous.
- For a cutoff, inspect the branch with `git log --first-parent --since-as-filter="$cutoff" --format='%h %p %cI %an <%ae> %cn %s'`. Inspect side history where relevant to the request. Select the last pre-window baseline and the last in-scope revision for a contiguous range. Inspect merge first-parent deltas and report material changes they bring in. Ignore stash and working-tree changes unless requested.
- For an author-filtered request with unrelated commits inside the range, inspect each selected commit against its parent. Export only selected changes, in dependency order, where they can be applied independently. For a selected merge, determine the intended parent delta first. If selected changes depend on excluded commits, identify the dependency and resolve the intended scope before bundling it.
- Preserve relevant files from the selected changes. For the established KMS transfer workflow, exclude `apiCatalogue.json` and `logback-spring.xml` unless the user asks to include them.

## Export and validate

Run from the source repository root. Here `base` and `tip` are the selected source revisions, and `patch_file` is an absolute output path outside the checkout. Adjust the pathspecs for the requested scope. This example uses the KMS exclusions.

```bash
set -e
excluded=(':(exclude,glob)**/apiCatalogue.json' ':(exclude,glob)**/logback-spring.xml')
git diff --binary --full-index --no-ext-diff --no-textconv --no-color \
  --src-prefix=a/ --dst-prefix=b/ "$base" "$tip" -- . "${excluded[@]}" > "$patch_file"
test -s "$patch_file"
(
  verify_dir=$(mktemp -d)
  cleanup_verify_index() {
    if [[ -f "$verify_dir/index" ]]; then unlink "$verify_dir/index"; fi
    rmdir "$verify_dir"
  }
  trap cleanup_verify_index EXIT
  export GIT_INDEX_FILE="$verify_dir/index"
  git read-tree "$base"
  git apply --cached --check "$patch_file"
  git apply --cached "$patch_file"
  git diff --cached --quiet "$tip" -- . "${excluded[@]}"
  git diff --cached --quiet "$base" -- ':(glob)**/apiCatalogue.json' ':(glob)**/logback-spring.xml'
)
git apply --stat "$patch_file"
```

For separate patches, verify each on its intended preimage and check the order on a temporary index when they share a baseline. If verification fails, diagnose the failure before delivering. Report the artifact path, selected commits or range, exclusions, and verification results. Source verification establishes that the export is complete for that baseline. Target verification depends on the target's file paths and patch context.

## Apply in the target repository

Copy the patch to the target environment and run from the target repository root. Source revision IDs are only used during export and source verification.

```bash
git apply --check "$patch_file" &&
git apply "$patch_file" &&
git status --short
```

If the check fails, inspect the reported files for existing or divergent changes. Apply to a target checkout only when the user requests it and identifies the target. For KMS patches that affect the API catalogue, regenerate it from the target sources after applying.

```bash
./python.sh sources/scripts/api_documentation.py &&
pnpm --dir sources exec prettier --write apps/kms-webui/src/pages/api-documentation/apiCatalogue.json &&
./python.sh sources/scripts/api_documentation.py --check
```

If a KMS patch changes project data, run `./harness/tools/cli.sh validate` as directed by the target repository.
