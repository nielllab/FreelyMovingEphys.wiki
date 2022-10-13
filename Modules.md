Any command that starts with the module name (`fmEphys`) does not need to run this from the locally cloned repository. If it is run in the `ephys1` environment, it can be run from any path.

## Analyze a full recording

```python -m fmEphys.pipeline -c /path/to/your/cfg.yml```

## Split recordings
Recordings of different stimuli, after being merged in sequence by Matlab ephys preprocessing, are split back into individual recordings.

```python -m fmEphys.splitrec -f /path/to/file.mat```

If you leave off the argument and only run `python -m fmEphys.splitrec` a dialog box will open.

## Preliminary receptive field mapping

If spike sorting is already done (dialog box will open):

```python -m fmEphys.prelimRF_sort```

If spike sorting isn't done, use LFP:

```python -m fmEphys.prelimRF_raw --wn_dir /path/to/hf1_wn --probe DB_P128-6```

Or `python -m fmEphys.prelimRF_raw` to open a dialog box.