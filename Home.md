# Name and Contact

Name: Prasun Anand

Email: prasunanand.bitsp@gmail.com

Contact: +919767903984

Twitter: prasun_anand

Github: prasunanand

Blog: http://www.prasunanand.com

# Biography
I am a fourth-year student at BITS Pilani KK Birla Goa Campus, Goa, India pursuing a dual degree in M.Sc. in Biological Sciences and B.E. in Chemical Engineering.

I worked with Ruby Science Foundation on the project “Port NMatrix to JRuby” for GSoC 2016. I successfully ported the SciRuby gems ‘nmatrix’ and ‘mixed_models’. The project report can be found here.

Previously, I have contributed to Jquery Foundation and BioJavascript.

Gems Published
Mitab Parser : A ruby parser for MITab file format.  
Repo: 
Gem link: https://rubygems.org/gems/mitab

# Project Title

High Performance Computing on Ruby/JRuby

# Project Details

## Brief Background

This project aims to harness the power of parallel computing provided by GPUs in a Ruby environment.
I would like to bring OpenCL to Ruby/JRuby by creating an ArrayFire gem and OpenCL backend for NMatrix using ArrayFire. The ArrayFire gem would be supported on JRuby as well as MRI.  I will be exposing ArrayFire linear algebra functionality to Ruby.

The ArrayFire accelerated computing library is a free, general-purpose, open-source library that simplifies the process of developing software that targets parallel and massively-parallel architectures including CPUs, GPUs, and other hardware acceleration devices. ArrayFire is used on devices from low-powered mobile phones to high-powered GPU-enabled supercomputers including CPUs from all major vendors (Intel, AMD, Arm), GPUs from the dominant manufacturers (NVIDIA, AMD, and Qualcomm), as well as a variety of other accelerator devices on Windows, Mac, and Linux. 

Last year I worked on porting NMatrix to jruby. After the port I benchmarked the functionalities of NMatrix on MRI and JRuby(link). NMatrix-JRuby was faster for basic operations and functions. But NMatrix-MRI was faster for calculation of determinants and matrix decomposition due to the highly optimised BLAS and LAPACK. These benchmarks prove that if parallelism is properly utilized it gives the best performance.

Currently, the Ruby community has these projects that bind OpenCL to Ruby:

1. opencl-ruby: https://github.com/Nanosim-LIG/opencl-ruby
2. Barracuda: https://github.com/lsegal/barracuda
3. sgc-ruby-cuda: https://github.com/xman/sgc-ruby-cuda

Developer activity and support for these projects is mixed at best,  and they are tough to use as they involve writing kernels and require a lot of effort to be put in buffer/RAM optimization. 

ArrayFire-Python, PyOpenCL and PyCUDA are competitors. ArrayFire-Python is rapidly gaining popularity due to its high-level approach, abstracting away from writing kernels and manual optimisation. PyOpenCL is difficult to use but still popular because it has been around for a long time. PyCUDA is limited to NVidia hardware.

An ArrayFire gem would create endless possibilities for Scientific computation on Ruby. as it would bring with it the large collection of functionality that is already covered in ArrayFire: linear algebra, data science, machine learning, computer vision, computational fluid dynamics, bioinformatics, etc.

There are many libraries that support OpenCL. I prefer ArrayFire because:

1. It abstracts away from the tedious tasks of writing kernels, handling memory management, and performing tuning and optimisation. 
2. It is optimized both for Nvidia and AMD GPUs. 
3. It has good support and a lot of community developer activity.

The next step then is to make the ArrayFire gem provide the  OpenCL backend for NMatrix.







## Implementation Details
I have already started working on the ruby wrapper called arrayfire-rb. 
Repo link: https://github.com/arrayfire/arrayfire-rb

```ruby
def jruby?
  /java/ === RUBY_PLATFORM
end

if jruby?
  require_relative 'jruby/arrayfire'
else
  require_relative 'mri/arrayfire'
end
```

### Functionalities

* Array: 
 * Build an Af_Array class and implement array operations on GPU.
 * Implement unary and binary operations on Af_array.

* Blas 
 * matrix multiplication

* Lapack
 *  determinant, 
 *  Transpose
 *  SVD factorization
 *  LU factorization
 *  Cholesky factorization
 *  QR factorization
 *  Random number generation

### Ruby implementation

Place ‘libaf.so’, ‘libafcpu.so’, ‘libafcuda.so’ ,‘libopencl.so’ in the Load path

```ruby
require ‘arrayfire.so’

<Add code sample>
```

### JRuby implementation

For jruby, I need to work on arrayfire-java and then create a wrapper for it in JRuby. 
Arrayfire-java had no support for matrices, a month ago.
Create JNI on arrayfire-java for matrix multiplication, determinant calculation, cholesky factorization, qr factorization, lu decomposition and solve. 

Arrayfire-java wrapper for matrix-multiplication has already been built. Currently the java wrapper for determinant and cholesky factorization is a work in progress as there is a small bug in dimension. Repo Link: https://github.com/arrayfire/arrayfire-java
Place ‘libaf.so’ in the Load path.

```ruby
require ‘arrayfire.jar’

<Add code sample>
require ‘ext/vendor/ArrayFire.jar
class Af_Array
  attr_accessor :dims, :elements
  def matmul(other)
    Blas.matmul(self.arr, other)
  end
end
```

### Garbage Collection

The major issue for large arrays would be Garbage collection since Scientific computation is RAM intensive. The NMatrix library has enough notes regarding garbage collection for large arrays when building C extension.

When I developed NMatrix-Jruby I learnt a lot of optimization techniques for developing a JRuby library. I shall be using java_methods for fast looping and it saves a lot of RAM.


### NMatrix-backend
Nmatrix uses flat array for n-dimensional matrices which would be taken care of by array class. The opencl backend will reside in nmatrix/ext/opencl directory 




### RAM Usage and Benchmarks

Sample code used for benchmarking can be found here: 
 https://github.com/prasunanand/ArrayFire-rb-benchmark

RAM consumed is upto 3GB RAM for 1e7 elements for both Ruby/JRuby. We ran some benchmark tests on arrays and it was the fastest of all.

### Addition


### Matrix Multiplication

# Project Deliverables

## Mid Term:
Arrayfire gem with complete support for arrays and matrices will be released. 

## Final Term:

NMatrix gem with backend support for opencl.

## Mentorship
I would be mentored by Pjotr Prins, John Woods, Naoki Nishida and Charles Nutter.

###Contacts: 

* Pjotr Prins: pjotr2016@thebird.nl
* John Woods: john.o.woods@gmail.com
* Naoki Nishida: domitry@gmail.com
* Charles Nutter: headius@headius.com

# Future Work
After the grant period I intend to add more functionalities to ArrayFire gem by adding wrappers for Signal Processing and Statistics. In future, Ruby will have its own rich machine-learning library like sci-kit learn. ArrayFire gem would definitely add a lot to improving the performance of these libraries.