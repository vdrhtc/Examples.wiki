### Problem

To calculate the solution of a sparse linear system, scipy.sparse library uses the open-source SuperLU which is rather slow as mentioned [here](https://github.com/scipy/scipy/issues/3831).

### Solution
#### MKL

To improve the performance on an **Intel** machine, one can build numpy with Intel MKL backend which contains the Paradiso solver. From the [Qutip documentation](http://qutip.org/docs/4.1/guide/guide-steady.html):

> As of QuTiP 3.2, the direct and power methods can take advantage of the Intel Pardiso LU solver in the Intel Math Kernel library that comes with the Anacoda (2.5+) and Intel Python distributions. This gives a substantial increase in performance compared with the standard SuperLU method used by SciPy. To verify that QuTiP can find the necessary libraries, one can check for INTEL MKL Ext: True in the QuTiP about box (qutip.about).

Numpy can be installed with MKL support automatically via ```pip instal intel-numpy```.

#### UMFpack

To force scipy use the umfpack, one should install the scikits.umfpack package and restart the Python interpreter. To check whether scipy recognizes it, one can use the following code (I would recommend checking it before and after the restart):

```python
import scipy.sparse.linalg
print(scipy.sparse.linalg.dsolve.linsolve.useUmfpack)
```

If the value does not change to True automatically, debugging may be done via examining the corresponding source file ```scipy/sparse/linalg/dsolve/linsolve.py``` which can be found [here](https://github.com/scipy/scipy/blob/v1.5.4/scipy/sparse/linalg/dsolve/linsolve.py).