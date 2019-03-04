This page provides explanations about the structure of the `peakdet_inter` back end. (Work in progress.)

* The main script, `peakdet_inter`, calls the function `FO`.

* In turn, `FO` calls the following functions: 

   * `CRO` to find crossings with the threshold on the derivative of the electroglottographic signal

   * `AMPOS` to detect the amplitude and position of all the peaks in the portion of signal

      * In turn, `AMPOS` calls `peakshape`. **This is a key component of the back-end**. Analysis of peak shape is performed inside this function, using the first and second derivatives of the electroglottographic signal. Closing peaks are detected from the second derivative of the signal, then compared on the basis of their characteristics on the first and second derivatives.

   * `detectmult` to detect double / multiple closing peaks

   * `simp` to select one peak for calculation of f0


