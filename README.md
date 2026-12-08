# E3D-NVS

**Novel View Synthesis from a Single Unposed Image Using Explicit 3D Representation**

Tanveer Younis, Dawar Khan, and Zhanglin Cheng — *Computers & Graphics*, Volume 138, Article 104640, 2026.

[Paper (DOI)](https://doi.org/10.1016/j.cag.2026.104640)

## Overview

E3D-NVS is a calibration-free framework for novel view synthesis from a single unposed RGB image. It reconstructs an explicit colored 3D point cloud and synthesizes views from user-defined virtual camera poses without per-scene optimization at inference time.

The framework introduces two components:

- **GeoScaleNet:** a voxel-based network that estimates a focal-length correction factor from the initial point cloud to improve geometric consistency.
- **RefinerUNet:** a gated convolutional refinement network that fills disoccluded regions and suppresses rendering artifacts while preserving the underlying explicit geometry.

## Citation

```bibtex
@article{younis2026e3dnvs,
  title={E3D-NVS: Novel view synthesis from a single unposed image using explicit 3D representation},
  author={Younis, Tanveer and Khan, Dawar and Cheng, Zhanglin},
  journal={Computers & Graphics},
  volume={138},
  pages={104640},
  year={2026},
  doi={10.1016/j.cag.2026.104640}
}
```
