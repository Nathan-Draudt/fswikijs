#  Name 
{{{
dtrecon -  convert raw data to diffusion tensor data
}}}
#  Synopsis 
{{{
dtrecon -i [instem] -o [outdir] [<options>]
}}}

#  Positional Arguments 
{{{
None
}}}

#  Required Flagged Arguments 
{{{
-i [instem]

-o [outdir]
  output directory
}}}

#  Optional Flagged Arguments 
{{{
-b [bvalue]
  bvalue in units s/mm^2
  default = auto`

-g [gradientfile]
  text file containing diffusion gradient directions
  default = auto

-mask [m]
  mask background w/ sensitivity parameter <m> where
  m ranges from -1 to 1
  m = 0 is recommended
  m > 0 is more inclusive
  m < 0 is less inclusive

-fastest [dim]
  fastest dimension
  options: auto, averages, directions
  default = auto

-trmax [tracemax]
  mask out voxels with trace > tracemax
  tracemax in units mm^2/s

-n
  use noise regularization
  only valid if number of directions > 7
}}}

#  Outputs 
{{{     
avgdwi  - global average of dwi's
lowb    - volume with no diffusion weighting
dtensor - diffusion tensor
fa      - fractional anisotropy
trace   - diffusion tensor trace
eigval  - three eigenvalues
eigvec1 - eigenvector 1
eigvec2 - eigenvector 2
eigvec3 - eigenvector 3
}}}

#  Example 1 
{{{
dtrecon -i data/f -o maps
}}}

#  Example 2 
{{{
dtrecon -i data/f -o maps -mask 0
}}}
#  See Also 
["raw2tensor"], ["tensor2eig"]

#  Author 
DavidTuch

#  Links 
FreeDiffusion

#  References 
## For example: ["Belliveau1991"]
NameYear

#  Reporting Bugs 
Report bugs to <freediffusion-support@nmr.mgh.harvard.edu>

#  Category 
## For example: CategoryFreeSurferCommandVolumeConversion
CategoryFreeDiffusionCommandReconstruction
