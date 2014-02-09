## Processing parameter mechanism in 2dx

## Definition of processing parameters

`# LABEL: Upper Resolution Limit (RESMAX)`

`# LEGEND: The upper limitation in resolution, in Angstroem. This one should be high resolution (e.g. 4.0 A), while the other RESMIN should be the lower resolution cutoff (e.g. 200A).`

`# EXAMPLE: RESMAX = "4.0"`

`# HELP: http://2dx.org/documentation/2dx-software/parameters/Resolution`

`# TYPE: Float "MIN=0.1;MAX=10000000.0;DEFAULT=16.0"`

`# LOCKED: NO`

`# INHERITABLE_UPON_INIT: YES`

`# SYNC_WITH_UPPER_LEVEL: NO`

`# ISWRONG: YES`

`set RESMAX = "4.0"`

## Usage of parameters in scripts