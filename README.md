# pla15-benchmarks
Files used to benchmark methods against the PLA15 dataset. The original PLA15 dataset includes the reference energies as a plaintext file and a PDB per complex (called 'minimized.pdb' in each subdirectory here). `.xyz` files were obtained from the 'minimized.pdb' file provided. The 'minimized_unique.pdb' files add unique atom identifiers to atoms that are labeled the same while being in the same residue and chain, preventing duplicate atom issues when using OpenMM's PDBFile function.

If you use this, please cite [the original PLA15 paper](https://pubs.acs.org/doi/full/10.1021/acs.jcim.9b01171) from Kristian Kříž and Jan Řezáč.

Peter Skopp supplied the PENNe interaction energies (kcal/mol) in [PLA15/raw_predictions.csv](PLA15/raw_predictions.csv) directly. We used his values without rerunning the PENNe calculations. See the [PENNe preprint](https://arxiv.org/abs/2612.04288).
