Minimum requirements:
- Multicore CPU, 32GB main memory, 128GB swap (SSD)
- Threaded parallel BLAS/LAPACK (on Ubuntu, e.g., openblas-pthread)

Settings for gc() in R 4.6: (on Ubuntu, copy the .Renviron file to your home directory ~) 
- ~/.Renviron
- R_GC_MEM_GROW=0
