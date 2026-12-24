# Adding a tool to spawn itself

Read this when the task is not "use a sandbox" but "spawn is missing a tool" — either
because a suite should carry it, or because a `spawn_create` call needed an attribute
that does not resolve.

The repository is <https://github.com/tristanqtn/spawn>. Its `CONTRIBUTING.md` is the
authority; this page is the short version, and the part that matters for an agent is the
**last section**: which files you may touch if the change is to merge without a human.

## A tool is one line

A tool is a nixpkgs attribute name in a suite's `tools` list. There is no registration
step and no plugin interface.

1. **Confirm the attribute against nixpkgs itself**, never a package-search site:

   ```sh
   nix eval --raw nixpkgs#<attr>.name
   ```

   Do not skip this and do not substitute a web search. The project's own spike resolved
   34 tools through an aggregator and got 6 wrong *in both directions* — an unfree
   package and an insecure one look exactly like a missing one until nix is asked.

2. **Add it to the narrowest suite that fits**, in `cli/profiles/<suite>.toml`. The
   building blocks are `recon`, `creds`, `pivot`, `wifi`, `osint`; the engagement suites
   (`active-directory`, `web`, `ctf`, `pentest`) compose them, so a tool added to `recon`
   reaches three other suites for free. `spawn profiles` prints what each is for.

3. **Check it resolves** — seconds, downloads nothing:

   ```sh
   printf 'schema = 1\nname = "t"\nprofiles = ["recon"]\n' > /tmp/t.toml
   spawn check /tmp/t.toml
   ```

4. **Check it runs**, which is the claim that actually matters:

   ```sh
   spawn smoke recon
   ```

## If the binary is not named after the attribute

Every tool is smoke-checked, and the default check is `command -v <attr>`. When that is
the wrong question, add an entry to the suite's `[smoke]` table:

```toml
[smoke]
thc-hydra = "hydra -h"                                    # attribute ≠ binary name
"python3Packages.impacket" = "python3 -c 'import impacket'"  # a module, not a script
```

Two rules for writing one, both learned from checks that passed while the tool was
broken:

- **Use only tools the suite installs.** `grep`, `sed` and `find` are not in a minimal
  suite. `$SPAWN_PROFILE` and coreutils are all that is guaranteed.
- **No pipes.** `foo --version | head -1` reports *head's* exit status, so a tool
  printing "command not found" passes.

## If nixpkgs has the wrong version

spawn can maintain the package itself: one file, `pkgs/<attr>.nix`, a plain
`final: prev:` overlay fragment. It applies only to manifests that resolve that
attribute, so a mistake cannot break an unrelated environment. `pkgs/hashcat.nix` and
`pkgs/neo4j.nix` are the worked examples — both state *why* the override exists, which
is the one thing a later reader cannot reconstruct.

An override **waits for a maintainer**. A fragment is arbitrary nix, evaluated on every
user's host at `spawn up`, outside any container, and no smoke check can tell a tampered
`src` from a real one -- so it is classified `engine`. Put an override in its own pull
request, apart from any suite edit, so the suite edit still merges itself.

## Stay on the side that merges itself

The pipeline classifies the change, and the classification decides whether a human is
needed. Run it before proposing the change:

```sh
spawn __changed $(git diff --name-only main...HEAD)
```

| Touched | Classified | Outcome |
|---|---|---|
| `profiles/*.toml` | `tool-only` | merges on green, typically under 30 minutes, nobody awake |
| `*.md` | `docs` | same |
| **anything else — any `.go` file, `pkgs/*.nix`, the workflows, the templates, `go.mod`** | `engine` | waits for a maintainer, indefinitely |

A rename counts under both its old and new names, so renaming a file to `*.md` does not
make it documentation.

So: **do not edit a Go file to add a tool.** Nothing about adding a tool requires one,
and one unrelated `.go` hunk moves the whole change into the queue it was designed to
avoid. If a change genuinely needs both, split it into two — the tool half merges today.
