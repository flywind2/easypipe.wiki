一、安装JAGS（若JAGS已经安装好，则只需设置JAGS环境变量）
自https://sourceforge.net/projects/mcmc-jags/?source=typ_redirect 下载JAGS最新版本（如：JAGS-4.2.0.tar.gz）。
# tar -xvf JAGS-4.2.0.tar.gz
# cd JAGS-4.2.0
# ./configure –prefix=$install_path 
# make 
# make install
如果JAGS已经安装好，则只需设置以下环境变量
$install_path为安装目录（/public/data/zbio/JAGS-4.2.0/）
设置JAGS 环境变量，将以下内容添加到~/.bashrc文件
export JAGS_ROOT=$install_path
export PKG_CONFIG_PATH=$JAGS_ROOT/etc
export LD_RUN_PATH=$JAG_ROOT/lib
export PATH=$install_path/bin:$PATH
二、安装rjags
# R CMD INSTALL --configure-args='--enable-rpath' rjags
或者
进入R环境，运行以下命令：
#> install.packages("rjags", configure.args="--enable-rpath")

三、安装PurBayes
进入R环境，运行以下命令：
#>install.packages("PurBayes")

