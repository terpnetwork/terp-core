# depwatch: plan the CometBFT GHSA-xhmq-g59g-c4cv bump

Status: patch_needed. go.mod requires github.com/cometbft/cometbft v0.40.0. The advisory's patched 0.40 line is 0.40.1.

This draft does not change go.mod. There is no CometBFT fork in this tree. The follow-up is a reviewed require bump to 0.40.1, not a silent edit.

Session folder: the repository root. `python3 -m depwatch spawn --run cometbft` from crates/depwatch. It does not push.

