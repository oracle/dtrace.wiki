# Introduction

This is the [Linux port](http://docs.oracle.com/cd/E37670_01/E38608/html/index.html)
of the Solaris Dynamic Tracing Framework.

It supports nearly all language features available in Solaris DTrace, and a
great many of the providers, including `fbt`, `usdt` and `pid`: perf events are
available as the `perf` provider.


# Source code

DTrace is composed of three portions, an in-kernel core built into the
[UEK kernels](https://github.com/oracle/linux-uek), this userspace utility, and
a type storage library, [libdtrace-ctf](https://github.com/oracle/libdtrace-ctf).

Trees [based on recent versions of upstream Linux](https://github.com/oracle/dtrace-linux-kernel)
are also available.

# RPMs

RPMs for Oracle Linux are available from here:

Kernel/OL release          | Repository
---------------------------|------------
5.4  (UEKR6), OL8, X86     | http://yum.oracle.com/repo/OracleLinux/OL8/UEKR6/x86_64/index.html
5.4  (UEKR6), OL8, AArch64 | http://yum.oracle.com/repo/OracleLinux/OL8/baseos/latest/aarch64/index.html
5.4  (UEKR6), OL7, X86     | http://yum.oracle.com/repo/OracleLinux/OL7/UEKR6/x86_64/index.html
5.4  (UEKR6), OL7, AArch64 | http://yum.oracle.com/repo/OracleLinux/OL7/UEKR6/aarch64/index.html
4.14 (UEKR5), OL7, x86     | https://yum.oracle.com/repo/OracleLinux/OL7/UEKR5/x86_64/index.html
4.14 (UEKR5), OL7, AArch64 | https://yum.oracle.com/repo/OracleLinux/OL7/latest/aarch64/index.html


# Licensing

The license for DTrace, post-0.6.1, is GPLv2 for the kernel component,
(GPL-compatible) UPL for dtrace-utils, and dual-licensed GPLv2/UPL for
libdtrace-ctf. (libdtrace-ctf master is now synched with a component in upstream
binutils trunk: that component is GPLv3+.)
