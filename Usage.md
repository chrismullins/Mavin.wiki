Below is a labeled screenshot of the MAVIN application, for reference.  In this window, a Recruitment Curve analysis has been performed

![](https://2a00baa4-a-62cb3a1a-s-sites.googlegroups.com/site/thehanlonlab/mavin/MEPViewer-interface-labeled-large-300.jpg?attachauth=ANoY7cqi2-9ljTxRIHd59Xh361YW1Pip_AgtbxiKrX9MkoeN-51Xy9OsAUYhZib7-B7AD1cHuePzszqhFqP-R9KSzGaY62hoMwjqNN6gwrIaLwvHkG8AzGLZ-9yb3mQQ95VciIXOXPUJ2bU7jYK76eE2GCrPD29LhTn-5cTwPtazhTHoYpyuXRByxdY9s6_q1cD2oSAfRZlySLmptJbB7zIbpj0zHoeu4MD6agVasrWfdu-YMchl-2OkOkGx9r2OBvYMM0ieIm-B&attredirects=0)

### Loading Files
***

Spike2 acquisition runs generally save out the EMG signal data in a file ending in `.smr`.  To load one of these files into MAVIN for analysis, click on the top "File" menu and click "Load", or simply use the keyboard shortcut `Ctrl+O`.  This will open up a dialog, where you can browse your filesystem and select a datafile.

If the file was loaded successfully, you should see the signal in the viewer.  If you don't, try re-centering the viewer by clicking the small 'A' in the lower-left corner of the viewer portion of the UI.  It should line up with the Y-axis of the current plot.


### Analyzing Signal
***

Now that you have a signal successfully loaded in, it's time to analyze it.  Each analysis is applied to the signal based on the values of the parameters in the left side of the UI.  Since runs will differ from patient to patient, the parameters should be adjusted until the annotations added to the signal match what you judge to be correct.  You may wish to record these parameters for each signal analyzed, so that the analysis can be reproduced later on.  The following sections will outline each parameter for each analysis mode.  The workflow is: 
 1. Load a file
 2. Select Analysis mode
 3. Annotate
 4. Inspect the annotations, and if they're good then skip to 6 -Save Results
 5. Adjust parameters and return to 3 - Annotate
 6. Save results to CSV (or simply copy+paste from the text console in the lower left corner)


**Basic MEP / Paired Associative Stimulus (PAS)**