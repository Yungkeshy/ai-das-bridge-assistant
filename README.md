# AI-DAS Bridge Defect Assistant

A screening aid for photos of concrete bridge elements that runs entirely in the browser: defect type with calibrated confidence, where each network looked (Grad-CAM heat-maps), a whole-photo scan and a printable inspection report. Five networks (ResNet-18, ResNet-50, EfficientNet-B0, ConvNeXt-Tiny, Swin-T), one at a time or all together. Photos never leave the device.

A research prototype from the AI-DAS project (AI4RISE Lab, Kennesaw State University), trained on the public GYU-DET photos of concrete beam bridges. It has not been validated for real inspections: use it as a screening aid for a qualified inspector, never instead of one.

AI4RISE Lab, Kennesaw State University — AI-DAS Sophomore Scholars project.

Data: Li, R., et al. (2025). Multi-defect type beam bridge dataset: GYU-DET. *Scientific Data*, 12, 1101.
