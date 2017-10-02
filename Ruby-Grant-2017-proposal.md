# Contact information

Name : Prasun Anand

Email : prasunanand.bitsp@gmail.com

Github Username: [prasunanand](https://github.com/prasunanand)

Blog : [www.prasunanand.com](http://www.prasunanand.com)

Phone : 

# Brief biography

I am an active SciRuby contributor. Currently, I work as a software engineer for [Genenetwork](http://genenetwork.org) working on
High Performance Genome scans for GWAS studies.  

**Qualifications:** 

1. M.Sc. Biological Sciences

   2012 - 2017, Birla Institute of Technology and Science, Pilani
2. B.E. Chemical Engineering
   
   2012 - 2017, Birla Institute of Technology and Science, Pilani

**Work Experience:**

I worked twice as a GSoC student with Ruby Science Foundation. During GSoC 2016, I worked on [Port NMatrix to JRuby](https://summerofcode.withgoogle.com/archive/2016/organizations/6193060446732288/). During GSoC 2017, I worked on [Creating the fastest math libraries for Ruby using GPU through ArrayFire and OpenCL](https://summerofcode.withgoogle.com/projects/#5070443972132864). Last year and currently, I have been working with Genenetwork on "Faster-LMM-D", an opensource software that helps in GWAS studies. Faster-LMM-D is written in D under active development, and has an outstanding performance, compared to other GWAS tools. It is the only GWAS tool with multi-core support and GPU support across all hardware.

Previously, I have contributed to Javascript projects with Jquery foundation and BioJavascript.    

**Projects:**
1. ArrayFire-rb
2. ArrayFire-d
3. NMatrix
4. CUDA_d
4. Faster-LMM-D
5. gperftools
6. RbCUDA

**Talks and Presentations:**
1. Speaker at Ruby Conference India, 2017 to talk about [Scientific Computing on JRuby](http://rubyconfindia.org/program/#prasun-anand).

   [Slides](https://www.slideshare.net/PrasunAnand2/scientific-computing-on-jruby)| [Video](https://www.youtube.com/watch?v=mZEZ13nr-LQ)
2. Speaker at Ruby DevRoom at FOSDEM, 2017 to talk about [Scientific Computing on JRuby](https://fosdem.org/2017/schedule/event/ruby_scientific_computing_on_jruby/)

   [Slides](https://www.slideshare.net/PrasunAnand2/fosdem2017-scientific-computing-on-jruby)| [Video](https://video.fosdem.org/2017/K.4.201/ruby_scientific_computing_on_jruby.mp4)

3. Presented a poster on [Faster Linear Mixed Models (LMM) ](https://github.com/prasunanand/faster_lmm_d) for online GWAS omics analysis​ at [Complex Trait Community Conference 2017, Memphis, Tennessee, USA](http://www.complextrait.org/ctc2017/).

   [Poster](https://github.com/prasunanand/resume/blob/master/CTC_2017_Poster_Faster_LMM_D.pdf) 

4. Talk selected for [RubyConf Indonesia](http://ruby.id/conf/2017/) on High Performance GPU computing with Ruby.

5. Speaker at Ruby World Conference, 2017, Matsue, Japan to talk about [GPU computing with Ruby](http://2017.rubyworld-conf.org)

6. Speaker at RubyConf 2017, New Orleans, USA to talk about [High Performance GPU computing with Ruby](http://rubyconf.org)

# Project Title

GPU-accelerated Libraries for Ruby to handle very large datasets. 

# Abstract

Few people realise it, but even the modest computers today, including mobile phones, have powerful GPUs. And these GPUs can be used serially and in parallel to CPUs, potentially delivering awesome performance.

In this project, I want to make it possible to combine the beauty of Ruby with transparent GPU processing with 
minimal overheads, so that software developers can easily use that power when available, and farm out computations transparently to GPU and CPU. 

This will work on Nvidia hardware running on client computers and on servers that make use of TESLA's.

# Background

Ruby being so old and a mature programming is still not preferred for Scientific Computing, mostly because it can’t handle large datasets . I created ArrayFire gem which has an outstanding performance and gem can be run on clusters and handle real world problems by crunching huge datasets.

CUDA® is a parallel computing platform and programming model invented by NVIDIA. With CUDA, engineers and scientists harness the enormous computing power of graphics processing units (GPUs) through commonly used languages including C, C++, Fortran, Python and MATLAB. GPU-accelerated applications run the sequential part of their workload on the CPU – which is optimized for single-threaded performance – while using CUDA to execute the compute intensive portion of the application on the GPU. GPU-accelerated applications perform many times faster than CPUs.(Source: https://developer.nvidia.com/cuda-zone)

A list of CUDA GPUs can be found [here](https://developer.nvidia.com/cuda-gpus).


**CUDA libraries**

Nvidia has been developing a lot of GPU accelerated libraries for linear algebra(CUDA, cuBLAS, cuSolver), Random Number Generation(cuRand), fast-fourier transform(cuFFT), Parallel Primitives and Data Structures(Thrust) and image processing (NVIDIA Performance Primitives Library). Many Python/Julia/C++ libraries are being built on top of these libraries. RbCUDA would fill this gap in the Ruby ecosystem making it a highly-preferable option for GPU computing. 

**Ruby Ecosystem**

In this project, I would like to take another step to **strengthen the Ruby ecosystem for Scientific software**. The RbCUDA gem that I intend to develop would provide more flexibility and power to a programmers/researchers/scientists to harness and optimize their solutions for GPU computing and run across all CUDA powered hardwares. RbCUDA interface with ** NMatrix, Numo::Narray and ArrayFire** will make it easily adopted by Rubyists.

The main objective of RbCUDA would be:

1. Map all of CUDA into Ruby
2. Ready-made on-GPU linear algebra, reduction, scan using cuBLAS, cuMath, cuSolver libraries.
3. Random Numer generator using cuRand
4. Near-zero wrapping overhead.
5. CUDA profiler for Ruby.

In the near future:

6. Fast-fourier transform(cuFFT)
7. Parallel Primitives and Data Structures(Thrust)
8. Image processing (NVIDIA Performance Primitives Library).

**ArrayFire versus RbCUDA**

ArrayFire gem has an outstanding performance. However, ArrayFire provides a lot of abstraction making it very easy for GPU programmers to use, but it takes away the freedom to control the hardware. Also, it takes away the freedom of optimizing. RbCUDA library will provide maximum control over GPU hardware with near zero overheads.
Ruby bindings will just make it easy to use the CUDA apis.

ArrayFire development is focused, on optimizing functionalities like  faster data-transfer and reducing memory bank conflicts. However, the control over these optimizations will make RbCUDA a more viable option for
Big Data computations.

**RbCUDA versus Python alternatives**

[PyCUDA](https://github.com/inducer/pycuda), [CuPy](https://github.com/cupy/cupy)(chainer), [scikit-cuda](https://github.com/lebedov/scikit-cuda) libraries are the Python bindings for CUDA.

CuPy is the core of Chainer, a deep-learning framework and Scikit-cuda is the core of Scikit-learn for handling GPU tensors.

[sgc-ruby-cuda](https://github.com/xman/sgc-ruby-cuda) is an existing alternative for CUDA Ruby bindings. However, this library just helps in executing custom kernels. It also doesn't have support cuBLAS, and other 
cuMath libraries.


**Grant Period**

During the grant period, I will create support for writing customized CUDA kernels for GPU computing and running them in a pure Ruby ecosystem. Next, I will create Ruby bindings for cuBLAS, cuBLASXT, cuSolver, cuRand. I will
create a comprehensive list of blog posts and examples that will help other Rubyists build other libraries on top of it.


**Practical Usage**

Once `RbCUDA` is ready, it will power [cuDNN Accelerated Frameworks](https://developer.nvidia.com/cudnn) written in Ruby.  I will use RbCUDA to add GPU support to BioRuby gems. [Bio::FasterLmmD](https://github.com/prasunanand/bio-faster_lmm_d) would be the first to use `RbCUDA` at its core for GPU acceleration, delivering great performance on all Nvidia Hardware.

Currently, [Faster-LMM-D](https://github.com/prasunanand/faster_lmm_d) uses ArrayFire-D for GPU support across all GPU devices. It uses cuda_d for GPU support on Nvidia hardware specifically. Faster-LMM-D using cuda_d backend is 1.5 times faster than Faster-LMM-D using `ArrayFire` backend on a Nvidia GTX 750Ti GPU.   

RbCUDA is faster than ArrayFire gem( see the benchmarks section). For custom kernels, RbCUDA would be a more favorable option over ArrayFire, as it will provide more control over hardware.

A lot of  Bioinformatics projects prefer Python because they can provide their software as a Web API using django/flask and Scientific Python libraries. With **Rails/Sinatra and NMatrix/ Narray and RbCUDA**, we create a similar stack for researchers to use Ruby for their projects.

# Codebase
https://github.com/prasunanand/rbcuda

# Technical Overview

## Dtypes and Array Dimensions

I will work with only with `double` dtype during the grant period. Arrays upto 3 dimesions would be supported.

## Array Size

CuBLAS and CuMath libraries allow array/matrix operations exceeding GPU RAM. It contains a number of critical matrix operations, which we can apply to different sized matrices in real life scenarios.

## Project Layout

The project layout is as follows


```
rbcuda
└── ext
    └── rbcuda
        ├── blas
        │   ├── cublas_api.c
        │   ├── cublas.c
        │   ├── cublas_v2.c
        │   └── cublasXt.c
        ├── driver
        │   └── driver.c
        ├── elementwise
        │   ├── arithmetic.c
        │   ├── exponential.c
        │   ├── hyperbolic.c
        │   ├── kernel.cu
        │   ├── kernel.ptx
        │   ├── numeric.c
        │   └── trigonometric.c
        ├── extconf.rb
        ├── interfaces
        │   ├── narray.c
        │   └── nmatrix.c
        ├── internals
        │   ├── cuda.c
        │   ├── cuda_defines.c
        │   ├── cuda_runtime_api.c
        │   └── vector_types.c
        ├── mkmf.rb
        ├── profiler
        │   └── cuda_profiler_api.c
        ├── random
        │   └── curand.c
        ├── rbcuda.cpp
        ├── rbcuda.h
        ├── ruby_rbcuda.c
        └── solver

```

## Internals

* [extconf.rb]() uses the `NMatrix` way of handling `C/C++` files.
* `GPU_Array` a GPU side array will use a C struct called as `dev_ptr` to store the elements of array on GPU. Like `NMatrix`, C++ would be mostly used to write the Ruby backend to adhere to DRY principles.

* If a templated global C++ function needs to be accessed from C (e.g., for either API or the Ruby interface), the following convention is utilized(borrowed from NMatrix):

* The C++ function is placed in a namespace (e.g., namespace rb_ { }) or is declared static if possible. The C function receives the prefix rb_, e.g., rb_cudamemalloc() (this function also happens to be static).

* C macros are capitalized and generally have the prefix RB_, as with RB_CUDTYPE().
* C functions (and macros, for consistency) are placed within extern "C" { } blocks to turn off C++ mangling.
* C macros (in extern blocks) may represent C++ constants (which are always defined in namespace af {} or a child thereof).

## Custom Kernel Code (Map all CUDA into Ruby)
In production, most of the times, scientific software require custom kernel code that suites to its needs.
`RbCUDA` will provide the ease of running kernel from a Ruby file, on the fly. The kernel code would be dynamically compiled and run on the GPU hardware to manipulate the array pointers.

ArrayFire doesn't allow injecting a kernel. However, with RbCUDA, a function can be plugged in the ArrayFire code using `ArrayFire::CUDA` class.

Currently, I have wrote an [example](https://github.com/prasunanand/rbcuda/blob/master/examples/kernel_add.rb) that illustrates matrix addition by injecting a kernel with `matSum` function. I am working on generalising it now to handle all possible use cases.

The main logic of injecting custom kernel can be found in the following code from file
[ext/rbcuda/driver/driver.c](https://github.com/prasunanand/rbcuda/blob/master/ext/rbcuda/driver/driver.c) and
[examples/kernel_add.rb]()

```ruby
def self.compile(src_str)
      src_file = Tempfile.new(["kernel_src", ".cu"])
      src_file.write(src_str)
      src_file.close

      out_file = Tempfile.new(["kernel", ".ptx"])
      out_file.close

      case RbConfig::CONFIG['target_os']
          system %{nvcc -ptx -Xcompiler -fPIC #{src_file.path} -o #{out_file.path}}
      end

      out_file
  end
```
`self.compile` takes the kernel code and writes it into a temp file. Next it tries to compile it into a `.ptx` file using `nvcc`. The `.ptx` file is then injected as `CuModule` in a specified context. This code is being generalized to make it more easy for a Ruby programmer for working with CUDA kernels. 

```ruby
Driver = rb_define_class_under(RbCUDA, "Driver", rb_cObject);
rb_define_singleton_method(Driver, "test_kernel", (METHOD)test_kernel, 1);

void initCUDA(char* module_file){
    int deviceCount = 0;
    CUresult err = cuInit(0);
    int major = 0, minor = 0;

    if (err == CUDA_SUCCESS)
        checkCudaErrors(cuDeviceGetCount(&deviceCount));

    if (deviceCount == 0) {
        fprintf(stderr, "Error: no devices supporting CUDA\n");
        exit(-1);
    }

    // get first CUDA device
    checkCudaErrors(cuDeviceGet(&device, 0));
    char name[100];
    cuDeviceGetName(name, 100, device);
    printf("> Using device 0: %s\n", name);

    // get compute capabilities and the devicename
    checkCudaErrors( cuDeviceComputeCapability(&major, &minor, device) );
    printf("> GPU Device has SM %d.%d compute capability\n", major, minor);

    checkCudaErrors( cuDeviceTotalMem(&totalGlobalMem, device) );
    printf("  Total amount of global memory:   %llu bytes\n",
           (unsigned long long)totalGlobalMem);
    printf("  64-bit Memory Address:           %s\n",
           (totalGlobalMem > (unsigned long long)4*1024*1024*1024L)?
           "YES" : "NO");

    err = cuCtxCreate(&context, 0, device);
    if (err != CUDA_SUCCESS) {
        fprintf(stderr, "* Error initializing the CUDA context.\n");
        cuCtxDetach(context);
        exit(-1);
    }

    err = cuModuleLoad(&module, module_file);
    if (err != CUDA_SUCCESS) {
        fprintf(stderr, "* Error loading the module %s\n", module_file);
        cuCtxDetach(context);
        exit(-1);
    }

    err = cuModuleGetFunction(&function, module, kernel_name);

    if (err != CUDA_SUCCESS) {
        fprintf(stderr, "* Error getting kernel function %s\n", kernel_name);
        cuCtxDetach(context);
        exit(-1);
    }
}
``` 


## Interfaces:

Use NMatrix/ Numo::NArray for storing CPU side arrays.
The first choice is using NMatrix.

**From CPU to GPU:** Every NMatrix array can be stored on the gpu memory by copying data to the GPU.
NMatrix#to_dev_ary will return a pointer to the gpu array.

```ruby
  cNMatrix = rb_define_class("NMatrix", rb_cObject);
  rb_define_method(cNMatrix, "to_dev_array", (METHOD)rb_nmatrix_to_gpu_ary_method, 0);
```

```ruby
extern VALUE rb_nmatrix_to_gpu_ary_method(VALUE nmatrix) {
  if (NM_DIM(nmatrix) > 3) {
    rb_raise(rb_eStandardError,
      "NMatrix must not have greater than 4 dimensions.");
  }

  if (NM_DTYPE(nmatrix) == nm::FLOAT64) {
    return Data_Wrap_Struct(Dev_Array, NULL, rbcu_free, rb_nmatrix_to_dev_ary(nmatrix));
  }
  else {
    rb_raise(rb_eStandardError,
      "NMatrix should be either :complex64, :complex128, :int32 or :float64 type.");
  }
  return Qnil;
}


dev_ptr* rb_nmatrix_to_dev_ary(VALUE nm) {
  DENSE_STORAGE* nmat = NM_STORAGE_DENSE(nm);
  dev_ptr* ptr = ALLOC(dev_ptr);

  if (nmat->dtype != nm::FLOAT64) {
    rb_raise(rb_eStandardError, "requires dtype of :float64 to convert to an Af_Array");
  }

  cudaMemcpy((void*)ptr->carray, (void*)nmat->elements, sizeof(double) * nmat->count, cudaMemcpyHostToDevice);

  return ptr;
}

```
**From GPU to CPU:** Once the computation is done, copy the `Dev_Array`'s `dev_ptr` and store it in a `NMatrix` struct.

```ruby
Dev_Array = rb_define_class_under(RbCUDA, "Dev_Array", rb_cObject);
rb_define_method(Dev_Array, "to_nmatrix", (METHOD)rb_dev_ary_to_nmatrix, 1);
```

```
static VALUE rb_dev_ary_to_nmatrix(VALUE self, VALUE shape) {
  dev_ptr* ptr;
  Data_Get_Struct(self, dev_ptr, ptr);

  size_t* shape_ary = ALLOC_N(size_t, 2);
  size_t count = 1;
  for (size_t index = 0; index < 2; index++) {
    shape_ary[index] = (size_t)NUM2LONG(RARRAY_AREF(shape, index));
    count *= (size_t)NUM2LONG(RARRAY_AREF(shape, index));
  }
  size_t size = sizeof(double)*count;

  double* elements = ALLOC_N(double, count);

  cudaMemcpy((void*)elements, (void*)ptr->carray, sizeof(double)*count, cudaMemcpyDeviceToHost);

  return rb_nmatrix_dense_create(nm::FLOAT64, shape_ary, 2, elements, (int)count);
}
```
Similarly, I will add interface for `Numo::NArray`.

## Runtime

The RbCUDA::CUDA module is responsible for binding the CUDA runtime to Ruby.
`cudaSetDevice`, `cudaGetDevice`, `cudaMalloc`, `cudaFree` are the main methods that we need for setting a GPU
device, transferring data between host and device(gpu) memory.

The implementation is as follows:

```ruby

typedef struct DEV_PTR
{
  double* carray;
}dev_ptr;

Runtime = rb_define_module_under(RbCUDA, "Runtime");
rb_define_singleton_method(Runtime, "cudaMalloc", (METHOD)rb_cudaMalloc, 1);
rb_define_singleton_method(Runtime, "cudaMemcpy", (METHOD)rb_cudaMemcpy, 4);
rb_define_singleton_method(Runtime, "cudaFree", (METHOD)rb_cudaFree, 1);

static VALUE rb_cudaMalloc(VALUE self, VALUE shape){
  dev_ptr* ptr = ALLOC(dev_ptr);
  size_t count = 1;
  for (size_t index = 0; index < 2; index++) {
    count *= (size_t)NUM2LONG(RARRAY_AREF(shape, index));
  }
  size_t size = sizeof(double)*count;
  cudaMalloc((void **)&ptr->carray, size);
  return Data_Wrap_Struct(Dev_Array, NULL, rbcu_free, ptr);
}

static VALUE rb_cudaMemcpy(VALUE self, VALUE dest_array, VALUE source_ary, VALUE count_val, VALUE kind){
  cudaMemcpyKind flag = rbcu_memcopy_kind(kind);
  size_t count = NUM2UINT(count_val);

  if(flag == cudaMemcpyHostToDevice){
    dev_ptr* ptr;
    Data_Get_Struct(dest_array, dev_ptr, ptr);
    double* host_array = ALLOC_N(double, count);
    for (size_t index = 0; index < count; index++) {
      host_array[index] = (double)NUM2DBL(RARRAY_AREF(source_ary, index));
    }

    cudaMemcpy((void*)ptr->carray, (void*)host_array, sizeof(double)*count, rbcu_memcopy_kind(kind));
  }else{
    dev_ptr* ptr;
    Data_Get_Struct(source_ary, dev_ptr, ptr);
    double* host_array = ALLOC_N(double, count);
    cudaMemcpy((void*)host_array, (void*)ptr->carray, sizeof(double)*count, rbcu_memcopy_kind(kind));
    VALUE* tem = ALLOC_N(VALUE, count);
    for (size_t index = 0; index < count; index++){
      tem[index] = DBL2NUM(host_array[index]);
    }
    dest_array = rb_ary_new4(count, tem);
    return dest_array;
  }
  return Qnil;
}

```
Similarly, I will be adding other bindings for `cuda_runtime_apis`. 


## CuBLAS library:
Matrix Multiplication
Nvidia provides readymade matrix multiplication for generalised use cases. Matrix Multiplication
is definitely a critical part of a solution to any big data problem. CuBLAS provides `cublasDgemm`(doubles)
and `cublasDgemmBatched`. Next is cuBLASXT providing `cublasXtDgemm` routine that takes advantage of multiple
CPUs on clusters for matrix multiplication.

Implementation of `cublasDgemm` is as follows:

```ruby
typedef struct RB_CUBLAS_HANDLE
{
  cublasHandle_t handle;
}rb_cublas_handle;

CuBLAS_v2 = rb_define_module_under(RbCUDA, "CuBLAS_v2");
rb_define_singleton_method(CuBLAS_v2, "cublasCreate_v2", (METHOD)rb_cublasCreate_v2, 0);
rb_define_singleton_method(CuBLAS_v2, "cublasDgemm_v2", (METHOD)rb_cublasDgemm_v2, 14);
rb_define_singleton_method(CuBLAS_v2, "cublasDestroy_v2", (METHOD)rb_cublasDestroy_v2, 1);

static VALUE rb_cublasCreate_v2(VALUE self){
  rb_cublas_handle* handler = ALLOC(rb_cublas_handle);;
  cublasCreate_v2(&handler->handle);
  return Data_Wrap_Struct(CuBLASHandler, NULL, rbcu_free, handler);
}

static VALUE rb_cublasDgemm_v2(VALUE self, VALUE handler_val, VALUE transa, VALUE transb,
                                VALUE m, VALUE n, VALUE k, VALUE alpha_val,
                                VALUE a_val, VALUE lda, VALUE b_val, VALUE ldb,
                                VALUE beta_val, VALUE c_val, VALUE ldc){
  rb_cublas_handle* handler;
  Data_Get_Struct(handler_val, rb_cublas_handle, handler);
  dev_ptr* ptr_a;
  dev_ptr* ptr_b;
  dev_ptr* ptr_c;
  Data_Get_Struct(a_val, dev_ptr, ptr_a);
  Data_Get_Struct(b_val, dev_ptr, ptr_b);
  Data_Get_Struct(c_val, dev_ptr, ptr_c);

  const double alf = 1;
  const double bet = 0;
  const double *alpha = &alf;
  const double *beta = &bet;

  cublasDgemm_v2(handler->handle, rbcu_cublasOperation_t(transa), rbcu_cublasOperation_t(transb),
                                  NUM2INT(m), NUM2INT(n), NUM2INT(k), ptr_a->carray, NUM2INT(lda), 
                                  ptr_b->carray, NUM2INT(ldb), beta, ptr_c->carray, NUM2INT(ldc));
  return Qnil;
}
static VALUE rb_cublasDestroy_v2(VALUE self, VALUE handler_val){
  rb_cublas_handle* handler;
  Data_Get_Struct(handler_val, rb_cublas_handle, handler);
  cublasDestroy_v2(handler->handle);
  return Qnil;
}
```
An example Ruby program that can be used for matrix multiplication can be found [here](https://github.com/prasunanand/rbcuda/blob/master/examples/matmul.rb).

## Elementwise operations

Rb_CUDA would have inbuilt readymade functions for Elementwise operations. `Arithmetic#method` will provide such functionality.

The following Elementwise operations would be supported.

1. Basic Arithmetic operations: +,-, *, /, >>, <<
2. Exponential and logarithmic functions: exp, log, expm1, log1p, etc.
3. Hyperbolic functions: sinh, cosh, tanh, etc.
4. Logical operations: &&, ||, |, &, <, >, <=, >=,==, !
5. Numeric functions: floor, round, min, max, etc.
6. Trigonometric functions: sin, cos, tan, etc.

I have created a rough example of implementing Arithmetic operations.

`cblasdgeam` can be used for adding two vectors. However, there are no such routines for other elementwise operations.

I am injecting `.ptx` code into `CUDAContext` and launching a function. Currently, I am getting garbage value when I copy data from GPU to CPU after `launchkernel` operation. I am working on it. Its a **work in progress**. When it is ready, it  can be expected as the fastest set of routines for Elementwise operations.

```ruby
 Arithmetic = rb_define_module_under(RbCUDA, "Arithmetic");
 rb_define_singleton_method(Arithmetic, "add", (METHOD)rb_elementwise_addition, 3);
```
```cu
+extern "C" {
   __global__ void Vector_Addition(int *a, int *b, int *c)
   {
     int tid = blockIdx.x;
     if (tid < 100)
         c[tid] = a[tid] + b[tid];
   }
 }
```

```ruby
static VALUE rb_elementwise_addition(VALUE self, VALUE array1_val, VALUE array2_val, VALUE size){

  char* module_file = "/home/prasun/dev/rbcuda/ext/rbcuda/elementwise/kernel.ptx";
  char* kernel = "Vector_Addition";
  dev_ptr* ptr_a;
  dev_ptr* ptr_b;
  dev_ptr* ptr_c = ALLOC(dev_ptr);
  Data_Get_Struct(array1_val, dev_ptr, ptr_a);
  Data_Get_Struct(array2_val, dev_ptr, ptr_b);

  cudaMalloc((void **)&ptr_c->carray, sizeof(double) * NUM2INT(size));
  initCUDA(module_file, kernel);

  printf("# Running the kernel...\n");

  // initialize
  printf("- Initializing...\n");
  initCUDA(module_file, kernel);

  // allocate memory
  runKernel2(ptr_a->carray, ptr_b->carray, ptr_c->carray);

  printf("# Kernel complete.\n");
  finalizeCUDA();

  double elements[100];

  cudaMemcpy((void*)elements, (void*)ptr_c->carray, sizeof(double)* NUM2UINT(size), cudaMemcpyDeviceToHost);
  for (int i = 0; i < 100; ++i)
  {
    printf("%d\n", elements[i]);
  }

  return Data_Wrap_Struct(Dev_Array, NULL, rbcu_free, ptr_c);
}

```


## CuRand library
`CuRand` library is used for Random Number Generation on the GPU on the basis of the engine and seed.

CUDA provides following Random engines:

1. Mersenne Twister MTGP
2. CURAND_RNG_PSEUDO_PHILOX4_32_10
3. CURAND_RNG_QUASI_SOBOL64
4. CURAND_RNG_QUASI_SCRAMBLED_SOBOL
5. XORWOW

I will add support for all of them.

## CuSolver library

The `CuSolver` library provides a set of routines similar to `Lapack` for factorizing a matrix and solving a
system of equations.

The major features would be:

1. LU Decomposition
2. QR decomposition
3. SV decomposition
4. Cholesky decomposition
5. Eigen Decomposition
6. Determinant calculation
7. Solve a system of equations

The bindings would be implemented in the same way as CuBLAS apis.

## Profiler

CUDA profilers apis is a critical part of understanding the code and optimizing it. I have completely implemented the Profiler apis.

```ruby
Profiler = rb_define_module_under(RbCUDA, "Profiler");
rb_define_singleton_method(Profiler, "cudaProfilerInitialize", (METHOD)rb_cudaProfilerInitialize, 3);
rb_define_singleton_method(Profiler, "cudaProfilerStart", (METHOD)rb_cudaProfilerStart, 0);
rb_define_singleton_method(Profiler, "cudaProfilerStop", (METHOD)rb_cudaProfilerStop, 0);

static VALUE rb_cudaProfilerInitialize(VALUE self, VALUE config_file_val, VALUE output_file_val, VALUE output_mode_val){
  char* config_file = StringValueCStr(config_file_val);
  char* output_file = StringValueCStr(output_file_val);
  cudaProfilerInitialize(config_file, output_file, rb_cuda_output_from_rbsymbol(output_mode_val));
  return Qtrue;
}

static VALUE rb_cudaProfilerStart(VALUE self){
  cudaProfilerStart();
  return Qtrue;
}

static VALUE rb_cudaProfilerStop(VALUE self){
  cudaProfilerStop();
  return Qtrue;
}

```

Output of profiling [the matrix multiplication code](https://github.com/prasunanand/rbcuda/blob/master/examples/profiler.rb)
```json
# CUDA_PROFILE_LOG_VERSION 2.0
# CUDA_DEVICE 0 GeForce GTX 750 Ti
# CUDA_CONTEXT 1
# TIMESTAMPFACTOR 14e96c24317d8324
method,gputime,cputime,occupancy
method=[ memcpyHtoD ] gputime=[ 16.544 ] cputime=[ 18.705 ] 
method=[ memcpyHtoD ] gputime=[ 16.288 ] cputime=[ 22.089 ] 
method=[ memcpyHtoD ] gputime=[ 1.216 ] cputime=[ 6.923 ] 
method=[ _Z19gemm_kernel2x2_coreIdLb0ELb0ELb0ELb0ELb0EEvPT_PKS0_S3_iiiiiiS1_S1_S0_S0_i ] gputime=[ 76.736 ] cputime=[ 11.967 ] occupancy=[ 0.469 ] 
method=[ _Z19gemm_kernel2x2_coreIdLb0ELb0ELb0ELb0ELb0EEvPT_PKS0_S3_iiiiiiS1_S1_S0_S0_i ] gputime=[ 73.024 ] cputime=[ 6.485 ] occupancy=[ 0.469 ] 
method=[ _Z19gemm_kernel2x2_coreIdLb0ELb0ELb0ELb0ELb0EEvPT_PKS0_S3_iiiiiiS1_S1_S0_S0_i ] gputime=[ 72.928 ] cputime=[ 5.739 ] occupancy=[ 0.469 ] 
method=[ _Z19gemm_kernel2x2_coreIdLb0ELb0ELb0ELb0ELb0EEvPT_PKS0_S3_iiiiiiS1_S1_S0_S0_i ] gputime=[ 72.928 ] cputime=[ 5.725 ] occupancy=[ 0.469 ] 
method=[ _Z19gemm_kernel2x2_coreIdLb0ELb0ELb0ELb0ELb0EEvPT_PKS0_S3_iiiiiiS1_S1_S0_S0_i ] gputime=[ 72.896 ] cputime=[ 5.701 ] occupancy=[ 0.469 ] 
``` 
(Note: The unit of time is microsecond).


## TDD and Documentation

I will use `minitest` for Test Driven Development. 

The test-suite can be found [here](https://github.com/prasunanand/rbcuda/tree/master/test).

I will use `rdocs` for documenting my code.

## Targeted Functionality for End-User

The [examples folder](https://github.com/prasunanand/rbcuda/tree/master/examples) showcase the ease of using RbCUDA. This syntax is very "Ruby like". 

# Benchmarks
![rbcuda_gemm](https://github.com/prasunanand/resume/blob/master/img/rbcuda/rbcuda_gemm.png)

(Note: The above benchmarks have been done on an AMD FX 8350 octacore processor and Nvidia GTX 750Ti GPU. CUDA backend of ArrayFire was used with double floating points.)

**Result**

RbCUDA is the fastest of all the Ruby libraries. The time taken for matrix multiplication is 
0.000017s on my machine. The plain C code takes me 0.000013s for this calculation.

RbCUDA is 24x faster than ArrayFire for matrix multiplication,
Most of the speed gain going straight to CUDA is probably from removing an
interaction layer (and buffers) as well as how the data is organized and fed to the 
underlying architecture.

Hence, an overhead of 0.000004s over plain C code makes, it highly efficient Maths library in Ruby.

# Timeline

**30th Oct - 10th Nov**

* Add bindings for methods Cuda and Cuda Runtime header files. 
* This will help in adding support for creating cuda streams, create cuda context, load a ptx file into context and launch kernel. 
* The cuda.h headers also include APIS to work with Graphics. I would not work on Graphics APIS. 
* I will create a `RbCUDA::Device` class to query the GPU devices available to the host.  

**11th Nov - 20th Nov**

* Memory Management: I will add APIs to set the `buffer-size` for `Cudastream` 
* When the CUDA headers are in place, I will build complete support for writing `custom` kernels.
* This would be a critical phase as I would need to create examples for working with `blocks` and `grids`. 

**21st Nov - 30th Nov**

* Add bindings for cublas for calculating matrix transpose, matrix norms, batched matrix multiplication.
* Add bindings for vector rotation and transformation. 

**1st Dec - 10th Dec**

* Add bindings for cublas operations that are batched.
* Add bindings for cublasXT.
* Add binding for matrix addition `geam` routine. 

**11th Dec - 20th Dec**

* Add support for Elementwise operations using kernels.
* Build support for logarithmic, exponential, bitwise operations, etc.
* Optimize the kernels for maximum support

**21st Dec - 3rd Jan**

* Documentation and Examples.
* Optimization and Benchmarks.
* Refactor the code and write blogs.

**Mid-Term Deliverables(Jan 4, 2018)**
1. CUDA APIs
2. CUDA Runtime APIs
3. Custom kernels for CUDA
4. CuBLAS
5. CuBLASXT
6. Arithmetic Routines for RbCUDA

**5th Jan - 15th Jan**

* Add bindings for CuRand library
* Add support for different random engines.

**16th Jan - 25th Jan**

* Add bindings for CuSolver library
* Add support for LU, SVD, QR, Cholesky factorization.

**16th Jan - 5th Feb**

* Add support for Eigen decomposition
* Add bindings for calculating determinants.
* Add solve routines. 

**6th Feb - 15th Feb**
* Interface RbCUDA with ArrayFire using `ArrayFire::CUDA` class.
* Interface RbCUDA with NArray to make it more easily adoptable for Ruby developers.

**16th Feb - 25th Feb**

* Work on Bio::FasterLmmD to showcase the use of RbCUDA gem. (This will be an optional deliverable
if I am unable to keep up with other tasks).
* Buffer period.

**26th Feb - 9th March**

* Documentation and Examples
* Optimization and Benchmarks
* Refactor the code and write blogs.

**Final Deliverables (Mar 10, 2018)**

1. CuRand
2. CuSolver
3. RbCUDA - ArrayFire interface
4. RbCUDA - NMatrix interface
5. Bio::FasterLmmD (Optional)

# Future-work
The future work involves working on cuFFT support. Next, we could add support for CUDA Graphics libraries and Image Processing libraries. 


# Technical Advisor
I have asked my GSoC mentor Pjotr Prins to advise me on the project. 
He is associated with BioRuby project and the Director of Genenetwork.

[Website](http://thebird.nl) 