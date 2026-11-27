# Dentiq media

Generated media for the Dentiq site: 3D anatomy models, image thumbnails and radiograph case images.
The site's build clones this repository and serves the files as static assets. Files are produced by the
pipelines in the main repository; do not edit them by hand.

## Licenses and attribution

Each folder keeps the license of its source. Full details: `docs/licenses.md` in the main Dentiq repository.

- `anatomy3d/` — derived glTF models (converted, simplified, smoothed, compressed):
  - BodyParts3D, © The Database Center for Life Science, licensed under CC Attribution 4.0 International.
  - Z-Anatomy, the libre 3D atlas of anatomy (G. Kervyn, M. Zielinski, L. Vinent), CC BY-SA 4.0,
    based on BodyParts3D (DBCLS) and "Cranial Nerves and Foramina" (University of Dundee, CAHID, CC BY 4.0).
  - Maxillary sinus surface from NasalSeg (Zhang et al., Zenodo 13893419), CC BY 4.0.
  - Because Z-Anatomy parts are CC BY-SA 4.0, the combined models are shared under CC BY-SA 4.0.
- `images/` — thumbnails of Wikimedia Commons files. Each file keeps its own license (CC0, public domain,
  CC BY or CC BY-SA); author, license and source link are shown under every image on the site.
- `gym/` — radiograph case images:
  - DENTEX (Hamamci et al., arXiv:2305.19112; MICCAI 2023), CC BY-NC-SA 4.0 (non-commercial; derived images keep the same license).
  - Annotated OPG Dataset (Khurshid Z, Waqas M, Faridoon F, Porntaveetus T, Trachoo V; Mendeley Data v1, 2025,
    doi:10.17632/mdvs6mjgf2.1), CC BY 4.0; converted to WebP.
  - `gym/periapical-intraoral/`: Intraoral Radiographic Database for Periapical Lesions, Restorations, and Tooth
    Decay Detection (Mendeley Data v1, doi:10.17632/znby8r7bvc.1), CC BY 4.0; scaled to ≤1400 px, converted to WebP.
  - `gym/bitewing-caries/`: Tichý A, Kunt L, Nagyová V, Kybic J. Dental caries in bitewing radiographs
    (Mendeley Data v1, doi:10.17632/4fbdxs7s7w.1), CC BY-NC 3.0 (non-commercial); converted to WebP.
  - `gym/aariz/`: 'Aariz cephalometric dataset (Khalid MA et al., Scientific Data 2025; Figshare
    doi:10.6084/m9.figshare.27986417), CC BY 4.0; scaled to ≤1400 px, converted to WebP.
