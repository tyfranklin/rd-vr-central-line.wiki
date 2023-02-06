## Abstract

## Demo quickstart

## Dev setup
```sh
git clone --recurse-submodules -j8 git://github.com/tyfranklin/rd-vr-residency.git ResidencyVR
cd ResidencyVR
```
- Unity setup 2021.3.13f1 (todo: steps)
- Headset setup (todo: quest 1 steps)
- Project init (todo: steps)

## Procedure

Seldinger method, recommended video (US, Mt Sinai)

[![Older procedural training video from US](https://img.youtube.com/vi/coEpM7IBzsM/0.jpg)](https://www.youtube.com/watch?v=coEpM7IBzsM "Go to Seldinger method video 1")

More recent example, minor updates (UK, Royal Berkshire)

[![Newer procedural training video from UK](https://img.youtube.com/vi/HuJzn_PF118/0.jpg)](https://www.youtube.com/watch?v=HuJzn_PF118 "Go to Seldinger method video 2")

## Reference projects
* Commercial
  * [example of commercial ultrasound training app for quest](https://www.oculus.com/experiences/quest/3672461322863683/)
  * [k-wave b-mode image linear transducer example helpfile](https://github.com/wme7/Aero-matlab/blob/master/K-wave/k-Wave/helpfiles/example_us_bmode_linear_transducer.html)
  * [k-wave example in octave](https://github.com/jdesbonnet/experiments_with_k-Wave/blob/master/examples/example_us_bmode_linear_transducer.m)
  * [Philips sim](http://perk-software.cs.queensu.ca/plus/doc/nightly/user/ProcedureUltrasoundSimulation.html)
  * [Philips sim unity plugin](https://github.com/Lyla-M/UnityOpenIGTLink)
  * [Philips sim SDK](https://github.com/philips-software/ius-libiuf)
  * [UFCSSALT mixed sim central line trainer](https://www.youtube.com/watch?v=P6yU7Uzwuvo)
* Academic
  * [ultrasound cannulation sim](https://amuscariaapps.itch.io/usim)
  * [ultrasound sim using deformable mesh](https://github.com/Blito/burgercpp)
  * [example of phantom scatterer generation](https://github.com/ingle/ultrasound-simulation)
  * [cardiac unity webgl sim](http://echosimulator.s3-website.ca-central-1.amazonaws.com)
  * [webcam-based training](https://github.com/doughtmw/AR-Ultrasound-Training)
  * [magicleap AR training](https://github.com/hoodlm/affordable-medical-ultrasound-training-simulator)


## Submission deadlines
* Conferences:
  * IEEE VR 2023: http://ieeevr.org/2023/
  * SIGGRAPH 2023: https://s2023.siggraph.org
  * ISMAR 2023: https://www.ismar2023.org
* Journals:

## Helpful docs

[Rudimentary ultrasound sim custom shader](https://avangarde-software.com/ultrasound-simulation-with-shaders/) (Note: this method uses slices from a 3DTexture object which requires static orientation of the transducer.)

[Quest deployment](https://developer.oculus.com/blog/development-automation-how-to-prioritize-best-practices/)

[Unity VFX toolbox sequencer](https://forum.unity.com/threads/release-thread-vfx-toolbox-image-sequencer.438465/)

## References: exploratory

[Rendering: volume surface](https://miccai-sb.github.io/materials/Submission3_Volume%20and%20Surface%20Rendering%20%20of%203D%20Medical%20Datasets%20in%20Unity.pdf)

[Rendering: real-time ultrasound shading](https://developer.nvidia.com/sites/all/modules/custom/gpugems/books/GPUGems/gpugems_ch40.html)

[Rendering: example, Organon educational sim](https://www.youtube.com/watch?v=VDK4J1fYS54)

[Rendering: MRI scan volume slice render](https://www.youtube.com/watch?v=-MSC1rahZH8#dialog)

[Rendering: library, volume render pro](https://assetstore.unity.com/packages/vfx/shaders/fullscreen-camera-effects/volume-viewer-pro-83185)

[Rendering: library, easy volume renderer](https://assetstore.unity.com/packages/vfx/shaders/easy-volume-renderer-192890#description)

[Voxelized ultrasound images, "cards in a deck"](https://www.youtube.com/watch?v=0-92hatFap0&t=53s)

Content dev: easier 3D ultrasound scanning ([hackaday article](https://hackaday.com/2017/11/06/turn-medical-imaging-from-2d-into-3d-with-just-10/), [duke article](https://physicians.dukehealth.org/articles/microchip-turns-2-d-ultrasound-machines-3-d-imaging-devices))

[Offshoot feat: phantom-based MR training](https://hackaday.com/2016/01/27/augmented-reality-ultrasound/)

[Offshoot feat: kits for at-home ultrasound training](https://hackaday.com/2016/04/12/a-developers-kit-for-medical-ultrasound/)

[Assets source: Visible Human Project](https://www.nlm.nih.gov/research/visible/visible_human.html)

[Best practices for Unity modularization](https://erdiizgi.com/why-modular-game-development-and-how-to-do-it-with-unity/)

[Example 3D texture import](https://neil.fraser.name/news/2007/11/19/)

## Citations: paper only
[1] O. Goksel and S. E. Salcudean, “Fast B-Mode Ultrasound Image Simulation of Deformed Tissue,” in 2007 29th Annual International Conference of the IEEE Engineering in Medicine and Biology Society, Lyon, France, Aug. 2007, pp. 87–90. doi: [10.1109/IEMBS.2007.4352229](https://doi.org/10.1109/IEMBS.2007.4352229).

[2] A. Liu, F. Tendick, K. Cleary, and C. Kaufmann, “A Survey of Surgical Simulation: Applications, Technology, and Education,” Presence: Teleoperators & Virtual Environments, vol. 12, no. 6, pp. 599–614, Dec. 2003, doi: [10.1162/105474603322955905](https://doi.org/10.1162/105474603322955905).

[3] C. Pinter et al., “SlicerVR for Medical Intervention Training and Planning in Immersive Virtual Reality,” IEEE Trans. Med. Robot. Bionics, vol. 2, no. 2, pp. 108–117, May 2020, doi: [10.1109/TMRB.2020.2983199](https://doi.org/10.1109/TMRB.2020.2983199).

[4] N.-J. Sung, M. S. Kim, M. Hong, and Y.-J. Choi, “GPU-Based Parallel Collision Detection for Deformable Objects,” KIPS Transactions on Software and Data Engineering, vol. 7, no. 1, pp. 25–32, Jan. 2018, doi: [10.3745/KTSDE.2018.7.1.25](https://doi.org/10.3745/KTSDE.2018.7.1.25).

## Citations: CGUI recent

[1] S. Agrawal, Y. Li, J.-S. Liu, S. K. Feiner, and S. Song, “Scene Editing as Teleoperation: A Case Study in 6DoF Kit Assembly.” arXiv, Aug. 02, 2022. Accessed: Nov. 01, 2022. [Online]. Available: http://arxiv.org/abs/2110.04450

[2] C. Elvezio, P. Amelot, R. Boyle, C. I. Wes, and S. Feiner, “Hybrid UIs for Music Exploration in AR and VR,” in 2018 IEEE International Symposium on Mixed and Augmented Reality Adjunct (ISMAR-Adjunct), Munich, Germany, Oct. 2018, pp. 411–412. doi: [10.1109/ISMAR-Adjunct.2018.00121](https://doi.org/10.1109/ISMAR-Adjunct.2018.00121).

[3] C. Elvezio, F. Ling, J.-S. Liu, B. Tversky, and S. Feiner, “Collaborative exploration of urban data in virtual and augmented reality,” in ACM SIGGRAPH 2018 Virtual, Augmented, and Mixed Reality, Vancouver British Columbia Canada, Aug. 2018, pp. 1–1. doi: [10.1145/3226552.3226570](https://doi.org/10.1145/3226552.3226570).

[4] C. Elvezio, F. Ling, J.-S. Liu, and S. Feiner, “Collaborative Virtual Reality for Low-Latency Interaction,” in The 31st Annual ACM Symposium on User Interface Software and Technology Adjunct Proceedings, Berlin Germany, Oct. 2018, pp. 179–181. doi: [10.1145/3266037.3271643](https://doi.org/10.1145/3266037.3271643).

[5] C. Elvezio, M. Sukan, S. Feiner, and B. Tversky, “Travel in large-scale head-worn VR: Pre-oriented teleportation with WIMs and previews,” in 2017 IEEE Virtual Reality (VR), Los Angeles, CA, USA, 2017, pp. 475–476. doi: [10.1109/VR.2017.7892386](https://doi.org/10.1109/VR.2017.7892386).

[6] C. Elvezio, M. Sukan, and S. Feiner, “Mercury: A Messaging Framework for Modular UI Components,” in Proceedings of the 2018 CHI Conference on Human Factors in Computing Systems, Montreal QC Canada, Apr. 2018, pp. 1–12. doi: [10.1145/3173574.3174162](https://doi.org/10.1145/3173574.3174162).

[7] C. Elvezio, M. Sukan, O. Oda, S. Feiner, and B. Tversky, “Remote collaboration in AR and VR using virtual replicas,” in ACM SIGGRAPH 2017 VR Village, Los Angeles California, Jul. 2017, pp. 1–2. doi: [10.1145/3089269.3089281](https://doi.org/10.1145/3089269.3089281).

[8] S. Feiner, “SYSTEMS AND METHODS FOR AUGMENTED REALITY GUIDANCE,” p. 2.

[9] S. K. Feiner, “SIGCHI Lifetime Research Award Talk-Seeing Past Looking Forward,” in Extended Abstracts of the 2018 CHI Conference on Human Factors in Computing Systems, Montreal QC Canada, Apr. 2018, pp. 1–3. doi: [10.1145/3170427.3185064](https://doi.org/10.1145/3170427.3185064).

[10] H. Furuya, L. Wang, C. Elvezio, and S. Feiner, “Augmented reality task guidance for international space station stowage operations,” in ACM SIGGRAPH 2018 Virtual, Augmented, and Mixed Reality, Vancouver British Columbia Canada, Aug. 2018, pp. 1–1. doi: [10.1145/3226552.3226579](https://doi.org/10.1145/3226552.3226579).

[11] E. Goetschel et al., “COVIZ: Visualization of Effects of COVID-19 on New York City Through Socially Impactful Virtual Reality,” in 2021 IEEE Conference on Virtual Reality and 3D User Interfaces Abstracts and Workshops (VRW), Lisbon, Portugal, Mar. 2021, pp. 703–704. doi: [10.1109/VRW52623.2021.00234](https://doi.org/10.1109/VRW52623.2021.00234).

[12] A. Grinshpoon, S. Sadri, G. J. Loeb, C. Elvezio, and S. K. Feiner, “Hands-Free Interaction for Augmented Reality in Vascular Interventions,” in 2018 IEEE Conference on Virtual Reality and 3D User Interfaces (VR), Reutlingen, Mar. 2018, pp. 751–752. doi: [10.1109/VR.2018.8446259](https://doi.org/10.1109/VR.2018.8446259).

[13] A. Grinshpoon, S. Sadri, G. J. Loeb, C. Elvezio, S. Siu, and S. K. Feiner, “Hands-free augmented reality for vascular interventions,” in ACM SIGGRAPH 2018 Emerging Technologies, Vancouver British Columbia Canada, Aug. 2018, pp. 1–2. doi: [10.1145/3214907.3236462](https://doi.org/10.1145/3214907.3236462).

[14] L. Grossman, S. Feiner, E. Mitchell, and R. Masterson Creber, “Leveraging Patient-Reported Outcomes Using Data Visualization,” Appl Clin Inform, vol. 09, no. 03, pp. 565–575, Jul. 2018, doi: [10.1055/s-0038-1667041](https://doi.org/10.1055/s-0038-1667041).

[15] F. He, M. Li, R. B. Maniker, D. O. Kessler, and S. K. Feiner, “Augmented Reality Guidance for Configuring an Anesthesia Machine to Serve as a Ventilator for COVID-19 Patients,” in 2021 IEEE Conference on Virtual Reality and 3D User Interfaces Abstracts and Workshops (VRW), Lisbon, Portugal, Mar. 2021, pp. 701–702. doi: [10.1109/VRW52623.2021.00233](https://doi.org/10.1109/VRW52623.2021.00233).

[16] S. Kohen, C. Elvezio, and S. Feiner, “MiXR: A Hybrid AR Sheet Music Interface for Live Performance,” in 2020 IEEE International Symposium on Mixed and Augmented Reality Adjunct (ISMAR-Adjunct), Recife, Brazil, Nov. 2020, pp. 76–77. doi: [10.1109/ISMAR-Adjunct51615.2020.00035](https://doi.org/10.1109/ISMAR-Adjunct51615.2020.00035).

[17] S. Kohen, C. Elvezio, and S. Feiner, “HoloFight: An Augmented Reality Fighting Game,” in ACM SIGGRAPH 2021 Immersive Pavilion, Virtual Event USA, Aug. 2021, pp. 1–2. doi: [10.1145/3450615.3464531](https://doi.org/10.1145/3450615.3464531).

[18] M. Krichenbauer, G. Yamamoto, T. Taketomi, C. Sandor, H. Kato, and S. Feiner, “Evaluating the effect of positional head-tracking on task performance in 3D modeling user interfaces,” Computers & Graphics, vol. 65, pp. 22–30, Jun. 2017, doi: [10.1016/j.cag.2017.04.002](https://doi.org/10.1016/j.cag.2017.04.002).

[19] K. Krosl, C. Elvezio, M. Hurbe, S. Karst, M. Wimmer, and S. Feiner, “ICthroughVR: Illuminating Cataracts through Virtual Reality,” in 2019 IEEE Conference on Virtual Reality and 3D User Interfaces (VR), Osaka, Japan, Mar. 2019, pp. 655–663. doi: [10.1109/VR.2019.8798239](https://doi.org/10.1109/VR.2019.8798239).

[20] K. Krosl, C. Elvezio, M. Hurbe, S. Karst, S. Feiner, and M. Wimmer, “XREye: Simulating Visual Impairments in Eye-Tracked XR,” in 2020 IEEE Conference on Virtual Reality and 3D User Interfaces Abstracts and Workshops (VRW), Atlanta, GA, USA, Mar. 2020, pp. 830–831. doi: [10.1109/VRW50115.2020.00266](https://doi.org/10.1109/VRW50115.2020.00266).

[21] F. F. Ling, C. Elvezio, J. Bullock, S. Henderson, and S. Feiner, “A Hybrid RTK GNSS and SLAM Outdoor Augmented Reality System,” in 2019 IEEE Conference on Virtual Reality and 3D User Interfaces (VR), Osaka, Japan, Mar. 2019, pp. 1044–1045. doi: [10.1109/VR.2019.8798315](https://doi.org/10.1109/VR.2019.8798315).

[22] J.-S. Liu, C. Elvezio, B. Tversky, and S. Feiner, “Using Multi-Level Precueing to Improve Performance in Path-Following Tasks in Virtual Reality,” IEEE Trans. Visual. Comput. Graphics, vol. 27, no. 11, pp. 4311–4320, Nov. 2021, doi: [10.1109/TVCG.2021.3106476](https://doi.org/10.1109/TVCG.2021.3106476).

[23] J.-S. Liu, B. Tversky, and S. Feiner, “Precueing Object Placement and Orientation for Manual Tasks in Augmented Reality,” IEEE Trans. Visual. Comput. Graphics, pp. 1–11, 2022, doi: [10.1109/TVCG.2022.3203111](https://doi.org/10.1109/TVCG.2022.3203111).

[24] J.-S. Liu, B. Tversky, and S. Feiner, “A Testbed for Exploring Multi-Level Precueing in Augmented Reality,” in 2022 IEEE Conference on Virtual Reality and 3D User Interfaces Abstracts and Workshops (VRW), Christchurch, New Zealand, Mar. 2022, pp. 540–541. doi: [10.1109/VRW55335.2022.00121](https://doi.org/10.1109/VRW55335.2022.00121).

[25] D. Miau and S. Feiner, “SpaceTokens: Interactive Map Widgets for Location-centric Interactions,” in Proceedings of the 2018 CHI Conference on Human Factors in Computing Systems, Montreal QC Canada, Apr. 2018, pp. 1–12. doi: [10.1145/3173574.3173822](https://doi.org/10.1145/3173574.3173822).

[26] S. N and S. Feiner, “Synesthesia AR: Creating Sound-to-Color Synesthesia in Augmented Reality,” in 2022 IEEE Conference on Virtual Reality and 3D User Interfaces Abstracts and Workshops (VRW), Christchurch, New Zealand, Mar. 2022, pp. 874–875. doi: [10.1109/VRW55335.2022.00288](https://doi.org/10.1109/VRW55335.2022.00288).

[27] S. Sadri et al., “Manipulating 3D Anatomic Models in Augmented Reality: Comparing a Hands-Free Approach and a Manual Approach,” in 2019 IEEE International Symposium on Mixed and Augmented Reality (ISMAR), Beijing, China, Oct. 2019, pp. 93–102. doi: [10.1109/ISMAR.2019.00-21](https://doi.org/10.1109/ISMAR.2019.00-21).

[28] A. Sanchawala, M. Dimofte, and S. K. Feiner, “A Location-Triggered Augmented Reality Walking Tour Using Snap Spectacles 2021,” in 2022 IEEE Conference on Virtual Reality and 3D User Interfaces Abstracts and Workshops (VRW), Christchurch, New Zealand, Mar. 2022, pp. 840–841. doi: [10.1109/VRW55335.2022.00271](https://doi.org/10.1109/VRW55335.2022.00271).

[29] J. W. Sappenfield, L. A. Cooper, R. E. Heithaus, and S. Lampotang, “A Comparison of Central Venous Access to the Internal Jugular Vein and Two Standard Approaches to the Subclavian Vein: A Study of Cross-Sectional Areas Using Computed Tomography Scans,” Cureus, Apr. 2022, doi: [10.7759/cureus.23823](https://doi.org/10.7759/cureus.23823).

[31] B. A. Smith, Q. Yin, S. K. Feiner, and S. K. Nayar, “Gaze locking: passive eye contact detection for human-object interaction,” in Proceedings of the 26th annual ACM symposium on User interface software and technology, St. Andrews Scotland, United Kingdom, Oct. 2013, pp. 271–280. doi: [10.1145/2501988.2501994](https://doi.org/10.1145/2501988.2501994).

[32] C. Treat, R. Maniker, and D. Kessler, “182 All Clear! Virtual Reality Defibrillator Training For Medical Students Is Feasible, Liked, and Improves Perceived Knowledge, Comfort, and Skills,” Annals of Emergency Medicine, vol. 80, no. 4, p. S83, Oct. 2022, doi: [10.1016/j.annemergmed.2022.08.206](https://doi.org/10.1016/j.annemergmed.2022.08.206).

[33] C. Trepkowski, D. Eibich, J. Maiero, A. Marquardt, E. Kruijff, and S. Feiner, “The Effect of Narrow Field of View and Information Density on Visual Search Performance in Augmented Reality,” in 2019 IEEE Conference on Virtual Reality and 3D User Interfaces (VR), Osaka, Japan, Mar. 2019, pp. 575–584. doi: [10.1109/VR.2019.8798312](https://doi.org/10.1109/VR.2019.8798312).

[34] G. Zhao, J. Orlosky, S. Feiner, P. Ratsamee, and Y. Uranishi, “Mitigation of VR Sickness during Locomotion with a Motion-Based Dynamic Vision Modulator,” IEEE Trans. Visual. Comput. Graphics, pp. 1–13, 2022, doi: [10.1109/TVCG.2022.3181262](https://doi.org/10.1109/TVCG.2022.3181262).

[35] Y. Zhao, E. Kupferstein, B. V. Castro, S. Feiner, and S. Azenkot, “Designing AR Visualizations to Facilitate Stair Navigation for People with Low Vision,” in Proceedings of the 32nd Annual ACM Symposium on User Interface Software and Technology, New Orleans LA USA, Oct. 2019, pp. 387–402. doi: [10.1145/3332165.3347906](https://doi.org/10.1145/3332165.3347906).