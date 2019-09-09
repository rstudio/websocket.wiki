Requires gcc 4.8, due to asio library.

Install gcc 4.8:

```
# If /etc/yum.repos.d/devtools-2.repo doesn't already exist
wget http://people.centos.org/tru/devtools-2/devtools-2.repo -O /etc/yum.repos.d/devtools-2.repo

yum -y install devtoolset-2-gcc devtoolset-2-binutils
yum -y install devtoolset-2-gcc-gfortran devtoolset-2-gcc-c++
```

Run R with gcc 4.8:

```
scl enable devtoolset-2 -- R
```

In that R session, install `websocket` as normal.