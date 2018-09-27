# Convolve on time dimension only
It seems inappropriate to discard MFCCs on forward pass. Also we should test not treating the MFCCs as a dimension but instead as features so the input to our network is for instance (40, 80, (9, 1)) for 40 MFCC coeffs.

# GAN-ify the framework
A discriminator network would most probably be useful

# Build output refiner
Make sure that no output it totally unrealistic

# SLAM
Far far away