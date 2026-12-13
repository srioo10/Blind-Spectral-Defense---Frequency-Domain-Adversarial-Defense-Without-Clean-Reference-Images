# WaveFence

**How easy is it to fool an image classifier? WaveFence estimates that from how the model reacts to each frequency band of an image, without running a single attack, and ships a frequency-aware denoiser and a web scanner built on the same idea.**

Adversarial attacks hide tiny, carefully chosen noise in an image. Models differ in which frequencies (smooth shapes vs. fine texture) they are most sensitive to, and that sensitivity tracks how easy they are to attack. WaveFence turns that into three tools:

| Tool | What it does | Where |
|---|---|---|
| **MeanLip** | Attack-free robustness score: average sensitivity of the model across frequency bands | `caat/spectral_lipschitz.py` |
| **PCSD** | Denoiser placed in front of a classifier; cleans attacked images, conditioned on the image's frequency profile | `pcsd/` |
| **RobuScan** | Gradio app: upload a CIFAR-10 ResNet18 checkpoint, get a spectral robustness report and grade | `robuscan/` |

## Results

All numbers come from the JSON files in `results/evaluation/`.

**MeanLip ranks models without attacking them.** Across 7 ImageNette models (VGG16, ResNet18/50, DenseNet121, MobileNetV2, EfficientNet-B0, ViT-B/16), MeanLip had the strongest link to PGD robustness of all scores tried: Spearman rho = -0.79, p = 0.035 (`e1_v2_gse_sli.json`).

**MeanLip separates robust from fragile models on CIFAR-10** (ResNet18, eps = 8/255):

| Model | Clean acc | PGD acc | MeanLip |
|---|---|---|---|
| Standard training | 92.1% | 0.0% | 0.227 |
| PGD adversarial training | 78.0% | 48.3% | 0.036 |
| LAT | 77.2% | 47.8% | 0.032 |

**PCSD lifts an adversarially trained model from 48.5% to 78.8%** on PGD-attacked CIFAR-10 images (best of 10 epochs, attack not aware of the denoiser, `e4_ablation_pcsd.json`). The ablation shows where the gain comes from: training the denoiser with the classifier's loss instead of pixel loss takes recovery from +12.7 to +30.2 points. A plain DnCNN trained the same way reaches +30.7, so the loss, not the architecture, does most of the work.

## RobuScan

<img width="1600" height="990" alt="image" src="https://github.com/user-attachments/assets/9da2971d-33e9-4d95-addb-0c3810bda992" />

<img width="1600" height="1199" alt="image" src="https://github.com/user-attachments/assets/df782413-8d49-49bd-8a32-599b4971b785" />

## Install

Needs Python 3.10 or newer. Install the PyTorch build for your machine first (see pytorch.org), then:

```bash
git clone https://github.com/srioo10/WaveFence.git
cd WaveFence
python -m venv .venv && source .venv/bin/activate
pip install -e .
```

Install it editable (`-e`): data, checkpoints and results are kept next to the code. Set `WAVEFENCE_ROOT` to keep
them somewhere else. Datasets and weights are not in git.

## Run it

```bash
robuscan                                 # scanner UI on http://127.0.0.1:7860
python -m caat.evaluate --checkpoint checkpoints/resnet18_cifar10_pgd_at.pth --name PGD-AT
python -m pcsd.train_pcsd --model pcsd --epochs 20
python -m experiments.e1_v2_gse_sli --n_images 200
```

RobuScan downloads the CIFAR-10 test set (about 170 MB) on first start. It listens on localhost only; set
`ROBUSCAN_HOST=0.0.0.0` to share it on your network. It only accepts CIFAR-10 ResNet18 checkpoints.

Training and the experiments need a GPU to finish in reasonable time.

## Tests

```bash
pip install -e '.[test]'
python -m pytest
```

The tests run the scoring pipeline on a random model and random images, on CPU, with no downloads. CI runs them
on every push. They do not reproduce the numbers above; those need the datasets, checkpoints and a GPU.

## Layout

```text
caat/          classifiers, attacks, spectral metrics, training and evaluation
pcsd/          profile-conditioned spectral denoiser
robuscan/      Gradio scanner
experiments/   experiment runners and plots
results/       saved evaluation JSONs
figures/       generated plots
reports/       full write-up (dip_combined_report.pdf)
```

## Related

[Blind-Spectral-Defense](https://github.com/srioo10/Blind-Spectral-Defense) is the companion project: instead of a learned denoiser, it picks one of four classic filters per image by matching the filter to the estimated attack spectrum.

## Limits

- Correlation results use 7 models, and most of them have near-zero PGD accuracy, so read MeanLip as a strong lead rather than a settled benchmark.
- The denoiser was evaluated against attacks on the classifier alone. An attacker who also targets the denoiser is a harder test.
- `results/` also holds an earlier line of work (PRI/VCI scores, CAAT models); the report in `reports/` separates the two.

Full details: [`reports/dip_combined_report.pdf`](reports/dip_combined_report.pdf).

## Status

Version 1.0.0. The research is finished and written up in `reports/`. See [CHANGELOG.md](CHANGELOG.md).

## Licence

MIT, see [LICENSE](LICENSE). By Sooraj S.
