In the following we demonstrate some features of the library, developed within the [NFN Geometry + Simulation](http://gs.jku.at).

## Domain parameterization

The parameterization of surfaces described by their boundary curves is a common process in computer-aided design.
For IGA, the ability to obtain exact, non-singular parameterizations of not only surfaces but also volumes and bulks is a prerequisite.

***

<table>
  <caption align="top">
    <p>The Geometry + Simulation logo represented as a multi-patch trivariate cubic spline domain.</p>
    <p>The multipatch model consists of 31 volumetric tensor-product B-spline patches.</p>
    For a live WebGL demo <a href=http://gs.jku.at/gs_gismo.shtml>click here</a>
  </caption>
  <tr align=center><td>
    <a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/attachment/wiki/public/Gallery/g_plus_s_3d.png">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/g_plus_s_3d.png" width="400px"/>
    </a>
  </td></tr>
</table>

***

<table>
  <caption align="top">
    <p>Left: Parameter lines of a regular parameterization of Austria with THB-splines</p>
    <p>Right: THB-mesh of a domain representing the (rotated) state of Indiana.</p>
    <p>Adaptively refined THB-splines allow a high resolution in areas with many details, 
    as well as a coarse representation of straight parts of the boundary.</p>
    <a href="http://www.sciencedirect.com/science/article/pii/S0167839615000370">Falini et. al.</a>, 
    <a href="http://www.gs.jku.at/pubs/domainParameterization.pdf">tech. report</a>
  </caption>
  <tr align=center>
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/austria.png">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/austria.png" width="300px"/>
    </a></td>
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/indiana_THB_mesh_BW.png">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/indiana_THB_mesh_BW.png" width="300px"/>
    </a></td>
  </tr>
</table>

***

<table>
  <caption align="top">
    <p>Four examples showing parameterization of Multi-Patch domains for Isogeometric Analysis using Patch Adjacency Graphs.</p>
    <a href="http://www.sciencedirect.com/science/article/pii/S0010448516300483">Buchegger et. al.</a>, 
    <a href="http://www.gs.jku.at/pubs/NFNreport44.pdf">tech. report</a>
  </caption>
  <tr align=center>
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/Param-Jet.png">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/Param-Jet.png" width="300px"/>
    </a></td>
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/Param-Hammer.png">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/Param-Hammer.png" width="300px"/>
    </a></td>
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/Param-Muffin.png">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/Param-Muffin.png" width="300px"/>
    </a></td>
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/Param-Car.png">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/Param-Car.png" width="300px"/>
    </a></td>
  </tr>
</table>

## Fitting

<table>
  <caption align="top">
    The THB-spline surface and control grid obtained by fitting of point data measured from a turbine blade.
  </caption>
  <tr align=center><td>
    <a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/af01_zoom_front.png">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/af01_zoom_front.png" width="240px"/>
    </a>
  </td></tr>
</table>

***

<table>
  <caption align="top">
    <p>The surface obtained by fitting point data using the standard B-spline technology often suffers from oscillations (left).</p>
    This problem can be solved using THB-splines (right) <a href="http://www.sciencedirect.com/science/article/pii/S1524070314000241">Kiss et al.</a>
  </caption>
  <tr align=center>
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/osc_zoom_04.png">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/osc_zoom_04.png" width="240px"/></a></td>
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/no_osc_zoom_04.png">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/no_osc_zoom_04.png" width="240px"/></a></td>
  </tr>
</table>

***

<table>
  <caption align="top">
    <p>The animations shows different interpolation of a function representing a steep cliff along a parametrized curve using HLR and prescribed refinement.</p>
    <p>As time progress the number of refinement levels is increased, from 0 to 11. The oscillations are caused by the choice of the interpolation points: a fixed number per mesh element.</p>
    <a href=http://www.sciencedirect.com/science/article/pii/S0167839615000801">Bressan et. al.</a>, 
    <a href="http://www.gs.jku.at/pubs/NFNreport23.pdf">tech. report</a>
  </caption>
  <tr align=center><td>
    <a href="https://www.youtube.com/embed/jRWgjemHsig?autoplay=0">
    <img src="https://img.youtube.com/vi/jRWgjemHsig/0.jpg" width="420" height="315"/></a>
  </td></tr>
</table>

## Solving PDEs

<table>
  <caption align="top">
    <p>Isogeometric Analysis on a 2D turbline blade.</p>
    From M.Sc. thesis "Isogeometric Analysis for Compressible Flows with Application in Turbomachinery" <a href="http://repository.tudelft.nl/view/ir/uuid%3A0570c58a-4366-4fee-8ceb-73808529fd2d">Jaeschke, A.M.</a>, TU Delft
  </caption>
  <tr align=center><td>
    <a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/turbine_blade.jpg">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/turbine_blade.jpg" width="480px"/>
    </a>
  </td></tr>
</table>

***

<table>
  <caption align="top">
    <p>A G-shaped volume domain. We solve a diffusion problem with adaptively refined THB-splines.</p>
    <p>The color corresponds to the value of the solution of the problem. Four levels of adaptive refinement are used here.</p>
    <p>The refinement is driven by a residual error estimator and is concentrated to the regions of activity of the solution.</p>
    The parametric element mesh with elements are colored according to the hierarchical level of refinement. Giannelli et al. 
    <a href="http://gs.jku.at/pubs/NFNreport30.pdf">tech. report</a>
  </caption>
  <tr align=center>
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/gshaped_phys.png">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/gshaped_phys.png" width="360px"/></a></td>
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/gshaped_elements.png">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/gshaped_elements.png" width="360px"/></a></td>
  </tr>
</table>

***

<table>
  <caption align="top">
    <p>Mesh grading for isogeometric analysis <a href="http://www.sciencedirect.com/science/article/pii/S0898122115001066">Langer et al.</a></p>
    <p>Isogeometric solution with an interior point singularity</p>
  </caption>
  <tr align=center>
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/CubeIntSing.jpg">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/CubeIntSing.jpg" height=240px/></a></td>
  </tr>
</table>

<table>
  <caption align="top">
    <p>3D Heart-shaped domain with a singularity on curved boundaries</p>
  </caption>
  <tr align=center>
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/heart_graded.jpg">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/heart_graded.jpg" height=240px/></a></td>
  </tr>
</table>

***

<table>
  <caption align="top">
    <p>Solution of a heat equation on jigsaw puzzle with zero source function and fixed boundary conditions</p>
    <a href="http://www.sciencedirect.com/science/article/pii/S0167839615000370">Falini et al.</a>, 
    <a href="http://www.gs.jku.at/pubs/domainParameterization.pdf">tech. report</a>.
  </caption>
  <tr align=center>
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/puzzle0.jpg">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/puzzle0.jpg" height=240px/></a></td> 
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/puzzle1.jpg">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/puzzle1.jpg" height=240px/></a></td> 
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/puzzle2.jpg">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/puzzle2.jpg" height=240px/></a></td>
  </tr>
</table>

***

<table>
  <caption align="top">
    <p>We solve the Poisson Equation on a triangle domain with three patches in the new basis of multipatch B-splines with enhanced smoothness (MPBES).</p>
    <p>The first picture shows the domain and the exact solution, the second picture compares the derivative of the numerical solutions that are achieved
       using C^0^ multipatch (on the left) and the new MPBES (on the right).
       <a href="http://www.ag.jku.at/pubs/2015bjm.pdf">Buchegger et al.</a></p>
  </caption>
  <tr align=center>
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/TrianglePatchesAndSolution.png">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/TrianglePatchesAndSolution.png" height=240px/></a></td>
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/TriangleMesh.png">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/TriangleMesh.png" height=240px/></a></td>
  </tr>
</table>

<table>
  <caption align="top">

Poisson Equation solving on a tunnel-shaped domain with ten patches with MPBES using adaptive refinement.

The first picture shows the domain and the exact solution, the second picture shows the mesh after seven adaptive refinement steps.
<a href="http://www.ag.jku.at/pubs/2015bjm.pdf Buchegger et al.</a>
  </caption>
  <tr align=center>
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/TunnelPatchesAndSolution.png">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/TunnelPatchesAndSolution.png" height=240px/></a></td>
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/TunnelMesh.png">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/TunnelMesh.png" height=240px/></a></td>
  </tr>
</table>

<table>
  <caption align="top">
    <p>Vector field visualization using line integral convolution. First two images show a scalar field in addition, the last two fields show results of a linear elasticity equation. 
       Accessible in class gsRender for 3D NURBS and 3D B-Splines.</p>
       http://motor-project.eu
  </caption>
  <tr align=center>
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/lic-collage.jpg">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/lic-collage.jpg" height=500px/></a></td>
  </tr>
  <caption align="bottom">
    Lohfink, Garth – TU Kaiserslautern – http://vis.uni-kl.de
  </caption>
</table>

***

<table>
  <caption align="top">
    <p>Surface visualization. Pictures on the right show different modi: All outer surfaces, UV-surface, UW-surface, VW-surface.
       Accessible in class gsRender for 3D NURBS and 3D B-Splines.</p>
       http://motor-project.eu
  </caption>
  <tr align=center>
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/solid-collage.jpg">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/solid-collage.jpg" height=500px/></a></td>
  </tr>
    <caption align="bottom">
      Lohfink, Garth – TU Kaiserslautern – http://vis.uni-kl.de
  </caption>
</table>

***

<table>
  <caption align="top">
    <p>Glyph based visualization of scalar fields (color, shape) and vector fields (rotation).
       Accessible in class gsRender for 3D NURBS and 3D B-Splines.</p>
       http://motor-project.eu
  </caption>
  <tr align=center>
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/superquadrics-collage.jpg">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/superquadrics-collage.jpg" height=500px/></a></td>
  </tr>
    <caption align="bottom">
      Lohfink, Garth – TU Kaiserslautern – http://vis.uni-kl.de
  </caption>
</table>

<table>
  <caption align="top">
    <p>Volume visualization using opacity. Top left image shows the result of a simple heat equation on a cube, remaining images show the possibility to isolate areas of a chosen range of scalar values by changing the transfer function.
       Accessible in class gsRender for 3D NURBS and 3D B-Splines.</p>
       http://motor-project.eu
  </caption>
  <tr align=center>
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/volume-collage.jpg">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/volume-collage.jpg" height=500px/></a></td>
  </tr>
    <caption align="bottom">
      Lohfink, Garth – TU Kaiserslautern – http://vis.uni-kl.de
  </caption>
</table>

<table>
  <caption align="top">
    <p>We solve the Stokes Equation on a Flow-Passage domain utilizing isogeometric Taylor Hood elements of hierarchical MPBES.</p>
    <p>The first picture shows the pressure field of the numeric solution, the second picture shows the magnitude of the velocity, the third picture visualizes the streamlines and
       the last picture shows the mesh after six levels of adaptive refinement. (Florian Buchegger, Dissertation)</p>
  </caption>
  <tr align=center>
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/FlowPassage-Pressure.png">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/FlowPassage-Pressure.png" height=300px/></a></td>
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/FlowPassage-Velocity.png">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/FlowPassage-Velocity.png" height=300px/></a></td>
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/FlowPassage-Streamlines.png">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/FlowPassage-Streamlines.png" height=300px/></a></td>
    <td><a href="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/FlowPassage-Mesh.png">
      <img src="https://ricamsvn.ricam.oeaw.ac.at/trac/gismo/raw-attachment/wiki/public/Gallery/FlowPassage-Mesh.png" height=300px/></a></td>
  </tr>
</table>
