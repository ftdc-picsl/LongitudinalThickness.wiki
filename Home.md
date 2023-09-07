# Longitudinal Cortical thickness


## ANTs longitudinal cortical thickness

Current approach, script recommended by Nick. Example call:


## ANTsPyNet

[ANTsPyNet function](https://github.com/ANTsX/ANTsPyNet/blob/065358d65bdc938b5db67fddfe63be289ea2c4d9/antspynet/utilities/cortical_thickness.py#L67C5-L67C36). 

Algorithm:

1. Create SST. One can pass a pre-existing SST, or pass an initial template to which all sessions are normalized.

2. Run deep_atropos on SST.

3. Affine registration of session T1w to SST.

4. Use posteriors from (2) as priors for segmentation of each session T1w.

5. Compute thickness using DiReCT.



## Major differences between ANTs and ANTsPyNet pipelines

| Stage | ANTs| ANTsXNet |
| :---         |     :---:      |          ---: |
| SST construction transform | SyN | Rigid |
| Final transform of session to SST   | SyN           | Quick affine |
| Segmentation of SST   | Atropos with priors from group template     | Deep Atropos    |
| Segmentation of session T1w     | In native space (by default)      | In SST space    |
| Transform to group template | SyN | Not computed |
 