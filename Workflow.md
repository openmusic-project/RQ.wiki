Download a simple example patch [here](../raw/master/docs/patches/patch-exemple-quant-system.omp) 

<img src="../raw/master/docs/images/screenshot-example-patch.png">

### Load a CHORD-SEQ

Just connect the first output (_self_) of the chord-seq you want to quantify to the _chord-seq_ input of the RQ box, then evaluate it (unlock/_b_ the box beforehand if necesssary). 

<img src="../raw/master/docs/images/monophonic.png" aligh="right">

The input chord-seq should be monophonic. That means that the chords and notes inside the chord-seq should not overlap (if they do, the algorithm will remove the overlap). But the system will perform correctly when the chord-seq contains chord objects that contain more than one note. If the notes inside a chord are not all of same duration, the algorithm will consider the chord's duration to be the duration of the longest note. 

