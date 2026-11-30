# 🍃 Morphology Lab: Segmenting Cells, Filaments, Leaf Veins & Dot Blots

Ten image-analysis problems solved with **thresholding, mathematical morphology, ridge filters, region measurements and watershed**, from fluorescence microscopy to a plant leaf and a protein dot blot. Every parameter choice is justified with numbers and visual comparisons.

| Leaf vein network (Sato ridge filter) | Dot blot quantification |
|---|---|
| ![](images/leaf_veins.jpg) | ![](images/dot_blot_heatmap.png) |

## Results

| Problem | Approach | Result |
|---|---|---|
| Nuclei (DAPI) | Gaussian σ = 1 → Otsu → fill holes | **6 nuclei**; Li and Triangle thresholds were too low, so the nuclei grew too large |
| Whole cells (microtubules) | Li threshold → closing disk(5) → fill holes | fragments cut from **154 (disk 1) to 48 (disk 5)** |
| Actin filaments | **Sato ridge filter** + hysteresis threshold → skeleton | **72** skeleton pieces vs 396 without filtering |
| Leaf veins | Sato ridge filter vs black top-hat | **2,940 px** of veins and **323 branch points** vs 2,224 px with morphology |
| Dot blot | median → rolling-ball background → Triangle threshold | all **28 dots** found; integrated intensity per dot |
| Touching blobs | distance transform + **watershed** | **62 → 68** objects |

![Nuclei](images/nuclei_segmentation.jpg)

**Choosing the structuring-element size** (closing with disk radius 1 → 12):

![Closing](images/closing_radius.png)

**Filament skeleton before and after the ridge filter:**

![Skeleton](images/filament_skeleton_zoom.png)

**Dot blot:** background correction makes even the faintest dots measurable.

![Dots](images/dot_blot_segmentation.jpg)

**Watershed** splits touching blobs:

![Watershed](images/watershed.jpg)

## Run it

```bash
pip install -r requirements.txt
# put the sample images in data/ (see data/README.md)
jupyter notebook morphology_segmentation.ipynb
```

## Tech stack

Python · scikit-image (filters, morphology, measure, segmentation, restoration) · SciPy · pandas · Matplotlib

## Part of a series

| Project | Topic |
|---|---|
| [bioimage-denoising-thresholding](https://github.com/rislam21/bioimage-denoising-thresholding) | Noise, filters and thresholds |
| [microscopy-segmentation-enhancement](https://github.com/rislam21/microscopy-segmentation-enhancement) | Automatic thresholding, sharpening, edge detection |
| [bioimage-morphology-lab](https://github.com/rislam21/bioimage-morphology-lab) | Morphology, skeletons, dot blot quantification, watershed |
| [multidimensional-bioimage-analysis](https://github.com/rislam21/multidimensional-bioimage-analysis) | 3D/4D hyperstacks, projections, cell tracking |

*Based on exercises from a university Bioimage Informatics course, extended into standalone projects.*
