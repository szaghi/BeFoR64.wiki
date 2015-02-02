To start using BeFoR64, you must import its main module:
```fortran
USE Lib_Base64
```
Now you have all the procedures for encoding/decoding your Fortran data into base64 ascii code.

### Encode

#### 1. Define a varying length string
By default, BeFoR64 encodes data into a varying length string, thus the compiler used must support such a Fortran (2003+) feature.

```fortran
character(len=:), allocatable:: code64 ! base64 encoded string
```

#### 2. Encode your data
Then, you can encode your Fortran data into a base64 ascii code. Presently, only numbers (integer and real of any kinds) are supported (both scalar and array). The calling signature is:

```fortran
call b64_encode(n=12._R8P,code=code64)
…
call b64_encode(n=[1,2,3,4],code=code64)
…
call b64_encode(n=1358,code=code64)
```

### Decode
No special data are required for decoding your data. The only requirement consists on the knowledge *a priori* of the type of data encoded. To decode a base64 code just do
```fortran
real(R8P)::    decoded_s      ! scalar to be decoded
integer(I8P):: decoded_a(1:4) ! array to be decoded
...
call b64_decode(code='AAAAAAAA8D8=',n=decoded_s)
call b64_decode(code='FwAAAAAAAABEAQAAAAAAABBwhAEAAAAAAgAAAAAAAAA=',n=decoded_a)
```
