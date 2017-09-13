# 肺结节智能诊断
   * 归一化CT Normalize CT scan
      * resize each CT scan ， each voxel represents a 1mm3 volume
      * Hounsfield units（0-1)
   * Find regions likely to have nodules
   * Predict nodule attributes
   * Aggregate nodule attribute predictions into a global patient-level diagnosis forecast
