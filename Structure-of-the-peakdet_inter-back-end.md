This page provides explanations about the structure of the `peakdet_inter` back end. (Work in progress.)

The main script, `peakdet_inter`, calls the function `FO`.

In turn, `FO` calls the following functions: 

* `CRO` to find crossings with the threshold on the derivative of the electroglottographic signal

* `AMPOS` to detect the amplitude and position of all the peaks in the portion of signal

* `detectmult` to detect double / multiple closing peaks

* `simp` to select one peak for calculation of f0


