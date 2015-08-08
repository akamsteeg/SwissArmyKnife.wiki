# Overview

An object pool is a way to use & reuse expensive objects to reduce, for example, memory load or garbage collection runs. For example, by caching and reusing HTTP/TCP connections you can reduce the overhead of opening and closing a lot of connections.

The `GenericObjectPool` class is an object pool that can hold and manage different types of poolable objects at once. It has almost infinite capacity so the calling code has complete control over what objects to put into it and how many of them.

# Usage

(to do)

# Thread safety

`GenericObjectPool` is thread-safe