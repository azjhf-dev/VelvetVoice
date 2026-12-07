# Fork notes (azjhf-dev)

Fork of ysharma3501/VelvetVoice, Apache-2.0, forked 2026-12-07.

Pinned upstream: main @ 5207936520146cd2501cfb238fc994652a57f8fc (2026-11-30). Upstream had 101 stars, created 2026-11-28. Young project, not yet widely validated.

Two bundles: `small` and `mini` (set via `bundle=` in the README example); device `cpu` or `cuda`. Upstream claims 2x-20x realtime on CPU.

Supply-chain notes (read, not run): pyproject installs llama-cpp-python prebuilt wheels from abetlen's GitHub releases (v0.3.38), and two git-URL dependencies: Aratako/MioCodec and langtech-bsc/vocos (branch matcha). Model weights come from Hugging Face (YatharthS/VelvetVoice). Review before running on a machine you care about.

Nothing has been run or modified in the code. Sync from upstream deliberately, not automatically.
