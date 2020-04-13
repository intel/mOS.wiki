
<h1>What is mOS for HPC</h1>
<p><span style="color: rgb(0,0,0);">mOS for HPC is an operating systems research project at Intel, targeting extreme scale HPC systems deploying <span style="color: rgb(0,0,0);">converged workflows for modeling / simulation, data analytics, and AI</span>.&nbsp; It aims to deliver a high performance computing environment with the scalability, low noise, and repeatability expected of lightweight kernels (LWK), while maintaining overall Linux compatibility that HPC plus AI / ML applications need. &nbsp;</span></p>
<p><span style="color: rgb(0,0,0);">mOS for HPC remains under development at this time. These materials are being made available to interested parties to explore, to test drive, and to provide feedback through the mailing list. Consider the quality level to be pre-alpha and as-is. It is not intended to be used in production or for business critical uses. The required knowledge level of users is expected to be expert for Linux internals and for operating system principles. Support is limited by the development team's ability to respond through the mailing list.&nbsp;</span></p>
<h1>What's new for v0.8?</h1>
<table class="wrapped relative-table" style="width: 100.0%;"><colgroup> <col style="width: 10.9737%;" /> <col style="width: 74.6522%;" /> <col style="width: 14.374%;" /> </colgroup>
<tbody>
<tr>
<th>Feature</th>
<th>Description</th>
<th>Learn More</th></tr>
<tr>
<td colspan="1">Linux 5.4.18</td>
<td colspan="1">mOS for HPC v0.8 is based on the long term support kernel Linux 5.4.18 from <a href="http://kernel.org">kernel.org</a>. <br />From a compatibility perspective, this version has been integrated and tested on a system based on SLES 15 SP1 with OpenHPC.</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">lwkctl auto</td>
<td colspan="1">
<p>Automatic configuration of memory using the <em>lwkctl</em> command now defaults to balancing designations across memory domains of the same memory type. The ability to designate the maximum possible memory from each node still exists through the use of the keyword=value: lwkmem=auto:max.</p></td>
<td colspan="1">man page for lwkctl</td></tr>
<tr>
<td colspan="1">lwkctl precise</td>
<td colspan="1">A new option, --precise, will generate an LWK partition only if the exact memory requested can be satisfied. The previous default behavior to create a partition with less memory if the requested memory cannot be obtained remains the same.</td>
<td colspan="1">man page for lwkctl</td></tr>
<tr>
<td colspan="1">Memory</td>
<td colspan="1">Various bug fixes and improvements in LWK memory manager</td>
<td colspan="1">git log</td></tr>
<tr>
<td colspan="1">yod</td>
<td colspan="1">Introduce additional resource reservation syntax to use a file to map resources for specific MPI ranks.</td>
<td colspan="1">yod man page &amp; git log</td></tr>
<tr>
<td colspan="1">LWK behavior</td>
<td colspan="1">Syscalls are all local now by default.</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Test &amp; validation</td>
<td colspan="1">More unit tests</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">RAS</td>
<td colspan="1">Improved and expanded RAS event system.</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Scheduler</td>
<td colspan="1">
<ul>
<li>Make round robin, instead of FIFO, scheduling the default</li>
<li>Do not time slice in round robin when there are fewer than two processes</li></ul></td>
<td colspan="1"><br /></td></tr></tbody></table>
<p><br /></p>
<h1>Platform requirements</h1>
<p>The development and testing for mOS for HPC v0.8 has been performed on systems with Intel(R) Xeon(R)&nbsp;<span style="color: rgb(0,0,0);">Scalable processor family and on systems with Intel(R) Xeon Phi(TM) product family. As a result, mOS for HPC includes optimizations considering technologies such as multi-socket CPUs<span style="color: rgb(0,0,0);">,&nbsp;</span>high core counts, Intel&reg; Hyper-Threading Technology; and complex memory configurations up to 8 NUMA domains (DDR + high bandwidth memory). Specific configurations include:</span></p>
<ul>
<li><span style="color: rgb(0,0,0);"> <span style="color: rgb(0,0,0);">Intel(R) Xeon(R) Gold 6140</span> <span style="color: rgb(0,0,0);">&nbsp;processors with 128GiB of DDR4, Intel(R) HT Technology on, and booted without subnuma clustering (SNC)</span> </span></li>
<li><span style="color: rgb(0,0,0);">Intel(R) Xeon Phi(TM) processors</span>&nbsp;7250 with 96GiB of DRAM and 16GiB of MCDRAM, <span style="color: rgb(0,0,0);">Intel(R) HT Technology on</span>, and&nbsp;booted in sub-NUMA clustering 4 (SNC-4) mode and&nbsp;flat memory mode</li></ul>
<p><span style="color: rgb(0,0,0);">Your mileage may vary on other platforms and configurations in terms of functionality and performance.</span></p>
<p><span style="color: rgb(0,0,0);">Additional remarks:</span></p>
<ul>
<li>If you use the Intel(R) Xeon Phi(TM) processor 7230, then&nbsp;Quadrant cluster mode, Flat memory mode is recommended.</li>
<li>If you want to make all of MCDRAM available to applications on Intel(R) Xeon Phi(TM) processors, you must verify that MCDRAM is hot-pluggable in the BIOS settings.&nbsp; Please see the Administrator's Guide.</li>
<li>The development team has observed lower performance of mOS for HPC when running in cache memory mode on Intel(R) Xeon Phi(TM) processors, which is not necessarily attributed to hardware.</li>
<li>Processors outside of the x86_64 architecture designation in Linux are unsupported &ndash; the kernel code will not configure and build.</li></ul>
<p>The Linux distribution used by the development team for building, installing, and testing mOS for HPC has been for SLES 15 SP1 with <a href="http://openhpc.community">OpenHPC</a>. There also has been limited testing with CentOS 7. &nbsp;Other distributions have had almost no testing, and may require adaptations for the build, install instructions to your environment.</p>
<p>mOS for HPC development plans to track Intel(R) Parallel Studio XE 2020 Cluster Edition for Linux*&nbsp;<span style="color: rgb(51,51,51);">and MPICH/MPICH4 updates as they become available.</span>&nbsp; Almost no testing has been done using other compilers (e.g. gcc) or MPI runtimes (e.g. MVAPICH or OpenMPI).&nbsp;</p>
<h1>Where to get code</h1>
<p>The mOS for HPC source can be checked out from GitHub at&nbsp;<a href="https://github.com/intel/mOS">https://github.com/intel/mOS</a>. &nbsp; Please see the Administrator's Guide for further instructions.</p>
<h1>Where to report issues or ask questions</h1>
<p>Register for the mOS for HPC mailing list at&nbsp;<a href="https://lists.01.org/mailman/listinfo/mos-devel">https://lists.01.org/mailman/listinfo/mos-devel</a>. Submit feedback and follow discussions through this list.&nbsp;Please note that this is the only mechanism for interactions with Intel on this project.</p>
<p><br /></p>
<p><sup> <span style="color: black;">*Other names and brands may be claimed as the property of others.</span> </sup></p>