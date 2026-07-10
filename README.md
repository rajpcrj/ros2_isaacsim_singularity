# ROS 2 Isaac Sim Singularity

This folder contains Singularity/Apptainer definition files for building a ROS 2 Humble container with NVIDIA Isaac Sim support.

## Files

- `ros2_isaacsim_singularity.def`: main definition file for building the ROS 2 + Isaac Sim container
- `ros2.def`: alternate ROS 2 Humble definition based on `ubuntu:22.04`

## Build the container

Use either `apptainer` or `singularity` to build a `.sif` image from the definition file.

### With Apptainer

```bash
apptainer build ros2_isaacsim_singularity.sif ros2_isaacsim_singularity.def
```

### With Singularity

```bash
singularity build ros2_isaacsim_singularity.sif ros2_isaacsim_singularity.def
```

## Run the container

```bash
apptainer exec ros2_isaacsim_singularity.sif bash
```

or:

```bash
singularity shell ros2_isaacsim_singularity.sif
```

## Notes

- Building a `.sif` image usually requires root privileges or a configured unprivileged build setup.
- The Isaac Sim definition file uses `nvcr.io/nvidia/isaac-sim:2024.1.0` as the base image.
- After the container starts, ROS 2 Humble is available through `/opt/ros/humble/setup.bash`.

