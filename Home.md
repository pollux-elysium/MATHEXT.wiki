Welcome to the MATHEXT wiki!

Recommended to use in repl with import * <br>
All angle in radians unless specified otherwise

***


Included default import:<br>
[cmath](https://docs.python.org/3/library/cmath.html)<br>
> [rec](https://docs.python.org/3/library/cmath.html#cmath.rect)<br>
>  rec(r,θ) returns complex<br>
> [pol](https://docs.python.org/3/library/cmath.html#cmath.polar)<br>
>  pol(complex) return tuples of real , imaginary<br>
> [phase](https://docs.python.org/3/library/cmath.html#cmath.phase)<br>
> phase(complex) return phase

[math](https://docs.python.org/3/library/math.html)
> [deg](https://docs.python.org/3/library/math.html#math.degrees)<br>
deg(radians) return degree<br>
[rad](https://docs.python.org/3/library/math.html#math.radians)<br>
rad(degree) return radians<br>
[sin](https://docs.python.org/3/library/math.html#math.sin)<br>
[cos](https://docs.python.org/3/library/math.html#math.cos)<br>
[tan](https://docs.python.org/3/library/math.html#math.tan)<br>
[asin](https://docs.python.org/3/library/math.html#math.asin)<br>
[acos](https://docs.python.org/3/library/math.html#math.acos)<br>
[atan](https://docs.python.org/3/library/math.html#math.atan)<br>
atan(radians) return arctan<br>
[atan2](https://docs.python.org/3/library/math.html#math.atan2)<br>
atan2(y,x) return arctan<br>
this gives full -pi to pi<br>
[hypot](https://docs.python.org/3/library/math.html#math.hypot)<br>
hypot(*coordinates) return hypotenuse<br>
accept any number of coordinates<br>
assume all coordinates are perpendicular to each other<br>
[sqrt](https://docs.python.org/3/library/math.html#math.sqrt)<br>
pi 3.141592653589793<br>
[isclose](https://docs.python.org/3/library/math.html#math.isclose)<br>
used to compare floating point numbers<br>
[log](https://docs.python.org/3/library/math.html#math.log)<br>
log(x,base = e) return log of x in base<br>

[statistics](https://docs.python.org/3/library/statistics.html)<br>
> [mean](https://docs.python.org/3/library/statistics.html#statistics.mean)<br>
mean(data) return mean<br>
[med](https://docs.python.org/3/library/statistics.html#statistics.median)<br>
med(data) return median<br>
[gmean](https://docs.python.org/3/library/statistics.html#statistics.geometric_mean)<br>
gmean(data) return geometric mean<br>
[hmean](https://docs.python.org/3/library/statistics.html#statistics.harmonic_mean)<br>
hmean(data) return harmonic mean<br>
[stdev](https://docs.python.org/3/library/statistics.html#statistics.stdev)<br>
stdev(data) return standard deviation<br>
[pstdev](https://docs.python.org/3/library/statistics.html#statistics.pstdev)<br>
pstdev(data) return population standard deviation<br>
[var](https://docs.python.org/3/library/statistics.html#statistics.variance)<br>
var(data) return variance<br>
[pvar](https://docs.python.org/3/library/statistics.html#statistics.pvariance)<br>
pvar(data) return population variance<br>
<b>all data must be iterable</b>

[itertools](https://docs.python.org/3/library/itertools.html)<br>
> [per](https://docs.python.org/3/library/itertools.html#itertools.permutations)<br>
per(data) return permutations<br>
> [com](https://docs.python.org/3/library/itertools.html#itertools.combinations)<br>
com(data) return combinations<br>
> [cum](https://docs.python.org/3/library/itertools.html#itertools.accumulate)<br>
cum(data,func) return cumulative sum of map(func,data)<br>

[numpy](https://numpy.org/doc/stable/) as np<br>
> [dot](https://numpy.org/doc/stable/reference/generated/numpy.dot.html)<br>
dot(a,b) return dot product of a and b<br>
> [cross](https://numpy.org/doc/stable/reference/generated/numpy.cross.html)<br>
cross(a,b) return cross product of a and b<br>
> [det](https://numpy.org/doc/stable/reference/generated/numpy.linalg.det.html)<br>
det(a) return determinant of a<br>
> [inv](https://numpy.org/doc/stable/reference/generated/numpy.linalg.inv.html)<br>
inv(a) return inverse of a<br>
> [solve](https://numpy.org/doc/stable/reference/generated/numpy.linalg.solve.html) as asolve<br>
asolve(a,b) return solution of a x = b<br>

[load](https://github.com/pollux-elysium/MATHEXT/wiki/load)
>ldi<br>
load int to list<br>
>ldie<br>
load int to list with evaluate<br>
>ldf<br>
load float to list<br>
>ldfe<br>
load float to list with evaluate<br>
>lda<br>
return 2d numpy array<br>
>ldae<br>
return 2d numpy array with evaluate<br>
>ldc<br>
load char to list<br>
ldw<br>
load word to list<br>

[stat](https://github.com/pollux-elysium/MATHEXT/wiki/Stat)
>percentile(data,percent)<br>
return percentile of data<br>
>tree(data,separation)<br>
return tree of data<br>
>freq(data)<br>
return frequency of data<br>
>undupe(data)<br>
return unduplicated data<br>

[listelemop](https://github.com/pollux-elysium/MATHEXT/wiki/List-Element-Operation)
>add<br>
add elementwise<br>
>sub<br>
subtract elementwise<br>
>mul<br>
multiply elementwise<br>
>div<br>
divide elementwise<br>

