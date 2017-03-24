
<h1>Launching applications on mOS for HPC</h1>
<p>Applications are run under mOS for HPC through the use of a launcher command called&nbsp;<strong><em>yod</em></strong>. &nbsp;Any program not launched with yod will simply run under the Linux kernel. &nbsp;This document discusses how to use yod in conjunction with mpirun but no attempt is made to discuss job schedulers.</p>
<h2>Launching processes with yod</h2>
<p>The yod&nbsp;utility of mOS&nbsp;is the fundamental mechanism for spawning Light-weight Kernel (LWK) processes.&nbsp; The syntax is:</p>
<p style="margin-left: 30.0px;"><code>yod <em>yod-arguments program program-arguments</em></code></p>
<p>One of yod's&nbsp;principal jobs is to reserve LWK resources (CPUs, memory)&nbsp;for the process being spawned.&nbsp; And yod supports a simple syntax whereby a fraction of LWK resources are reserved.&nbsp; This is useful when launching multiple MPI ranks per node.&nbsp; In such cases, the general pattern looks like this:</p>
<p style="margin-left: 30.0px;"><code>mpirun -ppn <em>N</em> <em>mpirun-args</em> yod -R 1/<em>N</em> <em>yod-args program program-args</em></code></p>
<p>This gives each MPI rank an equal portion of the LWK resources.</p>
<p>Please consult the yod man page for a more thorough description of the yod arguments. &nbsp;Please consult the mpirun man page for further information on&nbsp;<em>mpirun-args</em>.</p>
<p>In addition to those arguments documented in the yod man page, there are some additional backdoor options.&nbsp; These options are considered experimental and could easily change or even disappear in future releases.&nbsp;&nbsp;Some of the backdoor options are described in the table below.&nbsp; All of these are&nbsp;passed to yod via the <code>--opt </code>option.</p>
<p>&nbsp;</p>
<table>
<tbody>
<tr>
<th>Option</th>
<th>Arguments</th>
<th>Description</th>
<th>Additional Notes</th></tr>
<tr>
<td><code>move-syscalls-disable</code></td>
<td>None</td>
<td>Disables system call migration from LWK CPUs to designated system call CPUsDisables</td>
<td>&nbsp;</td></tr>
<tr>
<td><code>lwkmem-blocks-allocated</code></td>
<td>None</td>
<td>Enables the tracking and reporting of blocks allocated. Blocks are counted by size and NUMA domain. The block counts are reported in the kernel console at process exit.</td>
<td>
<p>This is a total count of block allocations. Block frees are not counted.&nbsp; Thus the total amount of memory allocations reported may exceed the amount of memory designated for the given NUMA domain.</p>
<p>This option is useful for debugging.&nbsp; It has no other noticeable effect on the hosted applications.</p></td></tr>
<tr>
<td><code>lwkmem-brk-clear-len</code></td>
<td><code><em>length</em></code></td>
<td>Specifies the number of bytes to clear (zero) at the beginning of an expanded heap (sbrk) region.&nbsp; The default is 4096 bytes.&nbsp; A negative number will clear all bytes.</td>
<td>
<p>There are no documented requirements in the brk system call documentation that require that heap extensions contain zeroed memory.&nbsp; However, in reality, the Linux implementation initially backs heap extensions with the zero page.</p>
<p>mOS will tend to use large pages to back the heap and zeroing out the entire large page is expensive and useful only if user-space software assumes that memory is zeroed.&nbsp; Performance is gained by zeroing less than the full amount.&nbsp; By default, mOS will clear only the first 4K.</p>
<p>AMG is one application that is known to fail if all of heap is not cleared by the kernel.&nbsp; It is possible that the application is using malloc when it should be using calloc.&nbsp; It is recommended that AMG be run with&nbsp;<code>--opt&nbsp; lwkmem-brk-clear-len=-1</code> .</p></td></tr>
<tr>
<td colspan="1"><code>lwkmem-load-elf-disable</code></td>
<td colspan="1">&nbsp;</td>
<td colspan="1">Disables loading the initialized/uninitialized sections of ELF binary image in mOS memory for an mOS process. This feature is enabled by default when the application is launched.</td>
<td colspan="1">The .data and/or .bss sections of program are loaded into LWK memory by default.&nbsp; This option&nbsp;forces .data&nbsp;and .bss sections to be loaded into Linux memory instead.&nbsp;</td></tr>
<tr>
<td colspan="1"><code>lwkmem-mmap-fixed</code></td>
<td colspan="1"><code><em>size</em></code></td>
<td colspan="1">Private, anonymous mmaps larger than <code><em>size</em></code> will be placed on fixed,&nbsp;1 GiB aligned&nbsp; boundaries, providing consistent behavior from run to run and adequate space for VMAs to expand (via mremap) without having to be moved.&nbsp;</td>
<td colspan="1">
<p>This option may be useful for applications that dynamically grow mmap'd regions -- the alignment of&nbsp;VMAs allows expansion between regions.</p>
<p>LAMMPS, in particular, can take advantage of this.&nbsp;</p></td></tr>
<tr>
<td colspan="1"><code>lwksched-stats</code></td>
<td colspan="1">&nbsp;<code><em>level</em></code></td>
<td colspan="1">&nbsp;
<p><span style="color: rgb(53,53,53);">Output counters to the kernel log at the time of process exit. Data detail controlled by the &lt;level&gt;. A value of 1 will generate an entry for every mOS CPU that had more than one mOS thread committed to run on it. A value of 2 will add a summary record for the exiting mOS process. A value of 3 will add records for all CPUs in the process and a process summary record for the exiting process regardless of commitment levels. Information provided: </span></p>
<p><span style="color: rgb(53,53,53);">PID: This is the TGID the process. This can be used to visually group the CPUs that belong to a specific process CPUID: CPU corresponding to the data being displayed </span></p>
<p><span style="color: rgb(53,53,53);">THREADS: number of threads within the process (main thread plus pthreads) </span></p>
<p><span style="color: rgb(53,53,53);">CPUS: number of cpus reserved for use by this process </span></p>
<p><span style="color: rgb(53,53,53);">MAX_COMMIT: high water mark of the number of mOS threads assigned to run on this </span></p>
<p><span style="color: rgb(53,53,53);">CPU MAX_RUNNING: high water mark of the number of tasks enqueued to the mOS run queue, including kernel tasks. </span></p>
<p><span style="color: rgb(53,53,53);">GUEST_DISPATCH: number of times a non-mOS thread (kernel thread) was dispatched on this CPU. </span></p>
<p><span style="color: rgb(53,53,53);">TIMER_POP: the number of timer interrupts. Typically this would be as a result of a POSIX timer expiring or RR dispatching if enabled through the option lwksched-enable-rr </span></p>
<p><span style="color: rgb(53,53,53);">SYS_MIGR: The number of system calls that were migrated to a Linux CPU for execution. </span></p>
<p><span style="color: rgb(53,53,53);">SETAFFINITY: The number of setaffinity system calls executed by this CPU. </span></p>
<p><span style="color: rgb(53,53,53);">UTIL-CPU: indicator that this CPU has been designated as a utility CPU meant to run utility threads such as the OMP monitor and the PSM Progress threads.</span></p></td>
<td colspan="1">
<p>This option is useful for debugging.</p>
<p>The content and format of the output are highly dependent on the current implementation of the mOS scheduler and therefore are likely to change in future releases.</p></td></tr></tbody></table>
<h1>Recommended environment variables</h1>
<p>The mOS kernel will assign unique CPU and memory resources for each process/rank within a node and will assign threads to the CPU resources owned by the process. For these reasons, it is advisable to apply these runtime specific environment variables that can inhibit this mOS behavior. &nbsp;&nbsp;</p>
<table>
<tbody>
<tr>
<th>Name</th>
<th>Value</th>
<th>Description</th></tr>
<tr>
<td>I_MPI_PIN</td>
<td>off</td>
<td>
<p>Disables process pinning in Intel MPI.&nbsp; Without this set, Intel MPI gets confused by isolated CPUs (including mOS LWK CPUS) and may attempt to assign ranks to cores not controlled by mOS.&nbsp;Symptoms include core dumps from the pmi_proxy (HYDRA).&nbsp; When disabled via &quot;I_MPI_PIN=off&quot;, processes forked by the pmi_proxy will inherit the affinity mask of the proxy, which is what we want for mOS' yod.</p>
<p>See <a href="https://software.intel.com/en-us/node/528818">https://software.intel.com/en-us/node/528818</a></p></td></tr>
<tr>
<td colspan="1">I_MPI_FABRICS</td>
<td colspan="1">shm:tmi</td>
<td colspan="1">For use on clusters with Intel(R) Omni-Path Fabric</td></tr>
<tr>
<td colspan="1">I_MPI_TMI_PROVIDER</td>
<td colspan="1">psm2</td>
<td colspan="1"><span>For use on clusters with Intel(R) Omni-Path Fabric</span></td></tr>
<tr>
<td colspan="1">I_MPI_FALLBACK</td>
<td colspan="1">0</td>
<td colspan="1">&nbsp;</td></tr>
<tr>
<td>PSM2_RCVTHREAD</td>
<td>0</td>
<td>Disables the PSM2 progress thread.&nbsp; If not disabled, the MPICH run-time will create an additional thread within the process. This additional thread could interfere with mOS process / thread placement and reduce performance. Some application environments may require the use of this progress thread in order to allow forward progress. In those environments&nbsp;the existence of the PSM2 progress thread must be made known to the mOS kernel through the yod --util_threads option. Please consult the yod man page for a more detailed description of this option.</td></tr>
<tr>
<td colspan="1">PSM2_MQ_RNDV_HFI_WINDOW</td>
<td colspan="1">4194304</td>
<td colspan="1"><span>For use on clusters with Intel(R) Omni-Path Fabric</span></td></tr>
<tr>
<td colspan="1">PSM2_MQ_EAGER_SDMA_SZ</td>
<td colspan="1">65536</td>
<td colspan="1"><span>For use on clusters with Intel(R) Omni-Path Fabric</span></td></tr>
<tr>
<td colspan="1">PSM2_MQ_RNDV_HFI_THRESH</td>
<td colspan="1">200000</td>
<td colspan="1"><span>For use on clusters with Intel(R) Omni-Path Fabric</span></td></tr>
<tr>
<td>KMP_AFFINITY</td>
<td>none</td>
<td>
<p>Does not bind OpenMP threads to CPU resources, allowing the mOS kernel to place the threads on CPU resources. If the operating system supports affinity, the compiler still uses the OpenMP thread affinity interface to determine machine topology. Specify <code><span class="keyword">KMP_AFFINITY=verbose,none</span></code> to list a machine topology map. The other KMP_AFFINITY options are supported with mOS can be specified if it is desired to allow the OpenMP run-time to place the OpenMP threads.</p>
<p>See <a href="https://software.intel.com/en-us/node/522691">https://software.intel.com/en-us/node/522691</a></p></td></tr>
<tr>
<td colspan="1">HFI_NO_CPUAFFINITY</td>
<td colspan="1">1</td>
<td colspan="1">
<p><span><span>For use on clusters with Intel(R) Omni-Path Fabric<br /></span></span><span>Forces PSM2 to&nbsp;</span><strong>not</strong><span>&nbsp;affinitize the PSM2 progress thread.</span></p>
<p>&nbsp;</p></td></tr></tbody></table>