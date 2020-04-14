
<p>This document provides the instructions to check out, build, install, boot and validate mOS for HPC. All the instructions provided&nbsp;below are&nbsp;validated on the following system configurations:</p>
<table class="wrapped"><colgroup><col /><col /></colgroup>
<tbody>
<tr>
<th>Component</th>
<th>Configuration</th></tr>
<tr>
<td>Processor</td>
<td><span style="color: rgb(0,0,0);">Intel(R) Xeon(R) Gold 6140 processor</span></td></tr>
<tr>
<td>Cluster mode</td>
<td>None</td></tr>
<tr>
<td colspan="1">Memory</td>
<td colspan="1">128 GB DDR4</td></tr>
<tr>
<td colspan="1">Distribution</td>
<td colspan="1">SLES 15 SP1</td></tr>
<tr>
<td colspan="1">Boot loader</td>
<td colspan="1">GRUB</td></tr></tbody></table>
<p><br /></p>
<p>The instructions are annotated where the build, install, boot and validation instructions differ for Intel(R) Xeon Phi(TM) processor 7250 based system configurations.</p>
<table class="wrapped"><colgroup> <col /> <col /> </colgroup>
<tbody>
<tr>
<th style="text-align: left;">Component</th>
<th style="text-align: left;">Configuration</th></tr>
<tr>
<td style="text-align: left;">Processor</td>
<td style="text-align: left;">Intel(R) Xeon Phi(TM) processor 7250</td></tr>
<tr>
<td style="text-align: left;">Cluster mode</td>
<td style="text-align: left;">SNC-4</td></tr>
<tr>
<td style="text-align: left;">Memory mode</td>
<td style="text-align: left;">Flat</td></tr>
<tr>
<td style="text-align: left;" colspan="1">Memory</td>
<td style="text-align: left;" colspan="1">96 GB DDR, 16 GB MCDRAM&nbsp;</td></tr>
<tr>
<td style="text-align: left;" colspan="1">Distribution</td>
<td style="text-align: left;" colspan="1">CentOS&nbsp;7.3</td></tr>
<tr>
<td colspan="1">Boot loader</td>
<td colspan="1">GRUB</td></tr></tbody></table>
<p>You may need to modify the&nbsp;steps documented here if you have different hardware or software.&nbsp; See the mOS for HPC v0.8 Readme for information about platform requirements.</p>
<h2>Check out</h2>
<p>The mOS for HPC source can be checked out from GitHub at&nbsp;<a href="https://github.com/intel/mOS/wiki">https://github.com/intel/mOS</a>.&nbsp;</p>
<blockquote>
<p><br /></p>
<p><span style="color: rgb(0,0,0);"><strong>~ $ git clone <a href="https://github.com/intel/mOS.git"><span style="color: rgb(0,0,0);">https://github.com/intel/mOS.git</span></a></strong></span><br /><span style="color: rgb(0,0,0);"><strong>Cloning into 'mOS'...</strong></span><br /><span style="color: rgb(0,0,0);"><strong>remote: Enumerating objects: 7128056, done.</strong></span><br /><span style="color: rgb(0,0,0);"><strong>remote: Total 7128056 (delta 0), reused 0 (delta 0), pack-reused 7128056</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Receiving objects: 100% (7128056/7128056), 1.44 GiB | 22.17 MiB/s, done.</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Resolving deltas: 100% (5921622/5921622), done.</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Checking out files: 100% (61523/61523), done.</strong></span><br /><span style="color: rgb(0,0,0);"><strong>~ $ cd mOS</strong></span><br /><span style="color: rgb(0,0,0);"><strong>mOS $ git checkout 5.4.18_0.8.mos</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Checking out files: 100% (61778/61778), done.</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Branch '5.4.18_0.8.mos' set up to track remote branch '5.4.18_0.8.mos' from 'origin'.</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Switched to a new branch '5.4.18_0.8.mos'</strong></span><br /><span style="color: rgb(0,0,0);"><strong>mOS $</strong></span></p></blockquote>
<h2>Configuration</h2>
<p>The mOS for HPC source contains the <em> <em>config.mos</em> </em>&nbsp;example file that should be used to configure it.&nbsp;The table below shows the settings needed to configure the source code.&nbsp;</p>
<table class="wrapped"><colgroup> <col /> <col /> </colgroup>
<tbody>
<tr>
<th>Mandatory setting</th>
<th>Description</th></tr>
<tr>
<td>
<p>CONFIG_MOS_FOR_HPC=y</p></td>
<td>&nbsp;Activate the mOS for HPC code in the Linux kernel</td></tr>
<tr>
<td>
<p>CONFIG_MOS_MOVE_SYSCALLS=y</p></td>
<td>&nbsp;Activate the mOS for HPC system call forwarding feature</td></tr>
<tr>
<td>
<p>CONFIG_MOS_SCHEDULER=y</p></td>
<td>&nbsp;Enable the mOS for HPC scheduler</td></tr>
<tr>
<td>
<p>CONFIG_MOS_LWKMEM=y</p></td>
<td>&nbsp;Enable the mOS for HPC memory management</td></tr>
<tr>
<th>Strongly recommended settings</th>
<th>Description</th></tr>
<tr>
<td>
<p>CONFIG_NO_HZ_FULL=y</p></td>
<td>&nbsp;Activate the tickless feature of Linux. In conjunction with the mOS for HPC scheduler, this limits noise on LWK CPUs.</td></tr>
<tr>
<td colspan="1">&nbsp;CONFIG_RCU_NOCB_CPU=y</td>
<td colspan="1">&nbsp;Offload RCU callback processing from boot-selected CPUs. mOS for HPC uses this capability to reduce noise on LWK CPUs.</td></tr>
<tr>
<td colspan="1">
<p>CONFIG_NODES_SHIFT=6</p>
<p>(or less than 6)</p></td>
<td colspan="1">This controls the size of the NUMA node masks with in the kernel. A value of 6 represents a mask size of 8 bytes and is sufficient for any system with 64 or less numa domains. If a value larger than 6 is specified, kernel memory is wasted and performance is impacted.</td></tr></tbody></table>
<p>In addition, there are several standard Linux kernel settings that mOS for HPC depends on; e.g., NUMA. See kernel/mOS/Kconfig for details. Although it may appear that it is possible to disable major functions in mOS for HPC by disabling them during the build process, please always use all four mandatory settings plus the strongly recommended ones. mOS for HPC has not really been tested with different settings combinations; not enabling all is for debugging only.</p>
<h2>Build</h2>
<p>It is recommended that you build kernel RPMs for installation of mOS for HPC.&nbsp; The minimum build system requirements can be found at <a href="https://www.kernel.org/doc/html/latest/process/changes.html">https://www.kernel.org/doc/html/latest/process/changes.html</a>.&nbsp; A sample configuration file, <em> <em>config.mos</em> </em>, is provided.&nbsp; Your specific compute node hardware may require a different configuration.&nbsp; Please run the following commands from the directory where you checked out mOS for HPC:</p>
<p><br /></p>
<blockquote>
<p><br /></p>
<p><span style="color: rgb(0,0,0);"><strong>mOS $ cp config.mos .config</strong></span><br /><span style="color: rgb(0,0,0);"><strong>mOS $ make -j 32 binrpm-pkg</strong></span><br /><span style="color: rgb(0,0,0);"><strong> HOSTCC scripts/basic/fixdep</strong></span><br /><span style="color: rgb(0,0,0);"><strong> HOSTCC scripts/kconfig/conf.o</strong></span><br /><span style="color: rgb(0,0,0);"><strong> LEX scripts/kconfig/lexer.lex.c</strong></span><br /><span style="color: rgb(0,0,0);"><strong> HOSTCC scripts/kconfig/expr.o</strong></span><br /><span style="color: rgb(0,0,0);"><strong> HOSTCC scripts/kconfig/confdata.o</strong></span><br /><span style="color: rgb(0,0,0);"><strong> YACC scripts/kconfig/parser.tab.[ch]</strong></span><br /><span style="color: rgb(0,0,0);"><strong> HOSTCC scripts/kconfig/symbol.o</strong></span><br /><span style="color: rgb(0,0,0);"><strong> HOSTCC scripts/kconfig/preprocess.o</strong></span><br /><span style="color: rgb(0,0,0);"><strong> HOSTCC scripts/kconfig/lexer.lex.o</strong></span><br /><span style="color: rgb(0,0,0);"><strong> HOSTCC scripts/kconfig/parser.tab.o</strong></span><br /><span style="color: rgb(0,0,0);"><strong> HOSTLD scripts/kconfig/conf</strong></span><br /><span style="color: rgb(0,0,0);"><strong>scripts/kconfig/conf --syncconfig Kconfig</strong></span><br /><span style="color: rgb(0,0,0);"><strong> UPD include/config/kernel.release</strong></span><br /><span style="color: rgb(0,0,0);"><strong>make -f ./Makefile</strong></span><br /><span style="color: rgb(0,0,0);"><strong> SYSTBL arch/x86/include/generated/asm/syscalls_32.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> SYSHDR arch/x86/include/generated/asm/unistd_32_ia32.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> SYSHDR arch/x86/include/generated/asm/unistd_64_x32.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> SYSTBL arch/x86/include/generated/asm/syscalls_64.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> SYSHDR arch/x86/include/generated/uapi/asm/unistd_32.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> SYSHDR arch/x86/include/generated/uapi/asm/unistd_64.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> SYSHDR arch/x86/include/generated/uapi/asm/unistd_x32.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> WRAP arch/x86/include/generated/uapi/asm/bpf_perf_event.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> WRAP arch/x86/include/generated/uapi/asm/errno.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> WRAP arch/x86/include/generated/uapi/asm/fcntl.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> WRAP arch/x86/include/generated/uapi/asm/ioctl.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> WRAP arch/x86/include/generated/uapi/asm/ioctls.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> WRAP arch/x86/include/generated/uapi/asm/ipcbuf.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> WRAP arch/x86/include/generated/uapi/asm/param.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> WRAP arch/x86/include/generated/uapi/asm/poll.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> WRAP arch/x86/include/generated/uapi/asm/socket.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> WRAP arch/x86/include/generated/uapi/asm/resource.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> WRAP arch/x86/include/generated/uapi/asm/sockios.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> WRAP arch/x86/include/generated/uapi/asm/termios.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> WRAP arch/x86/include/generated/uapi/asm/termbits.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> WRAP arch/x86/include/generated/uapi/asm/types.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> HOSTCC arch/x86/tools/relocs_32.o</strong></span><br /><span style="color: rgb(0,0,0);"><strong> HOSTCC arch/x86/tools/relocs_64.o</strong></span><br /><span style="color: rgb(0,0,0);"><strong> HOSTCC arch/x86/tools/relocs_common.o</strong></span><br /><span style="color: rgb(0,0,0);"><strong> WRAP arch/x86/include/generated/asm/dma-contiguous.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> WRAP arch/x86/include/generated/asm/early_ioremap.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> WRAP arch/x86/include/generated/asm/export.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> WRAP arch/x86/include/generated/asm/mcs_spinlock.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> WRAP arch/x86/include/generated/asm/mm-arch-hooks.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> WRAP arch/x86/include/generated/asm/mmiowb.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> UPD include/generated/uapi/linux/version.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> UPD include/generated/utsrelease.h</strong></span><br /><span style="color: rgb(0,0,0);"><strong> HOSTCC scripts/kallsyms</strong></span><br /><span style="color: rgb(0,0,0);"><strong> HOSTCC scripts/conmakehash</strong></span><br /><span style="color: rgb(0,0,0);"><strong> HOSTCC scripts/recordmcount</strong></span><br /><span style="color: rgb(0,0,0);"><strong> HOSTCC scripts/sortextable</strong></span><br /><span style="color: rgb(0,0,0);"><strong> HOSTCC scripts/asn1_compiler</strong></span><br /><span style="color: rgb(0,0,0);"><strong> HOSTCC scripts/extract-cert</strong></span><br /><span style="color: rgb(0,0,0);"><strong> HOSTCC scripts/genksyms/genksyms.o</strong></span><br /><span style="color: rgb(0,0,0);"><strong> LEX scripts/genksyms/lex.lex.c</strong></span><br /><span style="color: rgb(0,0,0);"><strong> YACC scripts/genksyms/parse.tab.[ch]</strong></span><br /><span style="color: rgb(0,0,0);"><strong> HOSTCC scripts/selinux/mdp/mdp</strong></span><br /><span style="color: rgb(0,0,0);"><strong> HOSTCC scripts/selinux/genheaders/genheaders</strong></span><br /><span style="color: rgb(0,0,0);"><strong> DESCEND objtool</strong></span></p>
<p><span style="color: rgb(0,0,0);"><strong>.</strong></span></p>
<p><span style="color: rgb(0,0,0);"><strong>.</strong></span></p>
<p><span style="color: rgb(0,0,0);"><strong>.</strong></span></p>
<p><br /></p>
<p><span style="color: rgb(0,0,0);"><strong>Processing files: kernel-headers-5.4.18_0.8.mos-1.x86_64</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Provides: kernel-headers = 5.4.18_0.8.mos kernel-headers = 5.4.18_0.8.mos-1 kernel-headers(x86-64) = 5.4.18_0.8.mos-1</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Requires(rpmlib): rpmlib(CompressedFileNames) &lt;= 3.0.4-1 rpmlib(FileDigests) &lt;= 4.6.0-1 rpmlib(PayloadFilesHavePrefix) &lt;= 4.0-1</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Obsoletes: kernel-headers</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Processing files: kernel-mOS-5.4.18_0.8.mos-1.x86_64</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Provides: kernel-mOS = 5.4.18_0.8.mos-1 kernel-mOS(x86-64) = 5.4.18_0.8.mos-1</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Requires(interp): /bin/sh</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Requires(rpmlib): rpmlib(CompressedFileNames) &lt;= 3.0.4-1 rpmlib(FileDigests) &lt;= 4.6.0-1 rpmlib(PayloadFilesHavePrefix) &lt;= 4.0-1</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Requires(post): /bin/sh</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Checking for unpackaged file(s): /usr/lib/rpm/check-files /home/admin/rpmbuild/BUILDROOT/kernel-5.4.18_0.8.mos-1.x86_64</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Wrote: /home/admin/rpmbuild/RPMS/x86_64/kernel-5.4.18_0.8.mos-1.x86_64.rpm</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Wrote: /home/admin/rpmbuild/RPMS/x86_64/kernel-headers-5.4.18_0.8.mos-1.x86_64.rpm</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Wrote: /home/admin/rpmbuild/RPMS/x86_64/kernel-mOS-5.4.18_0.8.mos-1.x86_64.rpm</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Executing(%clean): /bin/sh -e /var/tmp/rpm-tmp.UuYAPp</strong></span><br /><span style="color: rgb(0,0,0);"><strong>+ umask 022</strong></span><br /><span style="color: rgb(0,0,0);"><strong>+ cd .</strong></span><br /><span style="color: rgb(0,0,0);"><strong>+ rm -rf /home/admin/rpmbuild/BUILDROOT/kernel-5.4.18_0.8.mos-1.x86_64</strong></span><br /><span style="color: rgb(0,0,0);"><strong>+ exit 0</strong></span><br /><span style="color: rgb(0,0,0);"><strong>mOS $</strong></span></p></blockquote>
<h2>Installation</h2>
<h3>1.&nbsp;Install RPMS&nbsp;</h3>
<p>The RPMs&nbsp;built in the previous step needs to be installed on the&nbsp;compute nodes or into the compute node image.</p>
<p>At a minimum install the <em> <strong>kernel-<strong>5.4.18_0.8.mos</strong>-1.x86_64</strong> </em> and <strong> <em>kernel-mOS-<strong>5.4.18_0.8.mos</strong>-1.x86_64</em> </strong>&nbsp;RPMs into your compute node image.&nbsp;The exact RPM names may vary depending on the state of the code, whether a local version name is specified (in something like make menuconfig), and how many times&nbsp;the RPMs are built. However, the <strong>5.4.18_0.8.mos</strong><em><strong>&nbsp;</strong></em>&nbsp;part of the name should remain constant.</p>
<blockquote>
<p><br /></p>
<p><span style="color: rgb(0,0,0);"><strong>~ $ sudo rpm -ivh --force /home/admin/rpmbuild/RPMS/x86_64/kernel-5.4.18_0.8.mos-1.x86_64.rpm</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Preparing... ################################# [100%]</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Updating / installing...</strong></span><br /><span style="color: rgb(0,0,0);"><strong> 1:kernel-5.4.18_0.8.mos-1 ################################# [100%]</strong></span><br /><span style="color: rgb(0,0,0);"><strong>~ $ sudo rpm -ivh --force /home/admin/rpmbuild/RPMS/x86_64/kernel-mOS-5.4.18_0.8.mos-1.x86_64.rpm</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Preparing... ################################# [100%]</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Updating / installing...</strong></span><br /><span style="color: rgb(0,0,0);"><strong> 1:kernel-mOS-5.4.18_0.8.mos-1 ################################# [100%]</strong></span><br /><span style="color: rgb(0,0,0);"><strong>~ $</strong></span></p></blockquote>
<h3>2. Update&nbsp;GRUB&nbsp;with the new kernel command line</h3>
<p>After RPM installation the kernel needs to be added to the grub menu on the compute nodes. The kernel parameters needed are taken from /etc/defaults/grub via the GRUB_CMDLINE_LINUX variable in that file. &nbsp;Please update or replace the GRUB_CMDLINE_LINUX variable in that file as follows:</p>
<h4>Intel(R) Xeon(R) Example:</h4>
<blockquote>
<p><span style="color: rgb(0,0,0);"><strong> GRUB_CMDLINE_LINUX=&quot;console=tty0 console=ttyS0,115200n8 selinux=0 rd.lvm.lv=centos/root rd.lvm.lv=centos/swap intel_pstate=disable nmi_watchdog=0 kernelcore=16G nohz_full=&lt;<em>see following table</em>&gt;&quot;&nbsp;</strong></span></p></blockquote>
<h4>Intel(R) Xeon Phi(TM) Example:</h4>
<blockquote>
<p><span style="color: rgb(0,0,0);"><strong>GRUB_CMDLINE_LINUX=&quot;console=tty0 console=ttyS0,115200n8 selinux=0 <a href="http://rd.lvm.lv"><span style="color: rgb(0,0,0);">rd.lvm.lv</span></a>=centos/root <a href="http://rd.lvm.lv"><span style="color: rgb(0,0,0);">rd.lvm.lv</span></a>=centos/swap intel_pstate=disable nmi_watchdog=0 kernelcore=16G movable_node nohz_full=&lt;<em>see following table</em>&gt;&quot;</strong></span></p></blockquote>
<h2>Recommended Kernel Boot Parameters</h2>
<p><span style="color: rgb(0,0,0);">The following parameters and values are recommended for mOS for HPC.&nbsp; Not all combinations and variations of boot parameters have been validated and tested.&nbsp; Boot failure is possible if, for example, lwkcpus and lwkmem are not properly set for your system.&nbsp;<span style="color: rgb(0,0,0);">The lwkcpus and lwkmem parameters can be omitted and the lightweight kernel partition created after booting using the <em>lwkctl</em> command.&nbsp;<span style="color: rgb(0,0,0);">Please refer to Documentation/kernel-parameters.txt in the mOS for HPC kernel source for further details.</span> </span> </span></p>
<p><span style="color: rgb(0,0,0);"> <br /> </span></p>
<table class="wrapped"><colgroup> <col /> <col /> <col /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th>Recommended Value</th>
<th>Description</th></tr>
<tr>
<td><br /></td>
<td><br /></td>
<td><br /></td></tr>
<tr>
<td colspan="1">nmi_watchdog</td>
<td colspan="1">0</td>
<td colspan="1">Disable the NMI watchdog interrupt from occurring in order to eliminate this additional source of noise on the CPUs. An alternative method of turning off the watchdog is writing a zero to the system file /proc/sys/kernel/nmi_watchdog. This approach would eliminate the need to set it here.</td></tr>
<tr>
<td colspan="1"><span style="color: rgb(0,0,0);">intel_pstate</span></td>
<td colspan="1"><span style="color: rgb(0,0,0);">disable</span></td>
<td colspan="1"><span style="color: rgb(0,0,0);">Do not allow the system to dynamically adjust the frequency of the CPUs. When running HPC applications, we want a stable, consistent CPU frequency across the entire job.</span></td></tr>
<tr>
<td colspan="1">
<p>lwkcpus</p>
<p><br /></p></td>
<td colspan="1">topology dependent</td>
<td colspan="1">
<p>List of CPUs to be controlled by mOS. This includes the CPUs that will be exclusively owned by mOS (implicitly marked as 'isolated') and also Linux CPUs that will be used by mOS to host utility threads and to execute migrated system calls. The lwkcpus argument&nbsp;<em>designates</em> CPU resources to the LWK. The format of the entries is of the form:</p>
<p>lwkcpus=&lt;syscall cpu1&gt;.&lt;lwkcpu set1&gt;:&lt;syscall cpu2&gt;.&lt;lwkcpu set2&gt;...</p>
<p>For example:</p>
<p>lwkcpus=28.1-13,29-41:42.15-27,43-55</p>
<p>In this configuration, there are two Linux CPUs, 28 and 42, designated to handle syscalls. CPU 28 will host syscalls for LWK CPUs 1-13 and 29-41. CPU 42 will host syscalls for LWK CPUs 15-27 and 43-55.&nbsp; Note that this is a simplified example and may not be the optimized configuration.</p>
<p>This parameter is only required if a lightweight kernel partition is to be created at boot time. This parameter can be omitted and a lightweight kernel partition can be created after boot time using the lwkctl command.</p></td></tr>
<tr>
<td colspan="1">lwkmem</td>
<td colspan="1">
<p>topology dependent</p></td>
<td colspan="1">
<p>Designate memory for use by mOS. The amount of memory requested is specified in parse_mem format (K,M,G). Or designate memory via NUMA domain. The LWK memory&nbsp;requested using this kernel command line can only come from the movable memory in the system. Use the 'kernelcore' command line argument&nbsp;explained below to specify the total amount of non-movable and movable memory in the system.</p>
<p><u>Example #1:</u> lwkmem=126G</p>
<p>This requests the kernel to designate a total of 126G of physical memory to the LWK. The memory requested will be allocated from all online NUMA nodes which have movable memory.</p>
<p><u>Example #2:</u> lwkmem=0:58G,1:16G</p>
<p>This requests that the kernel designates a total of 58G of physical memory from NUMA node 0 and 16G of physical memory from NUMA node 1 to the LWK. If the full amount of requested memory can not be allocated on&nbsp;a specified NUMA&nbsp;node in the list, then the remainder of the request will be distributed uniformly among the requests on subsequent NUMA nodes in the request list. In this example, if the kernel could designate only 50G on NUMA node 0 then the remaining 8G of the request would be added to the 16G requested from NUMA node 1.</p>
<p>This parameter is only required if a lightweight kernel partition is to be created at boot time. This parameter can be omitted and a lightweight kernel partition can be created after boot time using the lwkctl command.</p></td></tr>
<tr>
<td colspan="1">kernelcore</td>
<td colspan="1">16G</td>
<td colspan="1">
<p>This Linux boot argument sets the total non-movable memory in the system. Non-movable memory is the memory used only by the Linux kernel and cannot be dedicated to the LWK. The kernel treats the rest of the physical memory as movable memory which can be dynamically provisioned between Linux and the LWK. The memory requested using the 'lwkmem' kernel parameter described above can only come from movable memory in the system. Adjust the 'kernelcore' kernel parameter value based on the requirement.</p>
<p>In mOS for HPC,</p>
<ol>
<li style="list-style-type: none;background-image: none;">
<ol>
<li>It is desirable to keep the total non-movable memory low since it cannot be dynamically moved between Linux and LWK.</li>
<li>It is desirable to&nbsp;contain the non-movable memory to only DDR so that the entire MCDRAM memory is movable and can be given to the LWK.</li></ol></li></ol>
<p>On an Intel(R) Xeon Phi(TM) processor, point&nbsp;b. can be accomplished by specifying the&nbsp;'movable_node' kernel parameter (described below)&nbsp;along with the 'kernelcore' parameter. Please see BIOS settings below for MCDRAM configuration.</p>
<p>Ex: kernel command line parameters: kernelcore=16G movable_node on a system with 96G DDR and 16G MCDRAM</p>
<p>In this case,</p>
<ul>
<li>There will be 16G of total non-movable memory in the system and it&nbsp;will be&nbsp;uniformly spread across only the DDR NUMA nodes.</li>
<li>The entire 16G MCDRAM memory will be movable memory which can be dedicated to the LWK, and the remaining 80G of DDR memory will be movable as well.</li></ul></td></tr>
<tr>
<td colspan="1">movable_node</td>
<td colspan="1"><br /></td>
<td colspan="1">
<p>On systems with the Intel(R) Xeon Phi(TM) processor, this marks MCDRAM NUMA nodes as movable nodes, if the MCDRAM is configured as hot-pluggable memory in BIOS, i.e. there won't be any kernel memory allocation in MCDRAM and all of it can be used by applications (Linux or LWK). Please see BIOS settings below for MCDRAM configuration.</p></td></tr>
<tr>
<td colspan="1">nohz_full</td>
<td colspan="1">CPU dependent</td>
<td colspan="1">1-&lt;number of logical CPUs -1&gt;. Ex: nohz_full=1-71</td></tr></tbody></table>
<p>&nbsp;The last step is to update the grub configuration using the grub2-mkconfig command. &nbsp;Please ensure that appropriate rd.lvm.lv&nbsp;settings are specified for your system.&nbsp; The grub configuration file is grub.cfg. &nbsp;The location of this file varies.&nbsp;The example below shows a system where it is located in /boot/efi/EFI/centos/grub.cfg. &nbsp;Other systems might have it in /boot/grub2/grub.cfg. &nbsp;You may want to save a backup copy of your grub.cfg file before the following step.</p>
<blockquote>
<p><span style="color: rgb(0,0,0);"><strong>$&nbsp;sudo grub2-mkconfig -o /boot/efi/EFI/centos/grub.cfg</strong> </span></p>
<p>Note:&nbsp;This command will add the kernel parameters in GRUB_CMD_LINUX to every entry in the grub menu. &nbsp;You should preserve and restore the existing kernel entries in grub.cfg after running grub2-mkconfig.</p></blockquote>
<h2>BIOS settings</h2>
<p>It is recommended to treat MCDRAM as hot-pluggable memory.&nbsp; This setting in conjunction with the 'movable_node' kernel parameter is necessary for maximum MCDRAM availability for applications (either Linux or LWK).&nbsp; The following BIOS menu is used to configure MCDRAM:</p>
<p style="margin-left: 30.0px;"><strong>EDKII Menu -&gt; Advanced -&gt; Uncore Configuration -&gt; Treat MCDRAM as Hot-Pluggable Memory ==&gt; &lt;Yes&gt;</strong></p>
<h2>Booting</h2>
<p>If mOS for HPC has been properly installed and configured then the grub boot menu should have an entry for mOS. &nbsp;Please select the <strong><em>5.4.18_0.8.mos</em> </strong> entry during boot.</p>
<blockquote>
<p><span style="color: rgb(0,255,0);"> <u> <strong> CentOS Linux (5.4.18_0.8.mos) 7 (Core)</strong> </u> </span> <br /> <strong>CentOS Linux (3.10.0-327.36.3.el7.x86_64) 7 (Core)</strong> <br /> <strong>CentOS Linux (0-rescue-71e25674024146aaa3ff5de0e403b11d) 7 (Core)</strong></p>
<p><strong>Use the ^ and v keys to change the selection.</strong></p>
<p><strong> Press 'e' to edit the selected item, or 'c' for a command prompt.</strong> <br /> <strong> The selected entry will be started automatically in 0s.</strong></p></blockquote>
<h2>Validate operational state</h2>
<p>In order to validate a successful installation, perform the following steps on the compute nodes where mOS for HPC is installed.</p>
<p>To test that yod is functional, launch a simple application using yod:</p>
<blockquote>
<p><span style="color: rgb(0,0,0);"> <strong>$ yod /bin/echo hello</strong> </span></p>
<p><span style="color: rgb(0,0,0);"> <strong>hello</strong> </span></p></blockquote>
<p><br /></p>
<p>If LWK memory is active then&nbsp;you should be able to see some LWK entries in the process mapping of an LWK process:</p>
<blockquote>
<p><span style="color: rgb(0,0,0);"><strong>[admin@knl-4 ~]$ yod cat /proc/self/maps | grep LWK</strong></span><br /><span style="color: rgb(0,0,0);"><strong>0060b000-0060d000 rwxp 00000000 00:00 0 LWK</strong></span><br /><span style="color: rgb(0,0,0);"><strong>00800000-00a00000 rwxp 00000000 00:00 0 [heap] LWK</strong></span><br /><span style="color: rgb(0,0,0);"><strong>2aaaaaaab000-2aaaaaaaf000 rwxp 00000000 00:00 0 LWK</strong></span></p></blockquote>
<p>The above example runs the <em>cat</em> program as an mOS process, reserving LWK memory resources for it.</p>
<p>Alternatively, you can use the lwkctl utility to view the mOS version and LWK configuration.</p>
<h4>Intel(R) Xeon(R) Example:</h4>
<blockquote>
<p><br /></p>
<p><span style="color: rgb(0,0,0);"><strong>$ lwkctl -s</strong></span><br /><span style="color: rgb(0,0,0);"><strong>mOS version : 0.8</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Linux CPU(s): 0,20,40,60 [ 4 CPU(s) ]</strong></span><br /><span style="color: rgb(0,0,0);"><strong>LWK CPU(s): 1-19,21-39,41-59,61-79 [ 76 CPU(s) ]</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Utility CPU(s): 0,20,40,60 [ 4 CPU(s) ]</strong></span><br /><span style="color: rgb(0,0,0);"><strong>LWK Memory(KB): 56623104 56623104 [ 2 NUMA nodes ]</strong></span><br /><span style="color: rgb(0,0,0);"><strong>CPU specification was automatically generated.</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Memory specification was automatically generated.</strong></span></p></blockquote>
<h4>Intel(R) Xeon Phi(TM) Example:</h4>
<blockquote>
<p><br /></p>
<p><span style="color: rgb(0,0,0);"><strong>$ lwkctl -s</strong></span><br /><span style="color: rgb(0,0,0);"><strong>mOS version : 0.8</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Linux CPU(s): 0-1,18-19,68-69,86-87,136-137,154-155,204-205,222-223 [ 16 CPU(s) ]</strong></span><br /><span style="color: rgb(0,0,0);"><strong>LWK CPU(s): 2-17,20-67,70-85,88-135,138-153,156-203,206-221,224-271 [ 256 CPU(s) ]</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Utility CPU(s): 0-1,18-19,68-69,86-87,136-137,154-155,204-205,222-223 [ 16 CPU(s) ]</strong></span><br /><span style="color: rgb(0,0,0);"><strong>LWK Memory(KB): 19922944 19922944 19922944 19922944 3145728 3145728 3145728 3145728 [ 8 NUMA nodes ]</strong></span><br /><span style="color: rgb(0,0,0);"><strong>CPU specification was automatically generated.</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Memory specification was automatically generated.</strong></span></p></blockquote>
<p>Check the dmesg log for mOS entries (Intel(R) Xeon Phi(TM) example):</p>
<blockquote>
<p><span style="color: rgb(0,0,0);"><strong>$ sudo dmesg | grep mOS</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 6.290489] mOS-lwkctl: Creating default memory partition: lwkmem=0:16G,1:16G,2:16G,3:16G,4:4G,5:4G,6:4G,7:4G</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 6.310113] mOS-mem: Initializing memory management</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 6.523033] mOS-mem: Node 0: va 0xffff888148000000 pa 0x148000000 pfn 1343488-5537791 : 4194304</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 6.541588] mOS-mem: Node 0: offlining va 0xffff888148000000 pa 0x148000000 pfn 1343488-5537791:4194304</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 11.317740] mOS-mem: Node 0: Requested 16384 MB Allocated 16384 MB</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 11.400463] mOS-mem: Node 1: va 0xffff888840000000 pa 0x840000000 pfn 8650752-12845055 : 4194304</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 11.419409] mOS-mem: Node 1: offlining va 0xffff888840000000 pa 0x840000000 pfn 8650752-12845055:4194304</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 14.307081] mOS-mem: Node 1: Requested 16384 MB Allocated 16384 MB</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 14.389595] mOS-mem: Node 2: va 0xffff888f40000000 pa 0xf40000000 pfn 15990784-20185087 : 4194304</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 14.409083] mOS-mem: Node 2: offlining va 0xffff888f40000000 pa 0xf40000000 pfn 15990784-20185087:4194304</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 17.359969] mOS-mem: Node 2: Requested 16384 MB Allocated 16384 MB</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 17.443401] mOS-mem: Node 3: va 0xffff889640000000 pa 0x1640000000 pfn 23330816-27525119 : 4194304</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 17.463244] mOS-mem: Node 3: offlining va 0xffff889640000000 pa 0x1640000000 pfn 23330816-27525119:4194304</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 20.401619] mOS-mem: Node 3: Requested 16384 MB Allocated 16384 MB</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 20.435741] mOS-mem: Node 4: va 0xffff888640000000 pa 0x640000000 pfn 6553600-7602175 : 1048576</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 20.455901] mOS-mem: Node 4: offlining va 0xffff888640000000 pa 0x640000000 pfn 6553600-7602175:1048576</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 21.394487] mOS-mem: Node 4: Requested 4096 MB Allocated 4096 MB</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 21.428897] mOS-mem: Node 5: va 0xffff888d40000000 pa 0xd40000000 pfn 13893632-14942207 : 1048576</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 21.449896] mOS-mem: Node 5: offlining va 0xffff888d40000000 pa 0xd40000000 pfn 13893632-14942207:1048576</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 22.345746] mOS-mem: Node 5: Requested 4096 MB Allocated 4096 MB</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 22.379905] mOS-mem: Node 6: va 0xffff889440000000 pa 0x1440000000 pfn 21233664-22282239 : 1048576</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 22.400215] mOS-mem: Node 6: offlining va 0xffff889440000000 pa 0x1440000000 pfn 21233664-22282239:1048576</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 23.187042] mOS-mem: Node 6: Requested 4096 MB Allocated 4096 MB</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 23.221759] mOS-mem: Node 7: va 0xffff889b40000000 pa 0x1b40000000 pfn 28573696-29622271 : 1048576</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 23.242156] mOS-mem: Node 7: offlining va 0xffff889b40000000 pa 0x1b40000000 pfn 28573696-29622271:1048576</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 24.048852] mOS-mem: Node 7: Requested 4096 MB Allocated 4096 MB</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 24.065554] mOS-mem: Requested 81920 MB Allocated 81920 MB</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 24.081471] mOS-lwkctl: LWK creating default LWKMEM partition..Done</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 24.098153] mOS-lwkctl: Creating default CPU partition:</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 24.098156] mOS-lwkctl: lwkcpu_profile=normal</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 24.164631] mOS: LWK CPUs 52-67,256-271 will ship syscalls to Linux CPU 1</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 24.182237] mOS: LWK CPUs 120-135,188-203 will ship syscalls to Linux CPU 69</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 24.200178] mOS: LWK CPUs 2-17,206-221 will ship syscalls to Linux CPU 137</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 24.218024] mOS: LWK CPUs 70-85,138-153 will ship syscalls to Linux CPU 205</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 24.236021] mOS: LWK CPUs 20-35,224-239 will ship syscalls to Linux CPU 19</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 24.253830] mOS: LWK CPUs 88-103,156-171 will ship syscalls to Linux CPU 87</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 24.271619] mOS: LWK CPUs 36-51,240-255 will ship syscalls to Linux CPU 155</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 24.289336] mOS: LWK CPUs 104-119,172-187 will ship syscalls to Linux CPU 223</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 24.307218] mOS: Configured LWK CPUs: 2-17,20-67,70-85,88-135,138-153,156-203,206-221,224-271</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 24.326811] mOS: Configured Utility CPUs: 1,19,69,87,137,155,205,223</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 24.343941] mOS: LWK CPU profile set to: normal</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 24.359875] mOS-sched: set unbound workqueue cpumask to 0-1,18-19,68-69,86-87,136-137,154-155,204-205,222-223</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 24.381437] mOS-sched: IDLE MWAIT enabled. Hints min/max=00000000/00000010. CPUID_MWAIT substates=00000110</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 27.968364] mOS-lwkctl: LWK creating default partition.. Done</strong></span></p>
<p><br /></p></blockquote>
<p><span style="color: rgb(51,51,51);">Check to validate that yod is using all the specified LWK CPUs:</span></p>
<blockquote>
<p><span style="color: rgb(0,0,0);"> <strong>$ [ $(yod cat /sys/kernel/mOS/lwkcpus_reserved) == $(cat /sys/kernel/mOS/lwkcpus) ] &amp;&amp; echo &quot;mOS for HPC is operational&quot; || echo &quot;mOS for HPC not operational&quot;</strong> </span> <br /> <span style="color: rgb(0,0,0);"> <strong>mOS for HPC is operational</strong> </span></p></blockquote>
<h2>Additional things to know&nbsp;</h2>
<p>When mOS is booted and managing resources, an obvious question is what common system tools tell you about the machine state. Here is some information.</p>
<table class="wrapped"><colgroup> <col /> <col /> </colgroup>
<tbody>
<tr>
<th>Command / Tool</th>
<th>Notes</th></tr>
<tr>
<td>top, htop</td>
<td>Behaves as expected showing CPU utilization, process placement across CPUs</td></tr>
<tr>
<td>
<p>/proc/meminfo</p>
<p>free</p></td>
<td>
<p>By default shows memory usage statistics&nbsp;on both Linux and LWK. Furthermore, the tool mosview can be used to see only LWK side usage or only Linux side usage.</p>
<p><br /></p></td></tr>
<tr>
<td>dmesg</td>
<td>mOS kernel will write information to the syslog, a good place to check for operational health</td></tr>
<tr>
<td colspan="1">debugging and profiling tools</td>
<td colspan="1">mOS maintains compatibility with Linux so that tools such as ptrace, strace, and gdb continue to work as expected. In addition, Intel(R) Parallel Studio XE tools such as Intel(R) VTune(TM) Profilier and Intel(R) Advisor also work as designed. Please see <a href="https://software.intel.com/en-us/vtune-help-building-and-installing-the-sampling-drivers-for-linux-targets">https://software.intel.com/en-us/vtune-help-building-and-installing-the-sampling-drivers-for-linux-targets</a> for information on building sampling drivers that are compatible with mOS.</td></tr></tbody></table>
<h2><span style="color: rgb(0,0,0);"> <span style="color: rgb(0,0,0);">Dynamic LWK partitioning</span> </span></h2>
<div class="page view">
<p class="wiki-content">In mOS for HPC&nbsp;the resources, CPUs and memory, can be dynamically partitioned between Linux and the LWK. An LWK partition can be created using the user space command utility 'lwkctl' after the kernel boots up.&nbsp;A default&nbsp;LWK partition can also be&nbsp;created during the kernel boot up by specifying the LWK resources needed on the kernel command line through kernel parameters 'lwkcpus='&nbsp;and 'lwkmem='.</p>
<p class="wiki-content">lwkcpus=&lt;syscall cpu1&gt;.&lt;lwkcpu set1&gt;:&lt;syscall cpu2&gt;.&lt;lwkcpu set2&gt;...</p>
<p class="wiki-content">lwkmem=&lt;n1&gt;:&lt;size1&gt;,&lt;n2&gt;:&lt;size2&gt;,...</p>
<p class="wiki-content"><span style="color: rgb(0,0,0);">Where,</span> n1,n2,.. are NUMA node numbers. size1,size2,.. are sizes of the LWKMEM requests on corresponding NUMA node.</p>
<p class="wiki-content">Based on the system need, this default LWK&nbsp;partition can be deleted later after the boot-up and a new LWK partition can be created using the&nbsp;lwkctl command.</p>
<p class="wiki-content"><em> <span style="color: rgb(255,0,0);">&nbsp;</span> </em></p>
<div class="wiki-content"><em> <span style="color: rgb(255,0,0);"> <u>Note:</u> Linux interfaces to hotplug CPU and memory can not be used to further hotplug CPU and memory when&nbsp;an LWK partition is in place.&nbsp; The LWK partition must be deleted to use those Linux interfaces.&nbsp; Please see the lwkctl command man page.</span> </em></div>
<h2 class="wiki-content">Utility - lwkctl</h2>
<p class="wiki-content">This command line utility&nbsp;offlines the resources on Linux and hands them over (designates) to the LWK and vice versa. Once this partitioning is&nbsp;complete, further resource partitioning between LWK processes (reservation) is done using the mOS job launch utility yod. The lwkctl command requires root privileges in order to create or delete an LWK partition. Both LWK CPU and LWK memory specifications need to be&nbsp;provided while creating an LWK partition. The specification value of <em>auto</em> is supported for both the LWK CPU and the LWK memory specifications. When <em>auto</em> is used, mOS will generate a topology-aware specification suitable for most HPC application environments.&nbsp; Deleting an LWK partition deletes both LWK CPU and LWK memory designations. The command can also be used to view the current LWK partition.</p>
<p class="wiki-content"><u>Quick Reference:</u></p>
<div class="wiki-content">
<ul>
<li>
<p>Creating&nbsp;LWK partition:</p>
<pre>sudo lwkctl -c 'lwkcpus=&lt;lwkcpu_spec&gt;&nbsp;lwkmem=&lt;lwkmem_spec&gt;'</pre>
<p><u>Example 1 (for Intel(R) Xeon Phi(TM)):</u></p>
<p><strong>sudo lwkctl -c 'lwkcpus=1.52-67,256-271:69.120-135,188-203:137.2-17,206-221:205.70-85,138-153:19.20-35,224-239:87.88-103,156-171:155.36-51,240-255:223.104-119,172-187 lwkmem=0:16G,1:16G,2:16G,3:16G,4:3968M,5:3968M,6:3968M,7:3968M'</strong></p>
<p><u>Example 2 - mOS determines the configuration:</u></p>
<p><strong>sudo lwkctl -c 'lwkcpus=auto lwkmem=auto'</strong></p>
<p><em> <span style="color: rgb(255,0,0);">Notice that the entire specification needs to be enclosed within ' '</span></em></p></li></ul></div>
<ul>
<li>Deleting LWK partition:
<pre>sudo lwkctl -d</pre></li></ul>
<ul>
<li>
<p>See the existing LWK partition:</p>
<p>To output in human readable format,</p>
<pre>lwkctl -s</pre>
<p>To output in raw format,</p>
<pre>lwkctl -s -r</pre></li></ul>
<p>For further details regarding the usage refer to the lwkctl man page on the compute node where mOS for HPC is installed.</p>
<h2>Interrupt&nbsp;balancing</h2>
<h3>LWKCPU awareness</h3>
<p>Typically distribution of interrupts across CPUs is managed by a user space daemon called irqbalance. This daemon is typically launched at the time of bootup by systemd. mOS supports the usage of irqbalance daemon for interrupt balancing, any other similar tools may need further adaptations in the mOS tool lwkctl.</p>
<p>In&nbsp;mOS the&nbsp;kernel tries to keep the interrupts on&nbsp;LWKCPUs to minimal, in doing so all attempts to&nbsp;affinitize&nbsp;interrupts to LWKCPUs from the user space is denied and&nbsp;a RAS message is printed which looks like the following print on the serial console or dmesg,</p>
<p><span style="color: rgb(255,0,0);">__irq_set_affinity(irq 333, mask 15) can not affinitize only to LWKCPUs ret -22</span></p>
<p>Notice that such an action can happen from the irqbalance daemon or any user space tool that&nbsp;is trying to balance interrupts across CPUs but&nbsp;is unaware of the presence of LWKCPUs when an LWK partition is created. In order to avoid such actions from the irqbalance daemon it can be restarted after setting its environment variable <span>IRQBALANCE_BANNED_CPUS </span>to LWKCPUs mask (which can be read from /sys/kernel/mOS/lwkcpus_mask). This ensures that irqbalance daemon ignores CPUs that are booted as LWKCPUs to distributed interrupts in the system.</p>
<p>On systems that have irqbalance daemon the user space tool lwkctl internally takes care of stopping this daemon when an LWK partition is being created or deleted and restarting it with the&nbsp;environment variable <span>IRQBALANCE_BANNED_CPUS</span> set to the value from /sys/kernel/mOS/lwkcpus_mask. It does so&nbsp;only if the irqbalance daemon was already running when lwkctl command was initiated to create or delete&nbsp;an LWK partition. So no further steps are necessary from the user to manually restart the irqbalance daemon. This automatic restart of irqbalance daemon does not take place upon&nbsp;kernel boot up in the case when a default LWK partition is created in the kernel, i.e. if the&nbsp;LWK partition specification is provided&nbsp;on the kernel command line. In such a case user needs to manually restart irqbalance daemon after setting the IRQBALANCE_BANNED_CPUS environment variable to LWKCPUs.</p>
<p>Below instructions provide&nbsp;one time steps to manually restart irqbalance daemon upon the kernel bootup&nbsp;<strong>only when a default LWK partition is created</strong> during the boot up,</p>
<p style="margin-left: 30.0px;">$&nbsp;sudo systemctl set-environment IRQBALANCE_BANNED_CPUS=$(cat /sys/kernel/mOS/lwkcpus_mask)</p>
<p style="margin-left: 30.0px;">$ sudo service irqbalance restart</p></div>
<p class="page view">Irrespective of whether a default&nbsp;LWK partition is created or not if a user is issuing lwkctl command subsequently after the boot up to dynamically create or delete the LWK partition then it is not necessary to repeat the above steps to manually restart the irqbalance daemon as it is automatically handled in the lwkctl command.</p>
<p class="page view"><span style="color: rgb(255,0,0);"><u><em>Note:</em></u> lwkctl command does not have a context across two such commands. It&nbsp;can not&nbsp;save/restore specific&nbsp;IRQBALANCE_BANNED_CPUS environment variables. It merely overwrites the existing value of the environment variable if it is already set in the systemd&nbsp;environment before&nbsp;issuing a lwkctl command. On a system, if a specific value of this environment variable is necessary when there is no LWK partition then&nbsp;the user has to manually set the environment variable IRQBALANCE_BANNED_CPUS after deleting the LWK partition and restart the irqbalance daemon.</span></p>
<h3 class="page view">Configuring irqbalance daemon</h3>
<p class="page view">Issuing lwkctl commands in quick succession (ex: through some test scripts or unit tests) results in&nbsp;systemd&nbsp;disabling irqbalance daemon as a security measure.&nbsp;&nbsp;By default systemd limits the restart rate of its services. To overcome this, one needs to set up the following file to ensure no such limits on restart rate is enforced by the systemd</p>
<p class="page view">For systemd version older than v230,</p>
<p class="page view" style="margin-left: 30.0px;">$ sudo cat /etc/systemd/system/irqbalance.service.d/override.conf</p>
<p class="page view" style="margin-left: 30.0px;">[Service]</p>
<p class="page view" style="margin-left: 30.0px;">StartLimitInterval=0</p>
<p class="page view">For systemd version v230 and beyond,</p>
<p class="page view" style="margin-left: 30.0px;">$ sudo cat /etc/systemd/system/irqbalance.service.d/override.conf</p>
<p class="page view" style="margin-left: 30.0px;">[Unit]</p>
<p class="page view" style="margin-left: 30.0px;">StartLimitIntervalSec=0</p>
<p class="page view"><br /></p>