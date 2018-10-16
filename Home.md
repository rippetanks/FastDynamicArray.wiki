# **FastDynamicArray wiki!**

High performance dynamic vector, optimized to minimize waste of memory.

***

## Ideas
We all know the classic strategy for dynamically allocating arrays. You allocate an array with size _n_ into the heap memory. When you insert the element _n + 1_ you allocate a new array with size _n*2_. If during the execution the number of elements becomes less than _capacity / 4_, the capacity of the array is halved.

**FastDynamicArray works in a different way**. When there is a need for new space, a **fixed-size block** is allocated and only the **block mapping array** is reallocated. The previously allocated blocks are not touched. When a block is no longer needed it is **deallocated**, without touching the other blocks. 

> The block mapping array introduces a minimum waste of memory (4 bytes per block in 64-bit architecture).

## Performance
The size of the blocks as a power of 2 allows us to address the array very quickly. The blocks can be contained without problems in a memory page, using processor caching optimization.

Here are some statistics on time and space. With _std array_ I mean a static array allocated on the stack, used as a comparison. See the files under the _Other_ folder for other implementations of the standard algorithm compared to FastDynamicArray. All tests are to be considered the worst case.

### INSERT (in _s_)
|Algorithm|100.000|1.000.000|25.000.000|50.000.000|
|:-------:|:-----:|:-------:|:--------:|:--------:|
|Edd Mann |0,001|0,007|0,209|0,418|
|StackOverflow|0,001|0,008|0,224|0,454|
|HappyBear|0,001|0,009|0,223|0,445|
|Matugm|0,001|0,008|0,225|0,448|
|Std Array|0,000|0,002|0,043|0,085|
|FastDynamic |0,001|0,007|0,171|0,347|

### READ (in _s_)
|Algorithm|100.000|1.000.000|25.000.000|50.000.000|
|:-------:|:-----:|:-------:|:--------:|:--------:|
|Edd Mann |0,000|0,005|0,121|0,242|
|StackOverflow|0,000|0,002|0,055|0,109|
|HappyBear|0,001|0,004|0,104|0,208|
|Matugm|0,000|0,004|0,105|0,206|
|Std Array|0,001|0,001|0,042|0,085|
|FastDynamic |0,001|0,004|0,113|0,227|

### WRITE (in _s_)
|Algorithm|100.000|1.000.000|25.000.000|50.000.000|
|:-------:|:-----:|:-------:|:--------:|:--------:|
|Edd Mann |0,001|0,005|0,121|0,241|
|StackOverflow|0,000|0,002|0,054|0,109|
|HappyBear|0,001|0,003|0,093|0,186|
|Matugm|0,000|0,002|0,058|0,116|
|Std Array|0,000|0,002|0,042|0,084|
|FastDynamic |0,001|0,004|0,107|0,214|

### SPACE (in _elements_)
|Algorithm|100.000|1.000.000|25.000.000|50.000.000|
|:-------:|:-----:|:-------:|:--------:|:--------:|
|Edd Mann |31.072|48.576|8.554.432|17.108.864|
|StackOverflow|63.840|310.720|16.943.040|33.886.080|
|HappyBear|2.400|638.400|1.214.400|2.428.800|
|Matugm|28.000|24.000|7.768.000|15.536.000|
|Std Array|49.999.000|49.999.000|25.000.000|0|
|FastDynamic |352|448|960|896|

### DELETE (in _s_)
|Algorithm|100.000|10.000|100.000|
|:-------:|:-----:|:----:|:-----:|
|Edd Mann |0,001|0,097|9,730|
|FastDynamic |0,002|0,157|15,705|

### POP (in _s_)
|Algorithm|100.000|1.000.000|25.000.000|50.000.000|
|:-------:|:-----:|:-------:|:--------:|:--------:|
|FastDynamic |0,001|0,007|0,180|0,352|

### Primitive types (in _s_)
|Type|size|100.000|1.000.000|25.000.000|50.000.000|
|:--:|:--:|:-----:|:-------:|:--------:|:--------:|
|char|8 bit|0,001|0,014|0,348|0,732|
|short int|16 bit|0,001|0,014|0,356|0,740|
|int|32 bit|0,001|0,014|0,355|0,718|
|long int|32 bit|0,001|0,013|0,348|0,704|
|long long int|64 bit|0,002|0,017|0,464|0,926|
|float|32 bit|0,001|0,014|0,358|0,718|
|double|64 bit|0,002|0,021|0,565|1,145|
|long double|96 bit|0,002|0,022|0,665|1,325|

> Tests performed on:
> * Windows 10 Pro 64bit (page 4 KB)
> * Intel Core i7-3770 3.40GHz (4 core) (8MB cache L3, 1MB cache L2, 256KB cache L1)
> * 8GB RAM DDR3 1600MHz