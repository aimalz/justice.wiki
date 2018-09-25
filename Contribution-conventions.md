Never commit directly to master.

Short-lived branches. Delete when merged.

If feel like you should add a test, but aren't sure what your test should do, check that the shapes of input/output numpy arrays make sense. 

When adding or changing a function, add a docstring or type annotation that demonstrates or describes the expected types and shapes.

Prefer importing modules to specific classes/functions. So:

`from justice import lightcurve`

to 

`from justice.lightcurve import SNDatasetLC`