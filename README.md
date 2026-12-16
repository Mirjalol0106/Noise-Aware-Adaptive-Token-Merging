# Noise-Aware Adaptive Token Merging for Efficient and Robust Vision Transformers

**Student:** Mirjalol Choriyev  
**University:** Central Asian University  
**Course:** Computer Vision (4-COV-10-413)  
**Lecturer:** Ibragim Atadjanov

## Project
This project tests a training-free Haar-wavelet-guided token-merging budget for a pretrained DeiT-Small image classifier under Gaussian noise. It compares:
1. DeiT-Small without token merging (baseline).
2. DeiT-Small with fixed ToMe budget `r=8`.
3. DeiT-Small with adaptive ToMe budget `r ∈ {4, 8, 12}`.

## Repository contents
- `notebooks/CVFinal.ipynb` — original Colab notebook containing the complete executed code, experiment steps, and outputs. This is the primary reproducibility record.
- `paper/Research_Paper.pdf` — expanded five-page IEEE conference-style research paper, compiled from the included LaTeX source.
- `paper/Research_Paper.tex` and `paper/references.bib` — editable paper source and references.
- `poster/Research_Poster.pdf` — revised A1 landscape research poster.
- `poster/Backup_Presentation_7_Slides.pptx` — optional 7-slide presentation backup.
- `results/` — CSV files transcribed from the final notebook outputs.
- `figures/` — figures generated from those recorded results.

## Main experimental details
- Model: pretrained `deit_small_patch16_224`, 1,000 ImageNet classes.
- Dataset: `WNJXYK/TTA-ImageNet-C`, configuration `gaussian_noise`, revision `v1.0`.
- Severity levels: 1, 3, and 5.
- Sample: 128 examples per severity; first 64 used for calibration and remaining 64 held out.
- Calibration thresholds from the combined 192-image calibration pool: `0.068961` and `0.112719`.
- Adaptive rule: score below low threshold → `r=12`; between thresholds → `r=8`; at/above high threshold → `r=4`.
- Environment recorded in Colab: Python 3.13.18, PyTorch 2.14.1+cu130, timm 0.4.12, Tesla T4 GPU.
- Preprocessing: RGB, `ToTensor`, ImageNet mean/std normalization. Dataset images are 224×224; full timm bicubic resize/center crop was not applied.

## Results
### Held-out top-1 accuracy
| Severity | Baseline | Fixed ToMe r=8 | Adaptive |
|---|---:|---:|---:|
| 1 | 79.69% (51/64) | 79.69% (51/64) | 79.69% (51/64) |
| 3 | 76.56% (49/64) | 79.69% (51/64) | 79.69% (51/64) |
| 5 | 40.63% (26/64) | 39.06% (25/64) | 37.50% (24/64) |

### Full-pipeline throughput
| Method | Median seconds | Images/s |
|---|---:|---:|
| Baseline | 0.29133 | 219.68 |
| Fixed ToMe r=8 | 0.25188 | 254.09 |
| Adaptive Haar-ToMe | 0.27360 | 233.92 |

The Haar score means were 0.050792, 0.092725, and 0.155891 for severities 1, 3, and 5; pooled Spearman correlation was 0.9426 (notebook p-value displayed as 0.0 due to rounding/underflow; report as p<0.001).

**Interpretation:** fixed ToMe had the highest measured full-pipeline throughput. Adaptive ToMe did not consistently improve accuracy and was slower than fixed ToMe. The experiment does not establish general robustness.

## Reproduce in Google Colab
1. Open `notebooks/CVFinal.ipynb` in Google Colab.
2. Select a GPU runtime (the recorded experiment used a Tesla T4).
3. Run all cells from top to bottom.
4. The notebook clones the official ToMe repository, installs `timm==0.4.12`, loads the dataset in streaming mode, and runs the experiments.

The notebook is the authoritative executed record. Re-running may produce slightly different timing results due to runtime and hardware variation.

## Third-party work and data
- ToMe: https://github.com/facebookresearch/ToMe — Bolya et al., ICLR 2023, https://arxiv.org/abs/2210.09461
- DeiT: Touvron et al., ICML 2021, https://arxiv.org/abs/2012.12877
- ImageNet-C: Hendrycks and Dietterich, ICLR 2019, https://arxiv.org/abs/1903.12261
- Dataset mirror: https://huggingface.co/datasets/WNJXYK/TTA-ImageNet-C

## Individual contribution
This is an individual project. The project work documented in the notebook includes environment setup, loading and checking the dataset labels, implementing the Haar score and adaptive budget rule, running calibration and held-out comparisons, measuring full-pipeline timing, and interpreting the results.

## AI / external assistance disclosure
AI tools assisted with editing, organization, and preparation of documentation. The student remains responsible for understanding and verifying the notebook, code, results, citations, and final submission. Edit this disclosure if it does not accurately describe the assistance used.

## Important interpretation and limitations
The Haar score is severity-responsive in this pilot, but adaptive ToMe does not outperform fixed ToMe on the reported accuracy or end-to-end throughput comparison. The experiment is limited to 64 held-out images per severity, one model, one corruption family, one GPU, three timing repetitions, and simplified preprocessing. These limitations are stated in the paper and should be acknowledged during the defence.

## Assistance disclosure
AI-based assistance supported literature discovery, code/documentation review, organization, wording, and preparation of the paper, poster, and slides. The student is responsible for verifying the final notebook, values, citations, and interpretation. Adjust this statement if needed to accurately describe the assistance used.

## Important interpretation and limitations
The Haar score is severity-responsive in this pilot, but adaptive ToMe does not outperform fixed ToMe on the reported accuracy or end-to-end throughput comparison. The experiment is limited to 64 held-out images per severity, one model, one corruption family, one GPU, three timing repetitions, and simplified preprocessing. These limitations are stated in the paper and should be acknowledged during the defence.

## Assistance disclosure
AI-based assistance supported literature discovery, code/documentation review, organization, wording, and preparation of the paper, poster, and slides. The student is responsible for verifying the final notebook, values, citations, and interpretation. Adjust this statement if needed to accurately describe the assistance used.

## Important interpretation and limitations
The Haar score is severity-responsive in this pilot, but adaptive ToMe does not outperform fixed ToMe on the reported accuracy or end-to-end throughput comparison. The experiment is limited to 64 held-out images per severity, one model, one corruption family, one GPU, three timing repetitions, and simplified preprocessing. These limitations are stated in the paper and should be acknowledged during the defence.

## Assistance disclosure
AI-based assistance supported literature discovery, code/documentation review, organization, wording, and preparation of the paper, poster, and slides. The student is responsible for verifying the final notebook, values, citations, and interpretation. Adjust this statement if needed to accurately describe the assistance used.

## Important interpretation and limitations
The Haar score is severity-responsive in this pilot, but adaptive ToMe does not outperform fixed ToMe on the reported accuracy or end-to-end throughput comparison. The experiment is limited to 64 held-out images per severity, one model, one corruption family, one GPU, three timing repetitions, and simplified preprocessing. These limitations are stated in the paper and should be acknowledged during the defence.

## Assistance disclosure
AI-based assistance supported literature discovery, code/documentation review, organization, wording, and preparation of the paper, poster, and slides. The student is responsible for verifying the final notebook, values, citations, and interpretation. Adjust this statement if needed to accurately describe the assistance used.

## Important interpretation and limitations
The Haar score is severity-responsive in this pilot, but adaptive ToMe does not outperform fixed ToMe on the reported accuracy or end-to-end throughput comparison. The experiment is limited to 64 held-out images per severity, one model, one corruption family, one GPU, three timing repetitions, and simplified preprocessing. These limitations are stated in the paper and should be acknowledged during the defence.

## Assistance disclosure
AI-based assistance supported literature discovery, code/documentation review, organization, wording, and preparation of the paper, poster, and slides. The student is responsible for verifying the final notebook, values, citations, and interpretation. Adjust this statement if needed to accurately describe the assistance used.
