## **Setting Up Visual Studio Code (VSCode) for SSH**

**Authors:** Paul, Matt
**Date:** 11/27/24

## **Description**  
This guide provides a step-by-step process for connecting VSCode to the HPC. 

## **Citations**  
- [VSCode Remote - SSH Extension Documentation](https://code.visualstudio.com/docs/remote/ssh)  
- [NYU HPC Documentation](https://sites.google.com/nyu.edu/nyu-hpc/)


---

### **1. Prerequisites**

Install the **Remote - SSH** extension in VSCode: https://code.visualstudio.com/docs/remote/ssh

---
   
The second part is to ask for a Job on the server to avoid running our script on the logging node. You can manually request a job and connect to it or use an automatic script developed by Matt.

### **2.1 Automatic Way**

The automatic way allows you to request a compute node (with parameters of your choice) and automatically create an SSH config file that will be accessible on VSCode in one click.

1. **Create a Bash File:**

   Create a bash file named `bpcn` and copy this code into it. Save it in a folder where it can be accessed.

<details>
<summary>bpcn</summary>
<br>


   ```bash
   bpcn() {
       DEFAULT_MEMORY="16GB"
       DEFAULT_CPUS=2

       print_usage() {
           echo "Usage: $0 [-m MEMORY] [-c CPUS]"
           echo "  MEMORY: Amount of memory per CPU to request (default: $DEFAULT_MEMORY)"
           echo "  CPUS: Number of CPUs to request (default: $DEFAULT_CPUS)"
       }

       get_job_status() {
           ssh hpc squeue --me | awk -v job_id="$job_id" '$1 == job_id {print $5}'
       }

       get_compute_node() {
           ssh hpc squeue --me | awk -v job_id="$job_id" '$1 == job_id {print $8}'
       }

       MEMORY=$DEFAULT_MEMORY
       CPUS=$DEFAULT_CPUS

       while getopts "m:c:h" opt; do
           case $opt in
               m) MEMORY="$OPTARG" ;;
               c) CPUS="$OPTARG" ;;
               h) print_usage
                  return 0 ;;
               *) print_usage
                  return 1 ;;
           esac
       done

       if ! [[ $MEMORY =~ ^[0-9]+[MG]B$ ]]; then
           echo "Invalid memory per CPU format. Example: 32GB or 420MB"
           print_usage
           return 1
       fi

       if ! [[ $CPUS =~ ^[0-9]+$ ]]; then
           echo "Invalid CPUs format. Must be an integer."
           print_usage
           return 1
       fi

       cmd="sbatch --parsable --time=8:00:00 --nodes=1 --mem-per-cpu=$MEMORY --cpus-per-task=$CPUS --output=logs/server-%j.out --wrap='sleep infinity'"
       echo "Running request for $MEMORY and $CPUS CPUs"
       job_id=$(ssh hpc "$cmd")
       echo "Job submitted with ID: $job_id"

       if [ -z "$job_id" ]; then
           echo "Failed to submit job"
           return 1
       fi

       STATUS=$(get_job_status)
       while [[ "$STATUS" != "R" ]]; do
           echo "Waiting for compute node..."
           sleep 10
           STATUS=$(get_job_status)
       done
       COMPUTE_NODE=$(get_compute_node)
       echo "Compute node: $COMPUTE_NODE"

       if [ -z "$COMPUTE_NODE" ]; then
           echo "No compute node available"
           return 1
       fi

       echo "Host cn" > ~/.ssh/configx
       echo "    LogLevel QUIET" >> ~/.ssh/configx
       echo "    HostName $COMPUTE_NODE" >> ~/.ssh/configx
       echo "    ProxyJump hpc" >> ~/.ssh/configx
       echo "    StrictHostKeyChecking no" >> ~/.ssh/configx
   }
   ```
</details>
2. **Add `bpcn` to Your Shell Configuration:**

   Add the following lines to your `.zshrc`:

   ```bash
   autoload -Uz bpcn
   fpath=(/path/to/bpcn/folder $fpath)
   ```

   Then source your `.zshrc` file:

   ```bash
   source ~/.zshrc
   ```

3. **Update Your SSH Config File:**

   Add the following lines to `~/.ssh/config`:

   ```bash
   Include ~/.ssh/configx

   Host hpc
       HostName bigpurple.nyumc.org
       User put_your_username
   ```

4. **Use `bpcn` Command:**

   Request a job using:

   ```bash
   bpcn
   ```

   Customize your request, for example:

   ```bash
   bpcn -m 32GB -c 4
   ```

   **Check Usage:**

   ```bash
   bpcn -h
   ```

5. **Connect in VSCode:**

   Once the job is created, click the newly created SSH connection in VSCode (should appear below the hpc one who correspond to your logging node configuration).

<img width="339" alt="Screenshot 2024-11-26 at 11 10 33 PM" src="https://github.com/user-attachments/assets/99a27ec3-36c2-48aa-8d5a-0511c5e4437c">

---

### **2.2 Manual Way**

You can manually request a compute node and configure your SSH settings in `~/.ssh/config`:

1. **Request a Compute Node first**

Examples:

#### General Computational Job (Compute Nodes):
```bash
salloc --partition=cpu_short --nodes=1 --ntasks=4 --cpus-per-task=2 --time=2:00:00 --mem-per-cpu=8G
```

#### High-Memory Job (Fat Nodes):
```bash
salloc --partition=fn_medium --nodes=1 --ntasks=1 --cpus-per-task=10 --time=12:00:00 --mem=512G
```

#### GPU-Accelerated Job:
```bash
salloc --partition=gpu4_medium --nodes=1 --ntasks=2 --cpus-per-task=4 --gres=gpu:2 --time=5-00:00:00 --mem-per-cpu=16G
```

---

2. **Change your SSH configuration on your ~./ssh/.config**

```bash
Host hpc
HostName node_name # Example: fn-0003
User username
ProxyJump username@bigpurple.nyumc.org
```

3. **Connect to the compute node**

Same way as [5. **Connect in VSCode:**](https://github.com/ruggleslab/.github/wiki/HPC-and-VScode#21-automatic-way-by-matt)


---
