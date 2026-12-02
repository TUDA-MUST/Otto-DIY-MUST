<img src="doc/img/tuda_logo.png" align="right" width="140"/>

# Otto DIY MUST
[![Badge_must](https://img.shields.io/badge/Made_by-MUST-blue)](https://www.etit.tu-darmstadt.de/must/home_must/index.en.jsp)
[![Badge](https://img.shields.io/badge/Built%20w%2F-KiCad-blue)](https://www.kicad.org/)
[![CC BY-SA 4.0][cc-by-sa-shield]][cc-by-sa]
[![DOI](https://img.shields.io/badge/DOI-10.1007%2F978--3--032--33868--6__49-blue)](https://doi.org/10.1007/978-3-032-33868-6_49)

<img align="right" src="doc/img/_DSC3524_square_bg.png"  width="140">

An open-source, classroom-ready PCB and hardware update for the [Otto DIY robot](https://www.ottodiy.com/), developed to improve reliability, reduce power consumption, and streamline assembly in hands-on STEM workshops at the Technical University of Darmstadt. This repository contains the hardware design files, 3D-printable parts, firmware references, and educator guides to run student-centered build-and-program sessions where learners construct and program individualized robots.

## Highlights

* Lower power consumption and longer runtime through optimized power management and LiPo integration.
* USB‑C connector for robust, reversible power and data, simplifying classroom use.
* Automatic charging and programming while charging via TP4056-based circuitry and workflow support.
* Clear silkscreen labeling and logical connector grouping to prevent wiring mistakes by learners.
* Durable mechanics with metal‑gear servos and 3D‑printed housings in multiple colors for personalization.

<p align="center" width="100%">
    <img width="33%" src="doc/img/otto_must_2_bgw_edit.png"> 
</p>

## Introduction

This design was developed and refined for TU Darmstadt’s “Schülerinnen Projekttage” (Girls’ Project Days) workshops, enabling learners to build and program individualized robots in a time‑boxed, facilitator‑led session. The improved PCB reduces downtime from charging and wiring mistakes, allowing more time for creative programming tasks and project extension activities.

<details>
    
<summary>Changelog</summary>

### 2.1
* widened THT pads for easier soldering of switch
* silkscreen improvements/renaming
### 2.0
* changed 9V battery to lipo battery with charging IC
* unified charging and programming into one USB-C port
* replaced linear voltage regulator with switching converter

</details>

## Citation

If you use or refer to this project, please cite our paper:

> M. Suppelt, S. Soennecken, J. Seiler, S. Wismath, S. Suppelt, A. Schneider, L. Riik, L. A. M. D’Angelo, and M. Kupnik, "From Assembly to Engagement: Improving Open-Source Robots to Inspire Early STEM Interest," in *Robotics in Education (RiE 2026)*, Lecture Notes in Networks and Systems, Springer, Cham, 2027, pp. 525–533. doi: [10.1007/978-3-032-33868-6_49](https://doi.org/10.1007/978-3-032-33868-6_49)

```bibtex
@inproceedings{Suppelt2027OttoDIYMUST,
  author    = {Suppelt, Mark and Soennecken, S{\"o}ren and Seiler, Julian and Wismath, Sonja and Suppelt, Sven and Schneider, Antoine and Riik, Luisa and D'Angelo, Laura A. M. and Kupnik, Mario},
  title     = {From Assembly to Engagement: Improving Open-Source Robots to Inspire Early {STEM} Interest},
  booktitle = {Robotics in Education},
  series    = {Lecture Notes in Networks and Systems},
  publisher = {Springer Nature Switzerland},
  address   = {Cham},
  year      = {2027},
  pages     = {525--533},
  doi       = {10.1007/978-3-032-33868-6_49}
}
```

GitHub also offers this citation via the **"Cite this repository"** button in the sidebar.

## References

This work is based on the famous [Otto DIY robot](https://www.ottodiy.com/).

## License: CC-BY-SA

This work is licensed under a
[Creative Commons Attribution-ShareAlike 4.0 International License][cc-by-sa].

[![CC BY-SA 4.0][cc-by-sa-image]][cc-by-sa]

[cc-by-sa]: https://creativecommons.org/licenses/by-sa/4.0/
[cc-by-sa-image]: https://licensebuttons.net/l/by-sa/4.0/88x31.png
[cc-by-sa-shield]: https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg
