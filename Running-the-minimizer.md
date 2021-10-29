To run the minimizer, go to `DESCBiasChallenge/likelihood` and do 

`PT_model = <your favorite PT model (in EuPT, 3EuPT, 3EuPT_bk2, 3EuPT_b3nl, LPT, 3LPT, 3LPT_bk2, 3LPT_b3nl, BACCO, 3BACCO_bk2)>`

`bin = <name of bin combination>`

`input = <name of input sample, e.g. red_abacus>`

`kmax_arr = (0.05 0.1 0.15 0.2 0.25 0.3 0.35 0.4)`

`kmax_tag = ("0p05" "0p1" "0p15" "0p2" "0p25" "0p3" "0p35" "0p4")`


`python kmax_test/kmax_test.py --path2defaultconfig kmax_test/kmax_abacus.yml --path2data /path/to/abacus_red_abacus.fits `
`--path2output /path/to/cobaya_out/${input}_bin=${bin}_PT=${PT_model}_param=s8-Oc_kmax=${kmax_tag[$((SLURM_ARRAY_TASK_ID))]}/${input}_bin=${bin}_PT=${PT_model}_param=s8-Oc_kmax=${kmax_tag[$((SLURM_ARRAY_TASK_ID))]} `
`--bias_model ${PT_model} --k_max ${kmax_arr[$((SLURM_ARRAY_TASK_ID))]} --fit_params Omega_c sigma8 cllike_cl6_b1 cllike_cl6_b1p `
                `cllike_cl6_b2 cllike_cl6_bs --bins cl6 sh5 --probes cl6 sh5 sh5 sh5`

If you would like to add new bias models, you might need to adapt the code after `# Set model` and `# Set bias parameter types used in each model`.