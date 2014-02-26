## v3.4.2

* Full OSX-10.8 and OSX-10.9 support
* Auto-saving added
* Move image to another project now supported on right-click, useful in case of two crystal conformations
* New bug tracker and developer wiki
* TTF correction script added for images with a higher tilt then a given value
* Internal version control system switched to git
* `ttfcorfitst` removed from _Unbend2_, as we do not recommend this option at all
* 2dx_automator added
* Automated drift-correction GUI added 
* Single Particle Processing scripts added, but not ready to use so far
* Difference-map functions added
* Command line merger 
* **[bug]** Beam-tilt refinement now working
* **[bug]** Maximal index in CCP4-script changed in order to achieve high resolution (better than 6A)
* Latest version of CTFFIND3 integrated (incl. OMP)
* Refine switch now also refines the tilt-geometry
* **[bug]** Resolution plot fixed
* **[bug]** Error on PLTILTK fixed
* **[bug]** Big in astigmatic handling of CTF fixed
* File initialization improved
* **[bug]** Synchronization for .raw.mrc files fixed
* **[bug]** Reference origin resetting works now
* Parameters are reset for a new image now
* Optimal image import for K2 Summit data
* Selection of multiple images with right-click now possible
* Possibility to generate non-CTF-corrected map
* Removed re-unbending from the standard script list
* Added options for tilt-angle range statistics
* Included fomstat in 2dx_merge_merge again
* Masking both lattices at the same time now possible
* **[bug]** Issue with symmetry p4 in hklsym fixed
* FDF translator added
* Better sync with backup script
* NANs removed from hklsym4-output
* mtzdunp now displays all reflections
* Non-scroll QComboBox added
* refine Defocus now uses only spots up to IQ-4
* FOM calculation for symmetry-constraint lattice lines implemented into 2dx_latlinek.for
* Lattice line in color now
* Tiff translator added
* Better spot scan masking functionally 
* Support for TVIPS-headers
* Origtilt output extended
* 2dx_hklsym3 removed
* **[bug]** Contour plot in p2 now working
* Amplitude scaling added
* Quality evaluation added (2D and 3D)
* Longer image names now supported
* MergeIQMAX added
* **[bug]** Unsigned/singed integer issue finally fixed
* **[bug]** TLTPLOT now used correctly
* Second lattice determination
* Shortcuts to image/merge directory added in 2dx_image/2dx_merge
* Shortcut to logbrowser added
* Updated change_dylib.sh
* More stable Linux support 
* SBGrid integration
* Full build-process done in cmake now
* Compilation optimized
* SCALIMAMP3d added
* Final map exported also as .tif
* Sub-volume generation of final map
* Use of cpack for Linux package generation
* Improved trash functionality
