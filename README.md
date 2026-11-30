# Ayodhya Land Cover Change, 2005 to 2025 (Python)

A short Python analysis of land cover change in Ayodhya District, Uttar Pradesh, using the class areas from my M.Sc. dissertation (Landsat 5 and 8 imagery classified with a Random Forest model in Google Earth Engine).

The full remote sensing project is here: [Ayodhya-lulc-lst-analysis](https://github.com/harinandan-np/Ayodhya-lulc-lst-analysis)

## Question
How did land cover in Ayodhya District change between 2005 and 2025, and which classes gained or lost area?
## Findings
- Built-up area grew almost four times, from about 64 to 253 sq km (+298%).
- Agricultural land shrank by about 229 sq km, the largest loss, which is consistent with built-up expansion on former farmland.
- Forest area increased by about 50 sq km (+10.8%).

## Results

| Class | 2005 (sq km) | 2025 (sq km) | Change (sq km) | Change (%) |
|---|---|---|---|---|
| Built-up | 63.58 | 253.05 | +189.47 | +298.0 |
| Forest | 460.01 | 509.78 | +49.77 | +10.8 |
| Agriculture | 1516.36 | 1287.55 | -228.81 | -15.1 |
| Water | 26.72 | 22.59 | -4.13 | -15.5 |
| Barren land | 32.67 | 26.51 | -6.16 | -18.9 |

![Change 2005 to 2025](landcover_change.png)

![Land cover by class](landcover_by_class.png)
## Method
Class areas come from my dissertation classification. In this repository I used Python (pandas and matplotlib) to calculate the change in sq km and percent and to draw the charts. The data table is in `landcover_areas_km2.csv`.

## Limitations
- The 2005 classification has lower accuracy (82.9%, Kappa 0.776) than 2015 (88.6%) and 2025 (91.4%), so small changes in 2005 numbers should be read with care.
- 2005 uses Landsat 5 and later years use Landsat 8, so sensor differences may affect the comparison.
- Images are April and May composites only, so seasonal effects are possible.

## Files
- `Ayodhya_landcover_change.ipynb`: the notebook
- `landcover_areas_km2.csv`: class areas and change
- `landcover_by_class.png`, `landcover_change.png`: charts

## Author
Harinandan N. P. | [LinkedIn](https://www.linkedin.com/in/harinandan4916/) | [GitHub](https://github.com/harinandan-np)
