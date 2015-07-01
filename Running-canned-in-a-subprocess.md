Running canned in a subprocess can cause problems. See [this issue](https://github.com/sideshowcoder/canned/issues/47). If you run into this in python you can try as [suggested in a comment](https://github.com/sideshowcoder/canned/issues/47#issuecomment-117362373) 

In case people are still running into this, here's how I solved it. Basically, if I didn't set a `STDIN/STDOUT/STDERR` for the `Popen` call, it seemed to work.
```
Startup.POPEN_CANNED = subprocess.Popen(['canned -p 3000 %s' % props.mockBase], shell=True, preexec_fn=os.setsid)
```
The `POPEN_CANNED` variable is just a static class variable to the returned Popen so that I can shutdown canned later with:
```
Startup.POPEN_CANNED.terminate()
Startup.POPEN_CANNED.wait()
```
Hope that helps.
