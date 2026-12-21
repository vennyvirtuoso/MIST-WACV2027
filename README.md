# MIST: Mamba-based Integrated Spatio-Temporal Model for Intracranial Vessel Segmentation in DSA Sequences

Vijendra Kumar Vaishya, Viraj Singh Gaur, Amruth Sagar, Swapna Sourav Rout, Kshitij Sharad Jadhav
Indian Institute of Technology Bombay

**WACV 2027**

📄 Paper: [MIST_WACV2027.pdf](MIST_WACV2027.pdf)

MIST is a dual-branch model for intracranial vessel segmentation in Digital Subtraction
Angiography (DSA) sequences. It models contrast flow over frames with Multi-Scale Temporal
Mamba (MSTMamba) and fuses it with a Minimum Intensity Projection (MinIP) prior via
Cross-Attention Spatio-Temporal Fusion (CrossSTF). Trained on DIAS and evaluated zero-shot
on the independent DSCA benchmark, MIST reaches a Dice score of 0.7801.
