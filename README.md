# Collaborative Robot-Based Test Bench for Knee Motion Simulation and ICR Estimation

**Master's Thesis — LS2N, École Centrale de Nantes**  
**February 2026 – August 2026**

This project was carried out as part of my Master's thesis at LS2N (Laboratoire des Sciences du Numérique de Nantes).

## Why This Project?

<p align="justify">
Meniscus repair techniques need to be mechanically evaluated before clinical use. At CHU Poitiers, repaired cadaveric knees are subjected to repeated gait-like flexion–extension cycles to evaluate the stability of the repair. A collaborative robot is used to provide controlled and repeatable cyclic motion during these experiments.
</p>

<p align="justify">
However, reproducing physiological knee motion with a robot is not straightforward. The human knee does not behave like a simple hinge with a fixed centre of rotation. During flexion and extension, the femur undergoes a combination of rolling and sliding relative to the tibia, causing the Instantaneous Centre of Rotation (ICR) to migrate throughout the motion.
</p>

## Problem Statement

<p align="justify">
In the existing robotic test setup, the knee motion is approximated using a fixed centre of rotation. An impedance-based compliant controller compensates for the difference between this fixed centre and the actual motion of the knee.
</p>

<p align="justify">
Although this compliance allows the robot to accommodate the motion, it also slows the flexion–extension cycle and increases the execution time of the experimental protocol.
</p>

<p align="justify">
The objective of my Master's thesis was therefore to estimate the migrating knee ICR and incorporate it into a velocity-based robot control strategy. The aim was to enable the robot to follow the changing centre of rotation during flexion–extension, reducing reliance on compliance and potentially shortening the execution time of the experimental protocol.
</p>

## Proposed Approach

<p align="justify">
The objective of this work was to develop a collaborative robot-based knee test bench capable of following the migrating knee ICR during flexion–extension.
</p>

The work was structured around four main questions:

1. **ICR Estimation** — Can the knee ICR trajectory be estimated from measured knee kinematic data?

2. **Cross Four-Bar Design** — Can the geometric parameters of a cross four-bar mechanism be optimised to reproduce the estimated ICR trajectory?

3. **Robot Control** — Can the Franka Research 3 (FR3) reproduce flexion–extension while following the moving ICR trajectory?

4. **Interaction Adaptation** — Can interaction-wrench information from repeated cycles be used to adapt the desired ICR trajectory?

## 1. ICR Estimation

### Reconstructing the Knee ICR

<p align="justify">
The first step was to determine how the centre of rotation of the knee changes during flexion–extension. I used tibiofemoral kinematic data from the [University of Denver Living Kinematics of the Knee dataset](https://digitalcommons.du.edu/living_kinematics_knee/1/), measured using high-speed stereo radiography. The flexion–extension (FE) angle, together with the anterior–posterior (AP) and superior–inferior (SI) translations, was used to reconstruct the motion of the tibia in the sagittal plane.
</p>

<p align="justify">
To estimate the Instantaneous Centre of Rotation, I used the Reuleaux geometric method. Two reference points were considered rigidly attached to the tibia, and their positions were reconstructed at consecutive configurations. The perpendicular bisectors of their displacements intersect at the instantaneous centre of rotation.
</p>

<p align="center">
  <img src="images/image.png" width="450">
</p>

<p align="center">
  <em>Geometric estimation of the knee ICR using the Reuleaux method.</em>
</p>



<p align="justify">
Repeating this calculation throughout the motion produced a reference trajectory showing how the knee ICR migrates during flexion–extension.
</p>


<p align="center">
  <img src="images/icr_trajectory_AP_SI1.png" width="450">
</p>

<p align="center">
  <em>Reference knee ICR trajectory reconstructed from the measured tibiofemoral kinematics.</em>
</p>

## 2. Cross Four-Bar Design and Optimisation

### From the Reference ICR to a Mechanism

<p align="justify">
Once the reference knee ICR trajectory had been reconstructed, the next challenge was to design a mechanism capable of reproducing a similar moving centre of rotation. A cross four-bar mechanism was selected because its instantaneous centre of rotation is defined by the intersection of its two crossed links and naturally changes as the mechanism moves.
</p>

<p align="justify">
By modifying the link lengths and geometric orientation of the mechanism, the resulting ICR trajectory can be shaped. This made it possible to formulate the mechanism design as an optimisation problem, where the objective was to find a geometry whose ICR trajectory closely approximated the reference knee ICR.
</p>

<p align="center">
  <img src="images/cross_fourbar_model.png" width="350">
</p>

<p align="center">
  <em>Kinematic model of the cross four-bar mechanism used for the design and optimisation.</em>
</p>


### Kinematic Model

<p align="justify">
I modelled the cross four-bar as a closed kinematic chain. For each prescribed flexion–extension angle, the loop-closure equations were solved to determine the dependent joint angles and therefore the complete mechanism configuration. The mechanism ICR was then obtained from the intersection of the crossed links.
</p>

<p align="justify">
Repeating this calculation over the complete flexion–extension range generated the ICR trajectory of a candidate mechanism. This trajectory could then be compared with the reference knee ICR obtained in the previous section.
</p>


### Why Optimisation Was Needed

<p align="justify">
Although a cross four-bar mechanism naturally generates a moving ICR, its trajectory depends strongly on the geometry of the mechanism. An arbitrary set of link lengths and orientations therefore does not necessarily reproduce the ICR trajectory observed in the human knee.
</p>


<p align="center">
  <img src="images/optimization_results.png" width="450">
</p>

<p align="center">
  <em>Comparison between the reference knee ICR and the ICR generated by the initial cross four-bar geometry.</em>
</p>

<p align="justify">
The mechanism geometry therefore had to be adjusted so that the generated ICR followed the reconstructed reference knee ICR as closely as possible. This led to an optimisation problem: finding the combination of geometric parameters that minimised the difference between the two trajectories while maintaining a feasible mechanism geometry.
</p>


### Mechanism Parameters

The cross four-bar geometry was defined by six design parameters: four link lengths (**l_dc, l_da, l_ab, l_cb**) and two orientation angles (**α, β**). These parameters determine the mechanism geometry and therefore the ICR trajectory generated during flexion–extension.

<p align="center">
  <img src="images/optimisation_parameters.png" width="350">
</p>

<p align="center">
  <em>Geometric parameters used to define and optimise the cross four-bar mechanism.</em>
</p>


### Optimising the Mechanism Geometry

I used a Genetic Algorithm in MATLAB to search for the combination of the six geometric parameters that best reproduced the reference knee ICR. For each candidate geometry, the mechanism ICR trajectory was generated and compared with the reference trajectory, while geometric constraints were used to maintain a feasible mechanism configuration.


<p align="center">
  <img src="images/optimized_icr_comparison.png" width="450">
</p>

<p align="center">
  <em>Reference knee ICR and ICR trajectory generated by the optimised cross four-bar mechanism.</em>
</p>


### Optimisation Result

The Genetic Algorithm reduced the bidirectional contour RMSE
between the crossed four-bar mechanism's ICR trajectory and
the reference knee ICR trajectory from **9.043 mm to 3.278 mm**,
representing a **63.8% reduction in geometric contour error**.

The optimisation minimised the geometric difference between
the two ICR contours under mechanical feasibility constraints.



### From Optimisation to Prototype

The optimised geometric parameters were used to design the final cross four-bar mechanism in SolidWorks. The mechanism was then manufactured and assembled for integration with the Franka Research 3 robotic test bench.


<p align="center">
  <img src="images/crossfourbar.jpeg" width="45%">
  <img src="images/IMG_20260821_131517612.jpg" width="45%">
</p>

<p align="center">
  <em>CAD design and manufactured prototype of the optimised cross four-bar mechanism.</em>
</p>

## 3. FR3 Integration and Robot Control

### Robotic Test Bench Integration

The optimised cross four-bar mechanism was integrated with a **Franka Research 3 (FR3)** collaborative robot. The FR3 provided the actuation required for the prescribed flexion–extension motion, while the passive cross four-bar mechanism generated the moving ICR.




<p align="center">
  <img src="images/crossfour_franka_setup.jpg" width="400">
</p>

<p align="center">
  <em>Experimental test bench integrating the Franka Research 3 with the optimised cross four-bar mechanism.</em>
</p>


### Control Framework

The robot control framework was implemented in **ROS 2**. The desired Cartesian motion was mapped to FR3 joint velocities using the pseudoinverse of the robot Jacobian. The mechanism ICR was transformed into the FR3 base frame so that the robot motion could be generated around the prescribed centre of rotation.

<p align="center">
  <img src="images/fixed_icr_controller.png" width="650">
</p>

<p align="center">
  <em>ROS 2 control framework used for the FR3 robotic test bench.</em>
</p>


### Compliant Interaction

An admittance controller used the measured external wrench at the robot end-effector to generate a compliant velocity correction. This correction was combined with the commanded motion before being mapped to joint velocities through the FR3 Jacobian.

#### Admittance Control Demonstration

[Watch the admittance control demonstration](https://github.com/user-attachments/assets/700e3930-b33f-4da6-a716-5cc4ab0e31da)

*Physical demonstration of the FR3 responding compliantly to external interaction using the admittance controller.*

### Control Strategies

Three control strategies were implemented and experimentally evaluated on the FR3 test bench:

- **Fixed ICR:** Used a constant centre of rotation as the baseline strategy.
- **Moving ICR:** Used the ICR trajectory generated by the optimised cross four-bar mechanism, allowing the prescribed centre of rotation to migrate during flexion–extension.
- **Iterative Learning Control (ILC):** Used interaction-wrench information from each completed flexion–extension cycle to update the desired ICR trajectory for the next cycle. The measured interaction was converted into bounded ICR corrections, allowing the desired ICR path to adapt iteratively based on the robot–mechanism interaction.

<p align="center">
  <img src="images/ilc_controller.png" width="650">
</p>

<p align="center">
  <em>ILC-based adaptation of the desired ICR trajectory using interaction-wrench feedback from repeated flexion–extension cycles.</em>
</p>

### Experimental Evaluation

The three control strategies were evaluated on the physical FR3 test bench during repeated flexion–extension cycles. Interaction forces were recorded to compare the behaviour of the different strategies.

<p align="center">
  <img src="images/01_force_comparison_defence.png" width="700">
</p>

<p align="center">
  <em>Interaction force magnitude over one flexion–extension cycle for the Fixed ICR, Moving ICR, and ILC strategies.</em>
</p>

<p align="justify">

The Fixed ICR strategy showed consistently higher interaction forces over much of the cycle. The Moving ICR strategy allowed the prescribed centre of rotation to migrate during flexion–extension, better representing the polycentric motion of the knee rather than assuming a fixed rotational centre. The ILC strategy extended this approach by adapting the desired ICR trajectory between repeated cycles using the measured interaction wrench, allowing the prescribed motion to respond to the observed robot–mechanism interaction.

</p>

### Experimental Demonstration

The following experiment shows the FR3 and optimised cross four-bar mechanism performing the prescribed flexion–extension motion on the physical test bench.

https://github.com/user-attachments/assets/ffddfd18-4c4d-4b1e-884f-40d5fc5f038a


*Physical validation of the FR3-based knee motion test bench during flexion–extension.*

### Limitations and Future Work

<p align="justify">

Ideally, following the correct ICR trajectory should minimise the external interaction wrench during flexion–extension. However, non-zero interaction forces and torques remained during the physical experiments.

</p>

<p align="justify">


The investigation indicated that this residual interaction could arise from several practical factors, including friction and compliance in the cross four-bar mechanism, mechanical alignment errors, differences between the modelled and physical mechanism geometry, and measurement variability. These effects mean that the physical system does not behave exactly like the ideal kinematic model.

</p>

<p align="justify">

The ILC strategy was therefore able to produce bounded adaptations of the desired ICR trajectory, but only a modest improvement in the measured interaction was observed.

</p>


<p align="justify">

Future work should focus on improving the mechanical robustness and alignment of the cross four-bar mechanism, further validating the physical ICR trajectory, and refining the ILC strategy and interaction metric through additional repeated experiments.

</p>

## What Was Achieved

This work resulted in a complete robotic test bench for investigating knee flexion–extension with an explicitly moving centre of rotation.

- Reconstructed the migrating knee ICR from measured tibiofemoral kinematic data.
- Designed and optimised a cross four-bar mechanism to reproduce the reference ICR trajectory, achieving a contour RMSE of **3.28 mm**.
- Manufactured the optimised mechanism and integrated it with a **Franka Research 3** robot.
- Developed a **ROS 2-based joint-velocity control framework** with admittance control for compliant physical interaction.
- Implemented and experimentally evaluated **Fixed ICR, Moving ICR, and ILC-based** control strategies.
- Demonstrated **Moving ICR control**, where the FR3 directly followed the prescribed migrating ICR trajectory during flexion–extension, with admittance control providing compliance during physical interaction.
- Implemented **Iterative Learning Control (ILC)** to adapt the desired ICR trajectory between repeated flexion–extension cycles using interaction-wrench feedback.


Overall, the project demonstrated the feasibility of combining biomechanical motion analysis, mechanism optimisation, and collaborative robot control to reproduce the migrating centre of rotation of the knee on a physical robotic test bench.











