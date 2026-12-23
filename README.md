# CRESCENT-CFM

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](license.txt)

Data and tools for the CRESCENT Community Fault Model ([CFM](https://cascadiaquakes.org/cfm/)): vector GIS files of crustal fault traces and 3D surfaces, Cascadia plate boundary meshes, and scripts for building the model.

**For the latest published version of the CFM and its documentation, please visit and cite:**

Fildes, R., Amos, C., Roland, E., Streig, A., Bennett, S., Hatem, A., Ledeczi, A., Meigs, A., Styron, R., & Tobin, H. (2026). CRESCENT CFM: Cascadia Region Community Fault Model (Version 1.0) [Dataset]. Zenodo. [https://doi.org/10.5281/zenodo.25220621](https://doi.org/10.5281/zenodo.25220621)


**Viewer:** https://cfm.cascadiaquakes.org

**Documentation:** https://cascadiaquakes.github.io/cfm-book/

---

## Features

**Data Files** 

The fault geometry files are all are located in the `crescent_cfm_files` folder. These faults were built in part using Python scripts available in `scripts` folder. Additional software and tools were used for fault construction. Fault properties, data inputs, and model information are described in a separate metadata table (`/misc_data/metadata/cfm_metadata.csv`). A full list of references for the CFM is available in the Zenodo repository linked above in the metadata table and supplement. 


The attributed fault traces are provided as both GeoJSON and Esri shapefiles (WGS 84):

- `crescent_cfm_crustal_traces.geojson`

- `crescent_cfm_crustal_traces_shp.zip`

The 3D meshes are provided as both GeoJSON and TSurf files (WGS 84 UTM10N):

- `crescent_cfm_crustal_3d.geojson`

- `crescent_cfm_crustal_3d_tsurfs.zip` (contains individual .ts files of all 3D fault surfaces)

- `/tsurf/` directory contains individual .ts files of all 3D fault surface (additionally 3 plate interface .ts files are provided here as well)


There are additional files in the `crescent_cfm_files` folder created for use in the CFM webviewer, but the ~1km resolution fault geometry files intended for most users of the CFM are the ones listed above.

**Plate interface files provided:**
- `casie21_plate_boundary.geojson` This is the Cascadia plate boundary from 
  Carbotte et al., 2024, represented as a triangular mesh. In this version, 
  each triangle is a separate GIS feature.
- `casie21_plate_boundary_multipart.geojson` This is the Cascadia plate 
  boundary from Carbotte et al., 2024, represented as a triangular mesh. In 
  this version, the entire surface is represented as a single multipart GIS 
  feature, which is optimized for many purposes, but cannot store information 
  element-wise.
- `slab2_cascadia_interface.geojson` This is the Cascadia plate boundary from 
  Slab2 (Hayes et al., 2018), represented as a triangular mesh. In this 
  version, each triangle is a separate GIS feature.
- `slab2_cascadia_interface_multipart.geojson` This is the Cascadia plate 
  boundary from Slab2 (Hayes et al., 2018), represented as a triangular mesh. 
  In this version, the entire surface is represented as a single multipart GIS 
  feature, which is optimized for many purposes, but cannot store information 
  element-wise.
- `mcrory_2012_cascadia_interface.geojson` This is the Cascadia plate boundary 
  from McRory et al., 2012. This is created as a mesh from the contours 
  provided by McRory, so it is lower resolution than the slab 
  geometries created from the Casie21 and Slab2 projects. It is a multipart GIS 
  feature.
- `cascadia_subduction_interface_temp.geojson` This is a mesh from Graham et 
  al., 2018, created from data of uncertain provenance.


*Plate interface references:*

- Carbotte, S. M., Boston, B., Han, S., Shuck, B., Beeson, J., Canales, J. P.,
  ... & Gahlawat, R. (2024). Subducting plate structure and megathrust
  morphology from deep seismic imaging linked to earthquake rupture
  segmentation at Cascadia. *Science Advances*, *10*(23), eadl3198.

- Hayes, G. P., Moore, G. L., Portner, D. E., Hearne, M., Flamme, H., Furtney,
  M., & Smoczyk, G. M. (2018). Slab2, a comprehensive subduction zone geometry
  model. *Science*, *362*(6410), 58-61.

- Graham, S. E., Loveless, J. P., & Meade, B. J. (2018). Global plate motions
  and earthquake cycle effects. *Geochemistry, Geophysics, Geosystems*,
  *19*(7), 2032-2048.

- McCrory, P. A., Blair, J. L., Waldhauser, F., & Oppenheimer, D. H. (2012).
  Juan de Fuca slab geometry and its relation to Wadati‐Benioff zone
  seismicity. *Journal of Geophysical Research: Solid Earth*, *117*(B9).

*Additional references for files in this repositry*
`/input_fault_data/` contains some of the data used to construct faults from the following references:
- Hatem, A. E., Collett, C. M., Briggs, R. W., Gold, R. D., Angster, S. J.,
  Field, E. H., & Powers, P. M. (2022). Simplifying complex fault data for
  systems-level analysis: Earthquake geology inputs for US NSHM 2023.
  *Scientific data*, *9*(1), 506.
- *in-progress collaborative research by Natural Resources Canada and the GEM Foundation
(Hobbs et al., *in prep*; Styron et al., *in prep*)*

---

## License

The CRESCENT-CFM data are licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0). This permissive open-data license allows a variety of non-commercial and commercial uses, as long as attribution to the dataset creators is given. See [license.txt](license.txt).

---

## Contacts

For questions or assistance with the CFM or this repository, please refer to 
the process below to ensure prompt support:

1. For general questions, not technical issues: Send an email to 
   [crescentcfm@cascadiaquakes.org](mailto:crescentcfm@cascadiaquakes.org).

2. Go to the **Issues Page**  Visit the repository’s `Issues` section to log 
   any inquiries or support requests.

3. **Create a New Issue**  On the `Issues` page, click `New issue` to start a 
   new submission or request.

4. **Provide Relevant Details**  When creating an issue, please include:

   - A brief description of your question or problem.
   - Links or attachments for any relevant files (e.g., images, data).

5. **Submit**  After completing the details, submit your issue. Our team will 
   review it and respond as soon as possible.

We're here to help with any questions or requests related to the CRESCENT-CFM!

---

## Acknowledgments

<table>
  <tr>
    <td align="center" valign="middle">
      <img src="https://raw.githubusercontent.com/cascadiaquakes/.github/main/assets/crescent-circle.png" alt="CRESCENT Logo" width="150" />
    </td>
    <td align="center" valign="middle">
      <img src="https://raw.githubusercontent.com/cascadiaquakes/.github/main/assets/nsf-logo.png" alt="NSF Logo" width="450" />
    </td>
  </tr>
</table>

This project is supported by the National Science Foundation through the Cascadia Region Earthquake Science Center (CRESCENT), Cooperative Agreement EAR-2225286.
