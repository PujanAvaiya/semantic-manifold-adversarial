# Semantic Manifold Adversarial

This project studies whether the local geometry of learned data distributions provides useful information for adversarial robustness. I started with a convolutional VAE and a separate MNIST classifier, then investigated tangent and normal spaces, score-derived geometry, and the reliability of estimated directions.

## Completed experiments

The [research archive](docs/research_archive/README.md) contains the earlier studies, with [notebook index](docs/research_archive/notebook_index.md), [consolidated findings](docs/research_archive/findings.md), and [saved results](results/research_archive/).

| Study | Notebook |
| --- | --- |
| Synthetic tangent recovery | [01](notebooks/research_archive/01_synthetic_tangent_recovery.ipynb) |
| Noise-aware tangent selection | [02](notebooks/research_archive/02_noise_aware_tangent_selector.ipynb) |
| Orientation reliability diagnostics | [04](notebooks/research_archive/04_orientation_reliability_diagnostics.ipynb) |
| Independent training seeds | [05](notebooks/research_archive/05_independent_seed_followup.ipynb) |
| Spectral error bounds | [06](notebooks/research_archive/06_spectral_error_bound_feasibility.ipynb) |
| MNIST score geometry | [07](notebooks/research_archive/07_mnist_digit1_score_geometry.ipynb), [08](notebooks/research_archive/08_mnist_pixel_space_directions.ipynb) |
| Dimension stress tests | [10](notebooks/research_archive/10_dimension_stress_benchmark.ipynb) |
| Decision-based attack benchmark | [12](notebooks/research_archive/12_hsja_ttba_blackbox_benchmark.ipynb) |
| VAE and energy-model studies | [13](notebooks/research_archive/13_vae_pca_attack_pilot.ipynb), [14](notebooks/research_archive/14_cifar_vae_tangent_attack.ipynb), [15](notebooks/research_archive/15_mnist_ebm_langevin.ipynb), [16](notebooks/research_archive/16_clean_mnist_ebm_vs_pca.ipynb) |

## What I found

- On a synthetic torus, increasing the smoothing scale improved estimated-rank recovery but did not consistently improve tangent orientation at the true rank.
- Independent-model agreement did not consistently predict tangent estimation error: adding it improved prediction MAE in only 6 of 16 model-family folds.
- A nearest-neighbor reference proxy correlated with true tangent error on the circle, ellipse and sphere, but not on the torus.
- The earlier MNIST targeted PDPGD run reached the target class in 59 iterations for one input. This is a single-example white-box result, not evidence of transfer or hard-label query savings.

These experiments motivated a more careful distinction between learning a data distribution and recovering geometric information useful to a classifier. The synthetic studies have known reference geometry; the MNIST experiments do not establish true tangent orientation or general transfer guarantees.

See [consolidated findings](docs/research_archive/findings.md) for exact settings, numbers and qualifications.

## Implementation

`src/` contains VAE and CNN models, local PCA and tangent-space routines, attack implementations and evaluation utilities. The [experiment mapping](docs/experiments.md) and [roadmap](docs/research_roadmap.md) document the planned sequence. Several numbered notebooks outside the research archive are experiment templates, not completed runs.

```bash
git clone https://github.com/PujanAvaiya/semantic-manifold-adversarial.git
cd semantic-manifold-adversarial
python -m pip install -r requirements.txt
```

Start with the archive notebooks and consult the [reproduction notes](docs/research_archive/reproduction.md). MNIST is downloaded through torchvision in the relevant notebooks. Some experiments require earlier checkpoints or saved artifacts.

## Related work

[Generative Class Geometry and Classifier Boundary Prediction](https://github.com/PujanAvaiya/Synthetic-Data-Boundary-Alignment-) is a separate study of whether independently fitted class distributions can predict hard-label classifier boundary crossings.

## Status

Exploratory research archive. The available results do not establish a general-purpose transferable adversarial attack or a certified geometry estimator.

