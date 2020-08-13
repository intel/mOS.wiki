  
<h1>What is mOS for HPC</h1>
<p><span style="color: rgb(0,0,0);">mOS for HPC is an operating systems research project at Intel, targeting extreme scale HPC systems.&nbsp; It aims to deliver a high performance computing environment with the scalability, low noise, and repeatability expected of light-weight kernels, while maintaining overall Linux compatibility that HPC applications need. &nbsp;</span></p>
<p><span style="color: rgb(0,0,0);">mOS for HPC is an active research project at Intel that remains under development. These materials are being made available to interested parties to explore, to test drive, and to provide feedback through the mailing list. Consider the quality level to be pre-alpha and as-is. It is not intended to be used in production or for business critical uses. The required knowledge level of users is expected to be expert for Linux internals and for operating system principles. Support is limited by the development team's ability to respond through the mailing list.&nbsp;Please note that these are the only mechanisms for interaction with Intel on this project.</span></p>
<h1>Platform requirements</h1>
<p>The development platform for mOS v0.4 has been on Intel(R) Xeon Phi(TM) CPU 7250 processor with at least 64GiB of DRAM and 16GiB of MCDRAM and&nbsp;booted in SNC-4 cluster mode, Flat memory mode. &nbsp;Your mileage may vary on other platforms and configurations in terms of functionality and performance:</p>
<ul>
<li>If you use Intel (R) Xeon Phi(TM) CPU 7230 processors, then&nbsp;Quadrant cluster mode, Flat memory mode is recommended.</li>
<li>Your mileage may vary on other cluster modes that have not been tested.&nbsp; Specifically, the development team has observed lower performance of mOS for HPC in cache modes, which is not necessarily attributed to hardware.</li>
<li>Limited testing has been performed on Intel (R) Xeon (R) E7-88xx processors.</li>
<li>Processors outside of the x86_64 architecture designation in Linux are unsupported &ndash; the kernel code will not configure and build.</li></ul>
<p>The Linux distribution used by the development team for building, installing, and testing mOS&nbsp;has been CentOS 7. &nbsp;Other distributions have had almost no testing, and may require that you adapt the build, install instructions to your environment. Unfortunately, the developers will not be able to assist in this work, but you can ask on the mailing list.</p>
<p>mOS has been tested using Intel(R) Parallel Studio XE 2017 Update 1 for Linux*, which includes Intel(R) MPI Library for Linux* OS, Version 2017 Update 1 Build 20161016 (id: 16418).&nbsp; Additionally, some testing has been done using MPICH as the MPI runtime, using Intel compilers as the underlying compiler and runtime. Almost no testing using other compilers (e.g. gcc) or MPI runtimes (e.g. mvapich or OpenMPI) has been done. The development team plans to track the Intel(R) Software Tools 2018 Beta programs as they become available.</p>
<h1>Where to get code</h1>
<p>The mOS for HPC source can be checked out from GitHub at&nbsp;<a href="https://github.com/01org/mOS" rel="nofollow">https://github.com/01org/mOS</a>. &nbsp; Please see the <em>Administrator's Guide</em> for further instructions.</p>
<h1>Where to report issues or ask questions</h1>
<p>Register for the mOS for HPC mailing list at&nbsp;<a href="https://groups.google.com/g/mos-devel/">https://groups.google.com/g/mos-devel/</a>. Please, submit feedback and follow discussions through this list.</p>
<p>&nbsp;</p>
