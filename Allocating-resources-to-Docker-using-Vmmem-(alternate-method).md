This method for allocating resources to Docker utilizes the virtual machine "Vmmem" that comes with Docker, which is **less robust but available on all Windows versions**.
    
1. Ensure that the C:\ drive and data drives are enabled for use.
1. Allow all CPUs to be utilized.
2. Provide more RAM: at least 16 MB of RAM is required, but more is better, and allowing Docker to utilize all available RAM is most robust.
3. Provide more disk space: at least 60 GB of disk space is required, but more is better, and allowing Docker to utilize all available disk space is most robust.

![vmmemSetup](https://user-images.githubusercontent.com/16342951/95661738-3c4fe180-0af7-11eb-8d61-a2c86172a22c.png)