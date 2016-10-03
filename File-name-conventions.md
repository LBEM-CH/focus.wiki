Data collection on Titan Krios, run by SerialEM.
Raw movies are called
File names           ;    Variable names          ;    Type
<oriname>.tif        ; imagename_original  (path) ;  TIFF, LZV compressed, 3838x3710x80
Gainreference.dm4    ; gainref_original    (path) ;   DM4 file, 3838x3710x1
Countdefects.txt     ; defects_original    (path) ; ASCII list of defect pixels (?)

Copied into 2dx as
<oriname>.mrcs              ;   import_rawstack                    ;   MRC, 3838x3710x80
Gainreference.dm4           ;   import_gainref                     ;   DM4 file, 3838x3710x1

unpack script.  
<oriname>_raw.mrcs          ;   raw_gaincorrectedstack             ;   MRC, 3838x3710x80
<oriname>_raw.mrc           ;   raw_gaincorrectedstack_2D          ;   MRC, 3838x3710x1
<oriname>_raw_fft.mrc       ;   raw_gaincorrectedstack_2D_fft      ;   MRC, 3838x3710x1

drift correction script.  
<oriname>_aligned.mrcs      ;    movie_stackname                   ;   MRC, 3838x3710x80
<oriname>_aligned.mrc       ;    movie_stackname_2D                ;   MRC, 3838x3710x1
<oriname>_aligned_fft.mrc   ;    movie_stackname_2D_fft            ;   MRC, 3838x3710x1

2dx intialize files script.  
<oriname>_aligned.mrcs      ;    movie_stackname                   ;   MRC, 3838x3710x80
<oriname>_aligned.mrc       ;    movie_stackname_2D                ;   MRC, 3838x3710x1
<oriname>_2dx.mrc           ;    nonmaskimagename                  ;   MRC, 3840x3840x1 (square)
m<oriname>_2dx.mrc          ;    imagename                         ;   MRC, 3840x3840x1 (square)

