# Linux: Ubuntu/Xubuntu

[Helium3's post with a guide for Xubuntu](https://bitcointalk.org/index.php?topic=167229.msg4851518#msg4851518)

# Linux: Gentoo

1. set your system to use gcc 4.6:

    check with: `gcc-config -l`

    set with: `gcc-config n` where `n` is the entry with 4.6.x version

1. emerge nvidia packages (unmask as necessary-you want cuda 5.5.x packages):

    ```emerge -atv nvidia-cuda-sdk nvidia-cuda-toolkit nvidia-drivers nvidia-settings```

1. emerge git:
    `emerge dev-vcs/git`

1. clone the cudaminer git repo:
    `git clone https://github.com/cbuchner1/CudaMiner.git`

1. compile it:
    ```
cd CudaMiner
# optional--build a specific version, eg a release--do: git checkout <tagname|sha>
./autogen.sh
./configure --with-cuda=/opt/cuda
make -j8 # assuming you have 8 core cpu
```

### to update

1. clear your local sandbox:

    `git checkout .`

1. update your repo:
    ```
git fetch
# if you built a specific version earlier, first go back to master before merging with: git checkout master
git merge origin/master

1. save your previous binary (you can always rebuild it if you know git :) )

    `cp cudaminer cudaminer.bak`

1. recompile:

    ```
make clean
# optional--build a specific version, eg a release--do: git checkout <tagname|sha>
./autogen.sh
./configure --with-cuda=/opt/cuda
make -j8 # assuming you have 8 core cpu
```

# Windows: TODO
