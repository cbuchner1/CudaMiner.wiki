# L - Legacy
for compute >=1.2? devices

# F - Fermi
for compute 2.0/2.1? devices

# K - Kepler
for compute 3.0 devices

# T - Titan
for compute 3.5 devices
good for higher N-factor scrypt-jane like YACoin

# X -Nvidia contributed
For Fermi

# Y - Nvidia contributed

# Z - Nvidia contributed
requires compute 3.5

Strictly speaking the Z kernel shouldn't need support for any -C flags, as a Compute 3.5
device is capable of running any read access through the texture cache...

The Z kernel is good for low N factor only. (scrypt-jane)

TODO