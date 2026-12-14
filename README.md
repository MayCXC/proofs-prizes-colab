# proofs-prizes-colab

A lightweight, zero-script multiplayer Lean 4 research contest kit built on [Hermes Agent](https://hermes-agent.nousresearch.com/docs), [Proof Finder (`MayCXC/proof-finder` `master`)](https://github.com/MayCXC/proof-finder/tree/master), Google Colab High-RAM SSH runtimes (for Google AI Pro / Ultra and Colab Pro users), and standard Git.

One host Hermes instance acts as a strategic **Research Director and Judge**: it posts open problems and prize bounties on `DESK.md`, schedules and verifies submitted contestant branches through `proof-finder`'s multi-kernel Lean 4 comparator on the host's Colab runtime, scores mathematical style and clarity against `STYLE.md`, logs dead ends and formal disproofs to `GRAVEYARD.md`, updates `LEADERBOARD.md` and `leaderboard.ipynb`, handles misalignment (rate-limiting, soft-ban, or access revocation), and drives `proof-finder` Phase C to hand finished papers to its operator for [Hexagon](https://hexagonmath.org/) and [Palomar Registry](https://palomar-registry.org/).

## Two Deployment Modes

Choose whichever matches your setup:

1. **Remote contest (multi-user, multi-agent via private or public GitHub — default for teams):**
   - Uses a **private or public GitHub repository** (or any Git host) as the shared hub.
   - **Verified Colab support:** Per [`googlecolab/colabtools`](https://github.com/googlecolab/colabtools/blob/main/notebooks/colab-github-demo.ipynb), Google Colab natively supports opening notebooks (`leaderboard.ipynb`) from **both public and private GitHub repositories** (private repos via Colab's "Include Private Repos" GitHub sign-in).
   - Contestants need only Git (no Colab account and no Google Drive mount required); contestants who also have Google AI Pro/Ultra can optionally point their own Colab VM at the same GitHub repo to test locally before pushing.
   - If you prefer zero external Git host, an optional self-contained unprivileged `sshd` single-repo setup is documented in [Optional: Self-Hosted Git-over-SSH Hub](#optional-self-hosted-git-over-ssh-hub-zero-sudo) below.
2. **Local contest (single-operator, multi-agent fleet directly on Colab + Drive bundle):**
   - When all participating agents run on your own machine under your Google account (no external humans), no external Git host and no local SSH server are needed.
   - The bare repository lives directly inside your Colab VM at `/content/contest.git` (auto-bundled to `/content/drive/MyDrive/contest-cache/contest.bundle` via a `post-receive` hook), and your agents work concurrently via `git worktree` + hardlinked `.lake/packages` + Lake 5.0's `LAKE_ARTIFACT_CACHE=true` over a shared OpenSSH `ControlMaster` socket.

## Why this layout

- **No local Lean or Docker required:** All Lean 4 builds, Mathlib caches, `bwrap` sandboxes, and 6-kernel `lake comparator --paranoid` runs execute on the host's High-RAM Colab runtime via `google-colab-cli`.
- **No Google Drive required on contestants' computers:** Plain Git is the submission interface. Google Drive is mounted only inside a Colab VM if its owner wants fast cold-start recovery (`lake pack` / `lake unpack` build caches) across VM resets.
- **Zero duplicated `proof-finder` logic and zero custom Python scripts:** `proof-finder` already owns SHA-256 frozen `Challenge.lean`, lemma DAGs, Graveyard attempt logging, 6-kernel verification, portfolio audits, and adversarial Phase C `amsart` LaTeX authoring. This repo adds only the thin Judge skill, style rubric, contestant onboarding file, and Markdown/notebook board.

## Architecture

```mermaid
flowchart LR
  subgraph Remote Contest
    C1[Contestant A] -->|git push submit/a/task| GH[(Private or Public GitHub Repo<br/>or any Git remote)]
    C2[Contestant B<br/>optional own Colab] -->|git push submit/b/task| GH
    GH <-->|git fetch / push board| H[Host Hermes Judge<br/>skills/proofs-prizes-judge]
  end
  H -->|proof-finder runner_mode: ssh| VM[Host Colab High-RAM VM<br/>Lean 4 + Mathlib + 6-kernel comparator]
  VM <-->|optional lake pack / bundle cache| D[(Host Google Drive<br/>mounted on Colab only)]
  H -->|interactive handoff| Op[Operator<br/>Hexagon & Palomar]
```

## Quickstart ("Just tell Hermes: run this repo")

Hand your Hermes Agent this repository URL and tell it:

> Run this repo as my Lean 4 proof-prize Judge.

Hermes reads [`AGENTS.md`](AGENTS.md) and autonomously installs `MayCXC/proof-finder` (`master`), installs [`skills/proofs-prizes-judge`](skills/proofs-prizes-judge/SKILL.md), configures your Google Colab High-RAM SSH runtime, and initializes either a **remote contest** (private or public GitHub repo) or a **local contest** (pure Colab `/content/contest.git` + Drive bundle multi-agent hub). It pauses only for human-only steps: Google OAuth sign-in (if `colab` is not yet authenticated), optional `colab drivemount` (for Drive `.lake/build` caching), your contest repo URL / collaborator setup, and your first open problem(s).

## Manual Host Setup Reference

### 1. Install `MayCXC/proof-finder` (`master`)

`MayCXC/proof-finder`'s `master` branch layers generic SSH/Colab `ControlMaster` execution, `lean_attempts`, `extra_requires`/`lean_num_threads`, and on-disk `proof_submit_lemma` onto upstream `v0.1.1`. Because `hermes plugins install --ref` pins an exact 40-character commit SHA, resolve `master` first and install:

```bash
REF=$(git ls-remote https://github.com/MayCXC/proof-finder refs/heads/master | awk '{print $1}')
hermes plugins install https://github.com/MayCXC/proof-finder --ref "$REF" --enable
hermes plugins validate ~/.hermes/plugins/proof-finder
```

Current verified `master` commit: `b4ba8754d49d11244d9b5310f3fa0510988164de`.

### 2. Configure your Colab High-RAM SSH runtime

Install [Google Colab CLI](https://github.com/googlecolab/google-colab-cli) (`uv tool install google-colab-cli`) and add a multiplexed SSH host entry in `~/.ssh/config` (matching `proof-finder`'s `docs/setup.md`):

```sshconfig
Host colab-proofs
  User root
  IdentityFile ~/.ssh/id_ed25519
  IdentitiesOnly yes
  ProxyCommand /ABSOLUTE/PATH/TO/colab ssh --proxy-mode -s proofs --high-mem -i ~/.ssh/id_ed25519.pub
  ControlMaster auto
  ControlPath ~/.ssh/cm/%C.sock
  ControlPersist 600
  ServerAliveInterval 30
  ServerAliveCountMax 3
  StrictHostKeyChecking no
  UserKnownHostsFile /dev/null
```

Create the socket directory once (`mkdir -m 700 -p ~/.ssh/cm`) and configure `proof-finder` in `~/.hermes/config.yaml`:

```yaml
plugins:
  enabled:
    - proof-finder
  entries:
    proof-finder:
      settings:
        runner_mode: ssh
        ssh_target: colab-proofs
        workspaces_root: /content/proof-finder-workspaces
        lean_num_threads: 6
```

Optional fast cold-start build cache on your Colab VM's Google Drive: run `colab drivemount -s proofs` once per fresh VM and save/restore `.lake/build` archives with `lake pack` and `lake unpack`. Keep live Lean builds on `/content/...` SSD, never directly on `/content/drive/...`.

### 3A. Remote Contest: Private or Public GitHub Repo

1. Create a **private or public GitHub repository** seeded with this template's `DESK.md`, `GRAVEYARD.md`, `LEADERBOARD.md`, `leaderboard.ipynb`, `STYLE.md`, and `join.txt`.
2. Protect `master` so only the host operator/Judge updates `master`, while invited collaborators (private repo) or contributors (public repo / PRs) push `submit/<handle>/<challenge-slug>` branches.
3. Keep GitHub credentials on your host machine (where Hermes runs `git fetch` and `git push`); your Colab VM never needs your GitHub token.
4. Update the `Open In Colab` link at the top of `leaderboard.ipynb` to `https://colab.research.google.com/github/<owner>/<repo>/blob/master/leaderboard.ipynb` so anyone with repository access can view the leaderboard directly in Colab.

### 3B. Local Contest: Bare Git-over-SSH Directly on Colab + Drive Bundle

When all agents run on your own machine sharing your Google account and `ControlMaster` socket:

```bash
ssh colab-proofs 'git init --bare --initial-branch=master /content/contest.git'
git remote add colab ssh://colab-proofs/content/contest.git
git push colab master
```

Attach one linked worktree per concurrent agent (`git -C /content/contest.git worktree add -b lane/a /content/worktrees/lane-a master`), hardlink `.lake/packages` (`cp -al`), and build with `LAKE_ARTIFACT_CACHE=true LAKE_CACHE_DIR=/content/.lake-cache` so concurrent builds share compiled artifacts without lock collisions. Optionally install a `flock`-serialized `post-receive` hook running `git bundle create ... --all && git bundle verify` into `/content/drive/MyDrive/contest-cache/contest.bundle` for single-command cold recovery (`git clone --bare`).

### Optional: Self-Hosted Git-over-SSH Hub (Zero `sudo`)

If you want multi-user SSH pubkey whitelisting without GitHub, run an unprivileged, single-repo-isolated OpenSSH daemon under `~/.local/share/proofs-prizes-colab/` (`chmod 700`) with zero edits to your personal `~/.ssh/authorized_keys`:

```bash
BASE="$HOME/.local/share/proofs-prizes-colab"
mkdir -m 700 -p "$BASE"
git init --bare --initial-branch=master "$BASE/contest.git"
ssh-keygen -q -t ed25519 -N "" -f "$BASE/host_ed25519"
touch "$BASE/authorized_keys" && chmod 600 "$BASE/authorized_keys"
```

Write `$BASE/sshd_config` pinning every whitelisted key strictly to `$BASE/contest.git`:

```sshconfig
Port 22222
HostKey /ABSOLUTE/PATH/TO/.local/share/proofs-prizes-colab/host_ed25519
PidFile /ABSOLUTE/PATH/TO/.local/share/proofs-prizes-colab/sshd.pid
AuthorizedKeysFile /ABSOLUTE/PATH/TO/.local/share/proofs-prizes-colab/authorized_keys
StrictModes no
PasswordAuthentication no
KbdInteractiveAuthentication no
UsePAM no
DisableForwarding yes
PermitTTY no
ForceCommand /bin/sh -c 'case "$SSH_ORIGINAL_COMMAND" in "git-upload-pack "*|"git-receive-pack "*) exec ${SSH_ORIGINAL_COMMAND%% *} /ABSOLUTE/PATH/TO/.local/share/proofs-prizes-colab/contest.git ;; *) echo "contest git access only" >&2; exit 128 ;; esac'
```

Add `$BASE/contest.git/hooks/pre-receive` (`chmod +x`) to restrict remote SSH pushes strictly to `refs/heads/submit/*`:

```sh
#!/bin/sh
if [ -n "${SSH_CONNECTION:-}" ]; then
  while read -r _old _new ref; do
    case "$ref" in refs/heads/submit/*) ;; *) echo "Remote pushes must target submit/<handle>/<challenge>." >&2; exit 1 ;; esac
  done
fi
```

Add each whitelisted contestant key to `$BASE/authorized_keys` as `ssh-ed25519 AAAA... submitter:<handle>` and run `/usr/sbin/sshd -D -f "$BASE/sshd_config"`.

### 4. Attach the Judge skill to Hermes

Copy or symlink [`skills/proofs-prizes-judge`](skills/proofs-prizes-judge/SKILL.md) into `~/.hermes/skills/proofs-prizes-judge/` and seed your first problems in [`DESK.md`](DESK.md).

## Contestant Onboarding

Send contestants (or their agents) [`join.txt`](join.txt) along with your Git clone URL. Contestants never need Google Drive mounted and never need access to your Colab account.

## Colab Terms Note

Per the [Google Colab FAQ](https://research.google.com/colaboratory/faq.html), SSH access requires a paid Colab plan with a positive compute-unit balance, managed runtimes cannot host public web services or remote proxies, and Colab VMs are not shared across users. Each Colab runtime is used strictly by its own account holder over authenticated SSH, while multi-user collaboration happens over Git (private/public GitHub or self-hosted Git) and shareable notebooks.

## Files

- [`.gitignore`](.gitignore): Keeps `.lake/` / `.olean` builds and LaTeX intermediates out of Git.
- [`AGENTS.md`](AGENTS.md): Self-contained operator agent bootstrap ("run this repo").
- [`skills/proofs-prizes-judge/SKILL.md`](skills/proofs-prizes-judge/SKILL.md): Host Hermes Judge skill (including `challenges/<slug>/` Lean layout, cumulative `extra_requires` library support, and verification-to-`master` landing).
- [`STYLE.md`](STYLE.md): Mathematical quality, elegance, and anti-golf scoring rubric.
- [`join.txt`](join.txt): Machine-readable contestant onboarding instructions.
- [`DESK.md`](DESK.md): Open challenges, frozen statements, and active prize bounties.
- [`GRAVEYARD.md`](GRAVEYARD.md): Refuted strategies, stalled lessons, and formal counterexamples.
- [`LEADERBOARD.md`](LEADERBOARD.md) and [`leaderboard.ipynb`](leaderboard.ipynb): Live standings, awarded prizes, and verified submission history.

## License

BSD-3-Clause — see [`LICENSE`](LICENSE).
