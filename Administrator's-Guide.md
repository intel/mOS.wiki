<p>See the mOS for HPC v0.4 Release Notes for information about platform requirements.</p>
<h1>Checkout</h1>
<p>The mOS for HPC source can be checked out from GitHub at&nbsp;<a href="https://github.com/01org/mOS">https://github.com/01org/mOS</a>. &nbsp;</p>
<blockquote>
<p><strong><span style="color: rgb(0,0,0);">[admin@head-1~]$ git clone <a href="https://github.com/01org/mOS.git"><span style="color: rgb(0,0,0);">https://github.com/01org/mOS.git</span></a></span></strong><br /><strong><span style="color: rgb(0,0,0);">Cloning into 'mOS'...</span></strong><br /><strong><span style="color: rgb(0,0,0);">remote: Counting objects: 5049465, done.</span></strong><br /><strong><span style="color: rgb(0,0,0);">remote: Total 5049465 (delta 0), reused 0 (delta 0), pack-reused 5049465</span></strong><br /><strong><span style="color: rgb(0,0,0);">Receiving objects: 100% (5049465/5049465), 1.07 GiB | 1.25 MiB/s, done.</span></strong><br /><strong><span style="color: rgb(0,0,0);">Resolving deltas: 100% (4155499/4155499), done.</span></strong><br /><strong><span style="color: rgb(0,0,0);">Checking out files: 100% (56357/56357), done.</span></strong><br /><strong><span style="color: rgb(0,0,0);">[admin@head-1 ~]$ cd mOS</span></strong><br /><strong><span style="color: rgb(0,0,0);">[admin@head-1 mOS]$ git checkout 4.9.5_0.4.mos</span></strong><br /><strong><span style="color: rgb(0,0,0);">Branch 4.9.5_0.4.mos set up to track remote branch 4.9.5_0.4.mos from origin.</span></strong><br /><strong><span style="color: rgb(0,0,0);">Switched to a new branch '4.9.5_0.4.mos'</span></strong><br /><strong><span style="color: rgb(0,0,0);">[admin@head-1 mOS]$</span></strong></p></blockquote>
<h1>Build</h1>
<p>It is recommended that you build kernel RPMs for installation of mOS for HPC. &nbsp;This is best done on a head node with plenty of memory and CPU resources. &nbsp;The minimum build system requirements can be found at &nbsp;<a href="https://www.kernel.org/doc/html/latest/process/changes.html">https://www.kernel.org/doc/html/latest/process/changes.html</a>&nbsp;. &nbsp; Please run the following commands from the directory where you checked out mOS for HPC:</p>
<blockquote>
<p><strong><span style="color: rgb(0,0,0);">[admin@head-1 mOS]$ cp .config.mos .config</span></strong><br /><strong><span style="color: rgb(0,0,0);">[admin@head-1 mOS]$ make olddefconfig</span></strong><br /><strong><span style="color: rgb(0,0,0);"> HOSTCC scripts/basic/fixdep</span></strong><br /><strong><span style="color: rgb(0,0,0);"> HOSTCC scripts/kconfig/conf.o</span></strong><br /><strong><span style="color: rgb(0,0,0);"> SHIPPED scripts/kconfig/zconf.tab.c</span></strong><br /><strong><span style="color: rgb(0,0,0);"> SHIPPED scripts/kconfig/zconf.lex.c</span></strong><br /><strong><span style="color: rgb(0,0,0);"> SHIPPED scripts/kconfig/zconf.hash.c</span></strong><br /><strong><span style="color: rgb(0,0,0);"> HOSTCC scripts/kconfig/zconf.tab.o</span></strong><br /><strong><span style="color: rgb(0,0,0);"> HOSTLD scripts/kconfig/conf</span></strong><br /><strong><span style="color: rgb(0,0,0);">scripts/kconfig/conf --olddefconfig Kconfig</span></strong><br /><strong><span style="color: rgb(0,0,0);">#</span></strong><br /><strong><span style="color: rgb(0,0,0);"># configuration written to .config</span></strong><br /><strong><span style="color: rgb(0,0,0);">#</span></strong><br /><strong><span style="color: rgb(0,0,0);">[admin@head-1 mOS]$ make -j 32 binrpm-pkg</span></strong><br /><strong><span style="color: rgb(0,0,0);">scripts/kconfig/conf --silentoldconfig Kconfig</span></strong><br /><strong><span style="color: rgb(0,0,0);"> CHK include/config/kernel.release</span></strong><br /><strong><span style="color: rgb(0,0,0);"> UPD include/config/kernel.release</span></strong><br /><strong><span style="color: rgb(0,0,0);">make KBUILD_SRC=</span></strong><br /><strong><span style="color: rgb(0,0,0);"> SYSTBL arch/x86/entry/syscalls/../../include/generated/asm/syscalls_32.h</span></strong><br /><strong><span style="color: rgb(0,0,0);"> SYSHDR arch/x86/entry/syscalls/../../include/generated/asm/unistd_32_ia32.h</span></strong><br /><strong><span style="color: rgb(0,0,0);"> SYSHDR arch/x86/entry/syscalls/../../include/generated/asm/unistd_64_x32.h</span></strong><br /><strong><span style="color: rgb(0,0,0);"> SYSTBL arch/x86/entry/syscalls/../../include/generated/asm/syscalls_64.h</span></strong><br /><strong><span style="color: rgb(0,0,0);"> SYSHDR arch/x86/entry/syscalls/../../include/generated/uapi/asm/unistd_32.h</span></strong><br /><strong><span style="color: rgb(0,0,0);"> SYSHDR arch/x86/entry/syscalls/../../include/generated/uapi/asm/unistd_64.h</span></strong><br /><strong><span style="color: rgb(0,0,0);"> SYSHDR arch/x86/entry/syscalls/../../include/generated/uapi/asm/unistd_x32.h</span></strong><br /><strong><span style="color: rgb(0,0,0);"> HOSTCC scripts/basic/bin2c</span></strong><br /><strong><span style="color: rgb(0,0,0);"> CHK include/config/kernel.release</span></strong><br /><strong><span style="color: rgb(0,0,0);"> WRAP arch/x86/include/generated/asm/clkdev.h</span></strong></p>
<p><strong><span style="color: rgb(0,0,0);">.</span></strong></p>
<p><strong><span style="color: rgb(0,0,0);">.</span></strong></p>
<p><strong><span style="color: rgb(0,0,0);">.</span></strong></p>
<p><strong><span style="color: rgb(0,0,0);">&nbsp;</span></strong></p>
<p><span style="color: rgb(0,0,0);"><strong>+ cp System.map /nfshome/admin/rpmbuild/BUILDROOT/kernel-4.9.5_0.4.mos_gac28c00-2.x86_64/boot/System.map-4.9.5_0.4.mos-gac28c00</strong></span><br /><span style="color: rgb(0,0,0);"><strong>+ cp .config /nfshome/admin/rpmbuild/BUILDROOT/kernel-4.9.5_0.4.mos_gac28c00-2.x86_64/boot/config-4.9.5_0.4.mos-gac28c00</strong></span><br /><span style="color: rgb(0,0,0);"><strong>+ bzip2 -9 --keep vmlinux</strong></span><br /><span style="color: rgb(0,0,0);"><strong>+ mv vmlinux.bz2 /nfshome/admin/rpmbuild/BUILDROOT/kernel-4.9.5_0.4.mos_gac28c00-2.x86_64/boot/vmlinux-4.9.5_0.4.mos-gac28c00.bz2</strong></span><br /><span style="color: rgb(0,0,0);"><strong>+ /usr/lib/rpm/brp-compress</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Processing files: kernel-4.9.5_0.4.mos_gac28c00-2.x86_64</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Provides: kernel = 4.9.5_0.4.mos_gac28c00-2 kernel(x86-64) = 4.9.5_0.4.mos_gac28c00-2 kernel-4.9.5_0.4.mos-gac28c00</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Requires(interp): /bin/sh /bin/sh /bin/sh</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Requires(rpmlib): rpmlib(CompressedFileNames) &lt;= 3.0.4-1 rpmlib(FileDigests) &lt;= 4.6.0-1 rpmlib(PayloadFilesHavePrefix) &lt;= 4.0-1</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Requires(post): /bin/sh</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Requires(preun): /bin/sh</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Requires(postun): /bin/sh</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Requires: <a href="http://libc.so"><span style="color: rgb(0,0,0);">libc.so</span></a>.6()(64bit) <a href="http://libc.so"><span style="color: rgb(0,0,0);">libc.so</span></a>.6(GLIBC_2.14)(64bit) <a href="http://libc.so"><span style="color: rgb(0,0,0);">libc.so</span></a>.6(GLIBC_2.2.5)(64bit) <a href="http://libc.so"><span style="color: rgb(0,0,0);">libc.so</span></a>.6(GLIBC_2.3)(64bit) <a href="http://libc.so"><span style="color: rgb(0,0,0);">libc.so</span></a>.6(GLIBC_2.3.4)(64bit) <a href="http://libc.so"><span style="color: rgb(0,0,0);">libc.so</span></a>.6(GLIBC_2.6)(64bit) <a href="http://libc.so"><span style="color: rgb(0,0,0);">libc.so</span></a>.6(GLIBC_2.7)(64bit) <a href="http://libm.so"><span style="color: rgb(0,0,0);">libm.so</span></a>.6()(64bit) <a href="http://libm.so"><span style="color: rgb(0,0,0);">libm.so</span></a>.6(GLIBC_2.2.5)(64bit) rtld(GNU_HASH)</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Processing files: kernel-headers-4.9.5_0.4.mos_gac28c00-2.x86_64</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Provides: kernel-headers = 4.9.5_0.4.mos_gac28c00 kernel-headers = 4.9.5_0.4.mos_gac28c00-2 kernel-headers(x86-64) = 4.9.5_0.4.mos_gac28c00-2</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Requires(rpmlib): rpmlib(CompressedFileNames) &lt;= 3.0.4-1 rpmlib(FileDigests) &lt;= 4.6.0-1 rpmlib(PayloadFilesHavePrefix) &lt;= 4.0-1</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Obsoletes: kernel-headers</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Processing files: kernel-mOS-4.9.5_0.4.mos_gac28c00-2.x86_64</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Provides: kernel-mOS = 4.9.5_0.4.mos_gac28c00-2 kernel-mOS(x86-64) = 4.9.5_0.4.mos_gac28c00-2</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Requires(rpmlib): rpmlib(FileDigests) &lt;= 4.6.0-1 rpmlib(PayloadFilesHavePrefix) &lt;= 4.0-1 rpmlib(CompressedFileNames) &lt;= 3.0.4-1</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Checking for unpackaged file(s): /usr/lib/rpm/check-files /nfshome/admin/rpmbuild/BUILDROOT/kernel-4.9.5_0.4.mos_gac28c00-2.x86_64</strong></span><br /><span style="color: rgb(0,255,0);"><strong>Wrote: /nfshome/admin/rpmbuild/RPMS/x86_64/kernel-4.9.5_0.4.mos_gac28c00-2.x86_64.rpm</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Wrote: /nfshome/admin/rpmbuild/RPMS/x86_64/kernel-headers-4.9.5_0.4.mos_gac28c00-2.x86_64.rpm</strong></span><br /><span style="color: rgb(0,255,0);"><strong>Wrote: /nfshome/admin/rpmbuild/RPMS/x86_64/kernel-mOS-4.9.5_0.4.mos_gac28c00-2.x86_64.rpm</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Executing(%clean): /bin/sh -e /var/tmp/rpm-tmp.TuY4ZP</strong></span><br /><span style="color: rgb(0,0,0);"><strong>+ umask 022</strong></span><br /><span style="color: rgb(0,0,0);"><strong>+ cd .</strong></span><br /><span style="color: rgb(0,0,0);"><strong>+ rm -rf /nfshome/admin/rpmbuild/BUILDROOT/kernel-4.9.5_0.4.mos_gac28c00-2.x86_64</strong></span><br /><span style="color: rgb(0,0,0);"><strong>+ exit 0</strong></span><br /><span style="color: rgb(0,0,0);"><strong>rm binkernel.spec</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[admin@head-1 mOS]$</strong></span></p>
<p>&nbsp;</p></blockquote>
<h1>Install</h1>
<p>The following installation instructions are for an Intel(R) Xeon Phi(TM) processor based compute node (named <strong>knl</strong>&nbsp;in this example) with a CentOS distribution. &nbsp;Red Hat distributions will be very similar. &nbsp;Other distributions may have different methods of installation. &nbsp;Please consult the documentation for your distribution to determine appropriate procedures. &nbsp;You will need root authority to install the kernel.</p>
<p>At a minimum install the <strong>kernel-4.9.5_0.4.mos_gac28c00-2.x86_64.rpm</strong>&nbsp;and <strong>kernel-mOS-4.9.5_0.4.mos_gac28c00-2.x86_64.rpm</strong>&nbsp;RPMs into your compute node image. &nbsp;The exact RPM names may vary depending on the state of the code, whether a local version name is specified (in something like make menuconfig), and how many times you've built mOS for HPC. &nbsp;However, the <em>4.9.5_0.4.mos</em> part of the name should remain constant.</p>
<p>&nbsp;</p>
<blockquote>
<p><span style="color: rgb(0,0,0);"><strong>[admin@knl ~]$ sudo rpm -ivh /nfshome/admin/rpmbuild/RPMS/x86_64/kernel-4.9.5_0.4.mos_gac28c00-2.x86_64.rpm</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Preparing... ################################# [100%]</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Updating / installing...</strong></span><br /><span style="color: rgb(0,0,0);"><strong> 1:kernel-4.9.5_0.4.mos_gac28c00-2 ################################# [100%]</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[admin@knl ~]$ sudo rpm -ivh /nfshome/admin/rpmbuild/RPMS/x86_64/kernel-mOS-4.9.5_0.4.mos_gac28c00-2.x86_64.rpm</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Preparing... ################################# [100%]</strong></span><br /><span style="color: rgb(0,0,0);"><strong>Updating / installing...</strong></span><br /><span style="color: rgb(0,0,0);"><strong> 1:kernel-mOS-4.9.5_0.4.mos_gac28c00################################# [100%]</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[admin@knl ~]$</strong></span></p></blockquote>
<blockquote>
<p>&nbsp;</p></blockquote>
<p>After RPM installation the kernel needs to be added to the grub menu. &nbsp;The kernel parameters needed for mOS for HPC are taken from /etc/defaults/grub via the GRUB_CMDLINE_LINUX variable in that file. &nbsp;Please update or replace the GRUB_CMDLINE_LINUX variable in that file as follows:</p>
<blockquote>
<p><span style="color: rgb(0,0,0);"><strong>GRUB_CMDLINE_LINUX=&quot;console=tty0 console=ttyS0,115200n8 selinux=0 <a href="http://rd.lvm.lv"><span style="color: rgb(0,0,0);">rd.lvm.lv</span></a>=centos/root <a href="http://rd.lvm.lv"><span style="color: rgb(0,0,0);">rd.lvm.lv</span></a>=centos/swap &nbsp;intel_idle.max_cstate=1 intel_pstate=disable nmi_watchdog=0 mce=ignore_ce tsc=reliable&nbsp;transparent_hugepage=never isolcpus=1,19,69,87,137,155,205,223 lwkcpus=1.52-67,256-271:69.120-135,188-203:137.2-17,206-221:205.70-85,138-153:19.20-35,224-239:87.88-103,156-171:155.36-51,240-255:223.104-119,172-187 lwkmem=0:16G,1:16G,2:16G,3:16G,4:3990M,5:3990M,6:3990M,7:3990M lwkmem_debug=0&quot;</strong></span></p></blockquote>
<p style="margin-left: 30.0px;">Note: The above GRUB_CMDLINE_LINUX setting is for a 68 core Xeon Phi processor in SNC-4 cluster mode, Flat memory mode. &nbsp;Please see the Uncore Configuration menu in the BIOS setup. &nbsp;The minimum parameters required for mOS for HPC are the parameters starting with <strong>isolcpus</strong>.</p>
<p style="margin-left: 30.0px;">&nbsp;</p>
<p>The last step is to update the grub configuration using the grub2-mkconfig command. &nbsp;Please ensure that appropriate <strong><span style="color: rgb(0,0,0);"><a href="http://rd.lvm.lv/" style="text-decoration: underline;">rd.lvm.lv</a></span></strong>&nbsp;settings are specified for your system. You will need root authority to update grub. &nbsp;The grub configuration file is grub.cfg. &nbsp;The location of this file varies. &nbsp;The example below shows a system where it is located in /boot/efi/EFI/centos/grub.cfg. &nbsp;Other systems might have it in /boot/grub2/grub.cfg. &nbsp;You may want to save a backup copy of your grub.cfg file.</p>
<blockquote>
<p><span style="color: rgb(0,0,0);"><strong>[admin@knl ~]$&nbsp;sudo grub2-mkconfig -o /boot/efi/EFI/centos/grub.cfg</strong></span></p>
<p><strong>Note:&nbsp;This command will add the kernel parameters in GRUB_CMD_LINUX to every entry in the grub menu. &nbsp;You should preserve and restore the existing kernel entries in grub.cfg after running grub2-mkconfig.</strong></p></blockquote>
<h1>Boot</h1>
<h2>Recommended Kernel Boot Parameters</h2>
<p>(Caution: not all combinations and variations of boot parameters have been validated and tested. <br />It is possible for the OS to not boot if for example lwkcpus and lwkmem are not properly set for your system)</p>
<table>
<tbody>
<tr>
<th>Name</th>
<th>Recommended Value</th>
<th>Description</th></tr>
<tr>
<td>tsc</td>
<td>reliable</td>
<td>This parameter marks the tsc as reliable. If not explicitly set, the kernel will continually be checking that the TSC is stabilized and in sync across the cpus, setting a 0.5 second timer on a CPU, validating, and then setting the timer on the next CPU in the mask of available CPUs. This flow continues as the system runs, introducing unwanted noise.&nbsp;</td></tr>
<tr>
<td>mce</td>
<td>ignore_ce</td>
<td>
<p>If this value is not set, at 5 minute intervals, machine check code wakes up and polls all of the machine check register status banks and potentially logs correctable machine check info that was stored into these banks by the hardware. An alternate approach to controlling this and other related machine check controls is to write to files in the /sys/devices/system/machinecheck/ directory.</p>
<p>The mOS kernel will need provide support to read and log correctable machine check info stored in these banks in a way to not disrupt an HPC application every 5 minutes. The current disabling the correctable error handling is not alone an acceptable long term solution.</p></td></tr>
<tr>
<td>intel_idle.max_cstate</td>
<td>1</td>
<td>Do not allow idle CPUs to drop below cstate 1. The allows the CPUs to be quickly awakened from halt</td></tr>
<tr>
<td colspan="1">nmi_watchdog</td>
<td colspan="1">0</td>
<td colspan="1">Disable the nmi watchdog interrupt from occurring in order to eliminate this additional source of noise on the CPUs. An alternative method of turning off the watchdog is writing a zero to the system file /proc/sys/kernel/nmi_watchdog. This approach would eliminate the need to set it here.</td></tr>
<tr>
<td colspan="1">intel_pstate</td>
<td colspan="1">disable</td>
<td colspan="1">Do not allow the system to dynamically adjust the frequency of the CPUs. When running HPC applications, we want a stable, consistent CPU frequency across the entire job.</td></tr>
<tr>
<td colspan="1"><span>transparent_hugepage</span></td>
<td colspan="1"><span>never</span></td>
<td colspan="1">&nbsp;</td></tr>
<tr>
<td colspan="1">isolcpus</td>
<td colspan="1">(see description)</td>
<td colspan="1">Isolate these CPUs from normal Linux scheduling activities. The value provided should be the list of Linux CPUs that are designated as the CPUs to execute the migrated syscalls and the Linux CPUs used to host utility threads. The list of LWK CPUs need not be specified here since these CPUs are implicitly included in the isolcpus mask.</td></tr>
<tr>
<td colspan="1">
<p>lwkcpus</p>
<p>&nbsp;</p></td>
<td colspan="1">topology dependent</td>
<td colspan="1">
<p>CPUs to be controlled by mOS. This includes the CPUs that will be exclusively owned by mOS (implicitly marked as 'isolated') and also Linux CPUs that will be used by mOS to host utility threads and to execute migrated system calls. The format of the entries is of the form:</p>
<p>For example:</p>
<p>lwkcpus=28.1-13,29-41:42.15-27,43-55</p>
<p>In this configuration, there are two Linux CPUs, 28 and 42, designated to handle syscalls. CPU 28 will host syscalls for LWK CPUs 1-13 and 29-41. CPU 42 will host syscalls for LWK CPUs 15-27 and 43-55.</p></td></tr>
<tr>
<td colspan="1">lwkmem</td>
<td colspan="1">
<p>topology dependent</p></td>
<td colspan="1">
<p>Designate memory for use by mOS. The amount of memory requested is specified in parse_mem format (K.M,G). Or designate memory via NUMA domain.</p>
<p>Example: lwkmem=126G</p>
<p>Example: lwkmem=0:58G,1:58G</p></td></tr></tbody></table>
<p>Expectation is that the following config options are used in the mOS for HPC build:</p>
<ul>
<li>CONFIG_NO_HZ_FULL=y</li>
<li>CONFIG_RCU_NOCB_CPU=y</li>
<li>CONFIG_NO_HZ_FULL_ALL=y</li>
<li>CONFIG_RCU_NOCB_CPU_ALL=y</li></ul>
<p>If these options are not used, additional kernel boot parameters may need to be specified.</p>
<p>&nbsp;</p>
<p>If mOS for HPC has been properly installed and configured the grub boot menu should have an entry for mOS. &nbsp;Please select the 4.9.5_0.4.mos entry during boot.</p>
<blockquote>
<p><br /> <span style="color: rgb(0,255,0);"><strong>CentOS Linux (4.9.5_0.4.mos-gac28c00) 7 (Core)</strong></span><br /><span style="color: rgb(0,0,0);"><strong>CentOS Linux (3.10.0-327.36.3.el7.x86_64) 7 (Core)</strong></span><br /><span style="color: rgb(0,0,0);"><strong> CentOS Linux (3.10.0-327.el7.x86_64) 7 (Core)</strong></span></p>
<p><span style="color: rgb(0,0,0);"><strong>Use the ^ and v keys to change the selection.</strong></span></p>
<p><span style="color: rgb(0,0,0);"><strong>Press 'e' to edit the selected item, or 'c' for a command prompt.</strong></span></p></blockquote>
<h1>Validate operational state</h1>
<p><strong>To test that yod is functional, launch a simple application using yod:</strong></p>
<blockquote>
<p><span style="color: rgb(0,0,0);"><strong>$ yod /bin/echo hello</strong></span></p>
<p><span style="color: rgb(0,0,0);"><strong>hello</strong></span></p></blockquote>
<p>&nbsp;</p>
<p><strong>If mOS for HPC LWK memory is active, you should see some LWK entries in the mapping:</strong></p>
<blockquote>
<p><span style="color: rgb(0,0,0);"><strong>$ yod cat /proc/self/maps | grep LWK</strong></span><br /><span style="color: rgb(0,0,0);"><strong>0060b000-0060d000 rw-p 00000000 00:00 0 LWK</strong></span><br /><span style="color: rgb(0,0,0);"><strong>00800000-00a00000 rw-p 00000000 00:00 0 &nbsp; &nbsp; &nbsp; &nbsp; [heap] LWK</strong></span><br /><span style="color: rgb(0,0,0);"><strong>2aaaaaaab000-2aaaaaaaf000 rw-p 00000000 00:00 0 LWK</strong></span></p></blockquote>
<p>&nbsp;</p>
<p><strong>Check the dmesg log for mOS entries</strong>:</p>
<blockquote>
<p><span style="color: rgb(0,0,0);"><strong>$ sudo dmesg | grep mOS</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 0.000000] mOS: lwkcpus_mask: &quot;2-17,20-67,70-85,88-135,138-153,156-203,206-221,224-271&quot;</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 0.000000] mOS-mem: There are 8 on-line NUMA domains.</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 0.000000] mOS-mem: Designated 82309021696 bytes of LWK memory.</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 0.694013] mOS: CPUs 0-1,18-19,68-69,86-87,136-137,154-155,204-205,222-223,272-279 will not move syscalls</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 0.704880] mOS: CPUs 2-17,206-221 will move syscalls onto CPUs 137</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 0.711914] mOS: CPUs 20-35,224-239 will move syscalls onto CPUs 19</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 0.718960] mOS: CPUs 36-51,240-255 will move syscalls onto CPUs 155</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 0.726084] mOS: CPUs 52-67,256-271 will move syscalls onto CPUs 1</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 0.733026] mOS: CPUs 70-85,138-153 will move syscalls onto CPUs 205</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 0.740145] mOS: CPUs 88-103,156-171 will move syscalls onto CPUs 87</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 0.747267] mOS: CPUs 104-119,172-187 will move syscalls onto CPUs 223</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 0.754572] mOS: CPUs 120-135,188-203 will move syscalls onto CPUs 69</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 0.761781] mOS: These CPUs are isolated: 1-17,19-67,69-85,87-135,137-153,155-203,205-221,223-271</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 41.863294] mOS: set unbound workqueue to 0-1,18-19,68-69,86-87,136-137,154-155,204-205,222-223,272-279 rc=0</strong></span><br /><span style="color: rgb(0,0,0);"><strong>[ 41.918227] mOS: Assigned LWK CPUs: 2-17,20-67,70-85,88-135,138-153,156-203,206-221,224-271</strong></span></p></blockquote>
<p>&nbsp;</p>
<p><strong>Check to validate that yod is using all the specified LWK CPUs:</strong></p>
<blockquote>
<p><span style="color: rgb(0,0,0);"><strong>$ [ $(yod cat /sys/kernel/mOS/lwkcpus_reserved) == $(cat /sys/kernel/mOS/lwkcpus) ] &amp;&amp; echo &quot;mOS for HPC is operational&quot; || echo &quot;mOS for HPC not operational&quot;</strong></span><br /><span style="color: rgb(0,0,0);"><strong>mOS for HPC is operational</strong></span></p></blockquote>
<h1>Additional Things to know&nbsp;</h1>
<p>When mOS is booted and managing resources, an obvious question is what common system tools tell you about the machine state. Here is some information.</p>
<table>
<tbody>
<tr>
<th>Command / Tool</th>
<th>&nbsp;</th></tr>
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