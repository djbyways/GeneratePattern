# GeneratePattern
Generates Mie scattering patterns :-)
32-bit MATLAB version originally coded by Mikhail Katliar @ Institute of Physics, Polish Academy of Sciences, in 2005

About 2010-2011 the helper files were rewritten to Matlab .mex running on CPU by Szymon Migacz, and ~2017 it was further rewritten for GPU by Tomasz Jakubczyk, but it is contained in the mrfin_gtx680 project - not stored here. All the work was performed as student practice at IPPAS.

For Mie theory, see e.g.:

@Book{Bohren,
  author =   {Bohren, C.F. and Huffman, D.R.},
  title =    {Absorption and Scattering of Light by Small Particles},
  publisher =    {Wiley},
  year =     {1998},
  address = {New York}
}

The most up-to-date Calculate_m.m can be found at DOI 10.5281/zenodo.18619097

Original C. Mätzler code from July 2002 can be found, e.g., at
https://github.com/clegett/mie/tree/master/matlab
