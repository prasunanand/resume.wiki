# Name and Contact

Name: Prasun Anand

Email: prasunanand.bitsp@gmail.com

Contact:

Twitter: prasun_anand

Github: prasunanand

Blog: http://www.prasunanand.com/

# Biography

This summer for the [SciRuby Foundation](http://sciruby.org) Google
Summer of Code 2016 program I ported the [nmatrix](https://github.com/SciRuby/nmatrix) and
[mixed_model](https://github.com/agisga/mixed_models) gems and to JRuby with interesting
[performance results](http://www.prasunanand.com/jruby/2016/08/22/gsoc16-project-report-port-nmatrix-to-jruby.html).
The project can be found [here](https://summerofcode.withgoogle.com/projects/#5746258761220096) and
will be added to SciRuby main line shortly.

Before GSoC I had little experience with Ruby, in earlier days I have
contributed to Javascript projects, and I have come to love
programming in Ruby and still learn new things.

Currently I am a final-year student at BITS Pilani KK Birla Goa Campus, Goa,
India pursuing a dual degree in M.Sc. in Biological Sciences and
B.E. in Chemical Engineering. Over the period I can work on this
project close to full time because I will combine it with a study
subject which will result in a Ruby gem targeted at analysis of EEG data.

# Project Title

Transparent GPU-computing for Ruby and JRuby

# Project Details

## Brief Background

Few people realise it, but even modest computers today, including
mobile phones, have powerful GPUs. And these GPUs can be used serially
and in *parallel* to CPUs, potentially delivering awesome
performance. This is how LibreOffice Calc achieved 30x-500x
performance increases, see
[slide 27](https://archive.fosdem.org/2014/schedule/event/calc_gpu_enabling_a_spreadsheet/attachments/slides/453/export/events/attachments/calc_gpu_enabling_a_spreadsheet/slides/453/libreoffice_gpu.pdf)
making it faster then a reference spreadsheet.

In this project I want to make it possible to combine the beauty of
Ruby with transparent GPU processing so that software developers can
easily use that power when available and farm out computations
transparently to GPU and CPU. This will work both on client computers
and on servers that make use of TESLA's and Intel Xeon Phi solutions.

One problem with GPUs is that they are different across
platforms. Recent development in libraries such as [OpenCl](https://www.khronos.org/opencl/) and
[ArrayFire](http://arrayfire.com/) make it easier to abstract away underlying
architecture. The ArrayFire gem will support JRuby as well as standard
Ruby.  Initially I will be exposing ArrayFire linear algebra
functionality to Ruby.

[OpenCL](https://www.khronos.org/opencl/) is an open source low level API for sending code to GPUs
and is now commonly available in software distributions.  The
ArrayFire accelerated computing library is a free, general-purpose,
open-source library that simplifies the process of developing software
by abstracting common routines and that targets parallel and
massively-parallel architectures including CPUs, GPUs, and other
hardware acceleration devices. ArrayFire is used on devices from
low-powered mobile phones to high-powered GPU-enabled supercomputers
including CPUs from all major vendors (Intel, AMD, Arm), GPUs from the
dominant manufacturers (NVIDIA, AMD, and Qualcomm), as well as a
variety of other accelerator devices on Windows, Mac, and Linux. Arrayfire
is also increasingly available in software distributions.

I wrote the NMatrix port to JRuby. After the port I benchmarked the
functionalities of NMatrix on MRI and JRuby(http://www.prasunanand.com/jruby/2016/08/22/gsoc16-project-report-port-nmatrix-to-jruby.html). NMatrix-JRuby was
faster for basic operations and functions. But NMatrix-MRI was faster
for calculation of determinants and matrix decomposition due to the
highly optimised BLAS and LAPACK libraries. These benchmarks prove
that if parallelism is utilised it gives the best performance.

Currently, the Ruby community has these projects that bind OpenCL to Ruby:

1. opencl-ruby: https://github.com/Nanosim-LIG/opencl-ruby
2. Barracuda: https://github.com/lsegal/barracuda
3. sgc-ruby-cuda: https://github.com/xman/sgc-ruby-cuda

Developer activity and support for these projects is mixed at best,
and they are tough to use as they involve writing kernels and require
a lot of effort to be put in buffer/RAM optimisation.

[ArrayFire-Python](https://github.com/arrayfire/arrayfire-python), [PyOpenCL](https://github.com/pyopencl/pyopencl) and [PyCUDA](https://github.com/inducer/pycuda) are the main
competitors. ArrayFire-Python is rapidly gaining popularity due to its
high-level approach, abstracting away from writing kernels and manual
optimisation. PyOpenCL is difficult to use but still popular because
it has been around for a long time. PyCUDA is limited to NVidia
hardware.

I have started an ArrayFire gem and bindings for Ruby and JRuby. I
think it crucial that both Rubies have access to the functionality.
It will be suitable for any application that requires numeric
processing.  What excites me particularly is that it will create
endless possibilities for scientific computation. My gem will bring
with it the large collection of functionality that is already
addressed by ArrayFire algorithms for linear algebra, data science,
machine learning, computer vision, computational fluid dynamics,
bioinformatics, etc. Performance increases can already be achieved by
simple summing and sorting of arrays.

ArrayFire is a great advance over OpenCL because

1. It abstracts away from the difficult task of writing kernels for multiple architectures; handling memory management, and performing tuning and optimisation
2. It is optimised both for common NVIDIA and AMD GPUs
3. It has great support and a lot of community developer activity

This project is about providing the next step: to make the ArrayFire
gem provide NMatrix operations. There exists a port of ArrayFire to
the JVM which I will use for JRuby. These bindings, however, I found
to be incomplete, so I will need to add more bindings in this library
too. Similar to my GSoC project I will use the
[Ruby LMM library](https://github.com/agisga/mixed_models) to measure performance. This library contains
a number of critical matrix operations and we can operate on different
sized matrices in real life scenarios. The goal of the LMM developers
is to run this software on an Intel Xeon Phi supercomputers in New
Orleans and [Knoxville](https://www.nics.tennessee.edu/beacon), using
my gem. While this may appear
ambitious, it is others who will attempt to run this software. Also,
similar to how Linux works on small and large machines, ArrayFire also
should work on both ends of the spectrum.

After developing the ArrayFire gem I hope we can generalise Ruby
operations in other parts of Ruby libraries and give Ruby programs a
free performance boost.


## Implementation Details

I have already started working on the ruby wrapper called arrayfire-rb.

Repo link: https://github.com/arrayfire/arrayfire-rb


### Functionalities

* Array:
 * Build an Af_Array class and implement array operations on GPU.
 * Implement unary and binary operations on Af_array.

* Blas
 * matrix multiplication

* Lapack
 *  Determinant,
 *  Transpose
 *  SVD factorization
 *  LU factorization
 *  Cholesky factorization
 *  QR factorization
 *  Solve

*  Random
 * Array with random elements

* Utilities
 * pretty print
 * slicing
 * indexing
 * reshape

**Example**

```ruby
require 'arrayfire'

# Initialization
a= Af_Array.identity(3,3)
pp a
# prints =>
# [
#   [ 1 , 0 , 0 ]
#   [ 0 , 1 , 0 ]
#   [ 0 , 0 , 1 ]
# ]

#Indexing
puts a[2,1]
#prints =>
# 0

#LAPACK feature: determinant calculation
puts a.det
# prints=>
# 1.0

# Addition of matrix
b = a + a
pp b
# prints =>
# [
#   [ 2 , 0 , 0 ]
#   [ 0 , 2 , 0 ]
#   [ 0 , 0 , 2 ]
# ]

# BLAS Feature => Matrix Multiplication
c = a.dot b
pp c
# prints =>
# [
#   [ 2 , 0 , 0 ]
#   [ 0 , 2 , 0 ]
#   [ 0 , 0 , 2 ]
# ]

#LAPACK feature: Solve an equation
lhs = Af_Array.new([3,3], [ 4, 5, 2, 3, 2, 1, -5 , 2, 12 ])
rhs = Af_Array.new([3,1], [18, 15, 19] )
sol = lhs.solve(rhs)
pp sol
# prints =>
# [
#   [ 5 ]
#   [-2 ]
#   [ 4 ]
# ]
```


### Ruby implementation

'libaf.so', 'libafcpu.so', 'libafcuda.so' ,'libopencl.so' should be
loadable shared libraries.

ArrayFire will be loaded as a shared lib
with

```ruby
require 'ext/arrayfire.so'
```

### JRuby implementation

For JRuby, I need to work on arrayfire-java and then create a wrapper
for it in JRuby.  Arrayfire-java had no support for matrices, a month
ago.  Create JNI on arrayfire-java for matrix multiplication,
determinant calculation, Cholesky factorization, qr factorization, Lu
decomposition and solve.

Arrayfire-java wrapper for matrix-multiplication has already been
built. Currently the java wrapper for determinant and Cholesky
factorization is a work in progress as there is a small bug in
dimension.

Repo Link: https://github.com/arrayfire/arrayfire-java

Place 'libaf.so' in the Load path.

```ruby
require 'ext/vendor/ArrayFire.jar'
class Af_Array
  attr_accessor :dims, :elements
  def matmul(other)
    Blas.matmul(self.arr, other)
  end
end
```

### Garbage Collection

The major issue for large arrays would be Garbage collection since
Scientific computation is RAM intensive. The NMatrix library has
enough notes regarding garbage collection for large arrays when
building C extension.

When I developed NMatrix-JRuby I learnt a lot of optimisation
techniques for developing a JRuby library. I shall be using
java_methods for fast looping and it saves a lot of RAM.

### NMatrix-backend

NMatrix uses flat array for n-dimensional matrices which would be
taken care of by array class. The opencl backend will reside in
nmatrix/ext/opencl directory


### RAM Usage and Benchmarks

I wrote the sample code used for bench marking and generating below
plots which can be found here:

 https://github.com/prasunanand/ArrayFire-rb-benchmark

Matrix addition and Matrix multiplication have been benchmarked using
Ruby code on JVM. I was not able to benchmark determinant and lu decomposition
using Ruby code. So, these functionalities are benchmarked using
ArrayFire-python.

RAM consumed is up to 3GB RAM for 1e7 elements for both Ruby/JRuby. We
ran some benchmark tests on arrays and it was the fastest of all.

### Matrix Addition

![Alt Matrix Addition](./img/add.png?raw=true "Fig.1. Matrix Addition")

### Matrix Multiplication

![Alt Matrix Multiplication](./img/matmul.png?raw=true "Fig.2. Matrix Multiplication")

## Matrix determinant

![Alt Matrix Determinant](./img/det.png?raw=true "Fig.3. Matrix Determinant")

## Matrix LU Decomposition

![Alt LU Decomposition](./img/lud.png?raw=true "Fig.4. LU Decomposition")

**Results**

ArrayFire is incredibly faster than NMatrix using different backends.

# Project Deliverables

The grant period starts from 23rd October. Before 23rd October, I will make sure that arrayfire-java wrapper has complete support for linear algebra functionalities. I have already wrapped matrix-multiplication functionality from BLAS. A few functionalities of LAPACK have been implemented but there is a bug in dimension. I am working with ArrayFire team on resolving the bug. Later, other LAPACK functionalities will be implemented.

The architecture of ArrayFire gem can be divided into three components: 
1. Ruby Frontend
2. MRI Backend
3. JRuby Backend

The main goal of the project would be to have complete support for double data type. I will implement Complex data type if all the goals are achieved early. The architecture of the application would ensure that Complex data type can be easily be built upon it.

## Mid Term:

For the mid term review I intend to release Arrayfire gem with complete support for arrays and matrices. The major goals would be:
* Initialization of Af_Array(1 dimension and 2 dimension/matrix)
* Indexing and slicing of Af_Array
* Elementwise_operators for Af_Array
* BLAS functionalities for Af_Array
* LAPACK functionalities for Af_Array
* Utilities for Af_Array

**Initialization of Af_Array(1 dimension and 2 dimension/matrix)**

ArrayFire-python wrapper is not great at memory allocation. I will use the NMatrix/NArray strategy to optimize memory use.

MRI backend : Af_Array will use C extension to store the dimension and elements of array. Like NMatrix, C++ would be mostly used to write the Ruby backend. 

If a templated global C++ function needs to be accessed from C (e.g., for either API or the Ruby interface), the following convention is utilized(*borrowed from NMatrix*):
* The C++ function is placed in a namespace (e.g., namespace af { }) or is declared static if possible. The C function receives the prefix af_, e.g., af_multiply() (this function also happens to be static).
* C macros are capitalized and generally have the prefix AF_, as with AF_DTYPE().
* C functions (and macros, for consistency) are placed within extern “C” { } blocks to turn off C++ mangling.
* C macros (in extern blocks) may represent C++ constants (which are always defined in namespace af {} or a child thereof).

AF_ALLOC(type), AF_CONSERVATIVE and AF_FREE(type) would be use to manage memory.

```C
#include <arrayfire.h>

static VALUE nm_init(int argc, VALUE* argv, VALUE nm);

cAfArray = rb_define_class("Af_Array", rb_cObject);
rb_define_method(cAfArray, "initialize", (METHOD)nm_init, -1);

static VALUE nm_init(int argc, VALUE* argv, VALUE af) {
  AF_CONSERVATIVE(af_register_value(&af));
  AF_CONSERVATIVE(af_register_values(argv, argc));
  
  AFARRAY afarray;
  
  afarray->dim = argv[0]
  afarray-> elements = argv[1]

  Unwrap(afarray,af)
  AF_CONSERVATIVE(af_unregister_values(argv, argc));
  AF_CONSERVATIVE(af_unregister_value(&af));

  return af;

  }
```

JRuby backend:
```ruby
require_relative './ext/ArrayFire.jar'
java_import 'com.arrayfire.Array'

class Af_Array
  def initialize(dims, elements)
    @dims = dims
    @elements = Af_Array.new elements
  end
end
```


**Indexing and slicing of Af_Array**

Slicing and Indexing feature would be implemented to access the elements along the rank of a matrix.
It will also help in indexing elements thus allowing to implement pretty_print.
Also enums will can be easily implemented when indexing and slicing are set up. The implementation would be similar to NArray/NMatrix.

This feature won't be tough to code as we would be dealing only with one and two dimension. 

For JRuby we need to use Java code for conversion of flat_arrays to matrix because:

1. Java loops are 1000 times faster for large arrays.
2. A lot of memory is saved as the JRuby compiler doesn't guess type at runtime.
3. The Garbage collector doesn't need to work a lot for optimizing memory.

**Elementwise_operators for Af_Array**

The elementwise_operators can be easily implemented using ArrayFire apis. Binary operations like addition, subtraction, elementwise multiplication, elementwise division and inequality operators.

Ruby Frontend
```ruby
class Af_Array
  {add: :+, sub: :-, mul: :*, div: :/, pow: :**, mod: :%}.each_pair do |ewop, op|
    define_method("af_elementwise_#{ewop}__") do |rhs|
      self._map_pair__(rhs) { |l,r| l.send(op,r) }
    end
  end
end
```
MRI backend:
```c
#define DEF_ELEMENTWISE_RUBY_ACCESSOR(oper, name)             \
static VALUE af_ew_##name(VALUE left_val, VALUE right_val) {  \
  return elementwise_op(af::EW_##oper, left_val, right_val);  \
}

static VALUE elementwise_op(af::ewop_t op, VALUE left_val, VALUE right_val) {

  AF_CONSERVATIVE(af_register_value(&left_val));
  AF_CONSERVATIVE(af_register_value(&right_val));

  AFARRAY* left;
  AFARRAY* result;

  VALUE symv = rb_intern(sym.c_str());
  sym = "__elementwise_" + af::EWOP_NAMES[op] + "__";
  AF_CONSERVATIVE(af_unregister_value(&left_val));
  AF_CONSERVATIVE(af_unregister_value(&right_val));
  return rb_funcall(left_val, symv, 1, right_val);

  return Data_Wrap_Struct(CLASS_OF(left_val), af_mark, af_delete, result);
}

DEF_ELEMENTWISE_RUBY_ACCESSOR(ADD, add)


```

JRuby backend:
```ruby
class Af_Array

  def +(other)
    result = create_dummy_af_array
    #check dimension
    raise(ShapeError, "Cannot add matrices with different dimension") if (@dim.length != other.dim.length)
    #check shape
    (0...dim).each do |i|
      raise(ShapeError, "Cannot add matrices with different shapes") if (@dim[i] != other.dim[i])
    end
    result.s = Arith.add(self, other)
    result
  end

end
```


**BLAS functionalities for Af_Array**

Blas functionality matmul has been already tested on JRuby. Other BLAS functionalities include transposing a matrix after matrix multiplication and transposing one of the matrices before multiplying. These apis can be easily wrapped.

MRI backend:
```c
rb_define_method(cAfArray, "dot", (METHOD)af_multiply, 1);
static VALUE af_multiply(VALUE left_v, VALUE right_v) {
  res = af_matmul(left_v,right_v, AF_MAT_NONE, AF_MAT_NONE);
  return res;
}
```

JRuby backend:
```ruby
class Af_Array
  def dot(other)
    result = create_dummy_af_array
    #check dimension
    raise(ShapeError, "Cannot multiply matrices with different dimension") if (@dim[1] != other.dim[0])
    result.s = Blas.matmul(self, other)
    result
  end
  alias :matmul :dot
end
```
**LAPACK functionalities for Af_Array**

MRI backend:
```c

rb_define_method(cAfArray, "dot", (METHOD)af_solve, 1);

static VALUE af_solve(VALUE left_v, VALUE right_v) {
  res = af_solve(left_v, right_v,  AF_MAT_NONE, AF_MAT_NONE, false);
  return res;
}
```

JRuby backend:
```ruby
class Af_Array
  def solve(rhs)
    result = create_dummy_af_array
    raise(ShapeError, "Must be called on square matrix") unless self.dim == 2 && self.shape[0] == self.shape[1]
    raise(ShapeError, "number of rows of b must equal number of cols of self") if 
      self.shape[1] != rhs.shape[0]
    result.s = Lapack.solve(self.elements, rhs.elements)
    result
  end
end
```


**Utilities for Af_Array**

The reshaping functionality can be implemented through the Ruby frontend itself. Just change the dimension.

Ruby frontend:
```ruby
class Af_Array
  def reshape new_shape,*shapes
    if new_shape.is_a?Fixnum
      newer_shape =  [new_shape]+shapes
    else  # new_shape is an Array
      newer_shape = new_shape
    end
    t = reshape_clone_structure(newer_shape)
    left_params  = [:*]*newer_shape.size
    right_params = [:*]*self.shape.size
    t[*left_params] = self[*right_params]
    t
  end
end
```
Other utilities would creating an identity matrix, matrix of random elements with specified dimensions.

## Final Term:

For the final term review I intend build OpenCL backend for NMatrix using ArrayFire gem and integrate it into the main codebase. Also, I will be testing mixed_models(LMM) with new NMatrix gem on Intel Xeon Phi supercomputers.

The major goals would be:
* NMatrix initialization using ArrayFire gem
* Modify NMatrix frontend to use OpenCL backend
* Test mixed_models(LMM) gem to use NMatrix with OpenCL backend

**NMatrix initialization using ArrayFire gem**


**Modify NMatrix frontend to use OpenCL backend**


**Test mixed_models(LMM) gem to use NMatrix with OpenCL backend**



## Optional Deliverables
These can also be done outside the grant period:
* Release docs for ArrayFire gem. 
* Write blog posts explaining how to utilize ArrayFire gem for High Performance Computing. This will involve writing iruby notebooks. 

## Mentorship

The following people are enthusiastic about my project and will mentor
me:

* Pjotr Prins: with Ruby since 2002, has access to TESLA's
  and the Knoxville supercomputer and mentors students annually for the
  SciRuby foundation
* John Woods: rocket scientist at @Int_Machines and leader of the
  SciRuby foundation
* Naoki Nishida: author of interactive web based plots for Ruby
* Charles Nutter: does headius need introduction?

# Future Work

After the grant period I intend to add more functionalities to
ArrayFire gem by adding wrappers for Signal Processing and
Statistics. In future, Ruby will have its own rich machine-learning
library like sci-kit learn. ArrayFire gem would definitely add a lot
to improving the performance of these libraries.