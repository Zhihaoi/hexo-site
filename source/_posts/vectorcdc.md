---
title: VectorCDC论文浅读
date: 2025-02-23 12:44:40
tags: 
    - deduplication
    - paper
categories: paper
password: cdc-2025
---

......
<!-- more -->

# 前言

VectorCDC[[1]](#VectorCDC)是存储顶会FAST'25年的论文，主要改进和优化了重复数据删除中的hashless Content-Defined Chunking（CDC）算法。因为我最近在做一些CDC相关的研究和工作，所以对这篇论文很感兴趣，这里记录一下我对这篇论文的理解、总结和思考。因本人水平有限，如有错误，欢迎指正。

# 背景和相关知识

## 数据重删阶段
数据重删（Data deduplication）一般来讲分为以下几个阶段：
1. Data Chunking，数据分块，将数据分割成固定大小的块，范围一般在1-64KB之间。
2. Chunk Hashing and Comparison，分割完数据后，对每个块进行hash计算，然后比较hash值，找出重复块。这里的hash值一般使用SHA或者MD5等hash（collision-resistant）算法计算。
3. Metadata Creation，对于重复的块，只保留一个副本，其他的块只保留元数据信息（recipe），指向重复块的位置。
4. Metadata and Chunk Storage，将元数据和块存储到存储介质中。

这四个阶段是VectorCDC文章中提到的，其他文章中对这些阶段的提法也都大差不差。数据重删最重要的是重删率，VectorCDC中用space savings来衡量重删率，space savings定义为：
![space_savings](https://zzh-blog-data.oss-cn-hangzhou.aliyuncs.com/img/20250226145657299.png)

即重删之前的数据大小和重删之后的数据大小的比值。重删率越高，space savings越大。

## 数据分块

数据分块是重删过程中计算开销最大（most compute-intensive phases）的一个阶段。一般来讲目前的重删系统都使用变长分块算法即CDC算法，固定分块（Fixed-size chunking）算法不怎么用，因为它不能抵抗boundary shift，即数据的插入、删除、更新等操作会导致数据的分块发生变化，从而影响重删率。而CDC算法可以根据数据的内容来分块，因此更加灵活。

CDC算法又分为hash-based CDC和hashless CDC两种，hash-based算法就是对数据流逐字节滑动一个固定大小的窗口，然后计算窗口内的数据的hash值，如果hash值和一个预先定义的值匹配（target mask），那就插入一个chunk boundary。这里的hash算法使用的是rolling hash算法，比如较著名的Rabin fingerprint算法和Gear算法[[2]](#Ddelta)，如下图。
![Rabin and Gear](https://zzh-blog-data.oss-cn-hangzhou.aliyuncs.com/img/20250226150518378.png)

hashless CDC算法则是不使用hash算法，而是利用局部极小值/极大值来插入分块边界，这样可以减少hash计算的开销，但可能会导致更低的重删率。VectorCDC就是一种hashless CDC算法。

## 使用AVX优化CDC算法

SS-CDC[[3]](#SS-CDC)使用AVX-512 instructions优化hash-based CDC算法，简单来说是把chunking阶段再分为rolling hash和boundary detection两个阶段，rolling hash阶段只用来找potential boundary candidates，但是可以并行；然后boundary detection阶段再连续地对candidates进行过滤，找到real boundaries。两个阶段都可以使用AVX-512 instructions来加速。

但是一些基于hash-based CDC算法的优化例如minimum chunk-size skipping就不能在SS-CDC中使用。Minimum chunk-size skipping是指每次找到一个chunk boundary后，就跳过一部分字节，然后继续找下一个chunk boundary，这样可以减少hash计算的开销。SS-CDC不能用这个优化的原因是因为SS-CDC的rolling hash阶段只是用来找potential boundary candidates，而不是real boundaries，所以不能直接跳过这部分字节。但是SS-CDC的第二个阶段可以跳过在这些字节范围内的potential boundary candidates。

另外，SS-CDC使用大量的AVX scatter/gather instructions，这些指令在处理不规则的内存访问时会有很大的性能开销，所以SS-CDC的性能并不是很好。从下面的吞吐量测试图中可以看到用SS-CDC的吞吐量并没有提高太多，这里面CRC的rolling过程和Rabin类似。

![SS-CDC speedups](https://zzh-blog-data.oss-cn-hangzhou.aliyuncs.com/img/20250226152928584.png)

经过一番分析，VectorCDC决定使用AVX instructions来优化hashless CDC算法。

**个人思考**：VectorCDC对SS-CDC的分析很准确。此外，SS-CDC在它的两个阶段内使用BitArray来记录potential boundary candidates，对较大的数据集来说，BitArray的内存开销会很大，且第二个阶段还要连续地扫描BitArray，这样可能会降低性能。

# VectorCDC算法

Hashless CDC算法也要滑动一个窗口，然后根据这个窗口的位置找局部极小值/极大值来插入分块边界。VectorCDC的主要改进是使用AVX instructions来加速这个过程。

下图是Asymmetric Extremum (AE)[[4]](#AE)算法的示例，简单来说是逐字节滑动一个固定大小的窗口，如果这个窗口前一个字节（位置为P）的值大于区间$(pre_boundary,P-1]$内所有字节的值，且不小于窗口内所有字节的值，那么就说P是一个极大值，反之亦然。这样就可以找到极大值或极小值，然后在窗口的最后一个字节处插入分块边界。

![AE](https://zzh-blog-data.oss-cn-hangzhou.aliyuncs.com/img/20250226154338191.png)

Rapid Asymmetric Maximum Algorithm (RAM)[[5]](#RAM)的判定标准又和AE不同。下图是RAM算法的示例，RAM先在$pre_boundary+1$的位置上固定一个窗口，将这个窗口内的最大值扫描出来。然后从这个窗口下一个字节开始，找到一个大于窗口内最大值的字节，并在这个字节的位置插入分块边界。

![RAM](https://zzh-blog-data.oss-cn-hangzhou.aliyuncs.com/img/20250226161310535.png)

VectorCDC将hashless算法的过程分为两个阶段Extreme Byte Search（EBS）和Range Scan（RS），并对每一个阶段使用AVX instructions来加速。

## Extreme Byte Search

对于EBS阶段，VectorCDC设计了Tree-based Search方法来找到窗口内的最大值。如下图所示，第一步将所有字节打包（packed）加载入AVX-compatible m512i variables中，一个m512i variable可以载入连续的64个字节。

第二步使用vector mm512_max instructions找到两个m512i variables之间的最大值，然后将这些最大值再载入一个m512i variable中。之后重复这个过程，直到到达这个搜索树的根节点，再对这个根节点的m512i variable进行扫描，找到拥有最大值的字节。

![Accelerating Extreme Byte Search](https://zzh-blog-data.oss-cn-hangzhou.aliyuncs.com/img/20250226163518851.png)

## Range Scan

对于RS阶段，VectorCDC设计了Packed Scanning方法。如下图所示，将最大值载入一个m512i variable中，然后将要扫描区域的64个连续的字节打包载入一个m512i variable中，然后使用mm512_cmpge instructions来比较这两个m512i variables，生成一个64-bit mask。

如果mask为0，说明这64个字节中没有大于最大值的字节，需要继续扫描下一个64个字节；如果mask不为0，说明这64个字节中有大于最大值的字节，那么就在这64个字节中找到大于最大值的字节，然后插入分块边界。这个过程不影响minimum chunk-size skipping优化。

![Packed Scanning](https://zzh-blog-data.oss-cn-hangzhou.aliyuncs.com/img/20250226165749382.png)

## 对AE和RAM优化

对RAM的优化很简单，VectorCDC的EBS阶段代替RAM在固定窗口中找最大值的过程，RS阶段代替RAM在窗口外找大于最大值的字节的过程。

![RAM优化](https://zzh-blog-data.oss-cn-hangzhou.aliyuncs.com/img/20250226171041345.png)

对AE的优化稍显复杂，因为它的固定窗口在找chunk boundary的过程中会不断地滑动，所以VectorCDC的RS阶段要不停地进行以更新最大值，而且每一个RS阶段之后都要进行一次EBS阶段。

![AE优化](https://zzh-blog-data.oss-cn-hangzhou.aliyuncs.com/img/20250226171116197.png)

**个人思考**：VectorCDC的优化思路很清晰也不复杂，做到了simple but effective。

此外，唯一的问题是对AE的优化没有那么直接，在只读了论文还没有看VectorCDC源码的情况下，我看到AE要进行多轮RS和EBS阶段，这毫无疑问会增加一些开销，在后文的测试中也看到对AE的优化效果并不是很好。

原始的AE需要两个变量分别记录固定窗口内和窗口之前的极值，在滑动的时候只需要将新的字节和这两个变量比较。因此我觉得对于AE应该还有一些优化的空间。VectorCDC可能碍于文章页数的限制，没有详细介绍AE的优化过程。

# 实验结果

实验结果主要是对VectorCDC和其他CDC算法的重删率和吞吐量进行对比。下图是重删率的比较，可以看到hashless CDC算法（AE和RAM）的重删率在四个数据集下都比hash-based CDC算法低，即space savings更低。此外使用vector指令之后不影响重删率。

![space savings](https://zzh-blog-data.oss-cn-hangzhou.aliyuncs.com/img/20250226172826977.png)

然后下图是吞吐量的比较，使用VectorCDC优化的VRAM吞吐量要高得多，提升很大。

![Throughput1](https://zzh-blog-data.oss-cn-hangzhou.aliyuncs.com/img/20250226173909855.png)

下图是分别使用AVX-256和SSE-128 instructions的吞吐量对比，可以看到使用AVX-256 instructions的吞吐量更高，同时使用VectorCDC优化的AE吞吐量并不是很高，其中原因已在前文提到。

![Throughput2](https://zzh-blog-data.oss-cn-hangzhou.aliyuncs.com/img/20250226174043648.png)

# 总结

VectorCDC利用Vector指令加速hashless CDC算法，主要Extreme Byte Search和Range Scan阶段。VectorCDC的优化思路很清晰，实验结果也很好。这是VectorCDC的开源仓库：[VectorCDC](https://github.com/UWASL/dedup-bench)。

# 参考文献

<a name="VectorCDC"></a>  
[1] [VectorCDC: A Vectorized Content-Defined Chunking Algorithm for Data Deduplication](https://www.usenix.org/conference/fast25/presentation/udayashankar).
<a name="Ddelta"></a> 
[2] [Ddelta: A deduplication-inspired fast delta compression approach](https://www.sciencedirect.com/science/article/pii/S0166531614000790).
<a name="SS-CDC"></a> 
[3] [SS-CDC: a two-stage parallel content-defined chunking for deduplicating backup storage](https://dl.acm.org/doi/10.1145/3319647.3325834).
<a name="AE"></a> 
[4] [A Fast Asymmetric Extremum Content Defined Chunking Algorithm for Data Deduplication in Backup Storage Systems](https://dl.acm.org/doi/10.1109/TC.2016.2595565).
<a name="RAM"></a> 
[5] [A new content-defined chunking algorithm for data deduplication in cloud storage](https://dl.acm.org/doi/10.1016/j.future.2017.02.013).



