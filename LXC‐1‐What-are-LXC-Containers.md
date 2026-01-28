# What is an LXC Container?

An LXC container is a lightweight, system level virtualization method that allows you to run many isolated Linux systems on one single host. It acts like a lightweight virtual machine. 

# Why would you use a LXC container over a traditional VM?

### Infrastructure vs Application

LXC containers are a form of infrastructure rather than a way to run an application like Docker. LXC containers can be ran like VM's, this allows you to run your infrastructure in a more lightweight fashion to save money and resources. 

### Transferable skills

Since an LXC is basically just a virtualized Linux system, excluding its own Kernel and a desktop environment, anyone with some experience with Linux will be able to effectively use an LXC container with minimal new training needed, unlike Kubes or Docker where it is an almost completely separate skill-set. 

### Isolation 

Each container runs its own Linux OS, not its own kernel though, they share their kernel with the host system. 

### Lightweight

They require fewer resources due to them sharing a kernel with the host machine rather than each LXC having its own kernel. 

### System vs. Application 

Docker focuses on running singular applications, LXC's focus on running a whole Linux system, excluding a desktop environment and a kernel. 

### Management

LXC containers can be created using `lxc-create`, but is much easier to make them in Proxmox's interface. Doing it this way also allows for a gui to be used for management which is makes it a lot more accessible to beginners or people who just hate using a terminal. 

### Security

You can customize the permissions of an LXC like a standard Linux system, root or non-root. 

# Diagram

<img width="391" height="277" alt="image" src="https://github.com/user-attachments/assets/bda7422c-48b2-4d0b-899d-4ce21bf03462" />

Image source: https://www.researchgate.net/publication/271195792/figure/fig2/AS:295071418208259@1447361916547/General-LXC-architecture.png

### Layer 1: Linux Kernel 

The yellow layer at the bottom represents the host systems kernel. If you're on windows this can be done using a combination of Docker and WSL, but that seems like a waste of time and resources when you can just run it on a regular Linux system. Your use case shouldn't be made up of Band-Aids and duct tape. All containers you run use this same kernel. This is what sets it apart of traditional virtualization, traditional VM's will each have their own kernel, taking up unneeded resources when a single kernel can just be shared.

### Layer 2: LXC (Container Runtime)

The red layer represents the LXC container management system. This arranges the containers properly and manages their lifecycle. It uses features such as:

1. Namespaces: Processes, network and filesystem isolation. 

2. Cgroups: Resource allocations and limits.

3. Capabilities: Privilege controls. 

### Layer 3: Arbiter

The blue layer, called the "Arbiter" is the coordination/management layer that interfaces between the LXC runtime and the individual containers. It handles:

1. Resource arbitration between containers

2. Communication routing 

3. Policy enforcement

4. Container orchestration decisions

### Layer 4: Individual Containers 

Grey cylinders on top are the LXC containers. Each of them contain:

1. Their own filesystems/rootfs

2. Isolated process trees

3. Network interfaces

4. Application workloads

# Sources

1. https://linuxcontainers.org/lxc/introduction/ 