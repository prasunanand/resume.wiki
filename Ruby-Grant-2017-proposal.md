# Contact information

Name : Prasun Anand

Email : prasunanand.bitsp@gmail.com

Github Username: [prasunanand](https://github.com/prasunanand)

Blog : [www.prasunanand.com](http://www.prasunanand.com)

Phone : 

# Brief biography



**Talks and Presentations:**
1. Speaker at Ruby Conference India, 2017 to talk about [Scientific Computing on JRuby](http://rubyconfindia.org/program/#prasun-anand).

   [Slides](https://www.slideshare.net/PrasunAnand2/scientific-computing-on-jruby)| [Video](https://www.youtube.com/watch?v=mZEZ13nr-LQ)
2. Speaker at Ruby DevRoom at FOSDEM, 2017 to talk about [Scientific Computing on JRuby](https://fosdem.org/2017/schedule/event/ruby_scientific_computing_on_jruby/). The trip to Brussels, Belgium was sponsored by [Emerging Technology Trust](https://twitter.com/ETT_India).

   [Slides](https://www.slideshare.net/PrasunAnand2/fosdem2017-scientific-computing-on-jruby)| [Video](https://video.fosdem.org/2017/K.4.201/ruby_scientific_computing_on_jruby.mp4)

3. Presented a poster on [Faster Linear Mixed Models (LMM) ](https://github.com/prasunanand/faster_lmm_d) for online GWAS omics analysis​ at [Complex Trait Community Conference 2017, Memphis, Tennessee, USA](http://www.complextrait.org/ctc2017/).

   [Poster](https://github.com/prasunanand/resume/blob/master/CTC_2017_Poster_Faster_LMM_D.pdf) 

4. Talk selected for [RubyConf Indonesia](http://ruby.id/conf/2017/) on High Performance GPU computing with Ruby.

5. Speaker at Ruby World Conference, 2017, Matsue, Japan to talk about [GPU computing with Ruby](http://2017.rubyworld-conf.org)

6. Speaker at RubyConf 2017, New Orleans, USA to talk about [High Performance GPU computing with Ruby](http://rubyconf.org)

# Abstract


Few people realise it, but even modest computers today, including mobile phones, have powerful GPUs. And these GPUs can be used serially and in parallel to CPUs, potentially delivering awesome performance.

Ruby being so old and a mature programming is still not preferred for Scientific Computing, mostly because it can’t handle large datasets . 



# Background

I created ArrayFire gem which has an outstanding performance and gem can be run on clusters and handle real world problems by crunching huge datasets.

sgc-ruby-cuda: https://github.com/xman/sgc-ruby-cuda

# Codebase
https://github.com/prasunanand/rbcuda

# Technical Overview
## Internals:
Use NMatrix/NArray for storing CPU side arrays.

## CuBLAS library:
Matrix Multiplication
Matrix Transpose

## CuMath library
Elementwise operations
Reduction/Stastistical operations
Norm

## CuRand library
Random engine 

## CuSolver library

LUD
SVD
Cholesky
QR

## TDD

## Targeted Functionality for End-User

# Benchmarks


## Custom Kernel Code


# Timeline

Nov
Dec
Mid-Term Deliverables(Jan 4, 2018)
Jan
February
Final Deliverables (Mar 10, 2018)


# Future-work