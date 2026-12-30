# Hydraulis

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25787819.svg)](https://doi.org/10.5281/zenodo.25787819)

![Section through a hydraulis: pipes, windchest, pnigeus and pistons, with the wind pressure read off the water column](hydraulis-card.png)

Working models of ancient and medieval organ wind systems, in one self-contained web page (English / 中文).

**Live demo:** https://koprophagos.neocities.org/hydraulis

Open `index.html` in any browser to run it offline. No installation, no build step.

## What is inside

| Tab | Instrument | Source of the geometry |
|---|---|---|
| Hydraulis | The Graeco-Roman water organ: pistons, pnigeus, ara, water column, 15-key keyboard with labial and reed ranks, with sound | Stefan Hagel, “Inside the Hydra” (2023); Heron, *Pneumatica* 1.42 for the single-piston variant |
| Heron’s wind organ | A wind wheel lifts a weighted piston; pressure = weight ÷ area | Heron, *Pneumatica* 1.43 |
| Banū Mūsā | “The Instrument which Plays by Itself”: two water chambers filled in turn, an air sphere, a pipe and an editable pin barrel | Farmer 1931, pp. 88 ff. |
| Muristus | The siren “whose sound travels sixty miles” and the reed-pipe organ (*urghanun al-zamrī*) | Farmer 1931, pp. 63–70, 128–33 |

The hydraulis tab ends with a table that recomputes every figure in Hagel’s article from the geometry and sets it beside his value.

## What is from the sources and what is assumed

- **Hydrostatics** (pressure, capacity, reserve) follow Hagel exactly.
- **Dynamics** are added here: pistons with check valves, isothermal air, a one-dimensional water column with turbulent loss, pipe air consumption ∝ √p.
- **Assumed values** (labial speaking window and pitch drift, wind-wheel efficiency, the Banū Mūsā water head and sphere volume, a man’s whole weight on one bellows) are marked in the notes under each tab and can all be changed with sliders.

## References

- Hagel, Stefan. 2023. “Inside the Hydra: Taking the Ancient Water Organ Seriously.” *Greek and Roman Musical Studies* 11 (1): 52–81. https://doi.org/10.1163/22129758-bja10055
- Heron of Alexandria. *Pneumatica*. In *Heronis Alexandrini opera quae supersunt omnia*, vol. 1, ed. Wilhelm Schmidt. Leipzig: Teubner, 1899.
- Farmer, Henry George. 1931. *The Organ of the Ancients from Eastern Sources (Hebrew, Syriac and Arabic)*. London: William Reeves.
- Sanjakdar Chaarani, Mona. “The Automatic Mechanical Hydraulic Organ of the Banū Mūsā ibn Shākir.” *Muslim Heritage*. https://muslimheritage.com/hydraulic-organ-of-banu-musa/

## How it was made

Built by the author with Claude, Anthropic's AI model. Claude wrote the code and worked the models out from the works listed under References; the author set the question, supplied the sources and directed the work. What comes from the sources and what is assumed is listed above and in the notes under each tab.

## How to cite

Releases of this repository are archived on Zenodo, each with its own DOI. Please cite the release you used. https://doi.org/10.5281/zenodo.25787819 stands for all versions and always leads to the latest one, where the DOI of each version is listed. Version 1.0.0, for example:

> Huang, Patrick. 2026. *Hydraulis: working models of ancient and medieval organ wind systems*, version 1.0.0. Zenodo. https://doi.org/10.5281/zenodo.25787820

## Licence

Code: MIT (see `LICENSE`). Nothing from the cited publications is included beyond short factual data and references. The fonts are loaded from Google Fonts and are not part of this repository.

---

### 中文簡介

古代與中世紀風琴供氣系統的可操作模型，單一網頁，中英雙語。四個分頁：依 Hagel〈Inside the Hydra〉的水風琴（含 Heron 單活塞版本）、Heron 風車風琴、Banū Mūsā 自奏樂器、Muristus「聲傳六十里」之號與簧管風琴。每個分頁底部都分開說明哪些來自原文、哪些是補充的假設，假設的數值都可以用滑杆調整。

製作方式：本頁由作者與 Claude（Anthropic 的 AI 模型）合作完成。程式由 Claude 撰寫，模型由 Claude 依上列文獻推定；題目、材料與取捨由作者決定。引用：各發行版存檔於 Zenodo，各有 DOI，請引用所用的那一版；https://doi.org/10.5281/zenodo.25787819 代表全部版本，總是通向最新一版，1.0.0 版是 https://doi.org/10.5281/zenodo.25787820 。授權：MIT（見 `LICENSE`）。
