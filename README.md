# Abell 3128 · Roman field atlas

**Version 1.0 | 8 December 2026.** Open the standalone HTML in a browser. Start with **Compare two neighbors**, then select **3D redshift space** and drag. RGC2002 301 and 320 are 1.91 arcmin apart on the image. Their measured redshifts are 0.10635 and 0.05721. Tap or hover for values. Use + and − to zoom. On an iPhone, if the downloaded file opens in a static preview, upload the notebook to [Colab](https://colab.research.google.com/) and run all cells. The last cell displays the viewer in the browser.

## What is plotted

| Stage | Count |
|---|---:|
| Rose et al. Table 1 measured velocities | 358 |
| Galactic stars removed | 23 |
| Published galaxy spectra | 335 |
| Fiber positions within the rectangular Roman image | 89 |
| Fiber positions passing the illuminated-area mask | 77 |
| Single qualifying image peak within 3 arcsec, admitted to 3D | 52 |
| No qualifying peak within 3 arcsec, dashed ring in 2D | 25 |
| Ambiguous peak or overlapping search radius | 0 |

| Redshift class | Overlay | 3D |
|---|---:|---:|
| Foreground | 3 | 2 |
| Cluster candidates | 53 | 37 |
| Background | 21 | 13 |

The cluster window follows Rose et al. Fig. 2, strictly 16,000 < cz < 19,500 km/s. This is a velocity selection for the double-cluster field. A spectrum's optical heliocentric redshift is z = cz / 299792.458 km/s. Galaxy motions, including orbital velocities within the cluster, affect this coordinate. The viewer uses image-plane angles and a linear redshift axis with an independent display scale of 0.88 image widths per full z range. No distance conversion or cosmology is used.

The CSV includes every plotted fiber, its published ID, J2000 coordinates in degrees, cz and its reported uncertainty in km/s, line code, class, candidate count, nearest qualifying separation in arcseconds, and 3D inclusion. An empty nearest separation means no peak passed the search. The normalized coordinates are measured from the left and top image edges. The 25 dashed rings have measured velocities but lack a positional image counterpart under this rule. The unmarked image sources have no assigned redshift **in this release**. Their total and their galaxy/star breakdown are unknown. The sampling cannot establish a void or filament.

## Inputs and verification

- **Image.** The five-filter Roman public color mosaic is release 2026-212a (7 December 2026). The working JPEG decodes to 6000 × 4065 pixels. The standalone viewer embeds a 3000 × 2032 derivative. Image credit: NASA, STScI, Caltech/IPAC. Processing: R. Hurt, A. Pagan, J. DePasquale, D. Fadda, V. Mehta, M. Rizzo. [STScI release](https://www.stsci.edu/contents/media/images/01M8PR7VW15VN734N59F9GHHET) · [JPEG download](https://www.astropix.org/archive/stsci/2026-212a/stsci_2026-212a_6000.jpg) · [AstroPix WCS](https://www.astropix.org/image/stsci/2026-212a)
- **Spectra.** Rose et al. (2002), AJ 123, 1216, electronic Table 1. VizieR J/AJ/123/1216/table1, published at CDS 2023-04-06. The velocities separate into 23 entries between −130 and 322 km/s and 335 entries starting at 9083 km/s, agreeing with the paper's stellar contamination count. Only Table 1 is plotted. [Paper](https://doi.org/10.1086/339183) · [Table download](https://vizier.cfa.harvard.edu/viz-bin/asu-tsv?-source=J/AJ/123/1216&-out.max=unlimited)
- **MAST.** An anonymous Mast.Caom.Filtered query for ROMAN / proposal 1061 returned 478 records marked PUBLIC. All 54 Level 2 records were F146. The 424 Level 3 records included 33 F062, 43 F106, 118 F146, 118 F158 and 112 F213. These are records for this query at retrieval time. No G150 redshift measurements were verified. For central F158 sky cell r01061_p_v01001001006001_054m53x61y39_f158, the product manifest lists a 505,442,802-byte calibrated coadd and a 1,148,827-byte source catalog, processing version 1.0.2. The anonymous file endpoint returned HTTP 400 for the coadd and catalog. The viewer uses the registered public color mosaic. The notebook includes the exact queries and returned manifests. No raw exposures were downloaded. [MAST](https://mast.stsci.edu/search/ui/) · [Archive API](https://mast.stsci.edu/api/v0/index.html)
- **Registration.** AstroPix supplies an ICRS TAN projection transferred from A3128_F213_noghost.fits, HDU 0, for the 31000 × 21000 reference raster. The notebook applies its reference pixel, signed scales and rotation, rescales to the actual decoded dimensions and flips the vertical axis. An independent Gaia DR3 check used G = 12–15 stars with proper motions, propagated from 2016.0 to approximately 2026.8. Of 108 reference positions on the mask, 106 had a peak within eight working pixels. Median, 95th percentile and maximum separations for these 106 were 0.279″, 0.536″ and 1.213″. The two misses are retained in the notebook's checks list. No astrometric adjustment was fitted. [Gaia DR3 catalog](https://vizier.cds.unistra.fr/viz-bin/VizieR?-source=I/355/gaiadr3)
- **Counterpart rule.** At 0.562″ per working pixel, require a local 11 × 11 median grayscale level above 3/255 for image coverage. Gaussian-smooth at 0.9 pixel and search for 5 × 5 local maxima above the local median by at least the larger of eight levels and three median absolute deviations. Refine each peak in a 3 × 3 patch. Exactly one peak within 3″ and no competing fiber search area qualifies for 3D. This measures positional agreement in processed imagery. Blended sources, offset fiber coordinates, and diffuse cores can evade the rule. No Roman source IDs, galaxy-wide completeness estimate, or image-color distances are asserted.
- **Reproduction and test.** Run the supplied notebook in a fresh Colab CPU runtime. It includes checksum-verified input snapshots and the viewer source. A clean-directory Python run rebuilt the HTML and CSV byte-for-byte. WebKit browser tests exercised the embedded image, redshift filter, class toggles, pair comparison, rotation, selection, zoom and reset at desktop and emulated iPhone dimensions, including touch selection with networking disabled. Physical iPhone hardware and a hosted Colab runtime were not tested.
