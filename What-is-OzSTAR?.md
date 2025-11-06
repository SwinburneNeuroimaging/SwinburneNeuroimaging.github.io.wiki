# What is OzSTAR?
OzSTAR is Swinburne's Supercomputer - a powerful machine designed to help Australian researchers analyse large amounts of data and run complex calculations that would be impossible on a regular computer or laptop. It actually consists of two linked supercomputers called 'OzSTAR' and 'Ngarrgu Tindebeek' (often shortened to just 'NT')-however, it is fairly common to refer to both together as "OzSTAR".

## What makes a computer *'super'*?
A supercomputer isn't just a faster version of your laptop-it's fundamentally different in how it works.

Your personal computer typically has 4-8 processor cores (more if you have a high-end machine) that can handle multiple tasks simultaneously, but on a relatively small scale. A supercomputer like OzSTAR or Ngarrgu Tindebeek has thousands of processors working together at once. Ngarrgu Tindebeek comprises over 11,000 compute cores and 88 specialised graphics processing units (GPUs), all connected by ultra-fast networking.

As a user of a supercomputer, you can request to use a portion of its resources for a period of time to complete your calculations. This is done through a job submission system: you specify what resources you need (such as how many CPU cores, how much memory, whether you need GPUs, and how long you expect the job to run), and the system schedules your job to run when those resources become available. You might request a single core for a quick test, or hundreds of cores to process an entire dataset in parallel. The supercomputer manages all the scheduling automatically, so multiple researchers can use different parts of the system simultaneously without interfering with each other's work.

>**_A supercomputer will not automatically 'speed up' your program_** 


However, just running your software, program, or analysis pipeline on a supercomputer doesn't mean it will automatically run 'super fast'-it's often the other way around. Software needs to be specifically designed or adapted to take advantage of parallel processing. If your analysis pipeline is designed to run step-by-step on a single core, it won't magically speed up just because it's running on a supercomputer. That said, there's still a benefit: your analysis runs on the supercomputer instead of your personal computer. This means if your program takes 8 hours to run, you don't need to have your laptop tied up and running all day-you can submit the job and continue with other work.

The real power of supercomputers comes when you have tasks that can be parallelised: processing multiple participants' data simultaneously, running hundreds of statistical permutations at once, or analysing a large quantity of data in parallel. This is where researchers see dramatic speed improvements-tasks that would take weeks on a desktop can be completed in hours.

## Why might you want to use OzSTAR?
If your research involves:

- Processing large datasets that require lots of memory
- Running analyses that take too long on your personal computer
- Doing computationally intensive statistical modeling
- Processing many similar tasks in parallel (like analysing hundreds of participants' data at the same time)

Then OzSTAR could dramatically speed up your research and enable analyses that simply aren't feasible on your computer. The facility is open to all Swinburne staff and students and to many researchers throughout Australia, making this a powerful resource for data analysis.

## Technical Information
OzSTAR supercomputing consists of *two* supercomputers, the older "OzSTAR" and the newer "Ngarrgu Tindebeek (NT)".

### [OzSTAR (Installed 2018)](https://supercomputing.swin.edu.au/ozstar)
- Standard Compute Nodes
    - Dell R740 14G Server
    - 2 x Intel Gold 6140 18-core processors 
    - 2 x NVIDIA P100 12GB PCIe GPUs 
    - 192 GB DDR4 RAM
    - 400 GB local SSD 
- High Memory Nodes
    - Dell R740 14G Server
    - 2 x Intel Gold 6140 18-core processors 
    - 2 x NVIDIA P100 12GB PCIe GPUs 
    - 384 GB RAM or 768 GB RAM
    - 2 TB NVMe flash SSD
- Fabric Interconnect
    - 100 Gigabit per second
    - High-performance Omni-Path architecture

### [Ngarrgu Tindebeek (NT) (Installed 2023)](https://supercomputing.swin.edu.au/ngarrgu-tindebeek)
- Standard Compute Nodes (150)
    - Dell PowerEdge R6525 Server
    - 2 x AMD EPYC 7543 2.8 GHz 32-core processors 
    - 256 GB DDR5 RAM
    - 2 TB NVMe local SSD 
- High Memory Nodes (10)
    - Dell PowerEdge R6525 Server
    - 2 x AMD EPYC 7543 2.8 GHz 32-core processors 
    - 1024 GB DDR5 RAM
    - 2 TB NVMe local SSD 
- Data Accelerator Nodes (22)
    - Dell PowerEdge XE8545 Server
    - 2 x AMD EPYC 7543 2.8 GHz 32-core processors 
    - 4 x NVIDIA A100 80 GB GPUs
    - 512 or 1024 GB DDR5 RAM
    - 2 TB NVMe local SSD 
- Fabric Interconnect
    - 200 Gigabit per second HDR Infiniband with NDR switching 
    - High-performance Omni-Path architecture 

## Extra Links and Information
- [The OzSTAR supercomputing documentation](https://supercomputing.swin.edu.au/docs/)
- [New OzSTAR Account Request](https://supercomputing.swin.edu.au/account-management/new_account_request)
- [Join an existing OzSTAR Project](https://supercomputing.swin.edu.au/account-management/login?next=/account-management/project_join_request)

