To build and run with ASan try:

```shell
CXXFLAGS="-fsanitize=address  -static-libasan" ./rebuild.sh -g
LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libasan.so.5.0.0 ipython
```