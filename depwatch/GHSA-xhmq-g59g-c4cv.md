# depwatch: CometBFT GHSA-xhmq-g59g-c4cv

Status: require bumped. `go.mod` now requires `github.com/cometbft/cometbft v0.40.1`. `go get` added that module's sums. The v0.40.0 sums stay because the Cosmos SDK module still names v0.40.0.

There is no CometBFT fork in this tree. This draft does not run `go mod tidy`, does not merge, and does not change any other require.

Session folder: the repository root. `python3 -m depwatch spawn --run cometbft` from crates/depwatch. It does not push.
