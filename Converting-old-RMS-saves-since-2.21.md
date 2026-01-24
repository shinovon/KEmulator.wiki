In original KEmulator and nnmod versions before 2.14, RMS records were stored separately for each devices, naming their dir something like `NokiaSERIES60_240x320`.

To use these saves in nnmod, each `.<record_name>` have to be moved to `rms/legacy` directory.
<br>
They will be automatically converted as application will try to access them.