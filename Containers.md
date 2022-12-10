**How to modify an Apptainer container without rebuilding it**

***

_Set up your environment_

Work on a machine where you have root privileges (e.g., ARDC Virtual Desktop)

***

_Modify the container using root privileges_

Root privileges are necessary to alter an Apptainer container

1. Create an Apptainer overlay of 1024M (this assumes that the new/modified files in the container do not exceed 1G; if that is not the case,  create a larger overlay)

    `singularity overlay create --size 1024 /tmp/overlay.img`

2. Run the Apptainer container CONTAINERFILE with sudo and specifying the overlay

    `sudo Apptainer shell --overlay /tmp/overlay.img CONTAINERFILE`

3. Make the required changes in the container. They will be persistent as long as you re-run the container with the overlay file

4. Quit the container

***

_Run the container using normal privileges_

Shifting back to normal privileges is required for graphics to work well. This is because the graphical environment is not properly set for the root user.

1. Run the container again in normal privileges but using the overlay that contains the changes. Also, attach the root user home directory in case some configuration files were saved there when modifying the container

     `singularity shell -B/root --overlay /tmp/overlay.img CONTAINERFILE`

2. Run the required commands. Remember that some configuration files might be under /root rather than under your home directory.