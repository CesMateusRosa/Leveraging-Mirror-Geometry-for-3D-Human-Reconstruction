# Leveraging Mirror Geometry for Monocular 3D Reconstruction of Human Pose

*A project for avatar gamification in rehabilitation therapy.*

**Note:** Code is currently under revision to improve usability and add optimizations.

---

This project is a 3D human pose estimation system that uses mirror geometry to overcome the inherent depth ambiguity in monocular pose estimation. By simulating a second view through reflection, the system enables multi-view triangulation for 3D human skeleton reconstruction.

\<br/>

\<p align="center">
&#x20; \<img src="Example.gif" alt="Example Animation" width="40%">
\</p>

\<br/>

## Reconstruction Pipeline

This project introduces and compares two methods for mirror-based reconstruction: (1) estimating the mirror plane's normal vector and (2) applying the fundamental matrix approach in a mirrored configuration. Both methods leverage a deep 2D pose estimator, which provides 2D keypoint estimates that enable the inference of 3D mirror geometry.

\<br/>

\<p align="center">   \<img src="3D_reconstruction_pipeline.png" alt="3D Reconstruction Pipeline" width="40%"> \</p>

This pipeline can be integrated with any 2D pose estimator by providing the skeleton model and limb connections to the 3D estimator.

## Experimental Keypoint Occlusion Method

An experimental method for estimating occluded points using mirror geometry is explored. This approach uses epipolar geometry constraints to generate estimates for missing keypoints.

\<br/>

\<p align="center">   \<img src="Occlusion Estimation.png" alt="Occlusion Estimation" width="40%"> \</p>

\<br/>

## Main References

R. Hartley and A. Zisserman, *Multiple View Geometry in Computer Vision*. Cambridge University Press, 2003.

C. Liu, Y. Li, K. Ma, D. Zhang, P. Bao, and Y. Mu, "Learning 3D human pose estimation from catadioptric videos," in *Proceedings of the Thirtieth International Joint Conference on Artificial Intelligence*, 2021.

