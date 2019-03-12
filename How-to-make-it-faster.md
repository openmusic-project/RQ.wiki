Hints to optimize the process
 
   * **Use a smaller schema** (see **Quantification parameters**). Try to remove from the schema any kind of subdivision you already know you don't want.
   * **Use a smaller tempo range**, or specify a tempo. That makes the tempo estimation step easier and saves a lot of computation.
   * **Use the option "Segments = beats"** to skip the tempo estimation step.
   * **Segment into smaller segments**. The longer the segments are, the more possible tempo values there will be. By cutting into smaller segments, you can limit the number of possible tempi and thus the computation time.

   * **Select a segment and press Q** to re-run the algorithm on this segment only. This is useful when you have changed the parameters on one segment only and you don't want to recompute all the segments.

**Do not compute less solutions**. What requires the most calculations is computing the best solution. Once it is computed, getting more solutions is much faster. For instance, it should take about the same time to compute 3 solutions instead of 10.