# Local preprocessing execution

## GUI contract

Inspection reports `workflow.executor.nextStage` and
`workflow.executor.eligible`. Keep the primary control disabled unless the next
stage is `pending`. Starting it requires changing the configuration to
`mode: preprocess` and `approved: true`; one invocation runs at most one stage.
The same control advances raw correction, shared preprocessing, optional PSC,
and final SBCI in order.

## Work tree and provenance

`<pipeline>/workflow/preprocessing_executor.py` copies `anat/`, `dwi/`, `func/`, `fmri/`,
and any partial `dwi_pipeline/` into:

```text
<run-output>/files/preprocessing_work/<subject>/
```

It hashes every copied source file into `source_provenance.json`. Reusing the
same output directory after any source change is rejected. Commands receive
only work-tree paths as writable outputs. Never replace the copy with writable
symlinks or hard links to patient inputs.

An exclusive `.execution.lock` prevents concurrent stage writers. Do not add a
force-unlock GUI action; stale locks require inspection of the owning process.
A job that is cancelled or reaches its time limit removes its lock as it stops
(SIGTERM); one killed outright cannot, and the next run stops with "Another
preprocessing execution owns …", naming the lock's pid, host and Slurm job.
Check that job with `squeue -j <job>`; only when it is gone, tell the user and
delete the lock with their yes.

## Stage markers

Write `state/<stage>.json` atomically only after all commands exit successfully,
the source fingerprint remains unchanged, and the stage-specific output
validator passes. A zero exit code alone is never completion.

On resume the planner treats a stage whose output files exist as finished and
skips it, and the corrected route's copies carry the correction's file names. The
marker's fingerprint is checked only for the stage about to run, and it holds the
stage's command line, not the profile, which the lab scripts read through the
environment. So each marker also records the stage's correction route
(`distortionCorrectedInput`) and the profile settings and parameters it used
(`settings`), and at start-up these are compared with the current settings for
every finished stage: a difference stops the run with a `stale_stage` issue
(SKILL.md, ground rule 5). Markers written before release 20261204b have no
`settings`; for them only the route is compared. The job script plans a used folder again
before its first call, so the check also runs when preprocessing had finished, and the
`--inspect` preflight reads the folder's markers (`--state-from`).

Each marker also records the work tree as the stage left it (`workTree`).
`workflow.restart_from` uses it to set aside what the stage it names and every later stage
wrote, in `files/restart-<time>/` with a `restart.json`, moving the markers last. It
refuses when a later stage changed a file an earlier one left, or when the stages ran under
an earlier release, unless it restarts from the first stage that ran.

Raw DWI correction derives phase encoding and readout time from the subject's
BIDS JSON, uses the image's Synb0-DISCO and the selected FreeSurfer license, then
runs CPU FSL `topup` and `eddy`. No cohort default or uncorrected fallback is
allowed. Raw fMRI correction reuses the validated DWI field map and requires
subject-specific effective echo spacing.

`prepare_data` uses MRtrix3 plus the Python 3 scilpy adapter. Registration,
FreeSurfer, fODF, FSFast, and optional PSC execute only the exact allowlisted
script name from the pipeline's `preprocessing/` folder (or from
`reference_scripts_dir` when one is set), with `SBCI_CONFIG` set to the selected
non-empty `preprocessing_config`, the dataset profile.
All script working directories are constrained to the copied subject tree.

The final `sbci` stage uses the image's SBCI Python (`SBCI_CORE_PY`), the scripts in
`<pipeline>/pipeline/`, and the existing SC/FC matrix validators. `workflow.run_psc` remains false by default because
PSC is an optional companion branch rather than an SBCI prerequisite.

## Stage order

1. `dwi_correction`
2. `fmri_correction`
3. `prepare_data`
4. `t1_dwi_registration`
5. `freesurfer`
6. `fodf_tissue`
7. `fsfast`
8. `psc` when explicitly selected
9. `sbci`
