**Geometry + Simulation Modules** (in short, gismo) is a software
framework which aims at providing a unified development framework
for isogeometric analysis, developed mainly in Linz, Austria.

The development of the **G+Smo** library
was initiated in the summer of 2012, along with the
kick-off meeting of the homonym Austrian National Research Network
"Geometry + Simulation". The initial design and implementation of
the library was envisaged by the library Coordinator.

**G+Smo** is an object-oriented, templated C++ library, that
implements a generic concept for IgA, based on abstract classes
for geometry map, discretization basis, assemblers, solvers
etc. It makes use of object polymorphism and inheritance
techniques in order to support a variety of different
discretization bases, namely B-spline, Bernstein, NURBS bases,
hierarchical and truncated hierarchical B-spline bases of
arbitrary polynomial order.

The main features of **G+Smo** include:
* Dimension independent code through template meta-programming.
* Tensor-product B-spline bases of arbitrary dimension and polynomial degree.
* Hierarchical and truncated hierarchical B-splines of arbitrary dimension and polynomial degree.


## Philosophy

The design and software development philosophy of **G+Smo** was triggered by the observation that simply augmenting existing libraries for geometric design or numerical analysis will not succeed, since the implementation of isogeometric methods requires a fundamentally new approach to unlock the full set of benefits of the isogeometric paradigm.

The goal of **G+Smo** is to realize the seamless integration of Finite
Element Analysis (FEA) and Computer-aided design (CAD) with
open-source code from and to the isogeometric analysis community.

Three general guidelines have been set for the development
process. Firstly, we promote both efficiency and ease of use;
secondly, we ensure code quality and cross-platform compatibility
and, thirdly, we always explore new strategies better suited for
isogeometric analysis before adopting FEA practices.

## People [this list is outdated]

**G+Smo** is jointly developed by several contributors at the Johannes Kepler University, and at the RICAM Institute of the Austrian Academy of Sciences. Moreover, contributions have been made by developers from third-party institutions.

* **Coordinator and maintainer**: Angelos Mantzaflaris

<table align="left" border="0">
    <tr>
      <td valign="top"> <!-- TODO: This tag gets border from CSS -->
            <strong>Developers</strong>
              <br>Andrea Bressan
              <br>Florian Buchegger
              <br>Antonella Falini
              <br>Michael Haberleitner
              <br>Christoph Hofer
              <br><a class="ext-link" href="http://www.numa.uni-linz.ac.at/~chofreither/"><span class="icon">&#x200B;</span>Clemens Hofreither</a>
              <br>Mario Kapl
              <br><a class="ext-link" href="https://www.dk-compmath.jku.at/people/gkiss/index_html"><span class="icon">&#x200B;</span>Gabor Kiss</a>
              <br>Stefan Kleiss
              <br><a class="ext-link" href="http://www.angelos-m.info"><span class="icon">&#x200B;</span>Angelos Mantzaflaris</a>
              <br><a class="ext-link" href="https://people.ricam.oeaw.ac.at/s.matculevich"><span class="icon">&#x200B;</span>Svetlana Matculevich</a>
              <br><a class="ext-link" href="http://www.moorestephen.weebly.com"><span class="icon">&#x200B;</span>Stephen Moore</a>
               <br><a class="ext-link" href="http://www.ag.jku.at/~mokris/"><span class="icon">&#x200B;</span>Dominik Mokris</a>
               <br><a class="ext-link" href="http://www.numa.uni-linz.ac.at/~rafetseder/index.en.shtml"><span class="icon">&#x200B;</span>Katharina Rafetseder</a>
              <br>Felix Scholz
              <br><a class="ext-link" href="http://www.numa.uni-linz.ac.at/~jarle/"><span class="icon">&#x200B;</span>Jarle Sogn</a>
              <br>Jaka Speh
              <br><a class="ext-link" href="http://www.numa.uni-linz.ac.at/~stefant/personal/"><span class="icon">&#x200B;</span>Stefan Takacs</a>
              <br>J&#xFC;rgen Vogl
              <br>Harald Weiner
              <br>Rainer Schneckenleitner
              <br>Pascal Weinmüller
      </td>
      <td valign="top">
            <strong>Scientific board</strong>
            <br><a class="ext-link" href="http://www.ag.jku.at/jue_bio_en.htm"><span class="icon">&#x200B;</span>Bert Juettler</a>
            <br><a class="ext-link" href="http://www.numa.uni-linz.ac.at/~ulanger"><span class="icon">&#x200B;</span>Ulrich Langer</a>
            <br><a class="ext-link" href="http://www.numa.uni-linz.ac.at/~zulehner"><span class="icon">&#x200B;</span>Walter Zulehner</a>
      </td>
      <td valign="top">
            <strong>External contributors</strong>
            <br><a class="ext-link" href="http://www.mathematik.uni-kl.de/en/das/members/msc-anmol-goyal/"><span class="icon">&#x200B;</span>Anmol Goyal</a> (TU. Kaiserslautern)
            <br><a class="ext-link" href="http://www.imp.p.lodz.pl/staff.html"><span class="icon">&#x200B;</span>Andrzej Jaeschke</a> (Lodz University of Technology)
             <br><a class="ext-link" href="http://vis.uni-kl.de/people/lohfink"><span class="icon">&#x200B;</span>Anna-Pia Lohfink</a> (TU. Kaiserslautern)
             <br><a class="ext-link" href="http://ta.twi.tudelft.nl/nw/users/matthias"><span class="icon">&#x200B;</span>Matthias M&#xF6;ller</a> (TU. Delft)
             <br><a class="ext-link" href="http://www.mathematik.uni-kl.de/en/das/members/dipl-math-alexander-shamanskiy"><span class="icon">&#x200B;</span>Alexander Shamanskiy</a> (TU. Kaiserslautern)
             <br><a class="ext-link" href="http://ta.twi.tudelft.nl/nw/users/rtielen"><span class="icon">&#x200B;</span>Roel Tielen</a> (TU. Delft)
             <br><a class="ext-link" href="http://www.mathematik.uni-kl.de/en/das/members/dipl-tech-math-oliver-weeger"><span class="icon">&#x200B;</span>Oliver Weeger</a> (TU. Kaiserslautern)
              <br><a class="ext-link" href="http://xiayang.weebly.com"><span class="icon">&#x200B;</span>Yang Xia</a> (U. Hong Kong)
      </td>
      <td valign="top">
            <strong>Past developers</strong>
            <br><a class="ext-link" href="http://www.dsi.unifi.it/users/giannell/index.html"><span class="icon">&#x200B;</span>Carlotta Giannelli</a> (U. Florence)
            <br><a class="ext-link" href="http://www.ewi.tudelft.nl/en/the-faculty/departments/applied-mathematics/numerical-analysis/people/postdoc/ir-f-khatami/"><span class="icon">&#x200B;</span>Faraz Khatami</a> (TU. Delft) 
            <br>David Mayer
            <br><a class="ext-link" href="http://www.ag.jku.at/~nguyen/"><span class="icon">&#x200B;</span>Manh Dang Nguyen</a> (U. Florida)
            <br><a class="ext-link" href="http://www.ag.jku.at/~pauley/"><span class="icon">&#x200B;</span>Michael Pauley</a>
      </td>
    </tr>
</table>

<!--- TODO: Reformat to look cool
<table class ="" align=left style="border:none;text-align:left;margin:auto;float:none">
  <tr>
    <td style="border:none;text-align:left;vertical-align:top">
    * **Current Developers**:
      - Andrea Bressan
      - Florian Buchegger
      - Antonella Falini
      - Michael Haberleitner
      - Christoph Hofer
      - [http://www.numa.uni-linz.ac.at/~chofreither/ Clemens Hofreither]
      - Mario Kapl
      - [https://www.dk-compmath.jku.at/people/gkiss/index_html Gabor Kiss]
      - Stefan Kleiss
      - [http://www.angelos-m.info Angelos Mantzaflaris]
      - [https://people.ricam.oeaw.ac.at/s.matculevich Svetlana Matculevich]
      - [http://www.moorestephen.weebly.com Stephen Moore]
      - [http://www.ag.jku.at/~mokris/ Dominik Mokris]
      - [http://www.numa.uni-linz.ac.at/~rafetseder/index.en.shtml Katharina Rafetseder]
      - Felix Scholz
      - [http://www.numa.uni-linz.ac.at/~jarle/ Jarle Sogn]
      - Jaka Speh
      - [http://www.numa.uni-linz.ac.at/~stefant/personal/ Stefan Takacs]
      - Jürgen Vogl
      - Harald Weiner
      - Rainer Schneckenleitner
    </td>
    <td style="border:none;text-align:left;vertical-align:top">
    * **Scientific board**:
      - [http://www.ag.jku.at/jue_bio_en.htm Bert Juettler]
      - [http://www.numa.uni-linz.ac.at/~ulanger Ulrich Langer]
      - [http://www.numa.uni-linz.ac.at/~zulehner Walter Zulehner]
    </td>
    <td style="border:none;text-align:left;vertical-align:top">
    * **External contributors**:
      - [http://www.mathematik.uni-kl.de/en/das/members/msc-anmol-goyal/ Anmol Goyal] (TU. Kaiserslautern)
      - [http://www.imp.p.lodz.pl/staff.html Andrzej Jaeschke] (Lodz University of Technology)
      - [http://vis.uni-kl.de/people/lohfink Anna-Pia Lohfink] (TU. Kaiserslautern)
      - [http://ta.twi.tudelft.nl/nw/users/matthias Matthias Möller] (TU. Delft)
      - [http://www.mathematik.uni-kl.de/en/das/members/dipl-math-alexander-shamanskiy Alexander Shamanskiy] (TU. Kaiserslautern)
      - [http://ta.twi.tudelft.nl/nw/users/rtielen Roel Tielen] (TU. Delft)
      - [http://www.mathematik.uni-kl.de/en/das/members/dipl-tech-math-oliver-weeger Oliver Weeger] (TU. Kaiserslautern)
      - [http://xiayang.weebly.com Yang Xia] (U. Hong Kong)
    </td>
    <th style="border:none;text-align:left;vertical-align:top">
    * **Past developers**:
      - [http://www.dsi.unifi.it/users/giannell/index.html Carlotta Giannelli] (U. Florence)
      - [http://www.ewi.tudelft.nl/en/the-faculty/departments/applied-mathematics/numerical-analysis/people/postdoc/ir-f-khatami/ Faraz Khatami] (TU. Delft)
      - David Mayer
      - [http://www.ag.jku.at/~nguyen/ Manh Dang Nguyen] (U. Florida)
      - [http://www.ag.jku.at/~pauley/ Michael Pauley]
    </th>
  </tr>
</table>
-->

## License

The library is licensed under the [Mozilla Public License Version 2.0](https://www.mozilla.org/MPL/2.0).

The MPL is a simple copyleft license. The MPL's "file-level" copyleft is designed to encourage contributors to share their modifications with the library, while still allowing them to combine the library with code under other licenses (open or proprietary) with minimal restrictions.

See [Frequently Asked Questions](https://www.mozilla.org/MPL/2.0/FAQ.html) regarding MPL2.

## Funding

The project is supported primarily by the Austrian National
Research Network [**Geometry + Simulation**][gismo].

It has received contributions from the
[**EXAMPLE**][example] and [**MOTOR**][motor] projects, funded by the
European Union.

[<img src="https://people.ricam.oeaw.ac.at/gismo/wiki/public/Gallery/gs_logo.jpg"      height="120" title="G+S"    >][gismo]
[<img src="https://people.ricam.oeaw.ac.at/gismo/wiki/public/Gallery/example_logo.png" height="120" title="EXAMPLE">][example]
[<img src="https://people.ricam.oeaw.ac.at/gismo/wiki/public/Gallery/motor_logo.jpg"   height="80"  title="MOTOR"  >][motor]

<!-- Refernces -->
[gismo]: http://www.gs.jku.at "G+S"
[example]: http://www.ag.jku.at/example "EXAMPLE"
[motor]: https://cordis.europa.eu/project/id/678727 "MOTOR"
