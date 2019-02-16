
* a Symja MMA mode [BeakerX Kernel](http://beakerx.com ) can be found in the Maven artifact: [matheclipse-beakerx](https://github.com/axkr/symja_android_library/tree/master/symja_android_library/matheclipse-beakerx)

Installed kernel files:

```
Lib/site-packages/beakerx/kernel/symjamma/kernel.json 
Lib/site-packages/beakerx/kernel/symjamma/lib/antlr4-runtime-4.7.jar
Lib/site-packages/beakerx/kernel/symjamma/lib/apfloat-1.8.3.jar
Lib/site-packages/beakerx/kernel/symjamma/lib/commonmark-0.12.1.jar
Lib/site-packages/beakerx/kernel/symjamma/lib/commons-csv-1.4.jar
Lib/site-packages/beakerx/kernel/symjamma/lib/guava-27.0-android.jar
Lib/site-packages/beakerx/kernel/symjamma/lib/hipparchus-core-1.4.jar
Lib/site-packages/beakerx/kernel/symjamma/lib/hipparchus-fft-1.4.jar
Lib/site-packages/beakerx/kernel/symjamma/lib/hipparchus-fitting-1.4.jar
Lib/site-packages/beakerx/kernel/symjamma/lib/hipparchus-ode-1.4.jar
Lib/site-packages/beakerx/kernel/symjamma/lib/hipparchus-optim-1.4.jar
Lib/site-packages/beakerx/kernel/symjamma/lib/hipparchus-stat-1.4.jar
Lib/site-packages/beakerx/kernel/symjamma/lib/jas-2.6.5961.jar
Lib/site-packages/beakerx/kernel/symjamma/lib/javalin-1.7.0.jar
Lib/site-packages/beakerx/kernel/symjamma/lib/jsr305.jar
Lib/site-packages/beakerx/kernel/symjamma/lib/log4j-api-2.5.jar
Lib/site-packages/beakerx/kernel/symjamma/lib/log4j-core-2.5.jar
Lib/site-packages/beakerx/kernel/symjamma/lib/logicng-1.4.1.jar
Lib/site-packages/beakerx/kernel/symjamma/lib/matheclipse-beakerx-1.0.0-SNAPSHOT.jar
Lib/site-packages/beakerx/kernel/symjamma/lib/matheclipse-core-1.0.0-SNAPSHOT.jar
Lib/site-packages/beakerx/kernel/symjamma/logo-32x32.png
Lib/site-packages/beakerx/kernel/symjamma/logo-64x64.png
```


```
Lib/site-packages/beakerx_magics/symjamma_magic.py
```

```
from IPython import get_ipython
from IPython.core.magic import (magics_class, cell_magic)
from .kernel_magic import KernelMagics
from ipykernel.zmqshell import ZMQInteractiveShell


@magics_class
class SymjaMMAMagics(KernelMagics):

    def __init__(self, shell):
        super(SymjaMMAMagics, self).__init__(shell)

    def start(self):
        super(SymjaMMAMagics, self).start('symjamma')

    @cell_magic
    def symjamma(self, line, cell):
        return self.run_cell(line, cell)


def load_ipython_extension(ipython):
    if isinstance(ipython, ZMQInteractiveShell):
        ipython.register_magics(SymjaMMAMagics)


if __name__ == '__main__':
    ip = get_ipython()
    ip.register_magics(SymjaMMAMagics)

```

Add line 

```
from .symjamma_magic import *
```

to file `Lib/site-packages/beakerx_magics/__init__.py`

```
Lib/site-packages/beakerx_magics/symjamma_magic.py
```

Run `beakerx install` to get the kernel installed in `share` folder:

`[InstallKernelSpec] Installed kernelspec symjamma in C:\Users\dev\Anaconda3\share\jupyter\kernels\symjamma`


* a Symja example in a [BeakerX Groovy notebook](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/beakerx/SymjaGroovy.ipynb)