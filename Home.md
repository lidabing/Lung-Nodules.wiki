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
   * Aggregate nodule attribute predictions into a global patient-level diagnosis forecast
