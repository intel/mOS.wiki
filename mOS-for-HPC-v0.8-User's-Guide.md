
<h1>Node resource management</h1>
<p>mOS for HPC combines a lightweight kernel (LWK)&nbsp;with Linux. Resources, e.g., CPUs and physical memory blocks, are either managed by the LWK or by the Linux kernel. The process of giving resources to the LWK, thereby taking them away from Linux management, is called <strong>designation</strong>. Resources that have been designated for the LWK are still visible from Linux but are now under LWK control. For example, the Linux kernel, when directed to do so, can perform I/O using memory designated for the LWK, but the LWK decides how that memory is managed. LWK resource designation can be done at boot time, or later using the lwkctl command.</p>
<p>Giving some or all the designated LWK resources to an mOS process is called <strong>reservation</strong> and is done at process launch time using a utility called yod (see below). The third stage, <strong>allocation</strong>, happens when a running process requests a resource; e.g., through calls like mmap() or sched_setaffinity(). A process can only allocate resources that have been reserved for it at launch time, and designated as an LWK resource before that.</p>
<p>Earlier versions of mOS sent most system calls to Linux CPUs for processing. Only about a dozen calls that directly affected LWK resources were handled by the LWK locally. Since version v0.8, Linux calls are no longer forwarded to Linux CPUs. The LWK has access to all the Linux kernel code and we found that running that code locally is more efficient and does not increase OS jitter of LWK cores. Linux CPUs are still needed to boot the system, handle interrupts and timer ticks, and occasionally as utility CPUs. A runtime system or a user can mark a given thread as a utility thread that may get moved to a Linux CPU if not enough idle LWK CPUs are available. Utility threads are usually not part of the high-performance computation but rather assist by monitoring or ensuring that progress is made in the background. As such, utility threads usually do not need a lot of compute power, but have a tendency to introduce noise into a system. Therefore, it is often best not to let them execute on the compute CPUs in use by the application. See the&nbsp;Utility Thread Application Programmer's Interface section further down.</p>
<h1>Checking CPUs and memory designated to the lightweight kernel</h1>
<p>The lwkctl command can be used to display the LWK partition information. This includes the list of LWK CPUs, LWK&nbsp;memory and utility CPUs.&nbsp;</p>
<p>To see the output in human readable format use,</p>
<pre>lwkctl -s</pre>
<p>To see the output in raw format use,</p>
<pre>lwkctl -s -r</pre>
<p>For further details regarding usage refer to the lwkctl man page on a compute node where mOS for HPC is installed.</p>
<h1>Launching applications on mOS for HPC</h1>
<p>Applications are run under mOS for HPC through the use of a launcher command called&nbsp;<strong><em>yod</em></strong>. &nbsp;Any program not launched with yod will simply run on Linux. &nbsp;This document discusses how to use yod in conjunction with mpirun, but does not discuss job schedulers.</p>
<h2>Launching processes with yod</h2>
<p>The yod&nbsp;utility of mOS&nbsp;is the fundamental mechanism for spawning LWK processes.&nbsp; The syntax is:</p>
<p style="margin-left: 30.0px;"><code>yod <em>yod-arguments program program-arguments</em></code></p>
<p>One of yod's&nbsp;principal jobs is to reserve LWK resources (CPUs, memory)&nbsp;for the process being spawned.&nbsp; yod supports a simple syntax whereby a fraction of the resources that have been designated for the LWK are reserved.&nbsp; This is useful when launching multiple MPI ranks per node.&nbsp; In such cases, the general pattern looks like this:</p>
<p style="margin-left: 30.0px;"><code>mpirun -ppn <em>N</em> <em>mpirun-args</em> yod -R 1/<em>N</em> <em>yod-args program program-args</em></code></p>
<p>This reserves for each MPI rank an equal portion of the designated LWK resources.</p>
<p>Please consult the yod man page for a more thorough description of the yod arguments. &nbsp;Please consult the mpirun man page for further information on&nbsp;<em>mpirun-args</em>.</p>
<p>In addition to the arguments documented in the yod man page, there are some experimental options.&nbsp; They can easily change or even disappear in future releases.&nbsp;&nbsp;Some of the experimental options are described in the table below.&nbsp; All of these are&nbsp;passed to yod via the <code>--opt </code>option.</p>
<p><br /></p>
<table class="wrapped relative-table" style="width: 100.0%;"><colgroup><col style="width: 9.35098%;" /><col style="width: 15.8787%;" /><col style="width: 40.2067%;" /><col style="width: 34.5637%;" /></colgroup>
<tbody>
<tr>
<th>Option</th>
<th>Arguments</th>
<th>Description</th>
<th>Additional Notes</th></tr>
<tr>
<td colspan="1">lwkmem-report</td>
<td colspan="1">&lt;level&gt;</td>
<td colspan="1">
<p>Generates a report of memory usage and writes to the kernel console when the process exits.</p>
<p>level:</p>
<p>0: default, no reporting</p>
<p>1: physical memory report</p>
<p>2: physical and virtual memory report</p></td>
<td colspan="1">xpmem statistics are in the virtual memory report.</td></tr>
<tr>
<td colspan="1">lwkmem-vmr-disable</td>
<td colspan="1">&lt;vmr&gt;</td>
<td colspan="1">
<p>Disables the use of LWK memory for the indicated VMR. Multiple comma separated VMRs can be specified. Supported vmr specifications: dbss, heap, anon_private, tstack</p></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">lwkmem-pma-cache</td>
<td colspan="1">&lt;page_type:num_pages&gt;</td>
<td colspan="1">Specify the number of cached physical pages to maintain for each of the page sizes. The default is 512 4k and 2m pages, and 4 1g pages. Multiple comma-separated arguments can be specified.</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">lwkmem-pma</td>
<td colspan="1">&lt;physical_mem_alloc&gt;</td>
<td colspan="1">Specify the physical memory allocator to be used. Currently the only physical memory allocater implemented is the 'buddy' allocator.</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">lwksched-disable-setaffinity=</td>
<td colspan="1">&lt;errno&gt;</td>
<td colspan="1">Do not perform any action as a result of the sched_setaffinnity system call if the target is an mOS thread.&nbsp;On return from the system call, set the returned ERRNO to the value provided.</td>
<td colspan="1">
<p>Examples:</p>
<p>(1)&nbsp; --opt lwksched-disable-setaffinity=0 will no-op the system call.</p>
<p>(2) &nbsp;--opt lwksched-disable-setaffinity=38 will cause the system call to fail with ENOSYS</p>
<p>This option is useful for debugging.&nbsp; There are no plans to make it officially supported.</p></td></tr>
<tr>
<td colspan="1">lwksched-enable-rr=</td>
<td colspan="1">&lt;time_quantum&gt;</td>
<td colspan="1">Modify the time quantum for round robin dispatching or disable round robin dispatching. By default, when more than one thread is executing on a CPU, round robin dispatching is automatically enabled with a 100ms time quantum. Each thread will execute&nbsp;up to the value of&nbsp; &lt;time_quantum&gt; milliseconds before being preempted by another thread of equal priority. The minimum supported time quantum is 10ms. If a value of 0 is specfied, automatic round robin dispatching will be disabled.&nbsp;</td>
<td colspan="1">
<p>Be default, no timer tick will occur if only one lwk thread is runnable on an LWK CPU.</p>
<p><br /></p></td></tr>
<tr>
<td colspan="1"><code>lwksched-stats</code></td>
<td colspan="1">&nbsp;<code><em>level</em></code></td>
<td colspan="1">&nbsp;
<p><span style="color: rgb(53,53,53);">Output counters to the kernel log at the time of process exit. Data detail is controlled by &lt;level&gt;. A value of 1 will generate an entry for every mOS CPU that had more than one mOS thread committed to run on it. A value of 2 will add a summary record for the exiting mOS process. A value of 3 will add records for all CPUs in the process and a process summary record for the exiting process regardless of commitment levels. Information provided: </span></p>
<p><span style="color: rgb(53,53,53);">PID: This is the TGID of&nbsp;the process. This can be used to visually group the CPUs that belong to a specific process CPUID: CPU corresponding to the data being displayed </span></p>
<p><span style="color: rgb(53,53,53);">THREADS: number of threads within the process (main thread plus pthreads) </span></p>
<p><span style="color: rgb(53,53,53);">CPUS: number of CPUs reserved for use by this process </span></p>
<p><span style="color: rgb(53,53,53);">MAX_COMMIT: high water mark of the number of mOS threads assigned to run on this CPU</span></p>
<p><span style="color: rgb(53,53,53);">CPU MAX_RUNNING: high water mark of the number of tasks enqueued to the mOS run queue, including kernel tasks. </span></p>
<p><span style="color: rgb(53,53,53);">GUEST_DISPATCH: number of times a non-mOS thread (kernel thread) was dispatched on this CPU. </span></p>
<p><span style="color: rgb(53,53,53);">TIMER_POP: the number of timer interrupts. Typically this would be as a result of a POSIX timer expiring or RR dispatching, if enabled through the option lwksched-enable-rr </span></p>
<p><span style="color: rgb(53,53,53);">SETAFFINITY: The number of sched_setaffinity system calls executed by this CPU. </span></p>
<p><span style="color: rgb(53,53,53);">UTIL-CPU: indicator that this CPU has been designated as a utility CPU meant to run utility threads such as the OMP monitor and the PSM Progress threads.</span></p></td>
<td colspan="1">
<p>This option is useful for debugging.</p>
<p>The content and format of the output are highly dependent on the current implementation of the mOS scheduler and therefore are likely to change in future releases.</p></td></tr>
<tr>
<td colspan="1"><code>util-threshold</code></td>
<td colspan="1">&nbsp;<code>&lt;X:Y&gt;</code></td>
<td colspan="1">The X value indicates the maximum number of LWK CPUs that can be used for hosting utility threads. The Y value represents the maximum number of utility threads allowed to be assigned to any one LWK CPU. Some examples: A value of &quot;0:0&quot; will prevent any utility threads from being placed on an LWK CPU and force all utility threads to be placed on the Linux CPUs that are defined to be the syscall target CPUs. A value of &quot;-1:1&quot; will allow any number of LWK CPUs to hold utility threads however only a&nbsp;maximum of one utility thread will be assigned to each LWK CPU.</td>
<td colspan="1">Default behavior is X = -1, Y = 1.&nbsp;The UTI API will be the preferred approach to controlling utility thread placement.</td></tr>
<tr>
<td colspan="1">idle-control</td>
<td colspan="1">&lt;<em>MECHANISM</em>,<em>BOUNDARY</em>&gt;</td>
<td colspan="1">
<p>MECHANISM is the fast-path idle/dispatch mechanism used by the idle task. The allowed values are:</p>
<ul>
<li>mwait - mwait instruction will be used for both fast dispatch and deep sleep situations.</li>
<li>halt - halt instruction in combination with an IPI sent by the waking thread will be used for fast dispatch. mwait will be used for deep sleep.</li>
<li>poll - polling will be used for fast dispatch, mwait will be used to request deep sleep.</li></ul>
<p>BOUNDARY is the boundary where the fast dispatch mechanism will be deployed. Beyond this boundary, the CPU will request deep sleep. The allowed values are:</p>
<ul>
<li>none - Entry to the idle task will always result in a request for deep sleep.</li>
<li>committed - A CPU that has a committed thread to run on it will use the fast dispatch mechanism. A CPU that is reserved by a process but does not have a thread assigned to run on it by the scheduler will request deep sleep using mwait.</li>
<li>reserved - A CPU reserved by the process will use the fast dispatch mechanism. A CPU that is not reserved will request deep sleep using mwait.</li>
<li>online - All LWK CPUs will use the fast dispatch mechanism. Deep sleep will never be requested.</li></ul></td>
<td colspan="1"><span>The default &lt;MECHANISM,BOUNDARY&gt; is: &lt;mwait,reserved&gt;</span></td></tr>
<tr>
<td colspan="1">cmci-control</td>
<td colspan="1">&lt;threshold, poll&gt;</td>
<td colspan="1">
<p>threshold:</p>
<ul>
<li>The number of correctable machine check events that must occur in a machine check bank before a correctable machine check interrupt is delivered to a LWK CPU that is hosting an mOS process. The value specified must be less than 32768.<span>&nbsp;</span><span>A value of 0 disables interrupt delivery to all LWK CPUs hosting the mOS process.</span></li>
<li>'disable-cmci': same as threshold = 0</li>
<li>'max-threshold': Set threshold to the maximum allowed value. This will typically be 32767 on newer hardware platforms. (note: this is the new default behavior)</li></ul>
<p>poll:</p>
<ul>
<li>'disable-poll': Polling will be disabled on the LWK CPUs that are hosting the mOS process. (note: this was the default behavior before this commit and will remain the default behavior)</li>
<li>'enable-poll': Polling will be enabled and operate with the same interval, behavior, and control as in the Linux OS</li></ul></td>
<td colspan="1">
<p>In all cases, when the mOS process ends, the machine check banks owned by the associated CPUs will be checked and any pending machine check events will be logged, even if we have not reached the threshold. Also any disabled CMCI's will be re-enabled, any modified thresholds will be restored, and polling will be re-enabled.</p>
<p>If a threshold is requested and the hardware does not support that threshold value, an info message will be written to the console log. There will be one message written per boot.</p></td></tr>
<tr>
<td colspan="1">enable-balancer</td>
<td colspan="1">&lt;type, param1, param2, param3&gt;</td>
<td colspan="1">
<p>type:</p>
<p>Can be either the value 'push' or 'pull'.</p>
<ul>
<li>push: This type of balancing action is initiated during the normal round robin scheduler timer tick.&nbsp; A thread may be pushed to an idle or lightly loaded CPU.
<ul>
<li>param1: Consider when delta load with target candidate greater than this value. Default: 12</li>
<li>param2: Consider when overcommitted CPU has executed for more than this time without blocking or yielding. Default 20ms</li>
<li>param3: The number of ms before a target CPU can be a target of another push. Default 10ms.</li></ul></li>
<li>pull: This type of balancing action occurs when a CPU goes into the idle state or if it has been in the idle state for a specified period of time. This idle CPU will look for the busiest CPU and potentially pull a thread from that CPU.
<ul>
<li>param1: idle timer tick frequency. Default: 100ms.</li>
<li>param2: overcommit threshold. Default: 20ms.</li>
<li>param3: idle time before first pull action. Default: 0ms.</li></ul></li></ul></td>
<td colspan="1">
<p>Can be useful in environments when CPU over-commitment cannot be avoided and the run-times are not able to intelligently place threads. If the enable-balancer option is speciffed with no parameters, the &quot;pull&quot; balancer will be the default and will use the default parameter values shown. If parameter values are not specified, the listed default values will be used.</p>
<p><br /></p></td></tr></tbody></table>
<h1>Recommended environment variables</h1>
<p>The mOS kernel will reserve unique CPU and memory resources for each process/rank within a node and will assign threads to the CPU resources owned (reserved) by the process. For these reasons, it is advisable to apply these runtime specific environment variables in order not to interfere with this mOS behavior.</p>
<table class="wrapped"><colgroup><col /><col /><col /></colgroup>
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
<td colspan="1">
<p>shm:tmi</p>
<p>shm:ofi</p></td>
<td colspan="1">For use on clusters with Intel(R) Omni-Path Fabric. Selects shared memory for intra-process communication.&nbsp; For 2018 Intel MPI editions, the recommended setting for inter-process communication is the&nbsp;Tag Matching Interface.&nbsp; Starting with 2019 Intel MPI editions, the&nbsp;recommended setting for inter-process communication is OpenFabrics Interfaces.&nbsp; See <a href="https://software.intel.com/en-us/mpi-developer-guide-linux-selecting-fabrics">https://software.intel.com/en-us/mpi-developer-guide-linux-selecting-fabrics</a>&nbsp;for additional information.</td></tr>
<tr>
<td colspan="1">I_MPI_TMI_PROVIDER</td>
<td colspan="1">psm2</td>
<td colspan="1"><span>For use on clusters with Intel(R) Omni-Path Fabric. Selects the PSM2 provider for the TMI fabric.&nbsp; This setting is recommended only for 2018 editions of Intel MPI; it has been deprecated or removed&nbsp;in 2019 editions.</span></td></tr>
<tr>
<td colspan="1">I_MPI_FALLBACK</td>
<td colspan="1">0</td>
<td colspan="1">Use only the specified communication fabric(s).</td></tr>
<tr>
<td>PSM2_RCVTHREAD</td>
<td>0 or 1</td>
<td>
<p>When set to 0, disables the PSM2 progress thread.</p>
<p>If not disabled, the&nbsp;PSM2 run-time will create an additional thread within each&nbsp;process. This additional thread could interfere with mOS process / thread placement and reduce performance. Some application environments may require the use of this progress thread in order to allow forward progress. In those environments&nbsp;the existence of the PSM2 progress thread must be made known to the mOS kernel through the yod --util_threads option. Please consult the yod man page for a more detailed description of this option.</p>
<p>Some 2019 Intel MPI editions require that this thread be enabled.</p></td></tr>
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
<p>Does not bind OpenMP threads to CPU resources, allowing the mOS kernel to choose from reserved CPU resources. If the operating system supports affinity, the compiler uses the OpenMP thread affinity interface to determine machine topology. Specify <code><span class="keyword">KMP_AFFINITY=verbose,none</span></code> to list a machine topology map. The other KMP_AFFINITY options are supported with mOS and can be specified if it is desired to allow the OpenMP run-time to place the OpenMP threads, overriding the mOS choices</p>
<p>See <a href="https://software.intel.com/en-us/node/522691">https://software.intel.com/en-us/node/522691</a></p></td></tr>
<tr>
<td colspan="1">HFI_NO_CPUAFFINITY</td>
<td colspan="1">1</td>
<td colspan="1">
<p><span><span>For use on clusters with Intel(R) Omni-Path Fabric. Disables </span></span><span>affinitization of the PSM2 progress thread.</span></p>
<p><br /></p></td></tr></tbody></table>
<h1>Utility Thread Application Programmer's Interface</h1>
<p>The UTIlity thread API (UTI API) has been developed by RIKEN Advanced Institute for Computational Science - Japan, Sandia National Laboratories, and Intel Corp. with feedback from Fujitsu and Argonne National Laboratory.</p>
<h2>Why use this API?</h2>
<p>The UTI API allows run-times and applications to control the placement of the threads which are not the primary&nbsp;computational threads within the application.</p>
<p>The API:</p>
<ul>
<li>Keeps these extra threads from interfering with computational threads.</li>
<li>Allows grouping and placing of utility threads across the ranks within a node to maximize performance.</li>
<li>Does not require the caller to have detailed knowledge of the system topology or the scheduler. Allows the kernel to&nbsp;provide intelligent placement and scheduling behavior.</li>
<li>Does not require the caller to be aware of other potentially conflicting run-time or application thread placement actions. CPU selection is managed globally across the node by&nbsp;mOS.</li></ul>
<h2>Utility Thread API Compiling and Linking</h2>
<ul>
<li>Header file /usr/include/uti.h contains the function and macro declarations.
<ul>
<li>#include &lt;uti.h&gt;</li></ul></li>
<li>Library /usr/lib/libmos.so contains the mOS implementation of the UTI API.&nbsp;&nbsp;Link using the following:
<ul>
<li>&quot;-lmos'</li></ul></li></ul>
<h2>Behaviors and Locations</h2>
<p>The&nbsp;programmer&nbsp;can provide behavior and location hints to the kernel. The kernel will then use its knowledge of the system topology and&nbsp;available scheduling facilities to intelligently place and run the utility thread.&nbsp; The scheduler can optimize scheduling actions for the utility thread for the following behaviors: CPU intensive, e.g., constant polling, high or low scheduling priority, processes that block or yield infrequently, or processes that expect to run on a dedicated CPU.&nbsp; The scheduler can also optimize placement considering:&nbsp; L1/L2/L3/NUMA-domain, specific Linux CPU, lightweight kernel CPU, or CPUs that handle fabric interrupts.</p>
<h2>Specifying a location</h2>
<p>There are various ways of specifying a location:</p>
<ul>
<li>Explicit NUMA domain
<ul>
<li>Supply a bit mask containing NUMA domains.</li></ul></li>
<li>Location&nbsp;relative to&nbsp;the caller of the API.
<ul>
<li>Same L1, L2, L3, or NUMA domain</li>
<li>Different L1, L2, L3, or NUMA domain</li></ul></li>
<li>Location relative to other utility threads specifying a common key.
<ul>
<li>Allows grouping of utility threads used across ranks within the node.</li>
<li>Used in conjunction with a specification of &quot;Same L1, L2, L3, or NUMA domain&quot;</li></ul></li>
<li>Type of CPU
<ul>
<li>Can be used in conjunction with the above location specifications</li>
<li>FWK -&nbsp;Linux CPU running under the Linux scheduler</li>
<li>LWK - lightweight kernel controlled CPU</li>
<li>Fabric Interrupt handling CPU</li></ul></li></ul>
<h2>Location Key Example</h2>
<p>This example shows the required sequence of operations to place utility threads on Linux CPUs running under the same L2 cache.</p>
<ul>
<li>Run-time agrees on a unique key value to use across ranks within a node.</li>
<li>Each rank creates a utility thread and specifies:
<ul>
<li>The same location key value.</li>
<li>Request&nbsp;<em>Same L2</em></li>
<li>Request <em>FWK</em> CPU type</li></ul></li>
<li>When the first utility thread is created, mOS will pick an appropriate Linux CPU&nbsp;and L2&nbsp;cache.</li>
<li>All subsequent utility threads created&nbsp;with the same key will be&nbsp;placed on Linux CPUs and share the same L2 cache.</li>
<li>The mOS kernel will assign&nbsp;the utility threads balanced across the available CPUs that satisfy the location requested.&nbsp;</li></ul>
<h2>UTI Attribute Object</h2>
<p>The UTI attribute object is an opaque object that contains the behavior and location information to be used by the kernel when a pthread is created. The definition of the fields&nbsp;within the object are OS specific and purposely hidden from the user interface.&nbsp;This object is treated similarly to the pthread_attr&nbsp;object within the pthread library. This object is passed&nbsp;to the uti_pthread_create() interface,&nbsp;along with the standard arguments passed to pthread_create(). The libmos.so library contains the functions&nbsp;used to prepare&nbsp;the attribute object for use.&nbsp;</p>
<h3>Initializing and Destroying the Attribute Object</h3>
<p>The following function is provided for initializing the attribute object before use:</p>
<ul>
<li>int uti_attr_init(uti_attr_t *attr);</li></ul>
<p>The following function is provided to destroy the attribute object:</p>
<ul>
<li>int uti_attr_destroy(uti_attr_t *attr);</li></ul>
<h3>Setting behaviors</h3>
<p>This is the list of library functions used to set behaviors in the attribute object:</p>
<ul>
<li>int uti_attr_cpu_intensive(uti_attr_t *attr);
<ul>
<li>CPU intensive thread, e.g. constant polling</li></ul></li>
<li>int uti_attr_high_priority(uti_attr_t *attr);
<ul>
<li>Expects high scheduling priority</li></ul></li>
<li>int uti_attr_low_priority(uti_attr_t *attr);
<ul>
<li>Expects low scheduling priority</li></ul></li>
<li>int uti_attr_non_cooperative(uti_attr_t *attr);
<ul>
<li>Does not play nice with others. Infrequenct yields and/or blocks</li></ul></li>
<li>int uti_attr_exclusive_cpu(uti_attr_t *attr);
<ul>
<li>Expectes to run on a dedicated CPU</li></ul></li></ul>
<h3>Setting locations</h3>
<p>This is the list of library functions used to set location in the attribute object:</p>
<ul>
<li class="O2">int uti_attr_numa_set(uti_attr_t *attr, unsigned long *nodemask,&nbsp;&nbsp; unsigned long maxnodes);</li>
<li class="O2">int uti_attr_same_numa_domain(uti_attr_t *attr);</li>
<li class="O2">int uti_attr_different_numa_domain(uti_attr_t *attr);</li>
<li class="O2">int uti_attr_same_l1(uti_attr_t *attr);</li>
<li class="O2">int uti_attr_different_l1(uti_attr_t *attr);</li>
<li class="O2">int uti_attr_same_l2(uti_attr_t *attr);</li>
<li class="O2">int uti_attr_different_l2(uti_attr_t *attr);</li>
<li class="O2">int uti_attr_same_l3(uti_attr_t *attr);</li>
<li class="O2">int uti_attr_different_l3(uti_attr_t *attr);</li>
<li class="O2">int uti_attr_prefer_lwk(uti_attr_t *attr);</li>
<li class="O2">int uti_attr_prefer_fwk(uti_attr_t *attr);</li>
<li class="O2">int uti_attr_fabric_intr_affinity(uti_attr_t *attr);</li>
<li class="O2">int uti_attr_location_key(uti_attr_t *attr, unsigned long key);</li></ul>
<h2 class="O2">Determining results</h2>
<p class="O2">The uti_pthread_create interface will return EINVAL if conflicting or invalid specifications are provided in the UTI attributes. For example, EINVAL will be returned if 'Same L2' and 'Different L2' are both requested. In these cases, no thread will be created.&nbsp;In other situations when there is no obvious conflict, the thread will be created, even if the requested location&nbsp;or behavior could not be satisfied. Location and behavior results can be determined using the&nbsp;interfaces listed below. The return values are 1=true, and 0=false. The&nbsp;setting of pthread attributes&nbsp;should be used with caution since, they will&nbsp;override the&nbsp;actions/results provided by the UTI attributes.</p>
<ul>
<li class="O2">int uti_result_different_numa_domain(uti_attr_t *attr);</li>
<li class="O2">int uti_result_same_l1(uti_attr_t *attr);</li>
<li class="O2">int uti_result_different_l1(uti_attr_t *attr);</li>
<li class="O2">int uti_result_same_l2(uti_attr_t *attr);</li>
<li class="O2">int uti_result_different_l2(uti_attr_t *attr);</li>
<li class="O2">int uti_result_same_l3(uti_attr_t *attr);</li>
<li class="O2">int uti_result_different_l3(uti_attr_t *attr);</li>
<li class="O2">int uti_result_prefer_lwk(uti_attr_t *attr);</li>
<li class="O2">int uti_result_prefer_fwk(uti_attr_t *attr);</li>
<li class="O2">int uti_result_fabric_intr_affinity(uti_attr_t *attr);</li>
<li class="O2">
<div class="O2 _mce_tagged_br">int uti_result_exclusive_cpu(uti_attr_t *attr);</div></li>
<li class="O2">
<div class="O2 _mce_tagged_br">int uti_result_cpu_intensive(uti_attr_t *attr);</div></li>
<li class="O2">
<div class="O2 _mce_tagged_br">int uti_result_high_priority(uti_attr_t *attr);</div></li>
<li class="O2">
<div class="O2 _mce_tagged_br">int uti_result_low_priority(uti_attr_t *attr);</div></li>
<li class="O2">
<div class="O2 _mce_tagged_br">int uti_result_non_cooperative(uti_attr_t *attr);</div></li>
<li class="O2">
<div class="O2 _mce_tagged_br">int uti_result_location(uti_attr_t *attr);</div></li>
<li class="O2">
<div class="O2 _mce_tagged_br">int uti_result_behavior(uti_attr_t *attr);</div></li>
<li class="O2">
<div class="O2 _mce_tagged_br">int uti_result(uti_attr_t *attr);</div></li></ul>
<h2 class="O2">Usage Example</h2>
<p class="O2">Note: if your application could be&nbsp;running concurrently&nbsp;with another application using&nbsp;the&nbsp;UTI API, you may need to&nbsp;generate a location key that does not mistakenly match the key in the other application. This example simply uses a statically defined key value.&nbsp;</p>
<blockquote>
<p><strong>#include &lt;uti.h&gt;</strong></p>
<p><strong>pthread_attr_t p_attr;</strong></p>
<p><strong>uti_attr_t uti_attr;</strong></p>
<p><strong>int ret;</strong></p>
<p><strong>..</strong></p>
<p><strong>/* Initialize the attribute objects */</strong></p>
<p><strong>if ((ret = pthread_attr_init(&amp;p_attr)) ||</strong></p>
<p><strong>&nbsp;&nbsp;&nbsp; (ret = uti_attr_init(&amp;uti_attr)))</strong></p>
<p><strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; goto uti_exit;</strong></p>
<p><strong>/* Request to put the thread on the same L2 as other utility threads.</strong></p>
<p><strong>&nbsp;* Also indicate that the thread repeatedly monitors a device.</strong></p>
<p><strong>&nbsp;*/</strong></p>
<p><strong>if ((ret = uti_attr_same_l2(&amp;uti_attr)) ||</strong></p>
<p><strong>&nbsp;&nbsp;&nbsp; (ret = uti_attr_location_key(&amp;uti_attr, 123456)) ||</strong></p>
<p><strong>&nbsp;&nbsp;&nbsp; (ret = uti_attr_cpu_intensive(&amp;uti_attr)))</strong></p>
<p><strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; goto uti_exit;</strong></p>
<p><strong>/* Create the utility thread */&nbsp;</strong></p>
<p><strong>if ((ret = uti_pthread_create(idp, &amp;p_attr, thread_start, thread_info, &amp;uti_attr)))</strong></p>
<p><strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; goto uti_exit;</strong></p>
<p><strong>/* Did the system accept our location and behavior request? */</strong></p>
<p><strong>if (!uti_result(&amp;uti_attr))</strong></p>
<p><strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; printf(&ldquo;Warning: utility thread attributes not honored.\n&rdquo;);</strong></p>
<p><strong>if ((ret = uti_attr_destroy(&amp;uti_attr)))</strong></p>
<p><strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; goto uti_exit;</strong></p>
<p><strong>..</strong></p>
<p><strong>uti_exit:</strong></p></blockquote>
<p>Interactions between pthread_attr and uti_attr</p>
<p>Avoid the use of pthread_attr_setaffinity_np when specifying a location with the uti_attr object. The pthread_attr_setaffinity_np directive is prioritized over the uti_attr location requests. If valid CPUs are specified, this&nbsp;action may alter the placement directives requested by the UTI attributes object. If invalid CPUs are provided, this will result in the uti_pthread_create interface returning EINVAL with no utility thread created.</p>
<p>Avoid the use&nbsp;of pthread_attr_set_schedparam and pthread_attr_setschedpolicy when specifying a behavior within the uti_attr_object. These attributes are prioritized over the uti_attr behavior requests.&nbsp;Usage may alter the actions that would have been taken based on the uti_attributes behavior hints. A policy or param that is invalid for an mOS process will result in the uti_pthread_create interface returning EINVAL with no utility thread created.</p>
<h1>Shared Memory with XPMEM</h1>
<p>The XPMEM implementation of mOS is derived from the open source XPMEM implementation <a style="text-align: left;text-decoration: none;" href="https://gitlab.com/hjelmn/xpmem"><u style="text-decoration: underline;">https://gitlab.com/hjelmn/xpmem.</u></a> It is compatible with the open source XPMEM implementation with respect to user APIs. <span style="color: rgb(51,51,51);text-decoration: none;">The user API description can be found either at the </span>open source XPMEM implementation specified at the link above or can be found in mOS XPMEM installation header files mentioned in the table below. In addition, a few fixes were made to the user space XPMEM library. Users can pick up these changes by re-building/linking their applications with mOS user space XPMEM library.</p>
<table class="wrapped"><colgroup><col /><col /></colgroup>
<tbody>
<tr>
<th>XPMEM component</th>
<th>Path to installation on mOS</th></tr>
<tr>
<td>Shared library</td>
<td>/usr/lib/<span style="color: rgb(11,1,23);">libxpmem.so</span></td></tr>
<tr>
<td>Header files</td>
<td>/usr/include/xpmem/</td></tr></tbody></table>
<p>XPMEM kernel module is loaded during the kernel boot up and will be ready to use upon a successful boot up without any additional steps needed by the user.</p>
<h2>Hugepage constraints</h2>
<p>The mOS XPMEM implementation supports huge pages for the attached virtual memory. This usage of huge pages for an attachment is subjected to constraints mentioned below. Terminology: an owner process is any user process that shares its virtual address space to be consumed by others; a non-owner is any other user process that attaches the owner's shared address space into its own virtual address space and then accesses the shared memory. The below table lists the constraints for huge page usage in the mOS XPMEM implementation and provides recommendations for handling such constraints.</p>
<p><br /></p>
<table class="relative-table wrapped" style="width: 99.88%;"><colgroup><col style="width: 43.86%;" /><col style="width: 56.12%;" /></colgroup>
<tbody>
<tr>
<td>
<p><strong>Constraints due to owner virtual&nbsp; memory</strong></p></td>
<td>
<p><strong>Recommendations</strong>&nbsp;</p></td></tr>
<tr>
<td>
<p>Usage of huge pages in the owner&nbsp; page table itself.</p></td>
<td>
<p>Map and share large LWK memory in the owner process.</p>
<p>Ex: For XPMEM share mmap() large areas (&gt;2 MB) using MAP_PRIVATE |&nbsp; MAP_ANONYMOUS flags or brk().</p></td></tr>
<tr>
<td>
<p>Remapping of huge pages is not&nbsp; supported for Linux memory.</p>
<p><span style="color: rgb(51,51,51);text-decoration: none;">For an LWK process the memory for data/bss, brk and private anonymous mmaps are allocated out of LWK memory and rest of the process memory is allocated from Linux memory (ex: text area, file backed mmaps etc). The huge pages supported by the mOS XPMEM in the non-owner is only for corresponding LWK memory in the owner process.</span></p></td>
<td>
<p>Avoid XPMEM share of Linux memory in the owner address space if large memory needs to be XPMEM shared. Expectation is that an LWK process will use more LWK memory than Linux memory.</p></td></tr>
<tr>
<td>
<p>The alignment of start address of&nbsp; shared segment</p>&nbsp;</td>
<td>
<p>Create a shared segment with a virtual start address aligned to a huge page boundary. Typically when large memory is mapped through LWKMEM the mapped address is already huge page aligned.</p></td></tr>
<tr>
<td>
<p>The length of shared segment.</p></td>
<td>Needs to be at least 2MB or 4MB based on the size of smallest huge TLB size supported by the hardware.&nbsp;</td></tr>
<tr>
<td>
<p>Holes in the virtual address space covered by the shared segment</p></td>
<td>
<p>It is recommended that the non-owner attaches to the owner's shared address space after it is mapped by the owner, Ex: using mmap, mremap or brk etc.&nbsp;Note this still supports creating an XPMEM share over the owners virtual address space that is not mapped yet (a hole); this recommendation simply states that the owner regions being attach to need to be fully mapped first.</p></td></tr>
<tr>
<td>
<p>Recreations of memory maps with larger sizes that could potentially result in using higher order huge pages</p></td>
<td>
<p>Alignment of an XPMEM attachment in the non-owner is largely dependent on the corresponding owner address space of the owner at the time of attachment. If the corresponding owner address space changes i.e. a previously existing map is unmapped and a new map is created with large size, then it is recommended to detach the existing xpmem attachment and create a new attachment to ensure that the attachment is aligned to newly allocated huge page size in the owner.</p></td></tr></tbody></table>
<table class="wrapped"><colgroup><col style="width: 218.0px;" /><col style="width: 645.0px;" /></colgroup>
<tbody>
<tr>
<td>
<p><strong>Constraints due to non-owner&nbsp;virtual memory</strong></p></td>
<td>
<p><strong>Recommendations</strong>&nbsp;</p></td></tr>
<tr>
<td>
<p>The length of XPMEM attachment used</p></td>
<td>
<p>It needs to be atleast 2MB or 4MB based on the size of smallest huge TLB size supported by the hardware.</p></td></tr>
<tr>
<td>
<p>Fixed start virtual address used for the attachment&nbsp;</p></td>
<td>
<p>Its recommended that the application not use a fixed start address (MAP_FIXED) for an&nbsp;attachment start address so that the kernel can choose a best huge page alignment for that attachment.</p></td></tr>
<tr>
<td>
<p>Offset of the attachment.&nbsp;</p></td>
<td>
<p>Offsets specifically that are not multiples of huge page size can result in attaching to an unaligned virtual memory start in the owner address space that in turn forces remap to use smaller pages if the resulting start/end address is in the middle of a huge page.&nbsp;</p></td></tr></tbody></table>
<p><br /></p>
<p>The yod option &lsquo;lwkmem-xpmem-stats&rsquo; has been implemented to capture the mOS XPMEM statistics while remapping huge pages. When this option is used, the statistics are visible in the dmesg log by each LWK process at the end of the run. It can be used while running an LWK application to see if the application experienced one of the above constraints.</p>
<p>Ex: yod -o lwkmem-xpmem-stats &lt;application&gt; &lt;application args&gt;<strong><br /></strong></p>
<h1>Tracing mOS Code</h1>
<p>Some components of the mOS&nbsp;LWK are instrumented with Linux' ftrace support.</p>
<p>Enabling/disabling trace events and dumping the trace buffer requires root permissions.</p>
<p>To enable tracing,&nbsp;write a&nbsp;'1' to&nbsp;the&nbsp;individual event's control file or to the global control file:</p>
<p><br /></p>
<p><code>&nbsp;&nbsp; # To see all of the supported events:</code></p>
<p><code>&nbsp;&nbsp;&nbsp;$ ls /sys/kernel/debug/tracing/events/mos</code></p>
<p><code>&nbsp;&nbsp;&nbsp;# To enable just the &quot;mos_clone_cpu_assign&quot; event:</code></p>
<p><code>&nbsp;&nbsp; $&nbsp;echo 1 &gt; /sys/kernel/debug/tracing/events/mos/mos_clone_cpu_assign/enable&nbsp;</code></p>
<p><code>&nbsp;&nbsp; # To enable all mOS events:</code></p>
<p><code>&nbsp;&nbsp; $ echo 1 &gt; /sys/kernel/debug/tracing/events/mos/enable</code></p>
<p>After you run, you can dump the trace buffer:</p>
<p><code>&nbsp;&nbsp; $ cat /sys/kernel/debug/tracing/trace</code></p>
<p>Tracing real workloads can easily overflow the trace ring, resulting in loss of data earlier in the run.&nbsp; This can be worked around easily by routing the ftrace pipe into a file prior to initiating the workload:</p>
<p><code>&nbsp;&nbsp; $ cat /sys/kernel/debug/tracing/trace_pipe | tee my.ftrace</code></p>
<p><br /></p>
