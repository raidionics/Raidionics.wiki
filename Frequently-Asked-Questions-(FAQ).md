## 1. The software crashes when clicking on run segmentation or run reporting.
Check the specifications of your processor to see if AVX instructions are supported (x86 architecture). The current TensorFlow library used as backend requires AVX instructions.
