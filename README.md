# GBM Vessel Co-option Model

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/liamshr/gbm-vessel-cooption-model/blob/main/gbm_vessel_cooption_model.ipynb)

A mathematical model of glioblastoma (GBM) vessel co-option: an axisymmetric arteriovenous vessel network embedded in a 2D tissue domain, with a library of vascular, chemical, cellular and mechanical equations for a coupled ODE–PDE model.

Advised by Dr. Paula Vasquez.

## Status: work in progress

- **Geometry (runnable):** tissue domain, 156-segment arteriovenous network (healthy, co-opted and remodeled stages), lumen outlines with junction narrowing, boundary-conforming triangular tissue mesh, lumen-interface detection, tumor configurations, tumor–vessel association map, and Poiseuille network flow with wall shear stress.
- **Equations (reference):** sourced equations for each subsystem, written in one consistent notation. They are **not yet fully coupled**: there is no time-stepping simulation or FEM solve yet.
- Parameter values for radii and boundary pressures are provisional test values, not calibrated GBM measurements.
- Mesh quality (small-angle elements) and mesh refinement still need checking before FEM results.

## Contents

| File | Description |
|---|---|
| `gbm_vessel_cooption_model.ipynb` | Part I: Geometry (runnable). Part II: Equation library. References. |
| `requirements.txt` | Python dependencies |
| `LICENSE` | All rights reserved (see below) |

## Running

```bash
pip install -r requirements.txt
jupyter notebook gbm_vessel_cooption_model.ipynb
```

Or open it in Google Colab with the badge above (the first code cell installs Shapely ≥ 2.1 there).

Run all cells. Part I builds and checks the geometry in a few seconds; Part II is equations only. Requires Shapely ≥ 2.1 for the constrained Delaunay mesh.

## References

- Bartha K, Rieger H (2006). Vascular network remodeling via vessel cooption, regression and growth in tumors. *J Theor Biol* 241(4):903–918.
- Baxter LT, Jain RK (1989). Transport of fluid and macromolecules in tumors. I. Role of interstitial pressure and convection. *Microvasc Res* 37(1):77–104.
- Cai Y, Zhang J, Li Z (2016). Multi-scale mathematical modelling of tumour growth and microenvironments in anti-angiogenic therapy. *BioMed Eng OnLine* 15(Suppl 2):155. doi:10.1186/s12938-016-0275-x
- D'Angelo C, Quarteroni A (2008). On the coupling of 1D and 3D diffusion-reaction equations: application to tissue perfusion problems. *Math Models Methods Appl Sci* 18(8):1481–1504.
- Fang Q, Sakadžić S, Ruvinskaya L, Devor A, Dale AM, Boas DA (2008). Oxygen advection and diffusion in a three-dimensional vascular anatomical network. *Opt Express* 16(22):17530–17541.
- Gandolfi A, De Franciscis S, d'Onofrio A, Fasano A, Sinisgalli C (2021). Angiogenesis and vessel co-option in a mathematical model of diffusive tumor growth: the role of chemotaxis. *J Theor Biol* 512:110526.
- Hahn A, Bode J, Krüwel T, et al. (2019). Glioblastoma multiforme restructures the topological connectivity of cerebrovascular networks. *Sci Rep* 9:11757. doi:10.1038/s41598-019-47567-w
- Hambardzumyan D, Gutmann DH, Kettenmann H (2016). The role of microglia and macrophages in glioma maintenance and progression. *Nat Neurosci* 19(1):20–27.
- Holash J, Maisonpierre PC, Compton D, et al. (1999). Vessel cooption, regression, and growth in tumors mediated by angiopoietins and VEGF. *Science* 284(5422):1994–1998.
- Kim Y, Jeon H, Othmer H (2017). The role of the tumor microenvironment in glioblastoma: a mathematical model. *IEEE Trans Biomed Eng* 64(3):519–527. doi:10.1109/TBME.2016.2637828
- Marino S, Hogue IB, Ray CJ, Kirschner DE (2008). A methodology for performing global uncertainty and sensitivity analysis in systems biology. *J Theor Biol* 254(1):178–196.
- Murray CD (1926). The physiological principle of minimum work: I. The vascular system and the cost of blood volume. *Proc Natl Acad Sci USA* 12(3):207–214.
- Netti PA, Roberge S, Boucher Y, Baxter LT, Jain RK (1996). Effect of transvascular fluid exchange on pressure–flow relationship in tumors: a proposed mechanism for tumor blood flow heterogeneity. *Microvasc Res* 52(1):27–46.
- Pries AR, Secomb TW, Gaehtgens P, Gross JF (1990). Blood flow in microvascular networks: experiments and simulation. *Circ Res* 67(4):826–834.
- Pries AR, Secomb TW, Gessner T, Sperandio MB, Gross JF, Gaehtgens P (1994). Resistance to blood flow in microvessels in vivo. *Circ Res* 75(5):904–915.
- Pries AR, et al. (1995). Pressure–radius relation, as given in Welter, Bartha & Rieger (2009), Sec. 2.4.
- Reglin B, Secomb TW, Pries AR (2009). Structural adaptation of microvessel diameters in response to metabolic stimuli: where are the oxygen sensors? *Am J Physiol Heart Circ Physiol* 297(6):H2206–H2219.
- Swanson KR, Alvord EC Jr, Murray JD (2002). Virtual brain tumours (gliomas) enhance the reality of medical imaging and highlight inadequacies of current therapy. *Br J Cancer* 86(1):14–18.
- Welter M, Bartha K, Rieger H (2009). Vascular remodelling of an arterio-venous blood vessel network during solid tumour growth. *J Theor Biol* 259(3):405–422.
- Zheng X, Koh GY, Jackson T (2013). A continuous model of angiogenesis: initiation, extension, and maturation of new blood vessels modulated by vascular endothelial growth factor, angiopoietins, platelet-derived growth factor-B, and pericytes. *Discrete Contin Dyn Syst B* 18(4):1109–1154.
- Zi Z (2011). Sensitivity analysis approaches applied to systems biology models. *IET Syst Biol* 5(6):336–346.

## License

Copyright © 2026 Liam Shure. All rights reserved. This is unpublished, in-progress research; see `LICENSE`.
