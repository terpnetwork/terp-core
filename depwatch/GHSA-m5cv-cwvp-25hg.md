# depwatch: plan the Cosmos SDK GHSA-m5cv-cwvp-25hg bump

Status: patch_needed. go.mod requires github.com/cosmos/cosmos-sdk v0.55.0. The advisory's patched 0.55 line is 0.55.2.

This draft does not change go.mod. There is no Cosmos SDK fork in this tree. The follow-up is a reviewed require bump to 0.55.2.

Session folder: the repository root. `python3 -m depwatch spawn --run cosmos-sdk` from crates/depwatch. It does not push.

