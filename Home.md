メモ：
# Theano インストール in Ubuntu
最初の作業

・OSバージョン確認　cat /etc/redhat-release　→

・GPUの確認（PCI接続デバイスからnVidia制GPUを検索）　lspci | grep -i nVidia 

# cudaをインストール
(7.0の場合は必要ない）Developer Drivers for Linux (270.41.19)をインストールする。

・該当OSに対応するCUDAツールキットのインストール https://developer.nvidia.com/cuda-downloads

・対応カーネルをオプションに設定し、shコマンドでrunファイルを実行 今環境の例：sudo sh devdriver_4.0_linux_32_270.41.19.run --kernel-source-path=/usr/src/kernels/2.6.32-573.1.1.el6.i686 --kernel-name='2.6.32-573.1.1.el6.i686' 

　×失敗する場合：XWindowを終了させる。ランレベルをinit3に設定する。

・これによりcudaがusr/local/cuda/（バージョン7.0の場合cuda7.0）ディレクトリができる。

# pycudaのインストール
・pycudaを落とす　git clone --recursive http://git.tiker.net/trees/pycuda.git

・pycudaディレクトリ内でconfigure.pyを実行し、make、make installする。このとき、~/.profileにパスを通しておく。
実際にあるディレクトリはcuda-7.0だが、シンボリックリンクがcudaにはられているためOK

`CUDA_ROOT=/usr/local/cuda`

`PATH=$PATH:/usr/local/cuda/bin`

`LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda/lib64:/usr/local/cuda/lib`

`CPATH=$CPATH:/usr/local/cuda/include`

`CUDA_INC_DIR=/usr/local/cuda/bin:$CUDA_INC_DIR`

・pycuda/test/test_driver.pyを実行。

✕ImportError: libcurand.so.7.0: cannot open shared object file: No such file or directory→sudo ldconfig /usr/local/cuda/lib64
