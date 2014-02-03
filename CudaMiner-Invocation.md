# Autotuning

* for the `-l` argument, either put `auto` or only put the letter for the kernel but omit the `NxM` portion
* add the `-D` argument so you can see the progress--otherwise you get a whole lot of nothing while waiting for it

eg, instead of:
```
cudaminer <wallet/pool parameters> <other tuning params> -l F1x16
```
do:
```
cudaminer <wallet/pool parameters> <other tuning params> -l auto -D
```
or:
```
cudaminer <wallet/pool parameters> <other tuning params> -l F -D
```
Also, ignore the "launch config F does not validate" warning message--just wait for it to get a batch of work and it will begin the autotune run.

# Tuning parameters
* `-l f|F|k|K|t|T<launch-config>` specify which kernel to use and its launch-config, must be uppercase:
    * f,F - Fermi
    * k,K - Kepler
    * t,T - Titan

    case selects different kernels:
    * lower case is for high N-factor scrypt-jane, the original cudaminer kernels, previously named F, K, and T
    * upper case is for low N-factor scrypt-jane, the nVidia-submitted kernels, previously named X, Y, and Z

    Launch config is `MxN`, where M and N are numbers.
    * M is usually best as a multiple of the number of SM units in the GPU
    * The product of M x N is limited by number of SM units, warps, and/or available GPU memory. (cbuchner1: please clarify for us)
* `-d n(,n...)` specify which device(s) to use, eg `-d 0,1,3` skips device 2
* `-i 0|1(,0|1...)` specify interactive or not per device, eg `-i 1,0,0` means interactive on the first device in the `-d` list
* `-H 0|1|2` specify where the sha-256 hash part is done:
    * 0 is on the CPU
    * 1 is on the CPU but spread across multiple CPU cores in parallel
    * 2 is on the GPU
* `-m 0|1` specify linear memory allocation, per device, eg `-m 1,0`
* `-C 0|1|2` specify texture cache memory allocation strategy, per device, eg `-C 1,2`
    * 0 none
    * 1 1-D, implies `-m 1`
    * 2 2-D, implies `-m 1`
* `-L n` lookup gap. 1 = none, 2 = 1, 3 = 2, etc.
* `-b n` batch size
* `-a scrypt`
* `-a scrypt-jane:X` where X can be either:
    * the N-factor
    * a coin's symbol in all caps, eg: `-a scrypt-jane:YAC`, from which it will lookup the current N-factor
        (I don't know if it has any way of knowing if the work it's doing will be for the same coin as you specify)

# Notes
The `-m 1` flag tells cudaminer to allocate all of its GPU memory in one big chunk. Whether this works depends a lot on your particular computer's main (CPU) memory size because of some peculiarities of the WDDM driver model for graphics.

You can also leave away the `-m 1` and try again.

