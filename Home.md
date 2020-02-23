# qpOASES


## Introduction

qpOASES is an open-source C++ implementation of the recently proposed **o**nline **a**ctive **se**t **s**trategy, which was inspired by important observations from the field of parametric quadratic programming (QP). It has several theoretical features that make it particularly suited for model predictive control (MPC) applications. Further numerical modifications have made qpOASES a reliable QP solver, even when tackling semi-definite, ill-posed or degenerated QP problems. Moreover, several interfaces to third-party software like [Matlab](http://www.mathworks.com/products/matlab) or [Simulink](http://www.mathworks.ch/products/simulink) are provided that make qpOASES easy-to-use even for users without knowledge of C/C++.

qpOASES can solve quadratic programming (QP) problems of any form equivalent to
```
min   1/2*x'Hx + x'g
s.t.  lb  <=  x <= ub
      lbA <= Ax <= ubA
```
where `H` denotes a (typically positive semi-definite) symmetric Hessian matrix and all other quantities match common notation. qpOASES also does a good job in detecting infeasible or unbounded QP problem formulations.

qpOASES has been initially released and developed at [KU Leuven](http://www.kuleuven.be) within the [Optimization in Engineering Center (OPTEC)](http://set.kuleuven.be/optec/). Current development is mainly supported by researchers at the [Interdisciplinary Center for Scientific Computing](http://www.iwr.uni-heidelberg.de/) at [Heidelberg University](http://www.uni-heidelberg.de/) and at [ABB Corporate Research](http://www.abb.com/cawp/abbzh254/ec72bb280fd24d47c1256b5700522f3a.aspx).

Note that there also exists a [Plain C Translation](./QpoasesEmbedded) of qpOASES for use cases where using C++ code is highly undesirable or even impossible.


## License and Download

qpOASES is open-source software, distributed under the [GNU Lesser General Public License (LGPL)](http://www.gnu.org/licenses/lgpl-2.1.html), version 2.1.

qpOASES is part of the [COIN-OR Initiative](http://www.coin-or.org/) and its code base is hosted in an SVN repository with public read access. You can either obtain the source code by using an SVN client or by downloading a zipped archive. More details are given on the [Download](./QpoasesDownload) page.



## Installation and Dependencies

qpOASES is self-contained! Except for a couple of standard C libraries, no further external software packages are required. Optionally, the [LAPACK](http://www.netlib.org/lapack) and [BLAS](http://www.netlib.org/blas) libraries can be linked for performing internal linear algebra operations.

qpOASES has been successfully installed on PCs running Linux, Windows or Mac OS X, and can also run on embedded computing hardware. Detailled information on how 
to install qpOASES can be found on the [Installation](./QpoasesInstallation) page.



## Documentation and Support

qpOASES has a fully documented source code (see its doxygen-generated [source code documentation](http://www.qpoases.org/go/doxygen)) and provides 
a concise [User's Manual](http://www.qpoases.org/go/manual). New users are recommended to get started by following the tutorial examples described in the manual.

In case you encounter any kind of troubles when installing or running qpOASES, please follow these steps:

1. check whether you can find any hint in the [User's Manual](http://www.qpoases.org/go/manual);
2. browse the [User Support](https://projects.coin-or.org/qpOASES/report/4) knowledge base to see whether other users have encountered your problem before;
3. browse [All Issues](https://projects.coin-or.org/qpOASES/report/2) reported by other users to see whether you find a solution to your problem.

If none of the above helps you to overcome your troubles, *you are most welcome to ask for support*. We strongly encourage you to send your bug report, question, remark, features request or any other kind of feedback by *[creating a new ticket](https://projects.coin-or.org/qpOASES/newticket)*. When doing so, please follow our simple [Feedback Guidelines](./QpoasesFeedback) in order to receive our help as soon as possible.




## Interfaces and Applications

qpOASES comes along with a number of interfaces to third-party software, namely [Matlab](http://www.mathworks.com/products/matlab), [Simulink](http://www.mathworks.ch/products/simulink), [octave](http://octave.sourceforge.net), [Scilab](http://www.scilab.org), and [Python](https://www.python.org). Please consult Chapter 6 of the [User's Manual](http://www.qpoases.org/go/manual) to get more information.

Moreover, qpOASES can be used as QP solver in a number of third-party software, including the [ACADO Toolkit](http://www.acadotoolkit.org), [MUSCOD-II](http://www.iwr.uni-heidelberg.de/~agbock/RESEARCH/muscod.php), [YALMIP](http://users.isy.liu.se/johanl/yalmip), [CasADi](http://www.casadi.org).

Finally, it is worth mentioning that qpOASES has been successfully used in numerous real-world applications and industrial projects. Some of them can be found on 
the [Success Stories](./QpoasesSuccess) page. If you also want to report your successful application of qpOASES, please send an e-mail to [[mailto:success`@`qpoases.org|success`@`qpoases.org]] or add to the Wiki yourself.



## Citing qpOASES

If you use qpOASES within your scientific work, we strongly encourage you to cite at least
one of the following publications.

* Reference to the **software**:
```
`@`ARTICLE{Ferreau2014,
author = {H.J. Ferreau and C. Kirches and A. Potschka and H.G. Bock and M. Diehl},
title = {{qpOASES}: A parametric active-set algorithm for quadratic programming},
journal = {Mathematical Programming Computation},
year = {2014},
volume = {6},
number = {4},
pages = {327--363},
keywords = {qpOASES, parametric quadratic programming, active set method,
            model predictive control}
}
```

* Reference to the **online active set strategy**:
```
`@`ARTICLE{Ferreau2008,
author = {H.J. Ferreau and H.G. Bock and M. Diehl},
title = {An online active set strategy to overcome the limitations of explicit MPC},
journal = {International Journal of Robust and Nonlinear Control},
year = {2008},
volume = {18},
number = {8},
pages = {816--830},
keywords = {model predictive control, parametric quadratic programming,
            online active set strategy}
}
```

* Reference to the **webpage**:
```
`@`MISC{qpOASES2017,
author = {H.J. Ferreau and A. Potschka and C. Kirches},
title = {{qpOASES} webpage},
howpublished = {http://www.qpOASES.org/},
year = {2007--2017},
keywords = {qpOASES, model predictive control, parametric quadratic programming,
            online active set strategy}
}
```

Further qpOASES-related publications can be found on 
the [Publications](./QpoasesPublications) page.



## Contact and Mailing List

If you want to receive latest information on qpOASES or participate in public discussions on future developments of the code, you should subscribe to the [qpOASES mailing list](http://list.coin-or.org/mailman/listinfo/qpoases). Note that unlike mailing lists of other projects hosted at COIN-OR, this **mailing list is not intended for reporting installation issues, bugs or minor feature requests**. Instead, please use Trac to [create a new ticket](https://projects.coin-or.org/qpOASES/newticket) for reporting these kind of issues.

In case you do not want to disclose your feedback to the public, you may to get in touch with the [qpOASES developers](./QpoasesAuthors) by sending an e-mail to [[mailto:support`@`qpOASES.org|support`@`qpOASES.org]].


----

See also  [Download](./QpoasesDownload), [Installation](./QpoasesInstallation),  [User's Manual](http://www.qpoases.org/go/manual),  [Source Code Documentation](http://www.qpoases.org/go/doxygen),  [User Support](https://projects.coin-or.org/qpOASES/report/4),  [Feedback Guidelines](./QpoasesFeedback),  [Success Stories](./QpoasesSuccess),  [Publications](./QpoasesPublications),  [Authors and Contributors](./QpoasesAuthors),  [Plain C Translation](./QpoasesEmbedded)
