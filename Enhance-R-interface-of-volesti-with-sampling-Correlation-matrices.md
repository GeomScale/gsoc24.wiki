## Overview 

Sampling from correlation matrices is useful for numerous applications in statistics and bioinformatics. 
It is a fundamental problem in numerous Bayesian models.
This coding project considers the case of sampling uniformly from the set of correlation matrices.
The aim is to expose in the R interface of `volesti` its C++ routines that one could use to sample Correlation matrices



## Related work

Sampling correlation matrices is a relatively difficult problem due to three constraints imposed on a rectangular matrix: positive definiteness, that is, a symmetric matrix with non-negative eigenvalues, fixed unit diagonal elements, and non-diagonal elements bounded in [-1,1]. `volesti relies on the geometric representation of correlation matrices in [1] and the Markov Chain Monte Carlo methods implemented in `volesti` for sampling from a multivariate truncated distribution.

`volesti` includes C++ implementations of MCMC methods to sample Correlation matrices. However, these implementations are not exposed in the R interface of `volesti`.

### References

[1] Efficient Bayesian inference of systemic risk interlinkages, V Arakelian, A Chalkis (2021).  

## Details of your coding project

The student will enhance the R interface of `volesti` with a new R function that will call the C++ samplers of `volesti` through Rcpp.

**Difficulty**: Easy  

## Size 
Small (90 hours)  


## Skills 

* Required: C++, R
* Preferred: Experience with CRAN packages

 


## Mentors

- [Vissarion Fisikopoulos](https://vissarion.github.io/) <vissarion.fisikopoulos at gmail.com> is an international expert in mathematical software, computational geometry, and optimization, and has previous GSOC mentoring experience with Boost C++ libraries (2016-2017) and the R-project (2017). 
- [Zafeirakis Zafeirakopoulos](http://zaf.zafeirakopoulos.info/index.html) is an expert in implementing and benchmarking geometric and algebraic algorithms and has previous GSOC experience with the R-project (2018, 2019).


Students, please contact the first and the third mentor after completing at least one of the tests below.

## Tests

Students, please do one or more of the following tests before contacting the mentors above.

- Easy: Compile and run CRAN version of `volesti`. 
- Hard: Modify an existing Rcpp function in the R interface of `volesti` to provide a new option to the user. This could be something simple; not a major change is required. Open a PR to merge this change into `Rvolesti` repository in GeomScale Org.

**For tips and references contact the Mentors!**

## Solutions of tests

Students, please post a link to your test results here.
- EXAMPLE STUDENT 1 NAME, LINK TO GITHUB PROFILE, LINK TO TEST RESULTS.

