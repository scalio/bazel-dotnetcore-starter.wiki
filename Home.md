# Issues

## Error cloning rules when using `git_repository` on Windows

Related issues:

- https://github.com/bazelbuild/bazel/issues/5265

- https://github.com/bazelbuild/bazel/issues/6759

Solution:

1. Make sure [MSYS2](https://docs.bazel.build/versions/master/install-windows.html#2-install-the-prerequisites) is installed along with it’s git package.

2. Check git from MSYS2 is the first one in the path:

```
where git
C:\msys64\usr\bin\git.exe
C:\Program Files\Git\cmd\git.exe
C:\Program Files\Git\mingw64\bin\git.exe
```

If not, rearrange PATH environment variable values (Start → type "env" → Edit the system environment variables → Click "Environment Variables...") and make sure path to `msys64\usr\bin` comes first.