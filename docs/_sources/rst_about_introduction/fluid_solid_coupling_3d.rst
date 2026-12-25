3D Fluid–Solid Coupling
=======================

OpenFDEM integrates smoothed particle hydrodynamics (SPH), the discrete element
method (DEM), and the finite element method (FEM) into a unified three-dimensional
framework for simulating complex interactions among fluids, granular materials,
and deformable structures.

Through two-way coupling, fluid forces drive particle transport and structural
deformation, while particle motion and structural deformation dynamically alter
the surrounding flow field.

.. raw:: html

   <div class="coupling3d-methods">
     <article class="coupling3d-method coupling3d-method-sph">
       <div class="coupling3d-method-copy">
         <h3>SPH</h3>
         <p class="coupling3d-method-name">Smoothed Particle Hydrodynamics</p>
         <p>Free-surface flow and wave dynamics</p>
       </div>
     </article>
     <article class="coupling3d-method coupling3d-method-dem">
       <div class="coupling3d-method-copy">
         <h3>DEM</h3>
         <p class="coupling3d-method-name">Discrete Element Method</p>
         <p>Particle motion and contact interactions</p>
       </div>
     </article>
     <article class="coupling3d-method coupling3d-method-fem">
       <div class="coupling3d-method-copy">
         <h3>FEM</h3>
         <p class="coupling3d-method-name">Finite Element Method</p>
         <p>Structural deformation and mechanical response</p>
       </div>
     </article>
   </div>

The **SPH–DEM–FEM coupling framework** supports a wide range of applications,
from laboratory-scale experiments involving waves, particles, and flexible
structures to large-scale geophysical flows over complex natural terrain.

Free-Surface Flows and Wave Dynamics
------------------------------------

.. raw:: html

   <div class="coupling3d-grid">
     <article class="coupling3d-item">
       <video autoplay loop muted playsinline preload="metadata"
              aria-label="Landslide-generated waves and debris transport"
              poster="../_static/videos/coupling3d/landslide-wave.jpg">
         <source src="../_static/videos/coupling3d/landslide-wave.mp4" type="video/mp4">
       </video>
       <div class="coupling3d-caption">
         <h3>Landslide-Generated Waves and Debris Transport</h3>
         <p>A rapid granular slide enters a water body, generating surface waves
         that propagate away from the impact zone as the debris continues to move downstream.</p>
       </div>
     </article>
     <article class="coupling3d-item">
       <video autoplay loop muted playsinline preload="metadata"
              aria-label="Dam overtopping and downstream flow"
              poster="../_static/videos/coupling3d/dam-overtopping.jpg">
         <source src="../_static/videos/coupling3d/dam-overtopping.mp4" type="video/mp4">
       </video>
       <div class="coupling3d-caption">
         <h3>Dam Overtopping and Downstream Flow</h3>
         <p>Water spills over the dam crest and spreads across the downstream
         terrain, illustrating the influence of local topography on free-surface
         flow evolution.</p>
       </div>
     </article>
     <article class="coupling3d-item">
       <video autoplay loop muted playsinline preload="metadata"
              aria-label="Wave interaction with coastal tetrapods"
              poster="../_static/videos/coupling3d/tetrapods.jpg">
         <source src="../_static/videos/coupling3d/tetrapods.mp4" type="video/mp4">
       </video>
       <div class="coupling3d-caption">
         <h3>Wave Interaction with Coastal Tetrapods</h3>
         <p>Comparative simulations with and without coastal tetrapods reveal
         the influence of these protective structures on wave propagation and attenuation.</p>
       </div>
     </article>
     <article class="coupling3d-item">
       <video autoplay loop muted playsinline preload="metadata"
              aria-label="Viroulet soil-water interaction benchmark"
              poster="../_static/videos/coupling3d/viroulet.jpg">
         <source src="../_static/videos/coupling3d/viroulet.mp4" type="video/mp4">
       </video>
       <div class="coupling3d-caption">
         <h3>Viroulet Soil–Water Interaction Benchmark</h3>
         <p>The three-dimensional flow field is presented alongside wave
         histories at multiple monitoring locations, enabling direct comparisons
         between numerical predictions, experimental measurements, and reference results.</p>
       </div>
     </article>
   </div>

Particle Transport and Fluid–Structure Interaction
--------------------------------------------------

.. raw:: html

   <div class="coupling3d-grid">
     <article class="coupling3d-item">
       <video autoplay loop muted playsinline preload="metadata"
              aria-label="Fluid-particle impact on a flexible net"
              poster="../_static/videos/coupling3d/net-impact.jpg">
         <source src="../_static/videos/coupling3d/net-impact.mp4" type="video/mp4">
       </video>
       <div class="coupling3d-caption">
         <h3>Fluid–Particle Impact on a Flexible Net</h3>
         <p>A mixture of water and granular particles impacts a flexible net.
         The coupled simulation captures momentum transfer among the fluid,
         particles, and deformable structure, as well as the resulting deformation
         of the net.</p>
       </div>
     </article>
     <article class="coupling3d-item">
       <video autoplay loop muted playsinline preload="metadata"
              aria-label="Flow around a flexible barrier"
              poster="../_static/videos/coupling3d/flexible-column.jpg">
         <source src="../_static/videos/coupling3d/flexible-column.mp4" type="video/mp4">
       </video>
       <div class="coupling3d-caption">
         <h3>Flow around a Flexible Barrier</h3>
         <p>A flexible barrier deforms under hydrodynamic loading, altering the
         surrounding flow field as its geometry evolves. This example illustrates
         the two-way interaction between fluid motion and structural deformation.</p>
       </div>
     </article>
     <article class="coupling3d-item">
       <video autoplay loop muted playsinline preload="metadata"
              aria-label="Scraper-induced particle entrainment"
              poster="../_static/videos/coupling3d/entrainment.jpg">
         <source src="../_static/videos/coupling3d/entrainment.mp4" type="video/mp4">
       </video>
       <div class="coupling3d-caption">
         <h3>Scraper-Induced Particle Entrainment</h3>
         <p>A moving scraper mobilizes granular material and transports
         particles along the flow path, demonstrating the interaction between mechanical
         motion, fluid flow, and granular materials.</p>
       </div>
     </article>
     <article class="coupling3d-item">
       <video autoplay loop muted playsinline preload="metadata"
              aria-label="Effect of initial flow velocity on particle entrainment"
              poster="../_static/videos/coupling3d/entrainment-speeds.jpg">
         <source src="../_static/videos/coupling3d/entrainment-speeds.mp4" type="video/mp4">
       </video>
       <div class="coupling3d-caption">
         <h3>Effect of Initial Flow Velocity on Particle Entrainment</h3>
         <p>Simulations at different initial flow velocities reveal the influence
         of flow conditions on particle entrainment and transport. Grain velocity,
         grain displacement, and mean water speed are compared across the simulations.</p>
       </div>
     </article>
   </div>

Large-Scale Geophysical Flows
-----------------------------

Gyirong Debris Flow
~~~~~~~~~~~~~~~~~~~

The Gyirong case demonstrates the application of three-dimensional fluid–solid
coupling to large-scale geophysical hazards over realistic mountainous terrain.

The simulation captures debris-flow propagation from the initial landslide
source through the valley toward Gyirong Customs, accounting for the influence
of complex topography on flow direction, velocity distribution, and lateral spreading.

Four complementary views of the same simulation illustrate the spatial and
temporal evolution of the debris flow at different scales.

.. raw:: html

   <article class="coupling3d-featured">
     <video autoplay loop muted playsinline preload="metadata"
            aria-label="Gyirong debris flow overall runout path"
            poster="../_static/videos/coupling3d/gyirong-overview.jpg">
       <source src="../_static/videos/coupling3d/gyirong-overview.mp4" type="video/mp4">
     </video>
     <div class="coupling3d-caption">
       <h3>Overall Runout Path</h3>
       <p>A full-terrain view traces the debris-flow trajectory from the
       landslide source through the valley toward Gyirong Customs.</p>
     </div>
   </article>

.. raw:: html

   <div class="coupling3d-grid coupling3d-grid-three">
     <article class="coupling3d-item">
       <video autoplay loop muted playsinline preload="metadata"
              aria-label="Gyirong debris flow velocity distribution and flow evolution"
              poster="../_static/videos/coupling3d/gyirong-speed.jpg">
         <source src="../_static/videos/coupling3d/gyirong-speed.mp4" type="video/mp4">
       </video>
       <div class="coupling3d-caption">
         <h3>Velocity Distribution and Flow Evolution</h3>
         <p>The color-coded velocity field reveals spatial variations in flow
         velocity, while the accompanying time histories illustrate changes in
         flow speed throughout the propagation process.</p>
       </div>
     </article>
     <article class="coupling3d-item">
       <video autoplay loop muted playsinline preload="metadata"
              aria-label="Gyirong debris flow valley-scale propagation"
              poster="../_static/videos/coupling3d/gyirong-valley.jpg">
         <source src="../_static/videos/coupling3d/gyirong-valley.mp4" type="video/mp4">
       </video>
       <div class="coupling3d-caption">
         <h3>Valley-Scale Propagation</h3>
         <p>The debris flow advances along the valley, with changes in valley
         geometry influencing its propagation and lateral spreading.</p>
       </div>
     </article>
     <article class="coupling3d-item">
       <video autoplay loop muted playsinline preload="metadata"
              aria-label="Local debris flow dynamics near Gyirong Customs"
              poster="../_static/videos/coupling3d/gyirong-customs.jpg">
         <source src="../_static/videos/coupling3d/gyirong-customs.mp4" type="video/mp4">
       </video>
       <div class="coupling3d-caption">
         <h3>Local Flow Dynamics near Gyirong Customs</h3>
         <p>A close-up view captures the advancing flow front and local velocity
         distribution in the vicinity of Gyirong Customs.</p>
       </div>
     </article>
   </div>
