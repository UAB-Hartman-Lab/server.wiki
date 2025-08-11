Legacy MATLAB releases contain [ABI](https://en.wikipedia.org/wiki/Application_binary_interface) incompatibilities with AlmaLinux 9 onwards. See https://github.com/mohammaddehnavi/mohi-docs/blob/main/Matlab/README.md#fix-install-matlab gist to fix these legacy MATLAB issues.

tl;dr remove the packaged `c++` libraries `libstdc++.so.6` and  `libstdc++.so.6.0.28` in `/opt/MATLAB/RELEASE/sys/os/glnxa64` and `/opt/MATLAB/RELEASE/bin/glnxa64` so MATLAB uses the newer system libraries instead.

```bash
mv /opt/MATLAB/RELEASE/sys/os/glnxa64/libstdc++.so.6{,.bk}
mv /opt/MATLAB/RELEASE/sys/os/glnxa64/libstdc++.so.6.0.28{,.bk}
mv /opt/MATLAB/RELEASE/bin/glnxa64/libstdc++.so.6{,.bk}
mv /opt/MATLAB/RELEASE/bin/glnxa64/libstdc++.so.6.0.28{,.bk}

```