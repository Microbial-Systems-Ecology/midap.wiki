These are high-quality datasets that serve as a reference for software testing.

The datasets are available here: https://www.dropbox.com/sh/jbgvb35h816u0wj/AAAmWF06FQB0jO-39bASvOTBa?dl=0

<html>
<body>
<!--StartFragment-->

ID | Description | Microfluidics | Phase/Fluorescence | Provider | Frame rate | Comment
-- | -- | -- | -- | -- | -- | --
Ref01 | E. coli | Mother machine | Phase only | Stephanie / Daan | 8 min | 2 positions
Ref02 | E. coli auxotrophs | Family machine | PH, GFP, RFP | Alma | 10 min | Two auxotrophic E coli strains in chambers of 60x60 um, with 160x magnification (1 pixel = 0.041 um). Published in: Dal Co et al, Nat Eco Evo 2020.Datasets by Alma described here: description_of_data.docx
Ref03 | E. coli | Family machine | PH only? | Alma / Simon | 1.45 min | E coli strain growing in microfluidic chambers of 60x40 um, images are taken every 1.45 min, with 100x magnification (1 pixel = 0.066 um). This fast imaging was used to track cells and measure growth rate. Published in: Dal Co et al, Phil Transaction B, 2019.
Ref04 | E. coli auxotrophs ( ?) | Family machine | PH, GFP, RFP | Alma / Simon | 6 min | E coli strain growing in microfluidic chambers of 60x40 um, images are taken every 6 min, with 100x magnification (1 pixel = 0.066 um). Published in: Dal Co et al, Phil Transaction B, 2019.
Ref05 | E. coli auxotrophs | Family machine | PH, GFP, mCherry | Gabri | 10 min | Dmet Dilv post-switch
Ref06 | E. coli auxotrophs | Family machine | PH only | Gabri | 1 min | Dmet Dilv pre-switch, 2 positions
Ref07 | E. coli MG1655 (TB204) | Family machine | PH, GFP | Glen | 5 min | For benchmarking of segmentation and tracking
Ref08 | Caulobacter crescentus | Family machine | PH, TxRed | Vanessa | 7 min | C. crescentus CB15 dflgH Mutant. Grows very densely and often close to the chamber entry since it cannot swim.
Ref09 | Pseudomonas aeruginosa | Family machine | PH, RFP | Simon | 7.5 min | 60X high NA objective
Ref10 | Vibrio cyclitrophicus ZF270 and Vibrio ordalii FS144 | Family machine | PH, GFP, TxRed | Glen | 5 min | ZF270-GFP; FS144-mKate2 (TxRed)
Ref11 | Vibrio cyclotrophicus ZF270 | Family machine | PH, GFP | Glen | 5 min | For benchmarking of segmentation and tracking
Ref12 | Bacillus subtilis | Family machine | PH only | Jordi | 1 min | Currently only mp4 file - ask Jordi for tiff stack
Ref13 | E. coli MG1655 (TB204) and L. plantarum WCFS1 | Family machine | PH, GFP | Gatwa | 5 min | E. coli with GFP, no fluorescence for L. plantarumNote that E. coli has quite different morphology and fluorescence intensity depending on its proximity to L. plantarum.
  |   |   |   |   |   |  
  |   |   |   |   |   |  
Refxx | Bacteroides thetaiotaomicron | Family machine |   | Glen (collab with Persat's lab) |   | NOT YET AVAILABLE
Refxx | E. coli auxotrophs with phage-induced lysis | Family machine |   | Emanuele? |   | NOT YET AVAILABLE
Refxx | E. coli with dynamic fluorescent marker (e.g. to track gene expression) | Family machine |   | Emanuele? |   | NOT YET AVAILABLE

<!--EndFragment-->
</body>
</html>

### Instructions for dataset providers

If you would like to contribute a reference dataset, please get in touch with Glen, Astrid, or Olga. We may then ask you to upload the data and provide information as indicated below.

<ol>
  <li>Update the details in the table if necessary.</li>
  <li>Upload the data into the Dropbox folder indicated above.</li>
  <li>Upload data for 1 position only, with imaging over at least a couple of hours.</li>
  <li>Imaging parameters:
    <ol>
      <li><p>Time-lapse images with at least 50 frames</p></li>
      <li><p>Mother or family machines</p></li>
      <li><p>At least 100x magnification</p></li>
      <li><p>Cells are sharp, high contrast with the background, no blur between frames</p></li>
      <li><p>Imaged with PH or PH and one or two fluorescence channels</p></li>
    </ol>
  </li>
  <li>Format:
    <ol>
      <li>.vsi or .tif files</li>
    </ol>
  </li>
  <li>File names:
    <ol>
      <li>PH only
        <ol>
          <li>Firstname_minutes-between-frames_organism_posX_PH.tif</li>
          <li>Example: Glen_5mins_Vcholerae_pos10_PH.tif</li>
        </ol>
      </li>
  <li>PH + fluorescence
    <ol>
      <li>Firstname_minutes-between-frames_organism_posX_PH.tif</li>
      <li>Firstname_minutes-between-frames_organism_posX_GFP.tif</li>
      <li>Firstname_minutes-between-frames_organism_posX_RFP.tif</li>
    </ol>
  </li>
</ol>