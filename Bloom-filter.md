# Overview

A [Bloom filter](https://en.wikipedia.org/wiki/Bloom_filter) is a data structure that can tell you whether a value is most likely in it, or definitely not. It's very fast, a lookup (test) is as fast as an insertion (add) and it's very space efficient. 

Often it's used for functionality like a  'Recommended reading' list. A website want to quickly display a list of recommend articles to a reader, but it might want to filter out articles the reader might already have read.

# Usage

The `BloomFilter` class is located in the `SwissArmyKnife.DataStructures` namespace. It's constructor takes one argument, the size of the internal buffer. Basically, the bigger the internal buffer is, the better the filter can tell you whether a value is most likely in it.

```csharp
var bloomfilter = new BloomFilter(100);
```

Add a value by calling the `Add()` method with a `byte` array of the data to insert into the filter.

```csharp
bloomFilter.Add(Encoding.ASCII.GetBytes("Lorem ipsum dolor sit amet"));
```

The `Test()` method is used to determine whether a value is most likely in the filter, or definitely not.

```csharp
var test = bloomfilter.Test(Encoding.ASCII.GetBytes("Lorem ipsum dolor sit amet"));
```

# Thread safety

`BloomFilter` is thread-safe