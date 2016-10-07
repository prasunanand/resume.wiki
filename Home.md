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
[mixed_model](https://github.com/agisga/mixed_models) gems to JRuby with interesting
[performance results](http://www.prasunanand.com/jruby/2016/08/22/gsoc16-project-report-port-nmatrix-to-jruby.html).
The project can be found [here](https://summerofcode.withgoogle.com/projects/#5746258761220096) and
will be added to SciRuby main line shortly.

Before GSoC I had little experience with Ruby. In earlier days I have
contributed to Javascript projects, and I have come to love
programming in Ruby and still learn new things.

Currently I am a final-year student at BITS Pilani KK Birla Goa Campus, Goa,
India pursuing a dual degree in M.Sc. in Biological Sciences and
B.E. in Chemical Engineering. Over the GSoC period I can work on this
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
performance increases (see
[slide 27](https://archive.fosdem.org/2014/schedule/event/calc_gpu_enabling_a_spreadsheet/attachments/slides/453/export/events/attachments/calc_gpu_enabling_a_spreadsheet/slides/453/libreoffice_gpu.pdf)),
making it faster than a reference spreadsheet.

In this project I want to make it possible to combine the beauty of
Ruby with transparent GPU processing so that software developers can
easily use that power when available, and farm out computations
transparently to GPU and CPU. This will work both on client computers
and on servers that make use of TESLA's and Intel Xeon Phi solutions.

One problem with GPUs is that they are different across
platforms. Recent development in libraries such as [OpenCL](https://www.khronos.org/opencl/) and
[ArrayFire](http://arrayfire.com/) make it easier to abstract away underlying
architecture. The ArrayFire gem I intend to develop will support JRuby as well as standard
Ruby.  Initially I will be exposing ArrayFire linear algebra
functionality to Ruby.

[OpenCL](https://www.khronos.org/opencl/) is an open source low level API for sending code to GPUs
and is now commonly available in software distributions.  The
ArrayFire accelerated computing library is a free, general-purpose,
open-source library that simplifies the process of developing software
by abstracting common routines, targeting parallel and
massively-parallel architectures including CPUs, GPUs, and other
hardware acceleration devices. ArrayFire works on devices from
low-powered mobile phones to high-powered GPU-enabled supercomputers,
including CPUs from all major vendors (Intel, AMD, ARM), GPUs from the
dominant manufacturers (NVIDIA, AMD, and Qualcomm), as well as a
variety of other accelerator devices on Windows, Mac, and Linux. Arrayfire
is also increasingly available in software distributions.

I wrote the NMatrix port to JRuby. After the port I benchmarked the
functionality of NMatrix on MRI and JRuby(http://www.prasunanand.com/jruby/2016/08/22/gsoc16-project-report-port-nmatrix-to-jruby.html). NMatrix-JRuby was
faster for basic operations and functions. NMatrix-MRI was faster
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

I have started work on an ArrayFire gem and bindings for Ruby and JRuby. I
think it crucial that both Rubies have access to the functionality.
It will be suitable for any application that requires numeric
processing.  What excites me particularly is that it will create
endless possibilities for scientific computation. My gem will bring
with it the large collection of functionality that is already
addressed by ArrayFire algorithms for linear algebra, data science,
machine learning, computer vision, computational fluid dynamics,
bioinformatics, etc. Performance increases can already be achieved for
simple summing and sorting of arrays.

ArrayFire brings a great advance over OpenCL because

1. It abstracts away from the difficult task of writing kernels for multiple architectures; handling memory management, and performing tuning and optimisation
2. It is optimised both for common NVIDIA and AMD GPUs
3. It has great support and a lot of community developer activity

This project is about providing the next step: to make the ArrayFire
gem provide NMatrix operations. There exists a port of ArrayFire to
the JVM which I will use for JRuby. Its bindings, however, are
incomplete, so I will also need to add bindings to this library.
As in my GSoC project I will use the
[Ruby LMM library](https://github.com/agisga/mixed_models) to measure performance. This library contains
a number of critical matrix operations, which we will apply to different
sized matrices in real life scenarios. The goal of the LMM developers
is to run this software on Intel Xeon Phi supercomputers in New
Orleans and [Knoxville](https://www.nics.tennessee.edu/beacon), using
my gem.

After developing the ArrayFire gem I hope we can generalise Ruby
operations in other parts of Ruby libraries and give Ruby programs a
free performance boost.


## Implementation Details

I have already started working on the ruby wrapper called arrayfire-rb.

Repo link: https://github.com/arrayfire/arrayfire-rb


### Targeted functionality

* Array:
 * An `Af_Array` class implementing array operations on GPU.
 * Implemented unary and binary operations on `Af_array`.

* BLAS
 * matrix multiplication

* LAPACK
 *  Determinant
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

# Indexing
puts a[2,1]
#prints =>
# 0

# Matrix addition
b = a + a
pp b
# prints =>
# [
#   [ 2 , 0 , 0 ]
#   [ 0 , 2 , 0 ]
#   [ 0 , 0 , 2 ]
# ]

# LAPACK feature: determinant calculation
puts a.det
# prints=>
# 1.0

# BLAS Feature: matrix multiplication
c = a.dot b
pp c
# prints =>
# [
#   [ 2 , 0 , 0 ]
#   [ 0 , 2 , 0 ]
#   [ 0 , 0 , 2 ]
# ]

# LAPACK feature: solve system of equations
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

`libaf.so`, `libafcpu.so`, `libafcuda.so` ,`libopencl.so` should be
loadable shared libraries.

ArrayFire will be loaded as a shared lib
with

```ruby
require 'ext/arrayfire.so'
```

### JRuby implementation

For JRuby, I need to extend ArrayFire-Java and create a wrapper
for it in JRuby.  Arrayfire-Java had no support for matrices up to a month
ago.  Create JNI on ArrayFire-Java for matrix multiplication,
determinant calculation, Cholesky factorization, qr factorization, Lu
decomposition and solve.

The ArrayFire-Java wrapper for matrix multiplication is done; 
the wrapper for determinant and Cholesky factorization is in progress.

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

A major issue for large arrays is garbage collection.
Scientific computation is RAM intensive. The NMatrix library has
enough notes regarding garbage collection for large arrays when
building C extension.

When I developed NMatrix-JRuby I learnt a lot of optimisation
techniques for developing a JRuby library. I will be using
java_methods for fast looping and for large reductions in RAM usage.

### NMatrix-backend

NMatrix uses flat arrays for n-dimensional matrices which would be
taken care of by the array class. The OpenCL backend will reside in
nmatrix/ext/opencl.


### RAM Usage and Benchmarks

I wrote the sample code used for benchmarking and generating the plots below
which can be found here:

https://github.com/prasunanand/ArrayFire-rb-benchmark

Matrix addition and matrix multiplication have been benchmarked using
Ruby code on the JVM. I was not able to benchmark determinant and lu decomposition
using Ruby code. So, these functionalities are benchmarked using
ArrayFire-python.

RAM consumed is up to 3GB for 1e7 elements for both Ruby/JRuby. We
ran some benchmark tests on arrays where it was the fastest of all.

### Matrix Addition

![Alt Matrix Addition](./img/add.png?raw=true "Fig.1. Matrix Addition")

### Matrix Multiplication

![Alt Matrix Multiplication](./img/matmul.png?raw=true "Fig.2. Matrix Multiplication")

## Matrix determinant

![Alt Matrix Determinant](./img/det.png?raw=true "Fig.3. Matrix Determinant")

## Matrix LU Decomposition

![Alt LU Decomposition](./img/lud.png?raw=true "Fig.4. LU Decomposition")

**Results**

ArrayFire is incredibly much faster than NMatrix using different backends.

# Project Deliverables

The grant period starts from 23rd October. Before 23rd October, I will make sure that the ArrayFire-Java wrapper has complete support for linear algebra functionality. I have already wrapped matrix-multiplication functionality from BLAS. A few functionalities of LAPACK have been implemented but have exposed a bug in dimension handling. I am working with the ArrayFire team to resolve the bug. Later, other LAPACK functionality will be implemented.

The architecture of the ArrayFire gem can be divided into three components: 
1. Ruby Frontend
2. MRI Backend
3. JRuby Backend

The main goal of the project is to have complete support for the double data type. I will implement the Complex data type if all the goals are achieved early. Otherwise, the architecture of the application will be such that the Complex data type can be easily added.

## Mid Term deliverables

For the mid term review I intend to release the Arrayfire gem with complete support for arrays and matrices. The major goals would be:
* Initialization of Af_Array(1 dimension and 2 dimension/matrix)
* Indexing and slicing of Af_Array
* Elementwise_operators for Af_Array
* BLAS functionalities for Af_Array
* LAPACK functionalities for Af_Array
* Utilities for Af_Array

**Initialization of Af_Array(1 dimension and 2 dimension/matrix)**

The ArrayFire-python wrapper is not great at memory allocation. I will use the NMatrix/NArray strategy to optimize memory use.

MRI backend : Af_Array will use a C extension to store the dimension and elements of array. Like NMatrix, C++ would be mostly used to write the Ruby backend. 

If a templated global C++ function needs to be accessed from C (e.g., for either API or the Ruby interface), the following convention is utilized(*borrowed from NMatrix*):
* The C++ function is placed in a namespace (e.g., namespace af { }) or is declared static if possible. The C function receives the prefix af_, e.g., af_multiply() (this function also happens to be static).
* C macros are capitalized and generally have the prefix AF_, as with AF_DTYPE().
* C functions (and macros, for consistency) are placed within extern "C" { } blocks to turn off C++ mangling.
* C macros (in extern blocks) may represent C++ constants (which are always defined in namespace af {} or a child thereof).

I will define ArrayFire-specific allocation macros that mirror the ruby ones(*borrowed from NMatrix*).AF_ALLOC(type), AF_CONSERVATIVE and AF_FREE(type) would be used to manage memory. More information can be found[here](https://github.com/SciRuby/nmatrix/wiki/NMatrix-Developer-Guide).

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

## Final Term deliverables

For the final term review I intend to build the OpenCL backend for NMatrix using the ArrayFire gem and integrate it into the main code base. Also, I will produce test result for running mixed_models(LMM) with the new NMatrix gem on Intel Xeon Phi supercomputers.

The major goals would be:
* NMatrix with an OpenCL backend
* Test mixed_models(LMM) gem to use NMatrix with OpenCL backend


**NMatrix with an OpenCL backend**

This is going to be tricky as we need to implement OpenCL backend for Ruby/JRuby. The code
for OpenCL backend will reside in ext/opencl directory. The issue with Numpy and PyCUDA
libraries is they are not properly linked which creates overhead due to copying when running Numpy with
GPU.
  
Copying data from NMatrix object to an Af_Array would be implemented using the C code as its 
a lot faster than Ruby code. Similarly, java methods would be used to copy data in case
of JRuby. 

In the nmatrix/lib/opencl directory there would be all the NMatrix wrappers that call the
ArrayFire-rb equivalents. The frontend decides to call BLAS and LAPACK(CPU) routines
or ArrayFire methods.

For example, if I need to configure NMatrix#det to use ArrayFire I just need to
add the following code in lib/nmatrix/nmatrix-opencl.rb
```ruby
class NMatrix
  def det
    af = Af_Array.new(@shape,@s)
    af.det
  end
end
```

The final outcome should be that any program that uses NMatrix can switch to GPU by
adding:
```ruby
require 'nmatrix/nmatrix-opencl'
```

Next, add changes to NMatrix tests. All the tests for NMatrix should be cleared.

**Test mixed_models(LMM) gem to use NMatrix with OpenCL backend**

When NMatrix is ready with an OpenCL backend, I will get all the tests for
mixed_models to pass. NMatrix is a dependency for mixed_models gem. I would have make
just a few changes to get mixed_models running on OpenCL.
Next, I would be testing it on Knoxville and New Orleans supercomputer with the help of my mentors.

## Optional Deliverables

These can also be done outside the grant period:
* Release docs for the ArrayFire gem. 
* Write blog posts explaining how to utilize the ArrayFire gem for High Performance Computing. This will involve writing iruby notebooks. 

## Mentorship

The following people are enthusiastic about my project and will mentor
me:

* Pjotr Prins: with Ruby since [2002](http://www.linuxjournal.com/article/5915), has access to TESLA's
  and the Knoxville supercomputer and mentors students annually for the
  SciRuby foundation
* John Woods: rocket scientist at @Int_Machines and leader of the
  SciRuby foundation
* Alexej Gossman: author of LMM for Ruby and has access to
  the New Orleans supercomputer
* Naoki Nishida: author of interactive web based plots for Ruby
* Charles Nutter: does headius need introduction?

# Future Work

After the grant period I intend to add more functionality to
the ArrayFire gem by adding wrappers for Signal Processing and
Statistics. In the future, Ruby will have its own rich machine-learning
libraries like sci-kit learn. The ArrayFire gem would certainly contribute a lot
to the performance of these libraries.
