# Process Injection using ptrace

In this lab, we will implement an attacker program to hijack a process by injecting codes and transform the control flow of the process, so the process will end up running the injected code from the attacker.

## Learning Goals
- Understand the underlying mechanism of ptrace, used by GDB, etc.
- Familiar yourself with the usage of system calls: ptrace, waitpid, etc.

## Steps
### Step 1: attach on the target process
First thing first, as a "tracer", we need to find the "tracee" identified by its PID.
Then we start attaching on the tracee via the system call [ptrace()](https://man7.org/linux/man-pages/man2/ptrace.2.html) with the arguments `PTRACE_ATTACH` and the `pid` for the tracee:

```c
if (ptrace(PTRACE_ATTACH, pid, NULL, NULL) == -1) {
    perror("ptrace attch");
    return 1;
}

if (waitpid(pid, &status, 0) == -1) {
    perror("waitpid");
    return 1;
}
```

You may notice the subsequent call [waitpid(2)](https://man7.org/linux/man-pages/man2/waitpid.2.html), 
which is served as a notification when the tracee is stopped, as the result of successful attachment.

### Step2: reconnaissance (on `/proc/<PID>/maps`)
If our goal is to inject a piece of code to the tracee, we must find out the memory region marked as executable, so the injected code can run.

One way to do so is by `/proc/<PID>/maps`: it shows the memory maps of the process, with what we are
interested about: memory address range and page permission. In the output, executable memory region 
would be marked `r-xp`. I recommend running this command on your own, so you get the picture.

Great. It's all clear. We read the file and check whether the line contains `r-xp` line by line. Easy peasy.

```c
long find_executable_memory(pid_t pid) {
    char maps_path[256], line[512];
    long addr = 0;
    
    snprintf(maps_path, sizeof(maps_path), "/proc/%ld/maps", (long)pid);
    
    FILE *maps_file = fopen(maps_path, "r");
    if (maps_file == NULL) {
        perror("open file");
        return NULL;
    }

    while (fgets(line, sizeof(line), maps_file)) {
        if (strstr(line, "r-xp")) {
            sscanf(line, "%lx-", &addr);
            break;
        }
    }

    fclose(maps_file);
    return addr;
}
```

## Step 3: 


## Observation

## Reference
- [ptrace(2)](https://man7.org/linux/man-pages/man2/ptrace.2.html)
- [waitpid(2)](https://man7.org/linux/man-pages/man2/waitpid.2.html)