<h1>What is mOS for HPC</h1>
<p><span style="color: rgb(0,0,0);">mOS for HPC is an operating systems research project at Intel, targeting extreme scale HPC systems.&nbsp; It aims to deliver a high performance computing environment with the scalability, low noise, and repeatability expected of lightweight kernels (LWK), while maintaining overall Linux compatibility that HPC applications need. &nbsp;</span></p>
<p><span style="color: rgb(0,0,0);">mOS for HPC remains under development at this time. These materials are being made available to interested parties to explore, to test drive, and to provide feedback through the mailing list. Consider the quality level to be pre-alpha and as-is. It is not intended to be used in production or for business critical uses. The required knowledge level of users is expected to be expert for Linux internals and for operating system principles. Support is limited by the development team's ability to respond through the mailing list.&nbsp;Please note that these are the only mechanisms for interaction with Intel on this project.</span></p>
<h1>What's new for v0.6?</h1>
<table>
<tbody>
<tr>
<th>Feature</th>
<th>Description</th>
<th>Learn More</th></tr>
<tr>
<td>mOS views</td>
<td>
<p>mOS for HPC now supports context sensitive views of various sysfs and procfs files.</p>
<p>These views describe system resources (CPUs and&nbsp;memory)&nbsp;from the perspective of a given process.&nbsp; A process can switch its view to see&nbsp;Linux resources or LWK resources or both. For example,&nbsp;in the Linux view&nbsp;the process sees&nbsp;resources that are only available to regular Linux (FWK) processes and does not include resources that are designated for LWK usage.</p>
<p>A new tool (mosview) provides the capability to query or set the view&nbsp;of a given process or launch a new process in the specified view.</p></td>
<td>
<p>See Documentation/mOS-view.txt</p></td></tr>
<tr>
<td colspan="1">Scheduler</td>
<td colspan="1">
<p><span style="color: rgb(0,0,0);">The&nbsp;LWK&nbsp;CPUs are placed in a low power state when no job is running in the LWK. Also allow Linux CPUs to enter low power state by no longer recommending the setting of the boot param&nbsp;'intel_idle.max_cstate=1'.</span></p>
<p><span style="color: rgb(0,0,0);">Allow TSC reliability checking to occur on the Linux CPUs without introducing interrupt activity on the LWK CPUs.&nbsp;This allows the detection of TSC drift and the switching of the clock source to the HPET timer for both Linux and LWK timekeeping if necessary. With this change we no longer recommend the setting of the boot param&nbsp;'tsc=reliable'.</span></p>
<p><span style="color: rgb(0,0,0);">Disable correctable machine check interrupts and correctable machine check polling on&nbsp;LWK CPUs reserved by a job running on the LWK to reduce noise. When the job ends, automatically re-enable polling and interrupts and drain the machine check buffers of&nbsp;correctable error information that may have occurred during the running of the job.&nbsp;With this change we no longer recommend the setting of the boot param 'mce=ignore_ce'.&nbsp;&nbsp;</span></p>
<p><span style="color: rgb(0,0,0);">Additional kernel trace points have been added and the verbosity of existing trace points have been improved.&nbsp;<span style="color: rgb(0,0,0);">&nbsp;</span></span></p></td>
<td colspan="1">&nbsp;</td></tr>
<tr>
<td colspan="1">UTI</td>
<td colspan="1">
<p><span style="color: rgb(0,0,0);">Improve handling of UTI requests for running on an exclusive LWK CPU. This request will now be honored in more situations.</span></p>
<p><span style="color: rgb(0,0,0);">Progressively relax placement of utility threads if initial request cannot be satisfied. For example, if request was to place on the same L1 and no other CPU on that L1 was available, placement on a CPU in the same L2 will be attempted next.</span></p>
<p><span style="color: rgb(0,0,0);">When a request to place a utility thread in the Linux scheduler is made, allow the thread to be run on all available Linux CPUs that match the request, not just one CPU. This allows the Linux scheduler to better balance the scheduling of threads on the limited number of resources it has available.</span></p></td>
<td colspan="1">&nbsp;</td></tr>
<tr>
<td colspan="1">Debug</td>
<td colspan="1">mOS for HPC v0.6 supports tracing and debug of the memory subsystem&nbsp;via the Linux ftrace facility.&nbsp; This is consistent with scheduler trace, which was previously introduced. Additional scheduler&nbsp;trace points have been added, along with&nbsp;improved verbosity of existing scheduler trace points.</td>
<td colspan="1">
<p><span style="color: rgb(0,0,0);"><span style="color: rgb(0,0,0);">See Tracing mOS Code in the mOS for HPC v0.6 User Guide</span></span></p></td></tr>
<tr>
<td>yod&nbsp;</td>
<td>
<p>mOS for HPC v0.6 contains improvements to yod's NUMA aware resource reservation algorithm, providing improved scalability on nodes with very large number of NUMA domains.</p></td>
<td>&nbsp;</td></tr>
<tr>
<td colspan="1">Linux 4.9.107</td>
<td colspan="1">mOS for HPC v0.6 is based on the Linux 4.9.107 kernel.</td>
<td colspan="1">&nbsp;</td></tr>
<tr>
<td>SMAP support</td>
<td>
<p>mOS for HPC now supports the Supervisor Mode Access Protection (SMAP) feature of the Intel Architecture.</p></td>
<td>&nbsp;</td></tr></tbody></table>
<p>&nbsp;</p>
<h1>Platform requirements</h1>
<p>The development platform for mOS for HPC v0.6 has been primarily Intel(R) Xeon Phi(TM) processors 7250 with 96GiB of DRAM and 16GiB of MCDRAM and&nbsp;booted in SNC-4 cluster mode and&nbsp;flat memory mode.&nbsp; Some testing of mOS for HPC v0.6 has been performed on certain models of Intel(R) Xeon(R) processors.&nbsp; Your mileage may vary on other platforms and configurations in terms of functionality and performance:</p>
<ul>
<li>If you use the Intel(R) Xeon Phi(TM) processor 7230, then&nbsp;Quadrant cluster mode, Flat memory mode is recommended.</li>
<li>If you want to make all of MCDRAM available to applications on Intel(R) Xeon Phi(TM) processors, you must verify that MCDRAM is hot-swap-able in the BIOS settings.&nbsp; Please see the Administrator's Guide.</li>
<li>The development team has observed lower performance of mOS for HPC when running in cache memory mode on Intel(R) Xeon Phi(TM) processors, which is not necessarily attributed to hardware.</li>
<li>Limited testing has been performed on systems with the Intel(R) Xeon(R) processor E7-88xx, the Intel(R) Xeon(R) Platinum 8168 processor, the Intel(R) Xeon(R) Gold 6138 processor, and the Intel(R) Xeon(R) Gold 6140 processor&nbsp;.</li>
<li>Processors outside of the x86_64 architecture designation in Linux are unsupported &ndash; the kernel code will not configure and build.</li></ul>
<p>The Linux distribution used by the development team for building, installing, and testing mOS for HPC has been CentOS 7. &nbsp;Other distributions have had almost no testing, and may require that you adapt the build, install instructions to your environment.<s><span style="color: rgb(255,0,0);">&nbsp;</span></s></p>
<p>mOS for HPC has been tested with applications using Intel(R) Parallel Studio XE 2018 Cluster Edition Update&nbsp;3 for Linux*, which includes Intel MPI (2018.3.222).&nbsp; <span style="color: rgb(51,51,51);">The development team plans to track the Intel(R) Software Tools 2018 programs and MPICH/MPICH4 updates as they become available.</span>&nbsp; Almost no testing has been done using other compilers (e.g. gcc) or MPI runtimes (e.g. MPICH or MVAPICH or OpenMPI).&nbsp;</p>
<h1>Where to get code</h1>
<p>The mOS for HPC source can be checked out from GitHub at&nbsp;<a href="https://github.com/intel/mOS">https://github.com/intel/mOS</a>. &nbsp; Please see the Administrator's Guide for further instructions.</p>
<h1>Where to report issues or ask questions</h1>
<p>Register for the mOS for HPC mailing list at&nbsp;<a href="https://lists.01.org/mailman/listinfo/mos-devel">https://lists.01.org/mailman/listinfo/mos-devel</a>. Submit feedback and follow discussions through this list.&nbsp;Please note that this is the only mechanism for interactions with Intel on this project.</p>
<p>&nbsp;</p>
<p><sup><span style="color: black;">*Other names and brands may be claimed as the property of others.</span></sup></p>