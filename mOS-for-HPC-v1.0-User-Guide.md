<h1>Node resource management</h1>
<p>mOS for HPC combines a lightweight kernel (LWK) with Linux. Resources, e.g., CPUs and physical memory blocks, are either managed by the LWK or by the Linux kernel. The process of giving resources to the LWK, thereby taking them away from Linux management, is called <strong>designation</strong>. Resources that have been designated for the LWK are still visible from Linux but are now under LWK control. For example, the Linux kernel, when directed to do so, can perform I/O using memory designated for the LWK, but the LWK decides how that memory is managed. LWK resource designation can be done at boot time, or later using the lwkctl command.</p>
<p>Giving some or all the designated LWK resources to an mOS process is called <strong>reservation</strong> and is done at process launch time using a utility called yod (see below). The third stage, <strong>allocation</strong>, happens when a running process requests a resource; e.g., through calls like mmap() or sched_setaffinity(). A process can only allocate resources that have been reserved for it at launch time, and designated as an LWK resource before that.</p>
<p>Earlier versions of mOS sent most system calls to Linux CPUs for processing. Only about a dozen calls that directly affected LWK resources were handled by the LWK locally. Since version v0.8, Linux calls are no longer forwarded to Linux CPUs. The LWK has access to all the Linux kernel code and we found that running that code locally is more efficient and does not increase OS jitter of LWK cores. Linux CPUs are still needed to boot the system, handle interrupts and timer ticks, and occasionally as utility CPUs for hosting application or runtime utility threads. A runtime system or a user can mark a given thread as a utility thread that may get moved to a Linux CPU if not enough LWK CPUs are available to execute the primary computation. Utility threads are usually not part of the high-performance computation but rather assist by monitoring or ensuring that progress is made in the background. As such, utility threads usually do not need a lot of compute power, but have a tendency to introduce noise into a system. Therefore, it is often best not to let them execute on the compute CPUs in use by the application. In many situations this can be accomplished using yod options. For more advanced management of utility threads, see <a href="https://github.com/intel/mOS/wiki/mOS-for-HPC-v1.0-Utility-Thread-API">mOS for HPC Utility Thread API</a>.</p>
<h1>Checking CPUs and memory designated to the lightweight kernel</h1>
<p>The lwkctl command can be used to display the LWK partition information. This includes the list of LWK CPUs, LWK memory and utility CPUs. </p>
<p>To see the output in human readable format use,</p>
<pre>lwkctl -s</pre>
<p>To see the output in raw format use,</p>
<pre>lwkctl -s -r</pre>
<p>For further details regarding usage refer to the lwkctl man page on a compute node where mOS for HPC is installed.</p>
<h1>Launching applications on mOS for HPC</h1>
<p>Applications are run under mOS for HPC through the use of a launcher command called <strong>
    <em>yod</em>
  </strong>.  Any program not launched with yod will simply run on Linux.  This document discusses how to use yod in conjunction with mpirun, but does not discuss job schedulers.</p>
<h2>Launching processes with yod</h2>
<p>The <em>yod </em>utility of mOS is the fundamental mechanism for reserving LWK resources for a process being spawned by the native job launcher.  The syntax is:</p>
<p style="margin-left: 30.0px;">
  <code>yod <em>yod-arguments program program-arguments</em>
  </code>
</p>
<p>One of<em> yod</em>'s principal jobs is to reserve LWK resources (CPUs, GPUs, memory) for the process being spawned.  <em>yod </em>supports a simple syntax whereby a fraction of the resources that have been designated for the LWK are reserved.  This is useful when launching multiple MPI ranks per node.  In such cases, the general pattern looks like this:</p>
<p style="margin-left: 30.0px;">
  <code>mpirun -ppn <em>N</em> <em>mpirun-args</em> yod -R 1/<em>N</em> <em>yod-args program program-args</em>
  </code>
</p>
<p>This reserves for each MPI rank an equal portion of the designated LWK resources.</p>
<p>Please consult the mpirun man page for further information on <em>mpirun-args</em>.</p>
<p>The following are the supported <em>yod </em>options. This information can also be found in the <em>yod </em>man page.</p>
<table class="relative-table wrapped" style="width: 94.8768%;">
  <colgroup>
    <col style="width: 34.4596%;"/>
    <col style="width: 65.5101%;"/>
  </colgroup>
  <tbody>
    <tr>
      <th scope="col">Option</th>
      <th scope="col">Description</th>
    </tr>
    <tr>
      <td>--<strong>resources</strong>, -<strong>R </strong>&lt;<u>
          <span style="color: rgb(0,51,102);">fraction</span></u>, <strong>all</strong>, <strong>MPI</strong>, <strong>file</strong>:<u>map_file</u>&gt;</td>
      <td>Reserves a portion of the LWK resources. If specified as a fraction, then the corresponding number of LWK cores and GPU devices are reserved, as well as an equal portion of the designated LWK memory. A <u>fraction</u> may be specified in floating point format or as a rational number M/N, where M and N are integers. If <strong>MPI </strong>is specified then MPI environment variables are used to determine the fractional amount  of  resources.   If <strong>file</strong>:<u>map_file</u> is specified, then a mapping file is used to specify LWK CPU and/or memory and/or number of utility threads per MPI rank. See RESOURCE MAP FILES for details. If <strong>all </strong>is specified, all designated LWK resources are reserved.  This option may not be combined with any of the <strong>--cpu</strong>, -<strong>-cores</strong>, <strong>--gpus</strong> or <strong>--mem</strong> options.</td>
    </tr>
    <tr>
      <td>--<strong>cpus</strong>, -<strong>c </strong>&lt;<u>list</u>, <u>
          <span style="color: rgb(0,51,102);">mask</span>
        </u>, <strong>all</strong>&gt;</td>
      <td>Reserves  the  specified  CPUs for the command being launched.  If <strong>all </strong>is specified, all available LWK CPUs are reserved.  Otherwise, the argument describes a list of LWK CPU to be reserved and is in either <u>list </u>or <u>mask </u>format.</td>
    </tr>
    <tr>
      <td>--<strong>cores</strong>, -<strong>C </strong>&lt;<u>number</u>, <u>fraction</u>, <strong>all</strong>, <strong>MPI</strong>&gt;</td>
      <td>Reserves the specified number of LWK cores for the command being launched.  If <strong>all </strong>is specified, all  available LWK cores are reserved.  Otherwise, the argument specifies either a <u>number </u>of cores to be reserved, or a <u>fraction </u>of the overall LWK cores designated for mOS use.  A fraction may be specified in floating point format or as a rational number M/N, where M and N are integers.   Fractions must be in the interval (0, 1].  If <strong>MPI </strong>is specified then MPI environment variables are used to determine the fractional amount of core resources.</td>
    </tr>
    <tr>
      <td colspan="2"> The following options control reservation of LWK memory.  If specified, then LWK CPUs must also be specified via either  the  --<strong>cpus  </strong>or the --<strong>cores </strong>option.</td>
    </tr>
    <tr>
      <td>--<strong>mem</strong>, -<strong>M </strong>&lt;<u>
          <span style="color: rgb(0,51,102);">size</span>
        </u>, <u>fraction</u>, <strong>all</strong>, <strong>MPI</strong>&gt;</td>
      <td>Reserve the specified amount of memory for the command being launched.  <u>Size </u>is an integer or decimal number, optionally augmented with K, M or G to indicate units of kilobytes, megabytes or gigabytes, respectively.  A <u>fraction </u>reserves memory as a portion  of  the overall amount of memory designated for LWK use.  Fractions must be in the interval (0.0, 1.0) and may be specified either in floating point format or as a rational number M/N, where M and N are integers (M &lt;= N). If <strong>all </strong>is specified,  then  all available LWK memory is reserved.  If <strong>MPI </strong>is specified then MPI environment variables are used to determine the fractional amount of memory resources.</td>
    </tr>
    <tr>
      <td colspan="2">The following options control the reservation of GPU devices. If these options are not specified and if the ZE_AFFINITY_MASK environment variable  is set, the ZE_AFFINITY_MASK will control the available GPU devices. If neither of these options nor the --<strong>resources</strong>/-<strong>R </strong>option is specified and the ZE_AFFINITY_MASK is not set, <em>yod </em>will reserve all available GPU devices.</td>
    </tr>
    <tr>
      <td>--<strong>gpus</strong>, -<strong>G </strong>&lt;<u>number</u>, <u>fraction</u>, <strong>all</strong>&gt;</td>
      <td>Reserves the specified number of GPU devices for the command being launched. If <strong>all </strong>is specified, all available GPU devices are reserved.  Otherwise, if the argument specifies either a <u>number </u>of GPU devices to be reserved, or a <u>fraction </u>of the total GPU devices available for mOS use.  A fraction may be specified in floating point format or as a rational number M/N, where M and N are  integers.  Fractions must be in the interval (0, 1].  If <strong>MPI </strong>is specified then MPI environment variables are used to determine the fractional amount of GPU resources.  If this option is specified, then LWK CPUs must also be specified  via  either  the --<strong>cpus </strong>or the --<strong>cores </strong>option along with memory. This option and the <strong>--gpu-tiles</strong> option are mutually exclusive.</td>
    </tr>
    <tr>
      <td>--<strong>gpu-tiles</strong>, -<strong>g </strong>&lt;<u>number</u>, <u>fraction</u>, <strong>all</strong>&gt;</td>
      <td>Reserves  the  specified  number  of  GPU  tiles for the command being launched. If <strong>all </strong>is specified, all available GPU tiles are reserved.  Otherwise, the argument specifies either a <u>number </u>of GPU tiles to be reserved, or a <u>fraction </u>of the  total  GPU  tiles available for mOS use.  A <u>fraction </u>may be specified in floating point format or as a rational number M/N, where M and N are integers.  Fractions must be in the interval (0, 1].  If <strong>MPI </strong>is specified then MPI environment variables are used  to  determine  the fractional  amount  of GPU resources.  If this option is specified, then LWK CPUs must also be specified via either the --<strong>cpus </strong>or the --<strong>cores </strong>option along with memory. This option and the --<strong>gpus </strong>option are mutually exclusive.</td>
    </tr>
    <tr>
      <td colspan="2">Additional options</td>
    </tr>
    <tr>
      <td>--<strong>util_threads</strong>, -<strong>u </strong>&lt;<u>number</u>&gt;</td>
      <td>Specify <u>number</u> of threads to be identified as utility threads within the process being launched. If a value  is specified,  the kernel will heuristically identify that number of threads as utility threads and provide special placement and behaviors to those threads. If no value is specified, the kernel will make no heuristic identification of utility threads. If the number of  utility threads is specified in the -<strong>R </strong>
        <strong>file:</strong><u>map_file</u> option then that value overrides the value specified here.</td>
    </tr>
    <tr>
      <td>--<strong>resource_algorithm </strong>&lt;<strong>numa</strong>, <strong>simple</strong>, <strong>random</strong>&gt;</td>
      <td>Controls  the selection and layout of CPUs relative to the overall set of designated LWK CPUs.  See RESOURCE ALGORITHMS for additional information.  The default is <strong>numa</strong>.</td>
    </tr>
    <tr>
      <td>--<strong>memory-preference</strong>, -<strong>p </strong>&lt;<u>preference</u>&gt;</td>
      <td>States preferences of types of memory to use for various kinds of allocations.  See MEMORY PREFERENCES  for  additional  information.</td>
    </tr>
    <tr>
      <td>--<strong>layout </strong>&lt;<u>description</u>&gt;</td>
      <td>Provides CPU (hardware thread) ordering suggestions to the mOS scheduler.  See THREAD LAYOUT for additional information.</td>
    </tr>
    <tr>
      <td>--<strong>rank-layout</strong> &lt;<strong>compact</strong>, <strong>scatter</strong>[:<u>stride</u>], <strong>disabled</strong>&gt;</td>
      <td>Provides  a hint to lay out ranks in a prescribed order.  A <strong>compact </strong>layout will place adjacent ranks near each other, from a NUMA perspective.  A <strong>scatter </strong>layout will interleave ranks using a stride; if not specified, the stride will  be  the  number  of  NUMA domains  for  CPUs.  Disabling the layout will not prescribe any specific layout of the ranks with respect to NUMA domains.  This option is a hint and requires additional support from the underlying MPI launch mechanism.</td>
    </tr>
    <tr>
      <td>--<strong>brk-clear-length</strong> <u>size</u>
      </td>
      <td>For non-negative size values, <u>size </u>defines the number of bytes to clear (zero) at the beginning of the expanded region when the brk system call expands the data segment.  For negative size values, the entire expanded region will be cleared.  The default behavior is to clear 4K.  The size argument may be specified in integer or symbolic format (4K, 2M, 1G, etc.).</td>
    </tr>
    <tr>
      <td>--<strong>mosview </strong>&lt;<strong>lwk</strong>, <strong>all</strong>&gt;</td>
      <td>Sets the mOS view of process being launched.  If <strong>lwk </strong>is specified, the process will see only LWK global resources but not Linux resources.  If <strong>all </strong>is specified, the process will see both LWK and Linux resources.  The default is <strong>all</strong>.</td>
    </tr>
    <tr>
      <td>--<strong>maxpage </strong>
        <u>scope</u>:<u>maxpage</u>
      </td>
      <td>Sets the largest page size that can be used for a virtual memory region.  s<u>cope </u>can be <strong>dbss </strong>for .data/.bss area, <strong>heap </strong>for brk area, <strong>anon_private </strong>for private anonymous area, <strong>tstack </strong>for thread stacks, <strong>stack </strong>for process stack or <strong>all </strong>for all LWK memory backed areas.  <u>maxpage </u>can be either <strong>4k</strong>, <strong>2m</strong>, or <strong>1g</strong>. Setting for multiple virtual memory regions can be specified by using separator '/'  between settings of each virtual memory region. One can specify a different maxpage for each region.  If setting for a virtual memory region is not specified then by default the largest page size supported by the hardware is used for that region, unless interleaving is active. If interleaving is active, then the default maximum page size is 2m.</td>
    </tr>
    <tr>
      <td>--<strong>pagefault </strong>
        <u>scope:level</u>
      </td>
      <td>Sets the page faulting level that can be used for a virtual memory region. <u>scope </u>can be <strong>dbss </strong>for .data/.bss area, <strong>heap </strong>for brk area, <strong>anon_private </strong>for private anonymous area, <strong>tstack </strong>for thread stacks, <strong>stack </strong>for process stack or <strong>all </strong>for all LWK memory backed areas.  <u>level </u>can be either nofault or <strong>onefault</strong>. Setting for multiple virtual memory regions can be specified by using  separator '/'  between settings of each virtual memory region. One can specify a different level for each region.  If setting for a virtual memory region is not specified then a default setting of <strong>nofault </strong>is applied.</td>
    </tr>
    <tr>
      <td>--<strong>mempolicy </strong>
        <u>scope:type</u>
      </td>
      <td>Sets the memory policy type that can be used for a virtual memory region.  <u>scope </u>can be <strong>dbss </strong>for .data/.bss area, <strong>heap </strong>for brk area, <strong>anon_private </strong>for private anonymous area, <strong>tstack </strong>for thread stacks, <strong>stack </strong>for process stack or <strong>all </strong>for all LWK memory backed areas.  type can be either <strong>normal</strong>, <strong>random</strong>, <strong>interleave</strong>, or <strong>interleave_random</strong>. Setting for multiple virtual memory regions  can  be specified  by  using  separator  '/'  between  settings of each virtual memory region.  One can specify a different type for each region. If setting for a virtual memory region is not specified then a default setting of <strong>interleave</strong> is applied if there is more than 1 NUMA domain reserved for a memory type otherwise the default setting is <strong>normal</strong>
      </td>
    </tr>
    <tr>
      <td>--<strong>dry-run</strong>
      </td>
      <td>Do not actually reserve resources and launch.</td>
    </tr>
    <tr>
      <td>--<strong>verbose</strong>, -<strong>v </strong>&lt;<u>number</u>&gt;</td>
      <td>Controls the verbosity of <em>yod</em>.  <u>number </u>is an integer between <strong>0</strong> and <strong>9</strong>. </td>
    </tr>
    <tr>
      <td>--<strong>help</strong>, -<strong>h</strong>
      </td>
      <td>Prints a terse version of this documentation.</td>
    </tr>
    <tr>
      <td>--<strong>option</strong>, -<strong>o </strong>
        <u>kernel-option[=value]</u>
      </td>
      <td>Passes  a <u>kernel-option</u> to the mOS kernel. In addition to the previously described options in this table, <em>yod </em>contains several experimental kernel options. These may be elevated to be fully supported or may disappear in future releases.  The kernel options are described in the following table. </td>
    </tr>
  </tbody>
</table>
<p>
  <br/>
</p>
<p>
  <br/>
</p>
<table class="wrapped relative-table" style="width: 94.9948%;">
  <colgroup>
    <col style="width: 9.88377%;"/>
    <col style="width: 16.6926%;"/>
    <col style="width: 57.1612%;"/>
    <col style="width: 16.3174%;"/>
  </colgroup>
  <tbody>
    <tr>
      <th colspan="2">Kernel Option<br/>
        <br/>
      </th>
      <th colspan="2">Description<br/>
        <br/>
      </th>
    </tr>
    <tr>
      <td colspan="2">
        <strong>lwkmem-report=</strong>&lt;<u>level</u>&gt;</td>
      <td colspan="2">
        <p>Generates a report of memory usage and writes to the kernel console when the process exits. Values for <u>level</u>:</p>
        <ul>
          <li>0: default, no reporting</li>
          <li>1: physical memory report</li>
          <li>2: physical and virtual memory report</li>
        </ul>xpmem statistics are in the virtual memory report.</td>
    </tr>
    <tr>
      <td colspan="2">
        <strong>lwkmem-vmr-disable</strong>=&lt;<u>vmr</u>&gt;</td>
      <td colspan="2">
        <p>Disables the use of LWK memory for the indicated VMR. Multiple comma separated VMRs can be specified. Supported <u>vmr </u>specifications: <strong>dbss</strong>, <strong>heap</strong>, <strong>anon_private</strong>, <strong>tstack</strong>
        </p>
      </td>
    </tr>
    <tr>
      <td colspan="2">
        <strong>lwkmem-pma-cache</strong>=&lt;<u>page_type:num_pages</u>&gt;</td>
      <td colspan="2">Specify the number of cached physical pages to maintain for each of the page sizes. The default is <strong>512 4k</strong> and <strong>2m</strong> pages, and <strong>4</strong> <strong>1g</strong> pages. Multiple comma-separated arguments can be specified.</td>
    </tr>
    <tr>
      <td colspan="2">
        <strong>lwkmem-pma</strong>=&lt;<u>physical_mem_alloc</u>&gt;</td>
      <td colspan="2">Specify the physical memory allocator to be used. Currently the only <u>physical_mem_alloc</u> implemented is the <strong>buddy </strong>allocator.</td>
    </tr>
    <tr>
      <td colspan="2">
        <strong>lwksched-disable-setaffinity</strong>=&lt;<u>errno</u>&gt;</td>
      <td colspan="2">Do not perform any action as a result of the sched_setaffinnity system call if the target is an mOS thread. On return from the system call, set the returned ERRNO to the value provided.<br/>
        <p>Examples:</p>
        <ul>
          <li>--opt lwksched-disable-setaffinity=0 will no-op the system call.</li>
          <li>--opt lwksched-disable-setaffinity=38 will cause the system call to fail with ENOSYS</li>
        </ul>
        <p>This option is useful for debugging.  There are no plans to make it officially supported.</p>
      </td>
    </tr>
    <tr>
      <td colspan="2">
        <strong>lwksched-enable-rr</strong>=&lt;<u>time_quantum</u>&gt;</td>
      <td colspan="2">Modify the time quantum for round robin dispatching or disable round robin dispatching. By default, when more than one thread is executing on a CPU, round robin dispatching is automatically enabled with a 100ms time quantum. Each thread will execute up to the value of  &lt;time_quantum&gt; milliseconds before being preempted by another thread of equal priority. The minimum supported time quantum is 10ms. If a value of 0 is specified, automatic round robin dispatching will be disabled.  By default, no timer tick will occur if only one LWK thread is runnable on an LWK CPU.</td>
    </tr>
    <tr>
      <td colspan="2">
        <strong>lwksched-stats</strong>
        =&lt;<u>level</u>&gt;
      </td>
      <td colspan="2">Output counters to the kernel log at the time of process exit. Data detail is controlled by &lt;level&gt;. A value of 1 will generate an entry for every mOS CPU that had more than one mOS thread committed to run on it. A value of 2 will add a summary record for the exiting mOS process. A value of 3 will add records for all CPUs in the process and a process summary record for the exiting process regardless of commitment levels. Information provided:<ul>
          <li>
            <span style="color: rgb(53,53,53);">PID: This is the TGID of the process. This can be used to visually group the CPUs that belong to a specific process CPUID: CPU corresponding to the data being displayed </span>
          </li>
          <li>
            <span style="color: rgb(53,53,53);">THREADS: number of threads within the process (main thread plus pthreads) </span>
          </li>
          <li>
            <span style="color: rgb(53,53,53);">CPUS: number of CPUs reserved for use by this process </span>
          </li>
          <li>
            <span style="color: rgb(53,53,53);">MAX_COMMIT: high water mark of the number of mOS threads assigned to run on this CPU</span>
          </li>
          <li>
            <span style="color: rgb(53,53,53);">CPU MAX_RUNNING: high water mark of the number of tasks enqueued to the mOS run queue, including kernel tasks. </span>
          </li>
          <li>
            <span style="color: rgb(53,53,53);">GUEST_DISPATCH: number of times a non-mOS thread (kernel thread) was dispatched on this CPU. </span>
          </li>
          <li>
            <span style="color: rgb(53,53,53);">TIMER_POP: the number of timer interrupts. Typically this would be as a result of a POSIX timer expiring or RR dispatching, if enabled through the option lwksched-enable-rr </span>
          </li>
          <li>
            <span style="color: rgb(53,53,53);">SETAFFINITY: The number of sched_setaffinity system calls executed by this CPU. </span>
          </li>
          <li>
            <span style="color: rgb(53,53,53);">UTIL-CPU: indicator that this CPU has been designated as a utility CPU meant to run utility threads such as the OMP monitor and the PSM Progress threads.</span>
          </li>
        </ul>
        <p>The content and format of the output are highly dependent on the current implementation of the mOS scheduler and therefore are likely to change in future releases.</p>
      </td>
    </tr>
    <tr>
      <td colspan="2">
        <strong>
          <span style="color: rgb(0,0,0);">util-threshold</span>
        </strong>
        =&lt;<u>X:Y</u>&gt;
      </td>
      <td colspan="2">The <u>X</u> value indicates the maximum number of LWK CPUs that can be used for hosting utility threads. The <u>
          <span style="color: rgb(0,51,102);">Y </span>
        </u>value represents the maximum number of utility threads allowed to be assigned to any one LWK CPU. Some examples: A value of <strong>0:0</strong> will prevent any utility threads from being placed on an LWK CPU and force all utility threads to be placed on the Linux CPUs that are defined to be the syscall target CPUs. A value of <strong>-1:1</strong> will allow any number of LWK CPUs to hold utility threads however only a maximum of one utility thread will be assigned to each LWK CPU.<br/>Default behavior is <u>X</u> = <strong>-1</strong>, <u>Y</u> = <strong>1</strong>. The UTI API would be a more controlled approach to placing a utility thread.</td>
    </tr>
    <tr>
      <td colspan="2">
        <strong>idle-control</strong>=&lt;<u>mechanism</u>,<u>boundary</u>&gt;</td>
      <td colspan="2">
        <p>
          <u>mechanism </u>is the fast-path idle/dispatch mechanism used by the idle task. The allowed values are:</p>
        <ul>
          <li>
            <strong>mwait </strong>- mwait instruction will be used for both fast dispatch and deep sleep situations.</li>
          <li>
            <strong>halt </strong>- halt instruction in combination with an IPI sent by the waking thread will be used for fast dispatch. mwait will be used for deep sleep.</li>
          <li>
            <strong>poll </strong>- polling will be used for fast dispatch, mwait will be used to request deep sleep.</li>
        </ul>
        <p>
          <u>boundary </u>is the boundary where the fast dispatch mechanism will be deployed. Beyond this boundary, the CPU will request deep sleep. The allowed values are:</p>
        <ul>
          <li>
            <strong>none </strong>- Entry to the idle task will always result in a request for deep sleep.</li>
          <li>
            <strong>committed </strong>- A CPU that has a committed thread to run on it will use the fast dispatch mechanism. A CPU that is reserved by a process but does not have a thread assigned to run on it by the scheduler will request deep sleep using mwait.</li>
          <li>
            <strong>reserved </strong>- A CPU reserved by the process will use the fast dispatch mechanism. A CPU that is not reserved will request deep sleep using mwait.</li>
          <li>
            <strong>online </strong>- All LWK CPUs will use the fast dispatch mechanism. Deep sleep will never be requested.</li>
        </ul>
        <span>The default &lt;<u>mechanism</u>,<u>boundary</u>&gt; is: &lt;<strong>mwait</strong>,<strong>reserved</strong>&gt;</span>
      </td>
    </tr>
    <tr>
      <td colspan="2">
        <strong>cmci-control</strong>=&lt;<u>threshold</u>, <u>poll</u>&gt;</td>
      <td colspan="2">
        <p>
          <u>threshold</u>:</p>
        <ul>
          <li>The number of correctable machine check events that must occur in a machine check bank before a correctable machine check interrupt is delivered to an LWK CPU that is hosting an mOS process. The value specified must be less than 32768.<span> </span>
            <span>A value of 0 disables interrupt delivery to all LWK CPUs hosting the mOS process.</span>
          </li>
          <li>
            <strong>disable-cmci</strong>: same as threshold = 0</li>
          <li>
            <strong>max-threshold</strong>: (default) Set threshold to the maximum allowed value. This will typically be 32767 on newer hardware platforms. </li>
        </ul>
        <p>
          <u>poll</u>:</p>
        <ul>
          <li>
            <strong>disable-poll</strong>: Polling will be disabled on the LWK CPUs that are hosting the mOS process. (note: this was the default behavior before this commit and will remain the default behavior)</li>
          <li>
            <strong>enable-poll</strong>: Polling will be enabled and operate with the same interval, behavior, and control as in the Linux OS</li>
        </ul>
        <p>In all cases, when the mOS process ends, the machine check banks owned by the associated CPUs will be checked and any pending machine check events will be logged, even if we have not reached the threshold. Also any disabled CMCI's will be re-enabled, any modified thresholds will be restored, and polling will be re-enabled.</p>
        <p>If a threshold is requested and the hardware does not support that threshold value, an info message will be written to the console log. There will be one message written per boot.</p>
      </td>
    </tr>
    <tr>
      <td colspan="2">
        <strong>enable-balancer</strong>=&lt;<u>type</u>, <u>param1</u>, <u>param2</u>, <u>param3</u>&gt;</td>
      <td colspan="2">
        <p>
          <u>type</u>: Can be either the value 'push' or 'pull'. If neither is specified, the default behavior will be <strong>pull</strong>
        </p>
        <ul>
          <li>
            <strong>push</strong>: This type of balancing action is initiated during the normal round robin scheduler timer tick.  A thread may be pushed to an idle or lightly loaded CPU.<ul>
              <li>
                <u>param1</u>: Consider when delta load with target candidate greater than this value. Default: <strong>12</strong>
              </li>
              <li>
                <u>param2</u>: Consider when overcommitted CPU has executed for more than this time without blocking or yielding. Default <strong>20</strong>ms</li>
              <li>param3: The number of ms before a target CPU can be a target of another push. Default <strong>10</strong>ms.</li>
            </ul>
          </li>
          <li>
            <strong>pull</strong>: This type of balancing action occurs when a CPU goes into the idle state or if it has been in the idle state for a specified period of time. This idle CPU will look for the busiest CPU and potentially pull a thread from that CPU.<ul>
              <li>
                <u>param1</u>: idle timer tick frequency. Default: <strong>100</strong>ms.</li>
              <li>
                <u>param2</u>: overcommit threshold. Default: <strong>20</strong>ms.</li>
              <li>
                <u>param3</u>: idle time before first pull action. Default: <strong>0</strong>ms.</li>
            </ul>
          </li>
        </ul>
        <p>Can be useful in environments when CPU over-commitment cannot be avoided and the run-times are not able to intelligently place threads.</p>
      </td>
    </tr>
  </tbody>
</table>
<h4>CPU MASKS AND LISTS</h4>
<p>The first logical CPU is CPU 0. The second is CPU 1. And so on. CPU masks in yod are hexadecimal literals specified in little endian order. The least significant bit corresponds to CPU 0 and so on. Masks must begin with either "0x" or "0X". CPU lists are CPU numbers or ranges of numbers separated by commas. For example, the list '0-2,8' is equivalent to mask 0x107.</p>
<h4>RESOURCE ALGORITHMS</h4>
<p>The <strong>--cpus</strong> form of LWK CPU reservation is explicit in that it specifically identifies the CPUs to be reserved. Other forms are less explicit and in these cases, <em>yod </em>uses the <strong>--resource_algorithm</strong> specification to reserve and select CPUs and memory. The <strong>numa </strong>resource algorithm attempts to reserve LWK cores and memory that are near each other in the NUMA sense. The <strong>simple </strong>resource algorithm reserves LWK cores from the available poll, in ascending order. Memory is reserved from NUMA domains in ascending order. The <strong>random </strong>CPU algorithm reserves LWK cores randomly from the available pool.</p>
<h4>THREAD LAYOUT</h4>
<p>The <strong>--layout </strong>&lt;description&gt; option may be used to suggest how software threads are assigned to CPUs (hardware threads) once specific CPUs have been reserved for the process being launched. The &lt;description&gt; argument may be specified as <strong>scatter</strong>, <strong>compact</strong>, or a permutation of the dimensions <strong>node</strong>, <strong>tile</strong>, <strong>core</strong>, and <strong>cpu</strong>.</p>
<p>The <strong>scatter </strong>option spreads threads out as much as possible within the reserved LWK CPUs. It is equivalent to <strong>node</strong>,<strong>tile</strong>,<strong>core</strong>,<strong>cpu </strong>and thus will attempt to spread out across nodes before repeating tiles, spread out across tiles before repeating cores, and so on. This is the default.</p>
<p>The compact option is the opposite of scatter and is equivalent to <strong>cpu</strong>,<strong>core</strong>,<strong>tile</strong>,<strong>node</strong>. It will select CPUs (hardware threads) on a core before moving to another core. Likewise, it will use all cores on a tile before expanding to another tile, and so on.</p>
<p>Other permutations of <strong>node</strong>, <strong>tile</strong>, <strong>core</strong>, and <strong>cpu </strong>may be passed to specify the sort order of the CPUs. </p>
<p>The <strong>node</strong>, <strong>tile</strong>, <strong>core</strong>, and <strong>cpu </strong>terms may also be augmented with a <strong>:&lt;count&gt;</strong> suffix which will prefer the number of the described entities. For example, <strong>cpu:1</strong> will construct a layout that uses the first CPU in all reserved cores before using the 2nd and subsequent CPUs in any reserved core. And so <strong>cpu:1,core,tile,node</strong> is compact from a node, tile and core perspective, but will initially consume one CPU per each reserved core before binding threads to the remaining CPUs of the reserved cores.</p>
<h4>MEMORY PREFERENCES</h4>
<p>Preferences have the form <strong>scope[:size]:order</strong>. The <strong>scope </strong>term identifies a virtual memory region and can be <strong>dbss </strong>for .data/.bss area, <strong>heap </strong>for brk area, <strong>anon_private</strong> for anonymous mmap area, <strong>tstack </strong>for thread stacks or <strong>all </strong>for all LWK memory backed areas.</p>
<p>The <strong>order </strong>term lists types of memory in order of preference. This is a comma delimited list of <strong>hbm</strong>, <strong>dram</strong>, and <strong>nvram</strong>. The default ordering is <strong>hbm,dram,nvram</strong>. If not all types of memory are explicitly stated, the list is implicitly completed with missing types from this default order. </p>
<p>The <strong>size </strong>term, if present, applies the preference to allocations larger than or equal to the specified size. If not specified, size is implicitly 1.</p>
<p>Multiple preferences are separated with a '/' character. </p>
<p>If no preference is specified, the default behavior <strong>all:1:hbm,dram,nvram</strong>. Any preferences specified are relative to this default and are applied in order from left to right. </p>
<p>
  <em>Example:</em> </p>
<p>
  <strong>yod -p all:dram/anon_private:65536:hbm</strong>
</p>
<p>Gives precedence to DRAM for all memory allocations, except private, anonymous mmaps of 64K or larger. These mmaps will first attempt to be satisfied with high bandwidth memory.</p>
<h4>RESOURCE MAP FILES</h4>
<p>The <strong>file:</strong> variant of the <strong>--resources</strong> option may be used to map CPU, memory, and number of utility threads per MPI rank. The file contains lines of the form:</p>
<p>&lt;local-rank&gt; &lt;resource-spec&gt;...</p>
<p>Where &lt;local-rank&gt; is either an integer identifying the Nth rank on the node or the wildcard character '*'. The &lt;resource-spec&gt; can identify  CPUs, cores, memory, number of utility threads, and/or resource option. The wildcard line is optional. It matches all ranks and should be the last line in the file. Comments are allowed and start with the '#' character.</p>
<p>This option requires that the MPI_LOCALRANKID environment variable is set to identify the rank's ordinal with the node.</p>
<p>Example:</p>
<p> # The first rank on the node will use 1/4 of the designated resources:</p>
<p> 0 -R 1/4</p>
<p> # The second rank on the node will use CPU 9 and 1 gigabyte of memory:</p>
<p> 1 -c 9 -M 1G</p>
<p> # All other ranks use 1 core and 1/8 of the designated memory:</p>
<p> * --cores 1 --mem 1/8</p>
<p>YOD ENVIRONMENT VARIABLES</p>
<p>YOD_VERBOSE may be used to control the verbosity. Specifying <strong>--verbose=</strong> on the command line takes precedence over this environment variable.</p>
<h1>Recommended environment variables</h1>
<p>The mOS kernel will reserve unique CPU and memory resources for each process/rank within a node and will assign threads to the CPU resources owned (reserved) by the process. For these reasons, it is advisable to prevent MPI implementations and high speed fabric implementations from placing processes and threads on specific CPUs. This behavior will likely cause a conflict with <em>yod</em>'s management of resources. For example, Intel MPI will by default attempt to pin ranks to specific CPUs. This action must be disabled by using I_MPI_PIN=off. Another example is in the Intel(R) Omni-Path Fabric. It will attempt to place a worker thread on a specific CPU. To disable this behavior, HFI_NO_CPUAFFINITY=1 should be set. Set the appropriate environment variables for you particular environment/hardware. In addition, if you are running in an OpenMP environment and if you want mOS to place the OpenMP threads, then KMP_AFFINITY=none should be set. You can allow OpenMP to place threads. The mOS OS will respect OpenMP thread placement.
If left to its own defaults, OneCCL may attempt to affinitize worker threads onto CPUs outside of the LWK CPUs that have been reserved for the current process. This will result in an error being reported by the runtime and the application will be terminated. The same problem will occur if the user supplied an affinity list containing CPUs outside of the reserved LWK CPUs. If no CCL_WORKER_AFFINITY list is provided, YOD will create one prior to executing the application. It will assign the CCL worker threads to the last 4 CPUs in the sequence list of reserved LWK CPUs. If a valid affinity specification is provided by the caller, no change will be performed. The environment variable that controls this is: CCL_WORKER_AFFINITY.
</p>
<p>
  <br/>
</p>
<h1>Shared Memory with XPMEM</h1>
<p>The XPMEM implementation of mOS is derived from the open source XPMEM implementation <a href="https://gitlab.com/hjelmn/xpmem">https://gitlab.com/hjelmn/xpmem</a>
  <a href="https://gitlab.com/hjelmn/xpmem">
    <u style="text-decoration: underline;">.</u>
  </a> It is compatible with the open source XPMEM implementation with respect to user APIs. <span style="color: rgb(51,51,51);text-decoration: none;">The user API description can be found either at the </span>open source XPMEM implementation specified at the link above or can be found in mOS XPMEM installation header files mentioned in the table below. In addition, a few fixes were made to the user space XPMEM library. Users can pick up these changes by re-building/linking their applications with mOS user space XPMEM library.</p>
<table class="wrapped">
  <colgroup>
    <col/>
    <col/>
  </colgroup>
  <tbody>
    <tr>
      <th>XPMEM component</th>
      <th>Path to installation on mOS</th>
    </tr>
    <tr>
      <td>Shared library</td>
      <td>/usr/lib/<span style="color: rgb(11,1,23);">libxpmem.so</span>
      </td>
    </tr>
    <tr>
      <td>Header files</td>
      <td>/usr/include/xpmem/</td>
    </tr>
  </tbody>
</table>
<p>XPMEM kernel module is loaded during the kernel boot up and will be ready to use upon a successful boot up without any additional steps needed by the user.</p>
<h2>Hugepage usage</h2>
<p>The mOS XPMEM implementation supports huge pages for the attached virtual memory. This usage of huge pages for an attachment is subjected to conditions mentioned below. Terminology: an owner process is any user process that shares its virtual address space to be consumed by others; a non-owner is any other user process that attaches the owner's shared address space into its own virtual address space and then accesses the shared memory. The below table lists the situations for huge page usage in the mOS XPMEM implementation and provides recommendations for handling such conditions.</p>
<p>
  <br/>
</p>
<table class="relative-table wrapped" style="width: 99.88%;">
  <colgroup>
    <col style="width: 43.86%;"/>
    <col style="width: 56.12%;"/>
  </colgroup>
  <tbody>
    <tr>
      <td>
        <p>
          <strong>Owner virtual  memory condition</strong>
        </p>
      </td>
      <td>
        <p>
          <strong>Attached memory behaviors</strong> </p>
      </td>
    </tr>
    <tr>
      <td>
        <p>Usage of huge pages in the owner page table itself.</p>
      </td>
      <td>
        <p>Map and share large LWK memory in the owner process.</p>
        <p>Ex: For XPMEM share mmap() large areas (&gt;2 MB) using MAP_PRIVATE |  MAP_ANONYMOUS flags or brk().</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>Remapping of huge pages is not  supported for Linux memory.</p>
        <p>
          <span style="color: rgb(51,51,51);text-decoration: none;">For an LWK process the memory for data/bss, brk and private anonymous mmaps are allocated out of LWK memory and rest of the process memory is allocated from Linux memory (ex: text area, file backed mmaps etc). The huge pages supported by the mOS XPMEM in the non-owner is only for corresponding LWK memory in the owner process.</span>
        </p>
      </td>
      <td>
        <p>Avoid XPMEM share of Linux memory in the owner address space if large memory needs to be XPMEM shared. Expectation is that an LWK process will use more LWK memory than Linux memory.</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>The alignment of start address of  shared segment</p> </td>
      <td>
        <p>Create a shared segment with a virtual start address aligned to a huge page boundary. Typically when large memory is mapped through LWKMEM the mapped address is already huge page aligned.</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>The length of the shared segment.</p>
      </td>
      <td>To use huge pages, the length needs to be at least 2MB. </td>
    </tr>
    <tr>
      <td>
        <p>Holes in the virtual address space covered by the shared segment</p>
      </td>
      <td>
        <p>It is recommended that the non-owner attaches to the owner's shared address space after it is mapped by the owner, Ex: using mmap, mremap or brk etc. Note this still supports creating an XPMEM share over the owners virtual address space that is not mapped yet (a hole); this recommendation simply states that the owner regions being attached need to be fully mapped first.</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>Recreations of memory maps with larger sizes that could potentially result in using higher order huge pages</p>
      </td>
      <td>
        <p>Alignment of an XPMEM attachment in the non-owner is largely dependent on the corresponding owner address space of the owner at the time of attachment. If the corresponding owner address space changes i.e. a previously existing map is unmapped and a new map is created with large size, then it is recommended to detach the existing xpmem attachment and create a new attachment to ensure that the attachment is aligned to newly allocated huge page size in the owner.</p>
      </td>
    </tr>
  </tbody>
</table>
<table class="wrapped">
  <colgroup>
    <col style="width: 218.0px;"/>
    <col style="width: 645.0px;"/>
  </colgroup>
  <tbody>
    <tr>
      <td>
        <p>
          <strong>Non-owner virtual memory actions</strong>
        </p>
      </td>
      <td>
        <p>
          <strong>Recommendations</strong> </p>
      </td>
    </tr>
    <tr>
      <td>
        <p>The length of XPMEM attachment used</p>
      </td>
      <td>
        <p>It needs to be at least 2MB.</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>Fixed start virtual address used for the attachment </p>
      </td>
      <td>
        <p>Its recommended that the application not use a fixed start address (MAP_FIXED) for an attachment start address so that the kernel can choose a best huge page alignment for that attachment.</p>
      </td>
    </tr>
    <tr>
      <td>
        <p>Offset of the attachment. </p>
      </td>
      <td>
        <p>Offsets specifically that are not multiples of huge page size can result in attaching to an unaligned virtual memory start in the owner address space that in turn forces remap to use smaller pages if the resulting start/end address is in the middle of a huge page. </p>
      </td>
    </tr>
  </tbody>
</table>
<p>
  <br/>
</p>
<h1>Tracing mOS Code</h1>
<p>Some components of the mOS LWK are instrumented with Linux' ftrace support.</p>
<p>Enabling/disabling trace events and dumping the trace buffer requires root permissions.</p>
<p>To enable tracing, write a '1' to the individual event's control file or to the global control file:</p>
<p>
  <br/>
</p>
<p>
  <code>   # To see all of the supported events:</code>
</p>
<p>
  <code>   $ ls /sys/kernel/debug/tracing/events/mos</code>
</p>
<p>
  <code>   # To enable just the "mos_clone_cpu_assign" event:</code>
</p>
<p>
  <code>   $ echo 1 &gt; /sys/kernel/debug/tracing/events/mos/mos_clone_cpu_assign/enable </code>
</p>
<p>
  <code>   # To enable all mOS events:</code>
</p>
<p>
  <code>   $ echo 1 &gt; /sys/kernel/debug/tracing/events/mos/enable</code>
</p>
<p>After you run, you can dump the trace buffer:</p>
<p>
  <code>   $ cat /sys/kernel/debug/tracing/trace</code>
</p>
<p>Tracing real workloads can easily overflow the trace ring, resulting in loss of data earlier in the run.  This can be worked around easily by routing the ftrace pipe into a file prior to initiating the workload:</p>
<p>
  <code>   $ cat /sys/kernel/debug/tracing/trace_pipe | tee my.ftrace</code>
</p>
<p>
  <br/>
</p>
