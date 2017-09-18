# 肺结节智能诊断
   * 归一化CT Normalize CT scan
      * resize each CT scan ， each voxel represents a 1mm3 volume
      * Hounsfield units（0-1)
   * Find regions likely to have nodules
      * 探测有用的信息的区域，放弃无用信息的区域
      * 为了加快速度，我们建立了一个模型，用于识别出现异常的扫描区域
   * Predict nodule attributes
       * diameter, lobulation, spiculation, and malignancy
       * 
   * Aggregate nodule attribute predictions into a global patient-level diagnosis forecast2、下载OpenCV 3和Numpy(OpenCV依赖Numpy库)
大家在这里就出了问题。如果使用直接使用pip install pyopencv安装一定会出错。这里使用了Python界活雷锋封装的安装包，大家根据自己的系统下载：

OpenCV 3：http://www.lfd.uci.edu/~gohlke/pythonlibs/#opencv
Numpy：http://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy
3、安装OpenCV和Numpy
将下载好的whl文件放置到一个方便的目录，打开cmd，安装之（本人安装的是32位Python，whl包放在了C盘）：

pip install c:\opencv_python-3.0.0-cp34-none-win32.whl
pip install c:\numpy-1.9.3+mkl-cp34-none-win32.whl



