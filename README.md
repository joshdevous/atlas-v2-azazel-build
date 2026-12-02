# atlas-v2-azazel-build

This repository only compiles one program for Atlas V2: azazel, the agent engine. It holds one
workflow and this file, and no secret. Its files are written in Atlas's repository
(`packages/engine-azazel/builder`) and copied here by `bun run engine:builder`; do not edit them
here.

The workflow `build-azazel` is started by hand or by Atlas with the commit to build, the compiler
image and the cargo arguments. It builds inside that image, signs the binary with GitHub's build
provenance attestation, signs the parameters it was given, and publishes the binary as a release
named for the commit. A server accepts the binary only after `gh attestation verify` agrees.
