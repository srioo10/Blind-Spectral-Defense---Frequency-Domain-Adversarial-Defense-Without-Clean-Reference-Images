# Changelog

## 1.0.0 (2026-12-13)

First release. MeanLip robustness score, PCSD denoiser and the RobuScan app, with the evaluation results in
`results/evaluation/`. Adds a `robuscan` command, CPU smoke tests and CI. RobuScan now listens on localhost by
default and rejects checkpoints that are not a CIFAR-10 ResNet18.
