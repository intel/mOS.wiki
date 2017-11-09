
<p>This document provides the instructions to check out, build, install, boot and validate mOS for HPC. All the instructions provided&nbsp;below are&nbsp;validated on the following system configuration:</p>
<table>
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
<td colspan="1" style="text-align: left;">Memory</td>
<td colspan="1" style="text-align: left;">96 GB DDR, 16 GB MCDRAM&nbsp;</td></tr>
<tr>
<td colspan="1" style="text-align: left;">Distribution</td>
<td colspan="1" style="text-align: left;">CentOS&nbsp;</td></tr>
<tr>
<td colspan="1">Boot loader</td>
<td colspan="1">GRUB</td></tr></tbody></table>
<p>You may need to modify the&nbsp;steps documented here if you have different hardware or software.&nbsp; See the mOS for HPC v0.5 Readme for information about platform requirements.</p>
<h2>Check out</h2>
<p>The mOS for HPC source can be checked out from GitHub at&nbsp;<a href="https://github.com/intel/mOS/wiki">https://github.com//intel/mOS</a>.&nbsp;</p>
<blockquote>
<p><strong>[admin@head ~]$ git clone <a href="https://github.com/intel/mOS.git">https://github.com/intel/mOS.git</a></strong><br /><strong>Cloning into 'mOS'...</strong><br /><strong>remote: Counting objects: 5049465, done.</strong><br /><strong>remote: Total 5049465 (delta 0), reused 0 (delta 0), pack-reused 5049465</strong><br /><strong>Receiving objects: 100% (5049465/5049465), 1.07 GiB | 1.25 MiB/s, done.</strong><br /><strong>Resolving deltas: 100% (4155499/4155499), done.</strong><br /><strong>Checking out files: 100% (56357/56357), done.</strong><br /><strong>[admin@head ~]$ cd mOS</strong><br /><strong>[admin@head mOS]$ git checkout 4.9.44_0.5.mos</strong><br /><strong> Branch 4.9.44_0.5.mos set up to track remote branch 4.9.44_0.5.mos from origin.</strong><br /><strong>Switched to a new branch '4.9.44_0.5.mos'</strong><br /><strong>[admin@head mOS]$</strong></p></blockquote>
<h2>Configuration</h2>
<p>The mOS for HPC source contains the <em>.config.mos</em>&nbsp;example file that should be used to configure it.&nbsp;The table below shows the settings needed to configure the source code.&nbsp;</p>
<table>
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
<td>
<p>CONFIG_NO_HZ_FULL_ALL=y</p></td>
<td>&nbsp;Full dynticks system on all CPUs by default (except CPU 0).</td></tr>
<tr>
<td colspan="1">&nbsp;CONFIG_RCU_NOCB_CPU=y</td>
<td colspan="1">&nbsp;Offload RCU callback processing from boot-selected CPUs. mOS for HPC uses this capability to reduce noise on LWK CPUs.</td></tr>
<tr>
<td colspan="1">CONFIG_RCU_NOCB_CPU_ALL=y</td>
<td colspan="1">&nbsp;All CPUs are build-forced no-CBs CPUs.</td></tr></tbody></table>
<p>In addition, there are several standard Linux kernel settings that mOS for HPC depends on; e.g., NUMA. See kernel/mOS/Kconfig for details. Although it may appear that it is possible to disable major functions in mOS for HPC by disabling them during the build process, please always use all four mandatory settings plus the strongly recommended ones. mOS for HPC has not really been tested with different settings combinations; not enabling all is for debugging only.</p>
<h2>Build</h2>
<p>It is recommended that you build kernel RPMs for installation of mOS for HPC.&nbsp; The minimum build system requirements can be found at <a href="https://www.kernel.org/doc/html/latest/process/changes.html">https://www.kernel.org/doc/html/latest/process/changes.html</a>.&nbsp; A sample configuration file, .<em>config.mos</em>, is provided.&nbsp; Your specific compute node hardware may require a different configuration.&nbsp; Please run the following commands from the directory where you checked out mOS for HPC:</p>
<blockquote>
<p><strong>[admin@head mOS]$ cp .config.mos .config</strong><br /><strong>[admin@head mOS]$ make olddefconfig</strong><br /><strong>HOSTCC scripts/basic/fixdep</strong><br /><strong>HOSTCC scripts/kconfig/conf.o</strong><br /><strong>SHIPPED scripts/kconfig/zconf.tab.c</strong><br /><strong>SHIPPED scripts/kconfig/zconf.lex.c</strong><br /><strong>SHIPPED scripts/kconfig/zconf.hash.c</strong><br /><strong>HOSTCC scripts/kconfig/zconf.tab.o</strong><br /><strong>HOSTLD scripts/kconfig/conf</strong><br /><strong>scripts/kconfig/conf --olddefconfig Kconfig</strong><br /><strong>#</strong><br /><strong># configuration written to .config</strong><br /><strong>#</strong><br /><strong>[admin@head mOS]$ make -j 32 binrpm-pkg</strong><br /><strong>scripts/kconfig/conf --silentoldconfig Kconfig</strong><br /><strong>CHK include/config/kernel.release</strong><br /><strong>UPD include/config/kernel.release</strong><br /><strong>make KBUILD_SRC=</strong><br /><strong>SYSTBL arch/x86/entry/syscalls/../../include/generated/asm/syscalls_32.h</strong><br /><strong>SYSHDR arch/x86/entry/syscalls/../../include/generated/asm/unistd_32_ia32.h</strong><br /><strong>SYSHDR arch/x86/entry/syscalls/../../include/generated/asm/unistd_64_x32.h</strong><br /><strong>SYSTBL arch/x86/entry/syscalls/../../include/generated/asm/syscalls_64.h</strong><br /><strong>SYSHDR arch/x86/entry/syscalls/../../include/generated/uapi/asm/unistd_32.h</strong><br /><strong>SYSHDR arch/x86/entry/syscalls/../../include/generated/uapi/asm/unistd_64.h</strong><br /><strong>SYSHDR arch/x86/entry/syscalls/../../include/generated/uapi/asm/unistd_x32.h</strong><br /><strong>HOSTCC scripts/basic/bin2c</strong><br /><strong>CHK include/config/kernel.release</strong><br /><strong>WRAP arch/x86/include/generated/asm/clkdev.h</strong><br /><strong>WRAP arch/x86/include/generated/asm/cputime.h</strong><br /><strong>WRAP arch/x86/include/generated/asm/early_ioremap.h</strong><br /><strong>WRAP arch/x86/include/generated/asm/mcs_spinlock.h</strong><br /><strong>WRAP arch/x86/include/generated/asm/dma-contiguous.h</strong><br /><strong>WRAP arch/x86/include/generated/asm/mm-arch-hooks.h</strong><br /><strong>CHK include/generated/uapi/linux/version.h</strong><br /><strong>UPD include/generated/uapi/linux/version.h</strong><br /><strong>HOSTCC scripts/kallsyms</strong><br /><strong>HOSTCC scripts/recordmcount</strong><br /><strong>HOSTCC scripts/conmakehash</strong><br /><strong>HOSTCC scripts/sortextable</strong><br /><strong>HOSTCC scripts/asn1_compiler</strong><br /><strong>HOSTCC scripts/extract-cert</strong><br /><strong>SHIPPED scripts/genksyms/parse.tab.c</strong><br /><strong>SHIPPED scripts/genksyms/lex.lex.c</strong><br /><strong>HOSTCC scripts/genksyms/genksyms.o</strong><br /><strong>CC scripts/mod/empty.o</strong><br /><strong>.</strong><br /><strong>.</strong><br /><strong>.</strong><br /><strong>Processing files: kernel-mOS-4.9.44_0.5.mos_g7f4fba2-2.x86_64</strong><br /><strong>Provides: kernel-mOS = 4.9.44_0.5.mos_g7f4fba2-2 kernel-mOS(x86-64) = 4.9.44_0.5.mos_g7f4fba2-2</strong><br /><strong>Requires(interp): /bin/sh</strong><br /><strong>Requires(rpmlib): rpmlib(FileDigests) &lt;= 4.6.0-1 rpmlib(PayloadFilesHavePrefix) &lt;= 4.0-1 rpmlib(CompressedFileNames) &lt;= 3.0.4-1</strong><br /><strong>Requires(post): /bin/sh</strong><br /><strong>Checking for unpackaged file(s): /usr/lib/rpm/check-files /nfshome/admin/rpmbuild/BUILDROOT/kernel-4.9.44_0.5.mos_g7f4fba2-2.x86_64</strong><br /><strong>Wrote: /nfshome/admin/rpmbuild/RPMS/x86_64/kernel-4.9.44_0.5.mos_g7f4fba2-2.x86_64.rpm</strong><br /><strong>Wrote: /nfshome/admin/rpmbuild/RPMS/x86_64/kernel-headers-4.9.44_0.5.mos_g7f4fba2-2.x86_64.rpm</strong><br /><strong>Wrote: /nfshome/admin/rpmbuild/RPMS/x86_64/kernel-mOS-4.9.44_0.5.mos_g7f4fba2-2.x86_64.rpm</strong><br /><strong>Executing(%clean): /bin/sh -e /var/tmp/rpm-tmp.oDHYqj</strong><br /><strong>+ umask 022</strong><br /><strong>+ cd .</strong><br /><strong>+ rm -rf /nfshome/admin/rpmbuild/BUILDROOT/kernel-4.9.44_0.5.mos_g7f4fba2-2.x86_64</strong><br /><strong>+ exit 0</strong><br /><strong>rm binkernel.spec</strong><br /><strong>[admin@head mOS]$</strong></p></blockquote>
<p>&nbsp;</p>
<h2>Installation</h2>
<h3>1.&nbsp;Install RPMS&nbsp;</h3>
<p>The RPMs&nbsp;built in the previous step needs to be installed on the&nbsp;compute nodes or into the compute node image.</p>
<p>At a minimum install the <em><strong><span style="color: rgb(112,112,112);">kernel-4.9.44_0.5.mos_g7f4fba2-2.x86_64.rpm</span></strong></em>&nbsp;and&nbsp;<em><strong><span style="color: rgb(112,112,112);">kernel-mOS-4.9.44_0.5.mos_g7f4fba2-2.x86_64.rpm</span></strong></em>&nbsp;RPMs into your compute node image.&nbsp;The exact RPM names may vary depending on the state of the code, whether a local version name is specified (in something like make menuconfig), and how many times&nbsp;the RPMs are built. However, the <em><strong><span style="color: rgb(112,112,112);">4.9.44_0.5.mos</span></strong></em>&nbsp;part of the name should remain constant.</p>
<blockquote>
<p><strong>[admin@compute ~]$ sudo rpm -ivh /nfshome/admin/rpmbuild/RPMS/x86_64/kernel-4.9.44_0.5.mos_g7f4fba2-2.x86_64.rpm</strong><br /><strong>Preparing... ################################# [100%]</strong><br /><strong>Updating / installing...</strong><br /><strong>1:kernel-4.9.44_0.5.mos_g7f4fba2-2 ################################# [100%]</strong><br /><strong>[admin@compute ~]$ sudo rpm -ivh --force /nfshome/admin/rpmbuild/RPMS/x86_64/kernel-mOS-4.9.44_0.5.mos_g7f4fba2-2.x86_64.rpm</strong><br /><strong>Preparing... ################################# [100%]</strong><br /><strong>Updating / installing...</strong><br /><strong>1:kernel-mOS-4.9.44_0.5.mos_g7f4fba################################# [100%]</strong><br /><strong>[admin@compute ~]$</strong></p></blockquote>
<p>&nbsp;</p>
<h3>2. Update&nbsp;GRUB&nbsp;with the new kernel command line</h3>
<p>After RPM installation the kernel needs to be added to the grub menu on the compute nodes. The kernel parameters needed are taken from /etc/defaults/grub via the GRUB_CMDLINE_LINUX variable in that file. &nbsp;Please update or replace the GRUB_CMDLINE_LINUX variable in that file as follows:</p>
<blockquote>
<p><span style="color: rgb(0,0,0);"><strong>GRUB_CMDLINE_LINUX=&quot;console=tty0 console=ttyS0,115200n8 selinux=0 <a href="http://rd.lvm.lv"><span style="color: rgb(0,0,0);">rd.lvm.lv</span></a>=centos/root <a href="http://rd.lvm.lv"><span style="color: rgb(0,0,0);">rd.lvm.lv</span></a>=centos/swap &nbsp;intel_idle.max_cstate=1 intel_pstate=disable nmi_watchdog=0 mce=ignore_ce tsc=reliable&nbsp;lwkcpus=1.52-67,256-271:69.120-135,188-203:137.2-17,206-221:205.70-85,138-153:19.20-35,224-239:87.88-103,156-171:155.36-51,240-255:223.104-119,172-187 kernelcore=16G movable_node lwkmem=0:16G,1:16G,2:16G,3:16G,4:3968M,5:3968M,6:3968M,7:3968M&quot;</strong></span></p></blockquote>
<p><em><span style="color: rgb(255,0,0);"><u>Note:</u>&nbsp;For installation&nbsp;on a newer Intel architecture CPUs with SMAP (Supervisor Mode Access Prevention)&nbsp;support, append 'nosmap' to the kernel command line. SMAP support will be&nbsp;enabled&nbsp;in future releases of mOS for HPC.</span></em></p>
<h2>Recommended Kernel Boot Parameters</h2>
<p><span style="color: rgb(0,0,0);">The following parameters and values are recommended for mOS for HPC.&nbsp; Not all combinations and variations of boot parameters have been validated and tested.&nbsp; Boot failure is possible if, for example, lwkcpus and lwkmem are not properly set for your system.&nbsp; Please refer to Documentation/kernel-parameters.txt in the mOS for HPC kernel source for further details.</span></p>
<p><span style="color: rgb(0,0,0);"><br /></span></p>
<table>
<tbody>
<tr>
<th>Name</th>
<th>Recommended Value</th>
<th>Description</th></tr>
<tr>
<td>tsc</td>
<td>reliable</td>
<td>This parameter marks the TSC as reliable. If not explicitly set, the kernel will continually check that the TSC is stabilized and in sync across the CPUs, setting a 0.5 second timer on a CPU, validating, and then setting the timer on the next CPU in the mask of available CPUs. This flow continues as the system runs, introducing unwanted noise.&nbsp;</td></tr>
<tr>
<td>mce</td>
<td>ignore_ce</td>
<td>
<p>If this value is not set, at 5 minute intervals, machine check code wakes up and polls all of the machine check register status banks and potentially logs correctable machine check info that was stored into these banks by the hardware. An alternate approach to controlling this and other related machine check controls is to write to files in the /sys/devices/system/machinecheck/ directory.</p>
<p>The mOS kernel will need provide support to read and log correctable machine check info stored in these banks in a way to not disrupt an HPC application every 5 minutes. The current disabling of the correctable error handling is not alone an acceptable long term solution.</p></td></tr>
<tr>
<td>intel_idle.max_cstate</td>
<td>1</td>
<td>Do not allow idle CPUs to drop below cstate 1. This allows the CPUs to be quickly awakened from a halt.</td></tr>
<tr>
<td colspan="1">nmi_watchdog</td>
<td colspan="1">0</td>
<td colspan="1">Disable the NMI watchdog interrupt from occurring in order to eliminate this additional source of noise on the CPUs. An alternative method of turning off the watchdog is writing a zero to the system file /proc/sys/kernel/nmi_watchdog. This approach would eliminate the need to set it here.</td></tr>
<tr>
<td colspan="1">intel_pstate</td>
<td colspan="1">disable</td>
<td colspan="1">Do not allow the system to dynamically adjust the frequency of the CPUs. When running HPC applications, we want a stable, consistent CPU frequency across the entire job.</td></tr>
<tr>
<td colspan="1">
<p>lwkcpus</p>
<p>&nbsp;</p></td>
<td colspan="1">topology dependent</td>
<td colspan="1">
<p>List of CPUs to be controlled by mOS. This includes the CPUs that will be exclusively owned by mOS (implicitly marked as 'isolated') and also Linux CPUs that will be used by mOS to host utility threads and to execute migrated system calls. The lwkcpus argument&nbsp;<em>designates</em> CPU resources to the LWK. The format of the entries is of the form:</p>
<p>lwkcpus=&lt;syscall cpu1&gt;.&lt;lwkcpu set1&gt;:&lt;syscall cpu2&gt;.&lt;lwkcpu set2&gt;...</p>
<p>For example:</p>
<p>lwkcpus=28.1-13,29-41:42.15-27,43-55</p>
<p>In this configuration, there are two Linux CPUs, 28 and 42, designated to handle syscalls. CPU 28 will host syscalls for LWK CPUs 1-13 and 29-41. CPU 42 will host syscalls for LWK CPUs 15-27 and 43-55.&nbsp; Note that this is a simplified example and may not be the optimized configuration.</p></td></tr>
<tr>
<td colspan="1">lwkmem</td>
<td colspan="1">
<p>topology dependent</p></td>
<td colspan="1">
<p>Designate memory for use by mOS. The amount of memory requested is specified in parse_mem format (K,M,G). Or designate memory via NUMA domain. The LWK memory&nbsp;requested using this kernel command line can only come from the movable memory in the system. Use the 'kernelcore' command line argument&nbsp;explained below to specify the total amount of non-movable and movable memory in the system.</p>
<p><u>Example #1:</u> lwkmem=126G</p>
<p>This requests the kernel to designate a total of 126G of physical memory to the LWK. The memory requested will be allocated from all online NUMA nodes which have movable memory.</p>
<p><u>Example #2:</u> lwkmem=0:58G,1:16G</p>
<p>This requests that the kernel designates a total of 58G of physical memory from NUMA node 0 and 16G of physical memory from NUMA node 1 to the LWK. If the full amount of requested memory can not be allocated on&nbsp;a specified NUMA&nbsp;node in the list, then the remainder of the request will be distributed uniformly among the requests on subsequent NUMA nodes in the request list. In this example, if the kernel could designate only 50G on NUMA node 0 then the remaining 8G of the request would be added to the 16G requested from NUMA node 1.</p></td></tr>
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
<td colspan="1">&nbsp;</td>
<td colspan="1">
<p>On systems with the Intel(R) Xeon Phi(TM) processor, this marks MCDRAM NUMA nodes as movable nodes, if the MCDRAM is configured as hot-pluggable memory in BIOS, i.e. there won't be any kernel memory allocation in MCDRAM and all of it can be used by applications (Linux or LWK). Please see BIOS settings below for MCDRAM configuration.</p></td></tr>
<tr>
<td colspan="1">nosmap</td>
<td colspan="1">&nbsp;</td>
<td colspan="1">
<p>Disable SMAP (Supervisor Mode Access Prevention) even if it is supported by the installed processor. This is necessary for v0.5 mOS for HPC on Intel(R) Xeon(R) Scalable processors.</p></td></tr></tbody></table>
<p>&nbsp;The last step is to update the grub configuration using the grub2-mkconfig command. &nbsp;Please ensure that appropriate <strong><span style="color: rgb(0,0,0);"><a href="http://rd.lvm.lv/" style="text-decoration: underline;">rd.lvm.lv</a></span></strong>&nbsp;settings are specified for your system.&nbsp; The grub configuration file is grub.cfg. &nbsp;The location of this file varies.&nbsp;The example below shows a system where it is located in /boot/efi/EFI/centos/grub.cfg. &nbsp;Other systems might have it in /boot/grub2/grub.cfg. &nbsp;You may want to save a backup copy of your grub.cfg file before the following step.</p>
<blockquote>
<p><span style="color: rgb(0,0,0);"><strong>[admin@compute ~]$&nbsp;sudo grub2-mkconfig -o /boot/efi/EFI/centos/grub.cfg</strong></span></p>
<p><strong>Note:&nbsp;This command will add the kernel parameters in GRUB_CMD_LINUX to every entry in the grub menu. &nbsp;You should preserve and restore the existing kernel entries in grub.cfg after running grub2-mkconfig.</strong></p></blockquote>
<h2>BIOS settings</h2>
<p>It is recommended to treat MCDRAM as hot-pluggable memory.&nbsp; This setting in conjunction with the 'movable_node' kernel parameter is necessary for maximum MCDRAM availability for applications (either Linux or LWK).&nbsp; The following BIOS menu is used to configure MCDRAM:</p>
<p style="margin-left: 30.0px;">EDKII Menu -&gt; Advanced -&gt; Uncore Configuration -&gt; Treat MCDRAM as Hot-Pluggable Memory ==&gt; &lt;Yes&gt;</p>
<h2>Booting</h2>
<p>If mOS for HPC has been properly installed and configured then the grub boot menu should have an entry for mOS. &nbsp;Please select the <strong><em>4.9.44_0.5.mos</em></strong> entry during boot.</p>
<blockquote>
<p><br /> <u><span style="color: rgb(0,255,0);"><strong>CentOS Linux (4.9.44_0.5.mos-g7f4fba2) 7 (Core)</strong></span></u><br /><strong> CentOS Linux (3.10.0-327.36.3.el7.x86_64) 7 (Core)</strong><br /><strong> CentOS Linux (3.10.0-327.el7.x86_64) 7 (Core)</strong><br /><strong> CentOS Linux (0-rescue-71e25674024146aaa3ff5de0e403b11d) 7 (Core)</strong><br /><br /></p>
<p><span style="color: rgb(0,0,0);"><strong>Use the ^ and v keys to change the selection.</strong></span></p>
<p><span style="color: rgb(0,0,0);"><strong>Press 'e' to edit the selected item, or 'c' for a command prompt.</strong></span></p></blockquote>
<h2>Validate operational state</h2>
<p>In order to validate the successful installation perform the following steps on the compute nodes where mOS for HPC is installed.</p>
<p>To test that yod is functional, launch a simple application using yod:</p>
<blockquote>
<p><span style="color: rgb(0,0,0);"><strong>$ yod /bin/echo hello</strong></span></p>
<p><span style="color: rgb(0,0,0);"><strong>hello</strong></span></p></blockquote>
<p>&nbsp;</p>
<p>If LWK memory is active then&nbsp;you should be able to see some LWK entries in the process mapping of an LWK process:</p>
<blockquote>
<p><strong>[admin@compute ~]$ yod cat /proc/self/maps | grep LWK</strong><br /><strong>0060b000-0060d000 rw-p 00000000 00:00 0&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;LWK</strong><br /><strong>00800000-00a00000 rw-p 00000000 00:00 0&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;[heap] LWK</strong><br /><strong>2aaaaaad0000-2aaaaaad1000 rw-p 00000000 00:00 0&nbsp; &nbsp; &nbsp;LWK</strong><br /><strong>2aaaaaadb000-2aaaaaadc000 rw-p 00000000 00:00 0&nbsp; &nbsp; &nbsp;LWK</strong><strong><br /></strong></p></blockquote>
<p>The above example runs the <em>cat</em> program as an mOS process and reserves CPU and memory resources for it.</p>
<p>Alternatively, you can use the lwkctl utility to view the version and configuration</p>
<blockquote>
<p><span style="color: rgb(0,0,0);"><strong>$ lwkctl -s</strong></span></p>
<p><span style="color: rgb(0,0,0);"><strong>mOS version&nbsp;&nbsp; : 0.5</strong></span></p>
<p><span style="color: rgb(0,0,0);"><strong>Linux&nbsp;&nbsp; CPU(s): 0-1,18-19,68-69,86-87,136-137,154-155,204-205,222-223</strong></span></p>
<p><span style="color: rgb(0,0,0);"><strong>LWK&nbsp;&nbsp;&nbsp;&nbsp; CPU(s): 2-17,20-67,70-85,88-135,138-153,156-203,206-221,224-271</strong></span></p>
<p><span style="color: rgb(0,0,0);"><strong>Syscall CPU(s): 1,19,69,87,137,155,205,223</strong></span></p>
<p><span style="color: rgb(0,0,0);"><strong>LWK Memory(KB): 16777216 16777216 16777216 16777216 4063232 4063232 4063232 4063232</strong></span></p></blockquote>
<p>Check the dmesg log for mOS entries:</p>
<blockquote>
<p><strong>[admin@compute ~]$ sudo dmesg | grep mOS</strong><br /><strong>[ 9.545869] mOS-lwkctl: Creating default memory partition: lwkmem=0:16G,1:16G,2:16G,3:16G,4:3968M,5:3968M,6:3968M,7:3968M</strong><br /><strong>[ 9.567896] mOS-mem: Initializing memory management</strong><br /><strong>[ 9.643603] mOS-mem: Node 0: va 0xffff880148000000 pa 0x148000000 pfn 1343488-5537791 : 4194304</strong><br /><strong>[ 9.663267] mOS-mem: Node 0: offlining va 0xffff880148000000 pa 0x148000000 pfn 1343488-5537791:4194304</strong><br /><strong>[ 14.230354] mOS-mem: Node 0: Requested 16384 MB Allocated 16384 MB</strong><br /><strong>[ 14.308151] mOS-mem: Node 1: va 0xffff880840000000 pa 0x840000000 pfn 8650752-12845055 : 4194304</strong><br /><strong>[ 14.328154] mOS-mem: Node 1: offlining va 0xffff880840000000 pa 0x840000000 pfn 8650752-12845055:4194304</strong><br /><strong>[ 17.455287] mOS-mem: Node 1: Requested 16384 MB Allocated 16384 MB</strong><br /><strong>[ 17.533716] mOS-mem: Node 2: va 0xffff880f40000000 pa 0xf40000000 pfn 15990784-20185087 : 4194304</strong><br /><strong>[ 17.553985] mOS-mem: Node 2: offlining va 0xffff880f40000000 pa 0xf40000000 pfn 15990784-20185087:4194304</strong><br /><strong>[ 20.738638] mOS-mem: Node 2: Requested 16384 MB Allocated 16384 MB</strong><br /><strong>[ 20.816507] mOS-mem: Node 3: va 0xffff881640000000 pa 0x1640000000 pfn 23330816-27525119 : 4194304</strong><br /><strong>[ 20.837243] mOS-mem: Node 3: offlining va 0xffff881640000000 pa 0x1640000000 pfn 23330816-27525119:4194304</strong><br /><strong>[ 23.993380] mOS-mem: Node 3: Requested 16384 MB Allocated 16384 MB</strong><br /><strong>[ 24.027940] mOS-mem: Node 4: va 0xffff880640000000 pa 0x640000000 pfn 6553600-7569407 : 1015808</strong><br /><strong>[ 24.048745] mOS-mem: Node 4: offlining va 0xffff880640000000 pa 0x640000000 pfn 6553600-7569407:1015808</strong><br /><strong>[ 24.957771] mOS-mem: Node 4: Requested 3968 MB Allocated 3968 MB</strong><br /><strong>[ 24.990975] mOS-mem: Node 5: va 0xffff880d40000000 pa 0xd40000000 pfn 13893632-14909439 : 1015808</strong><br /><strong>[ 25.012297] mOS-mem: Node 5: offlining va 0xffff880d40000000 pa 0xd40000000 pfn 13893632-14909439:1015808</strong><br /><strong>[ 25.768498] mOS-mem: Node 5: Requested 3968 MB Allocated 3968 MB</strong><br /><strong>[ 25.802185] mOS-mem: Node 6: va 0xffff881440000000 pa 0x1440000000 pfn 21233664-22249471 : 1015808</strong><br /><strong>[ 25.823928] mOS-mem: Node 6: offlining va 0xffff881440000000 pa 0x1440000000 pfn 21233664-22249471:1015808</strong><br /><strong>[ 26.604472] mOS-mem: Node 6: Requested 3968 MB Allocated 3968 MB</strong><br /><strong>[ 26.639108] mOS-mem: Node 7: va 0xffff881b40000000 pa 0x1b40000000 pfn 28573696-29589503 : 1015808</strong><br /><strong>[ 26.661040] mOS-mem: Node 7: offlining va 0xffff881b40000000 pa 0x1b40000000 pfn 28573696-29589503:1015808</strong><br /><strong>[ 27.433979] mOS-mem: Node 7: Requested 3968 MB Allocated 3968 MB</strong><br /><strong>[ 27.452519] mOS-mem: Requested 81408 MB Allocated 81408 MB</strong><br /><strong>[ 27.470434] mOS-lwkctl: LWK creating default LWKMEM partition..Done</strong><br /><strong>[ 27.489302] mOS-lwkctl: Creating default CPU partition:</strong><br /><strong>[ 27.534176] mOS-lwkctl: lwkcpu_profile=normal</strong><br /><strong>[ 27.551638] mOS: LWK CPUs 52-67,256-271 will ship syscalls to Linux CPU 1</strong><br /><strong>[ 27.571877] mOS: LWK CPUs 120-135,188-203 will ship syscalls to Linux CPU 69</strong><br /><strong>[ 27.592444] mOS: LWK CPUs 2-17,206-221 will ship syscalls to Linux CPU 137</strong><br /><strong>[ 27.612893] mOS: LWK CPUs 70-85,138-153 will ship syscalls to Linux CPU 205</strong><br /><strong>[ 27.633536] mOS: LWK CPUs 20-35,224-239 will ship syscalls to Linux CPU 19</strong><br /><strong>[ 27.654019] mOS: LWK CPUs 88-103,156-171 will ship syscalls to Linux CPU 87</strong><br /><strong>[ 27.674554] mOS: LWK CPUs 36-51,240-255 will ship syscalls to Linux CPU 155</strong><br /><strong>[ 27.695170] mOS: LWK CPUs 104-119,172-187 will ship syscalls to Linux CPU 223</strong><br /><strong>[ 27.716051] mOS: Configured LWK CPUs: 2-17,20-67,70-85,88-135,138-153,156-203,206-221,224-271</strong><br /><strong>[ 27.738506] mOS: LWK CPU profile set to: normal</strong><br /><strong>[ 27.756590] mOS-sched: set unbound workqueue cpumask to 0-1,18-19,68-69,86-87,136-137,154-155,204-205,222-223,272-279</strong><br /><strong>[ 74.209866] mOS-lwkctl: mOS: LWK creating default partition.. Done</strong><br /><br /></p></blockquote>
<p><span style="color: rgb(51,51,51);">Check to validate that yod is using all the specified LWK CPUs:</span></p>
<blockquote>
<p><span style="color: rgb(0,0,0);"><strong>$ [ $(yod cat /sys/kernel/mOS/lwkcpus_reserved) == $(cat /sys/kernel/mOS/lwkcpus) ] &amp;&amp; echo &quot;mOS for HPC is operational&quot; || echo &quot;mOS for HPC not operational&quot;</strong></span><br /><span style="color: rgb(0,0,0);"><strong>mOS for HPC is operational</strong></span></p></blockquote>
<h2>Additional things to know&nbsp;</h2>
<p>When mOS is booted and managing resources, an obvious question is what common system tools tell you about the machine state. Here is some information.</p>
<table>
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
<p>Shows memory allocated to Linux only (mOS takes the designated system memory away from Linux during boot)</p>
<p>The free command displays Linux memory information only (see /proc/meminfo)</p></td></tr>
<tr>
<td>dmesg</td>
<td>mOS kernel will write information to the syslog, a good place to check for operational health</td></tr>
<tr>
<td colspan="1">debugging and profiling tools</td>
<td colspan="1">mOS maintains compatibility with Linux so that tools such as ptrace, strace, and gdb continue to work as expected. In addition, Intel Parallel Studio XE tools such as Intel(R) Vtune(TM) Amplifier and Intel(R) Advisor also work as designed</td></tr></tbody></table>
<h2><span style="color: rgb(0,0,0);"><span style="color: rgb(0,0,0);">Dynamic LWK partitioning</span> </span></h2>
<div class="page view">
<p class="wiki-content">In mOS for HPC&nbsp;the resources -&nbsp;CPUs and memory can be dynamically partitioned between Linux and the LWK. An LWK partition can be created using the user space command utility 'lwkctl' after the kernel boots up.&nbsp;A default&nbsp;LWK partition can also be&nbsp;created during the kernel boot up by specifying the LWK resources needed on the kernel command line through kernel parameters 'lwkcpus='&nbsp;and 'lwkmem='.</p>
<p class="wiki-content">lwkcpus=&lt;syscall cpu1&gt;.&lt;lwkcpu set1&gt;:&lt;syscall cpu2&gt;.&lt;lwkcpu set2&gt;...</p>
<p class="wiki-content">lwkmem=&lt;n1&gt;:&lt;size1&gt;,&lt;n2&gt;:&lt;size2&gt;,...</p>
<p class="wiki-content"><span style="color: rgb(0,0,0);">Where,</span> n1,n2,.. are NUMA node numbers. size1,size2,.. are sizes of the LWKMEM requests on corresponding NUMA node.</p>
<p class="wiki-content">Based on the system need this default LWK&nbsp;partition can be deleted later after the boot up and a new LWK partition can be created using lwkctl command.</p>
<p class="wiki-content"><em><span style="color: rgb(255,0,0);">&nbsp;</span></em></p>
<div class="wiki-content"><em><span style="color: rgb(255,0,0);"><u>Note:</u> Linux interfaces to hotplug CPU and memory can not be used to further hotplug CPU and memory when&nbsp;an LWK partition is in place.&nbsp; The LWK partition must be deleted to use those Linux interfaces.&nbsp; Please see the lwkctl command man page.</span></em></div>
<h2 class="wiki-content">Utility - lwkctl</h2>
<p class="wiki-content">This command line utility&nbsp;offlines the resources on Linux and hands it over (designates) to the LWK and vice versa. Once this partitioning is&nbsp;complete, further resource partitioning between LWK processes (reservation) is done using the mOS job launch utility yod. The lwkctl command requires root privileges in order to create or delete an LWK partition. Both LWK CPU and LWK memory specifications need to be&nbsp;provided while creating an LWK partition.&nbsp;Deleting an LWK partition deletes both LWK CPU and LWK memory designations. The command can also be used to view the current LWK partition.</p>
<p class="wiki-content"><u>Quick Reference:</u></p>
<div class="wiki-content">
<ul>
<li>
<p>Creating&nbsp;LWK partition:</p>
<pre>sudo lwkctl -c 'lwkcpus=&lt;lwkcpu_spec&gt;&nbsp;lwkmem=&lt;lwkmem_spec&gt;'</pre>
<p><u>Example:</u></p>
<p>sudo lwkctl -c 'lwkcpus=1.52-67,256-271:69.120-135,188-203:137.2-17,206-221:205.70-85,138-153:19.20-35,224-239:87.88-103,156-171:155.36-51,240-255:223.104-119,172-187 lwkmem=0:16G,1:16G,2:16G,3:16G,4:3968M,5:3968M,6:3968M,7:3968M'</p>
<p><em><span style="color: rgb(255,0,0);">Notice that the entire specification needs to be enclosed within ' '</span></em></p></li></ul></div>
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
<p>For further details regarding the usage refer to the lwkctl man page on the compute node where mOS for HPC is installed.</p></div>
