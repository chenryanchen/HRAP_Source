HRAP reviewed standalone MATLAB source (not an App Designer .mlapp)

1. Keep your original HRAP.mlapp unchanged as a backup.
2. Put this HRAP.m in its own folder, separate from HRAP.mlapp.
3. In MATLAB, set Current Folder to this folder.
4. Ensure the HRAP_Source repository (including NOX.m, sim_loop.m,
   mass.m, impulse.m, const_OF.m, shift_OF.m) is on the MATLAB path.
5. Run: clear classes
6. Run: HRAP
7. Load Baseline_HTPB.mat from the app. If prompted for a propellant,
   select HTPB.mat. Both example MAT files are included here.

Fixes include: 
- Configuration loading: Resolves broken absolute propellant file paths and correctly loads saved grain dimensions, injector settings, and units
- Tank dimensions: Corrects checkbox logic so tank diameter remains editable when calculating tank volume from dimensions
- Unit conversions: Fixes incorrect psi-to-psf conversions, the grain length conversion for meters, and missing lbm plotting conversions
- Propellant density: Applies the GUI-entered density and selected units to fuel mass calculations instead of retaining the original propellant density
- Plotting: Corrects Total Motor Mass calculations, outdated axis labels, and unit conversion factors carried over from previous plots
- Simulation validation: Rejects zero or negative timesteps and checks that simulation duration is compatible with the timestep
- Performance calculations: Corrects burn time determination for intermittent thrust and excludes non-burning periods from average thrust calculations
- Data exports: Fixes the RSE specific impulse mass conversion, burn duration reporting, and CSV regression rate conversion to mm/s
- File handling: Allows users to locate missing propellant files instead of relying on saved paths from another computer
- Error handling: Adds checks for invalid simulation inputs, missing propellant data, and canceled file selection dialogs

