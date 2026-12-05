# Week 1 Interview Practice

**Time:** 30 minutes

Practise answering these questions aloud. Aim for clear, concise explanations and practical examples.

1. **A user says their computer is slow. What do you check first?**  
   Check Task Manager for CPU, memory and disk usage; confirm available storage; review recently installed software and startup apps; ask when the issue began. Make one controlled change at a time.

2. **What is the difference between RAM and SSD storage?**  
   RAM is fast, temporary working memory and is volatile. An SSD stores data persistently, including when power is off.

3. **What is an operating system?**  
   It manages hardware resources and provides common services and interfaces for applications and users.

4. **What is the difference between a Linux kernel and a Linux distribution?**  
   The kernel manages core system resources. A distribution combines the kernel with system utilities, package management and applications.

5. **How would you find the current directory and current user in Linux?**  
   Use `pwd` for the working directory and `whoami` for the current user.

6. **What does `chmod 600 file` mean?**  
   The owner can read and write the file; group and other users have no permissions.

7. **What is a hypervisor?**  
   Software or firmware that creates and manages virtual machines and allocates host resources to them.

8. **Explain NAT versus bridged networking for a VM.**  
   NAT lets a guest access external networks through the host. Bridged mode places the guest directly on the physical LAN as another device.

9. **Why is a snapshot not a backup?**  
   A snapshot commonly depends on the original VM storage. A backup is a separate recovery copy that can survive loss of the original storage.

10. **What would you check before creating a VM on a laptop with 8 GB RAM?**  
    Check current free memory, host workload, CPU virtualization support, free disk space and guest requirements. Avoid allocating too much memory and do not run a guest if the host would become unstable.

## Practice method
- Spend about 2 minutes per question.
- Answer in your own words.
- Give a real example where possible.
- If you do not know an answer, say what you would check rather than guessing.
