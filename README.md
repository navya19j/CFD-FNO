# CFD-FNO: Scaling Multiphase Flow Predictions with Fourier Neural Operators

**Published:** Chemical Engineering Journal, Vol. 503, 2025 (Elsevier)  
**Authors:** Navya Jain, Shantanu Roy, Hariprasad Kodamana, Prapanch Nair  
**Citations:** 14  
**Paper:** https://doi.org/10.1016/j.cej.2024.157671  
**Scholar:** https://scholar.google.com/citations?user=I7rJC8gAAAAJ

---

## Overview

This work investigates whether Fourier Neural Operators (FNO) trained on small, representative porous media domains can generalise to predict multiphase flow across **larger spatial domains** — a capability we call *domain-scaling*.

Key findings:
- FNO trained on pore-scale direct numerical simulations accurately predicts **single-phase flow** through porous media
- Successfully extends to **two-phase flows** through cylindrical pore arrangements  
- Demonstrates FNO's potential as a fast surrogate for expensive CFD simulations at scales unseen during training

## Method

1. **CFD simulations** — DNS of single- and two-phase flow through 2D/3D porous geometries
2. **FNO surrogate** — Fourier Neural Operator (Li et al., arXiv:2010.08895) trained on simulation outputs (velocity, pressure, phase fields)
3. **Domain scaling** — Model trained on a small domain, evaluated on domains 2-4x larger without retraining
4. **Evaluation** — Relative L2 error and RMSE against ground-truth CFD fields

## Citation

```bibtex
@article{jain2025scaling,
  title={Scaling the predictions of multiphase flow through porous media using operator learning},
  author={Jain, Navya and Roy, Shantanu and Kodamana, Hariprasad and Nair, Prapanch},
  journal={Chemical Engineering Journal},
  volume={503},
  pages={157671},
  year={2025},
  publisher={Elsevier}
}
```

## Related Work

- Coursework predecessor: [Coupling-CFD-with-FNO](https://github.com/navya19j/Coupling-CFD-with-FNO)
- Original FNO paper: Li et al., [arXiv:2010.08895](https://arxiv.org/abs/2010.08895)

## Dependencies

```
PyTorch >= 1.12
numpy, scipy, matplotlib
```

Code and dataset available on request — contact via the Google Scholar profile above.
