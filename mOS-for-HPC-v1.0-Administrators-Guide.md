<p>This document provides the instructions to check out, build, install, boot and validate mOS for HPC. All the instructions provided below have been validated on the following system configuration:</p>
<table class="wrapped">
  <colgroup>
    <col/>
    <col/>
    <col/>
  </colgroup>
  <tbody>
    <tr>
      <th>Component</th>
      <th>Build Configuration</th>
      <th colspan="1">Boot &amp; Test Configuration</th>
    </tr>
    <tr>
      <td>Processor</td>
      <td>
        <span style="color: rgb(0,0,0);">Intel(R) Xeon(R) E5-2699 v3 processor</span>
      </td>
      <td colspan="1">
        <p>
          <span style="color: rgb(0,0,0);">2 Intel(R) Xeon(R) Platinum 8470 processors </span>
        </p>
        <p>
          <span style="color: rgb(0,0,0);">6 Ponte Vecchio Xe-HPC(R) GPUs </span>
        </p>
        <p>4 HPE Slingshot<span style="color: rgb(0,0,0);">(R)</span> NICs</p>
      </td>
    </tr>
    <tr>
      <td>Cluster mode</td>
      <td>n/a</td>
      <td colspan="1">non-SNC/SNC4</td>
    </tr>
    <tr>
      <td colspan="1">Memory</td>
      <td colspan="1">64 GB DDR4</td>
      <td colspan="1">1 TB DDR5 128G HBM</td>
    </tr>
    <tr>
      <td colspan="1">Distribution</td>
      <td colspan="1">SLES 15 SP3</td>
      <td colspan="1">SLES 15 SP4 / SLES 15 SP3</td>
    </tr>
    <tr>
      <td colspan="1">Boot loader</td>
      <td colspan="1">n/a</td>
      <td colspan="1">GRUB</td>
    </tr>
  </tbody>
</table>
<p>
  <span style="letter-spacing: 0.0px;">
    <br/>You may need to modify the steps documented here if you have different hardware or software.</span>
</p>
<h2>Check out</h2>
<p>The mOS for HPC source can be checked out from GitHub at <a href="https://github.com/intel/mOS/wiki">https://github.com/intel/mOS</a>. </p>
<blockquote>
  <p>
    <span style="color: rgb(0,0,0);">
      <strong>git clone <a href="https://github.com/intel/mOS.git">
          <span style="color: rgb(0,0,0);">https://github.com/intel/mOS.git</span>
        </a>
      </strong>
    </span>
    <br/>
    <span style="color: rgb(0,0,0);">
      <strong>cd mOS</strong>
    </span>
  </p>
</blockquote>
<h2>Configuration</h2>
<p>The mOS for HPC source contains the <em> <em>config.mos</em> </em> example file that can be used as a starting point to configure it. Your specific compute node hardware may require a different configuration.  The table below shows the settings needed to configure the source code. </p>
<table class="wrapped relative-table" style="width: 100.0%;">
  <colgroup> <col style="width: 13.443%;"/> <col style="width: 86.557%;"/> </colgroup>
  <tbody>
    <tr>
      <th>Mandatory setting</th>
      <th>Description</th>
    </tr>
    <tr>
      <td>
        <p>CONFIG_MOS_FOR_HPC=y</p>
      </td>
      <td> Activate the mOS for HPC code in the Linux kernel</td>
    </tr>
    <tr>
      <td>
        <p>CONFIG_MOS_LWKMEM=y</p>
      </td>
      <td> Enable the mOS for HPC memory management. It is possible to build mOS without LWKMEM enabled, but this is not recommended.</td>
    </tr>
    <tr>
      <td colspan="1">CONFIG_MOS_ONEAPI_LEVELZERO=y</td>
      <td colspan="1">Enables GPU resource management in the mOS kernel. Requires that both the level-zero-* and level-zero-devel-* packages are installed on build system. Required that the level-zero-* package is installed on the compute node. If your system does not contain accelerators managed by OneAPI, then the this configuration does not need to be set and the level-zero packages are not required.</td>
    </tr>
    <tr>
      <td>
        <p>CONFIG_NO_HZ_FULL=y</p>
      </td>
      <td> Activate the tickless feature of Linux. In conjunction with the mOS for HPC scheduler, this limits noise on LWK CPUs.</td>
    </tr>
    <tr>
      <td colspan="1">
        <p>CONFIG_NODES_SHIFT=6</p>
      </td>
      <td colspan="1">This controls the size of the NUMA node masks with in the kernel. A value of 6 represents a mask size of 8 bytes and is sufficient for any system with 64 or less numa domains. If a value larger than 6 is specified, kernel memory is wasted and performance is impacted.</td>
    </tr>
    <tr>
      <td colspan="1">CONFIG_MAXSMP is not set</td>
      <td colspan="1">Ensure this configuration option is not set to 'y'. It will create very large CPU and NUMA masks that will waste large amounts of kernel memory</td>
    </tr>
    <tr>
      <td colspan="1">
        <p>CONFIG_DAX=y</p>
        <p>CONFIG_DEV_DAX=y</p>
        <p>CONFIG_DEV_DAX_HMEM=y</p>
        <p>CONFIG_DEV_DAX_HMEM_DEVICES=y</p>
        <p>CONFIG_DEV_DAX_KMEM=y</p>
        <p>CONFIG_FS_DAX=Y</p>
        <p>CONFIG_FS_DAX_PMD=y</p>
      </td>
      <td colspan="1">Required to have HBM memory presented as NUMA domains in the OS system memory.</td>
    </tr>
  </tbody>
</table>
<h2>Build</h2>
<p>It is recommended that you build kernel RPMs for installation of mOS for HPC.  The minimum build system requirements can be found at <a href="https://www.kernel.org/doc/html/latest/process/changes.html">https://www.kernel.org/doc/html/latest/process/changes.html</a>.  Please run the following commands from the directory where you checked out mOS for HPC:</p>
<p>
  <br/>
</p>
<blockquote>
  <p>
    <span style="color: rgb(0,0,0);">
      <strong>cp config.mos .config</strong>
    </span>
    <br/>
    <span style="color: rgb(0,0,0);">
      <strong>make -j 32 rpm-pkg</strong>
    </span>
    <br/>
    <span style="color: rgb(0,0,0);">
      <strong> </strong>
    </span>
  </p>
</blockquote>
<h2>Installation</h2>
<h3>1. Install RPMS </h3>
<p>The RPMs built in the previous step needs to be installed on the compute nodes or into the compute node image.</p>
<p>At a minimum install the <em> <strong>kernel-<strong>5.14.21_1.0.mos</strong>-1.x86_64</strong> </em> and <strong> <em>kernel-mOS-<strong>5.14.21_1.0.mos</strong>-1.x86_64</em> </strong> RPMs into your compute node image. The exact RPM names may vary depending on the state of the code, whether a local version name is specified (in something like make menuconfig), and how many times the RPMs are built. However, the <strong>5.14.21_1.0.mos</strong>
  <em>
    <strong> </strong>
  </em> part of the name should remain constant.</p>
<blockquote>
  <p>
    <span style="color: rgb(0,0,0);">
      <strong>sudo rpm -ivh --force ${HOME}/rpmbuild/RPMS/x86_64/kernel-5.14.21_1.0.mos-1.x86_64.rpm</strong>
    </span>
  </p>
  <p>
    <span style="color: rgb(0,0,0);">
      <strong>sudo rpm -ivh --force ${HOME}/rpmbuild/RPMS/x86_64/kernel-mOS-5.14.21_1.0.mos-1.x86_64.rpm</strong>
    </span>
  </p>
</blockquote>
<p>If you wish to use the GPU resource management support in mOS, the level-zero-* package is required to be installed on the compute node.</p>
<h3>2. Update GRUB with the new kernel command line</h3>
<p>After RPM installation the kernel needs to be added to the grub menu on the compute nodes. The kernel parameters needed are taken from /etc/defaults/grub via the GRUB_CMDLINE_LINUX variable in that file.  Please update or replace the GRUB_CMDLINE_LINUX variable in that file as follows:</p>
<h4>
  <span style="color: rgb(0,0,0);">Intel(R) Xeon(R) Example (Aurora blade):</span>
</h4>
<blockquote>
  <p>
    <span style="color: rgb(0,0,0);">
      <strong>GRUB_CMDLINE_LINUX="selinux=0 intel_pstate=disable nmi_watchdog=0 kernelcore=64G pci=noaer,noats,pcie_bus_perf tsc=reliable nohz_full=1-51,53-103,105-155,157-207 </strong>console=tty0 console=ttyS0,115200<strong>"</strong>
    </span>
  </p>
</blockquote>
<h4>Intel(R) Xeon Phi(TM) Example:</h4>
<blockquote>
  <p>
    <span style="color: rgb(0,0,0);">
      <strong>GRUB_CMDLINE_LINUX="</strong>console=tty0 console=ttyS0,115200n8 <strong>selinux=0 intel_pstate=disable nmi_watchdog=0 kernelcore=8% movable_node nohz_full=&lt;<em>see following table</em>&gt;"</strong>
    </span>
  </p>
</blockquote>
<h2>Recommended Kernel Boot Parameters</h2>
<p>
  <span style="color: rgb(0,0,0);">The following parameters and values are recommended for mOS for HPC.  Not all combinations and variations of boot parameters have been validated and tested.  Boot failure is possible if, for example, lwkcpus and lwkmem are not properly set for your system. It is recommended that the<span style="color: rgb(0,0,0);"> <em>lwkcpus </em>and <em>lwkmem </em>parameters be omitted and the lightweight kernel partition created after booting using the <em>lwkctl</em> command. The lwkctl command supports creating an LWK partition using automatic configuration of memory and CPUs. The command also supports deleting of the LWK partition.  The resulting auto configuration from the lwkctl command can then later be used in the kernel boot parameters as a known good initial configuration if desired. <span style="color: rgb(0,0,0);">Please refer to Documentation/kernel-parameters.txt in the mOS for HPC kernel source for further details.</span> </span> </span>
</p>
<p>
  <span style="color: rgb(0,0,0);"> <br/>
  </span>
</p>
<table class="wrapped relative-table" style="width: 100.0%;">
  <colgroup> <col style="width: 9.76015%;"/> <col style="width: 8.2626%;"/> <col style="width: 81.9773%;"/> </colgroup>
  <tbody>
    <tr>
      <th>Name</th>
      <th>Recommended Value</th>
      <th>Description</th>
    </tr>
    <tr>
      <td>
        <br/>
      </td>
      <td>
        <br/>
      </td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <td colspan="1">nmi_watchdog</td>
      <td colspan="1">0</td>
      <td colspan="1">Disable the NMI watchdog interrupt from occurring in order to eliminate this additional source of noise on the CPUs. An alternative method of turning off the watchdog is writing a zero to the system file /proc/sys/kernel/nmi_watchdog. This approach would eliminate the need to set it here.</td>
    </tr>
    <tr>
      <td colspan="1">
        <span style="color: rgb(0,0,0);">intel_pstate</span>
      </td>
      <td colspan="1">
        <span style="color: rgb(0,0,0);">disable</span>
      </td>
      <td colspan="1">
        <span style="color: rgb(0,0,0);">Do not allow the system to dynamically adjust the frequency of the CPUs. When running HPC applications, we want a stable, consistent CPU frequency across the entire job.</span>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <p>lwkcpus</p>
        <p>(not needed if using lwkctl)</p>
      </td>
      <td colspan="1">
        <p>topology dependent</p>
        <p>
          <br/>
        </p>
      </td>
      <td colspan="1">
        <p>
          <span style="color: rgb(23,43,77);">Boot-time designation of LWK CPUs is no longer necessary. It is now possible (and recommended) to boot the system without this option and then use the lwkctl command to designate LWK CPUs and memory once the system is up.</span>
        </p>
        <p>
          <span style="color: rgb(23,43,77);">CPUs to be controlled by the mOS LWK. This includes the CPUs that will be exclusively owned by the LWK and also Linux CPUs that will be used by mOS to host utility threads.</span>
        </p>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <p>lwkmem</p>
        <p>(not needed if using lwkctl)</p>
      </td>
      <td colspan="1">
        <p>topology dependent</p>
        <p>
          <br/>
        </p>
      </td>
      <td colspan="1">
        <p>
          <span style="color: rgb(23,43,77);">Boot-time designation of LWK memory is no longer necessary. It is now possible (and recommended) to boot the system without this option and then use the lwkctl command to designate LWK CPUs and memory once the system is up.</span>
        </p>
        <p>Designate memory for use by mOS. The amount of memory requested is specified in parse_mem format (K,M,G). Or designate memory via NUMA domain. The LWK memory requested using this kernel command line can only come from the movable memory in the system. Use the 'kernelcore' command line argument explained below to specify the total amount of non-movable and movable memory in the system.</p>
        <p>
          <u>Example #1:</u> lwkmem=126G</p>
        <p>This requests the kernel to designate a total of 126G of physical memory to the LWK. The memory requested will be allocated from all online NUMA nodes which have movable memory.</p>
        <p>
          <u>Example #2:</u> lwkmem=0:58G,1:16G</p>
        <p>This requests that the kernel designates a total of 58G of physical memory from NUMA node 0 and 16G of physical memory from NUMA node 1 to the LWK. If the full amount of requested memory can not be allocated on a specified NUMA node in the list, then the remainder of the request will be distributed uniformly among the requests on subsequent NUMA nodes in the request list. In this example, if the kernel could designate only 50G on NUMA node 0 then the remaining 8G of the request would be added to the 16G requested from NUMA node 1.</p>
      </td>
    </tr>
    <tr>
      <td colspan="1">kernelcore</td>
      <td colspan="1">
        <p>8%</p>
        <p>Or specify an explicit value that is at least 8% of total memory</p>
      </td>
      <td colspan="1">
        <p>This Linux boot argument sets the total non-movable memory in the system. Non-movable memory is the memory used only by the Linux kernel and cannot be dedicated to the LWK. The kernel treats the rest of the physical memory as movable memory which can be dynamically provisioned between Linux and the LWK. The memory requested using the 'lwkmem' kernel parameter described above can only come from movable memory in the system. Adjust the 'kernelcore' kernel parameter value based on the requirement.</p>
        <p>In mOS for HPC,</p>
        <ol>
          <li style="list-style-type: none;background-image: none;">
            <ol>
              <li>It is desirable to keep the total non-movable memory low since it cannot be dynamically moved between Linux and LWK.</li>
              <li>It is desirable to contain the non-movable memory to only DDR so that the entire HBM memory is movable and can be given to the LWK.</li>
            </ol>
          </li>
        </ol>
        <p>This can be accomplished by specifying the 'movable_node' kernel parameter (described below) along with the 'kernelcore' parameter. Please see BIOS settings below for MCDRAM (HBM) configuration.</p>
        <p>Ex: kernel command line parameters: kernelcore=16G movable_node on a system with 96G DDR and 16G HBM</p>
        <p>In this case,</p>
        <ul>
          <li>There will be 16G of total non-movable memory in the system and it will be uniformly spread across only the DDR NUMA nodes.</li>
          <li>The entire 16G HBM memory will be movable memory which can be dedicated to the LWK, and the remaining 80G of DDR memory will be movable as well.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">movable_node</td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <p>If HBM is identified as EFI special purpose memory (Sapphire Rapids BIOS) or as hot-pluggable memory (KNL BIOS), then the movable_node marks HBM NUMA nodes as movable nodes,  there won't be any kernel memory allocation in HBM and all of it is available for use by applications (Linux or LWK). Please see BIOS settings below for MCDRAM configuration.</p>
      </td>
    </tr>
    <tr>
      <td colspan="1">nohz_full</td>
      <td colspan="1">CPU dependent</td>
      <td colspan="1">
        <p>Recommend specifying the CPUs on the first CORE of each socket.  For example on the Aurora blades which have 52 cores per socket: nohz_full=1-51,53-103,105-155,157-207.</p>
      </td>
    </tr>
  </tbody>
</table>
<p> The last step is to update the grub configuration using the grub2-mkconfig command.  Please ensure that appropriate rd.lvm.lv settings are specified for your system.  The grub configuration file is grub.cfg.  The location of this file varies. The example below shows a system where it is located in /boot/efi/EFI/centos/grub.cfg.  Other systems might have it in /boot/grub2/grub.cfg.  You may want to save a backup copy of your grub.cfg file before the following step.</p>
<blockquote>
  <p>
    <span style="color: rgb(0,0,0);">
      <strong>$ sudo grub2-mkconfig -o /boot/efi/EFI/centos/grub.cfg</strong> </span>
  </p>
  <p>Note: This command will add the kernel parameters in GRUB_CMD_LINUX to every entry in the grub menu.  You should preserve and restore the existing kernel entries in grub.cfg after running grub2-mkconfig.</p>
</blockquote>
<h2>BIOS settings for Intel(R) Xeon Phi(TM)</h2>
<p>When running on a Xeon Phi(R) platform (i.e. KNL), It is recommended to treat MCDRAM as hot-pluggable memory.  This setting in conjunction with the 'movable_node' kernel parameter is necessary for maximum MCDRAM availability for applications (either Linux or LWK).  The following BIOS menu is used to configure MCDRAM:</p>
<p style="margin-left: 30.0px;">
  <strong>EDKII Menu -&gt; Advanced -&gt; Uncore Configuration -&gt; Treat MCDRAM as Hot-Pluggable Memory ==&gt; &lt;Yes&gt;</strong> </p>
<h2>Booting</h2>
<p>If mOS for HPC has been properly installed and configured then the grub boot menu should have an entry for mOS.  Select the <strong>
    <em>5.14.21_1.0.mos</em> </strong> entry during boot.</p>
<h2 class="wiki-content">Using HBM in Sapphire Rapids</h2>
<p class="wiki-content">
  <span style="color: rgb(23,43,77);">HBM is treated as "EFI Specific Purpose Memory" by bios. The kernel is built with DAX configured. HBM memory on SPR is then presented to the OS as two DAX "devices", one for each socket. These devices can then be targeted using the DAXCTL command to reconfigure the contained HBM memory into system memory available to the OS as additional NUMA nodes. The command puts all of this memory into "zone movable" and prevents it from being used by any kernel allocations. Each of the 2 64G blocks of HBM memory will be in the movable zone. The following is the command that must be executed:</span>
</p>
<p class="wiki-content">
  <strong>
    <span style="color: rgb(23,43,77);">daxctl reconfigure-device --mode=system-ram all</span>
  </strong>
</p>
<p class="wiki-content">
  <span style="color: rgb(23,43,77);">Depending on your Linux distribution, you may need to modify the above command. It is possible that your system has udev rules that may attempt to online system memory. If so, then the above daxctl command will be racing with the udev rule to online memory, and may cause fragmentation in the Linux buddy allocator. This can lead to less than optimal usage of HBM memory both by Linux and by the LWK partition. Proper behavior can be observed looking at /proc/buddyinfo after boot. If all of the memory for the HBM NUMA nodes does not show up in the last column of the table, then this race condition is likely occurring. To fix this, modify the daxctl command so that only the udev rule is on-lining the memory. Also be sure to specify the movable_node parameter in the kernel command line (described earlier), otherwise the memory on-lined by the udev rule will all be on zone_normal and not useable by the LWK.</span>
</p>
<p class="wiki-content">
  <span style="color: rgb(23,43,77);">
    <strong>daxctl reconfigure-device --mode=system-ram --no-online all</strong>
  </span>
</p>
<h2>
  <span style="color: rgb(23,43,77);"> </span>Run-Time LWK Partitioning using the lwkctl Utility</h2>
<p class="wiki-content">In mOS for HPC the resources, CPUs and memory, can be dynamically partitioned between Linux and the LWK. An LWK partition can be created using the user space command utility 'lwkctl' after the kernel boots up. This command line utility will offline the resources on Linux and hand them over (designates) to the LWK and vice versa. Once this partitioning is complete, further resource partitioning between LWK processes (reservation) is done using the mOS job launch utility <em>yod</em>. The <em>lwkctl </em>command requires root privileges in order to create or delete an LWK partition. Both LWK CPU and LWK memory specifications need to be provided while creating an LWK partition. The specification value of <em>auto</em> is supported for both the LWK CPU and the LWK memory specifications. When <em>auto</em> is used, mOS will generate a topology-aware specification suitable for most HPC application environments.  Deleting an LWK partition deletes both LWK CPU and LWK memory designations. The command can also be used to view the current LWK partition.</p>
<p class="wiki-content">
  <u>Quick Reference:</u>
</p>
<ul>
  <li>
    <p>Creating LWK partition:</p>
    <pre>sudo lwkctl -c 'lwkcpus=&lt;lwkcpu_spec&gt; lwkmem=&lt;lwkmem_spec&gt;'</pre>
    <p>
      <u>Example 1 - mOS determines the configuration:</u>
    </p>
  </li>
  <li>
    <strong>sudo lwkctl -c 'lwkcpus=auto lwkmem=auto'</strong>
    <p>
      <br/>
    </p>
    <p>
      <u>Example 2 - (for Intel(R) Xeon Phi(TM)):</u>
    </p>
    <p>
      <strong>sudo lwkctl -c 'lwkcpus=1.52-67,256-271:69.120-135,188-203:137.2-17,206-221:205.70-85,138-153:19.20-35,224-239:87.88-103,156-171:155.36-51,240-255:223.104-119,172-187 lwkmem=0:16G,1:16G,2:16G,3:16G,4:3968M,5:3968M,6:3968M,7:3968M'</strong>
    </p>
    <p>
      <em> <span style="color: rgb(255,0,0);">Notice that the entire specification needs to be enclosed within ' '</span>
      </em>
    </p>
  </li>
</ul>
<ul>
  <li>Deleting LWK partition:<pre>sudo lwkctl -d</pre>
  </li>
</ul>
<ul>
  <li>
    <p>See the existing LWK partition:</p>
    <p>To output in human readable format,</p>
    <pre>lwkctl -s</pre>
    <p>To output in raw format,</p>
    <pre>lwkctl -s -r</pre>
  </li>
</ul>
<p>The following table is a complete description of the lwkctl command options.</p>
<table class="relative-table wrapped" style="width: 86.5277%;">
  <colgroup>
    <col style="width: 23.6528%;"/>
    <col style="width: 76.3472%;"/>
  </colgroup>
  <tbody>
    <tr>
      <th scope="col">LWKCTL Option</th>
      <th scope="col">Description</th>
    </tr>
    <tr>
      <td>
        <p>--<strong>create</strong>, -<strong>c </strong>'&lt;<u>spec</u>&gt;'</p>
      </td>
      <td>
        <p>Creates a new LWK partition. If an LWK partition already exists then it will be deleted before creating the new partition. LWK CPU and memory specifications for the new partition are passed as arguments in the following format:</p>
        <p>'&lt;<u>spec</u>&gt;':</p>
        <p>'<strong>lwkcpus=</strong>&lt;<u>lwkcpu_spec</u>&gt;<strong> </strong>
          <strong>lwkmem=</strong>&lt;<u>lwkmem_spec</u>&gt;'</p>
        <p>Specifying  <strong>lwkcpus=auto</strong>  and <strong>lwkmem=auto</strong> will cause the system to automatically generate an LWK partition based on the available CPU and memory resources, using the system topology. The resulting LWK partition will work well for many HPC applications.  The <strong>lwkmem=auto:max</strong>  specification  will aggressively allocate all available memory to the LWK partition without regards to balancing memory designations across the numa domains.</p>
        <p>The syntax for the &lt;<u>lwkcpu_spec</u>&gt;: &lt;<u>utility cpu1</u>&gt;.&lt;<u>lwkcpu set1</u>&gt;:&lt;<u>utility cpu2</u>&gt;.&lt;<u>lwkcpu set2</u>&gt;...</p>
        <p>The syntax for the &lt;<u>lwkmem_spec</u>&gt;: &lt;<u>n1</u>&gt;:&lt;<u>size1</u>&gt;,&lt;<u>n2</u>&gt;:&lt;<u>size2</u>&gt;,...</p>
        <p>n1,n2,.. are NUMA node numbers. size1,size2,.. are sizes of the LWKMEM requests on corresponding NUMA node.  Based  on  available kernel movable memory and alignment the designated LWK memory will be less than or equal to the requested size. LWK memory requests are aligned on sparse memory section boundary which is in general set to 128MB. LWK memory is allocated  from  movable memory of Linux kernel(i.e. from ZONE_MOVABLE pages). In order to have movable memory on every node the kernel needs to be booted with the kernelcore argument to specify the total non-movable memory in the  system. </p>
      </td>
    </tr>
    <tr>
      <td>--<strong>delete</strong>, -<strong>d</strong>
      </td>
      <td>Deletes the existing LWK partition and releases corresponding resources to Linux. </td>
    </tr>
    <tr>
      <td>--<strong>show</strong>, -<strong>s</strong>
      </td>
      <td>Displays information of the existing LWK partition.</td>
    </tr>
    <tr>
      <td>--<strong>raw</strong>, -<strong>r</strong>
      </td>
      <td>Modifies the format of --<strong>show</strong>/-<strong>s </strong>option to display the unprocessed partition specification of LWK.</td>
    </tr>
    <tr>
      <td>--<strong>precise</strong>, -<strong>p </strong>&lt;<u>yn</u>&gt;</td>
      <td> Modifies  the behavior of --create/-c option. If --<strong>precise yes</strong> is specified and the requested memory designation cannot be completed or if the requested memory size for any NUMA domain is not on a 128M boundary, the attempt to  create  the  LWK  partition will  fail.   If --<strong>precise no</strong> is specified and the requested memory designation cannot be completed, the partition will be created using the available memory. If no option is specified, the default behavior is '--<strong>precise no</strong>'.</td>
    </tr>
    <tr>
      <td>--<strong>timeout</strong>, -<strong>t</strong>
      </td>
      <td>Specifies the timeout (in seconds) that lwkctl will wait for a serialization lock.  This lock prohibits multiple  invocations  of lwkctl  that alter the partition from running concurrently.  The default is 300 (five minutes).  If specified as zero, then lwkctl will block indefinitely waiting for the lock.</td>
    </tr>
    <tr>
      <td>--<strong>force</strong>, -<strong>f</strong>
      </td>
      <td>Force the deletion or creation of the partition even if there is a job running on the node.  Please note that  using  using  this option  could impact active jobs.  And if resources are currently being consumed by active jobs, this option will not necessarily guarantee that those resources are freed or that the partitioning will complete successfully.  Use with caution.</td>
    </tr>
    <tr>
      <td>--<strong>verbose</strong>, -<strong>v </strong>&lt;<u>number</u>&gt;</td>
      <td>Controls the verbosity of lwkctl.  Number is an integer between 0 and 4.</td>
    </tr>
    <tr>
      <td>--<strong>help</strong>, -<strong>h</strong>
      </td>
      <td>Prints a terse version of this documentation.</td>
    </tr>
  </tbody>
</table>
<h2>
  <span style="color: rgb(0,0,0);"> Boot-Time LWK Partitioning </span>
</h2>
<p class="wiki-content"> A default LWK partition can also be created during the kernel boot up by specifying the LWK resources needed on the kernel command line through kernel parameters 'lwkcpus=' and 'lwkmem='.</p>
<p class="wiki-content">lwkcpus=&lt;linux cpu1&gt;.&lt;lwkcpu set1&gt;:&lt;linux cpu2&gt;.&lt;lwkcpu set2&gt;...</p>
<p class="wiki-content">lwkmem=&lt;n1&gt;:&lt;size1&gt;,&lt;n2&gt;:&lt;size2&gt;,...</p>
<p class="wiki-content">
  <span style="color: rgb(0,0,0);">Where,</span> n1,n2,.. are NUMA node numbers. size1,size2,.. are sizes of the LWKMEM requests on corresponding NUMA node.</p>
<p class="wiki-content">Based on the system need, this default LWK partition can be deleted later after the boot-up and a new LWK partition can be created using the lwkctl command.</p>
<p class="wiki-content">The specification of <em>auto </em>is not a supported kernel command line value for the <em>lwkcpu </em>or othe <em>lwkmem </em>parameters.</p>
<p class="wiki-content">Tip: If you plan to use boot-time LWK partitioning, first use lwkctl to create the partition and display the resulting partition configuration. These values can then be used as a starting point for the boot time kernel parameters.</p>
<p class="wiki-content">
  <em>
    <span style="color: rgb(255,0,0);">
      <u>Note:</u> Linux interfaces to hotplug CPU and memory can not be used to further hotplug CPU and memory when an LWK partition is in place.  The LWK partition must be deleted to use those Linux interfaces.</span>
  </em>
</p>
<h2>Validate operational state</h2>
<p>In order to validate a successful installation, perform the following steps on the compute nodes where mOS for HPC is installed.</p>
<p>To test that <em>yod </em>is functional, launch a simple application using <em>yod</em>:</p>
<blockquote>
  <p>
    <span style="color: rgb(0,0,0);"> <strong>$ yod /bin/echo hello</strong> </span>
  </p>
  <p>
    <span style="color: rgb(0,0,0);"> <strong>hello</strong> </span>
  </p>
</blockquote>
<p>
  <br/>
</p>
<p>If LWK memory is active then you should be able to see some LWK entries in the process mapping of an LWK process:</p>
<p>
  <strong>jeattine@skl-10:~&gt;yod cat /proc/self/maps | grep LWK</strong>
  <br/>
  <strong>155555327000-15555532b000 rw-p 00000000 00:00 0                          [anon_private] [LWK]</strong>
  <br/>
  <strong>1555554c4000-1555554e6000 rw-p 00000000 00:00 0                          [anon_private] [LWK]</strong>
  <br/>
  <strong>15555553e000-155555540000 rw-p 00000000 00:00 0                          [anon_private] [LWK]</strong>
  <br/>
  <strong>555555607000-555555609000 rw-p 00000000 00:00 0                          [dbss] [LWK]</strong>
  <br/>
  <strong>555555800000-555555821000 rw-p 00000000 00:00 0                          [heap] [LWK]</strong>
</p>
<p>The above example runs the <em>cat</em> program as an mOS process, reserving LWK memory resources for it.</p>
<p>Alternatively, you can use the lwkctl utility to view the mOS version and LWK configuration.</p>
<h4>Intel(R) Xeon(R) Example:</h4>
<p>
  <strong>jeattine@skl-10:~&gt;lwkctl -s</strong>
  <br/>
  <strong>mOS version     : 1.0</strong>
  <br/>
  <strong>Linux     CPU(s): 0,24,48,72 [ 4 CPU(s) ]</strong>
  <br/>
  <strong>LWK       CPU(s): 1-23,25-47,49-71,73-95 [ 92 CPU(s) ]</strong>
  <br/>
  <strong>Utility   CPU(s): 0,24,48,72 [ 4 CPU(s) ]</strong>
  <br/>
  <strong>LWK/Linux GPU(s): [ 0 GPU(s) ]</strong>
  <br/>
  <strong>LWK   Memory(KB): 88080384 88080384 [ 2 NUMA nodes ]</strong>
</p>
<h4>Intel(R) Xeon Phi(TM) Example:</h4>
<p>
  <span style="color: rgb(0,0,0);">
    <strong>$ lwkctl -s</strong>
  </span>
  <br/>
  <span style="color: rgb(0,0,0);">
    <strong>mOS version : 1.0</strong>
  </span>
  <br/>
  <span style="color: rgb(0,0,0);">
    <strong>Linux CPU(s): 0-1,18-19,68-69,86-87,136-137,154-155,204-205,222-223 [ 16 CPU(s) ]</strong>
  </span>
  <br/>
  <span style="color: rgb(0,0,0);">
    <strong>LWK CPU(s): 2-17,20-67,70-85,88-135,138-153,156-203,206-221,224-271 [ 256 CPU(s) ]</strong>
  </span>
  <br/>
  <span style="color: rgb(0,0,0);">
    <strong>Utility CPU(s): 0-1,18-19,68-69,86-87,136-137,154-155,204-205,222-223 [ 16 CPU(s) ]</strong>
  </span>
  <br/>
  <span style="color: rgb(0,0,0);">
    <strong>LWK Memory(KB): 19922944 19922944 19922944 19922944 3145728 3145728 3145728 3145728 [ 8 NUMA nodes ]</strong>
  </span>
  <br/>
  <span style="color: rgb(0,0,0);">
    <strong>CPU specification was automatically generated.</strong>
  </span>
  <br/>
  <span style="color: rgb(0,0,0);">
    <strong>Memory specification was automatically generated.</strong>
  </span>
</p>
<p>Check the dmesg log for mOS entries (Intel(R) Xeon(R) example):</p>
<blockquote>
  <p>
    <strong>[ 2304.588958] mOS-mem: Initializing memory management. precise=no</strong>
    <br/>
    <strong>[ 2304.706098] mOS-mem: Node  0: Free range [0x0000000298000000-0x00000015b7ffffff] pfn [2719744-22773759] [20054016] pages</strong>
    <br/>
    <strong>[ 2304.716964] mOS-mem: Node  0: Offlining  [0x0000000298000000-0x00000015b7ffffff] pfn [2719744-22773759] [20054016] pages</strong>
    <br/>
    <strong>[ 2305.978386] mOS-mem: Node  0: Requested 78336 MB Allocated 78336 MB</strong>
    <br/>
    <strong>[ 2306.178184] mOS-mem: Node  1: Free range [0x0000001a40000000-0x0000002dafffffff] pfn [27525120-47906815] [20381696] pages</strong>
    <br/>
    <strong>[ 2306.189132] mOS-mem: Node  1: Offlining  [0x0000001a40000000-0x0000002dafffffff] pfn [27525120-47906815] [20381696] pages</strong>
    <br/>
    <strong>[ 2307.638936] mOS-mem: Node  1: Requested 79616 MB Allocated 79616 MB</strong>
    <br/>
    <strong>[ 2307.645205] mOS-mem: Requested 157952 MB Allocated 157952 MB</strong>
    <br/>
    <strong>[ 2307.650865] mOS: Configured LWK CPUs: 3-23,27-47,51-71,75-95</strong>
    <br/>
    <strong>[ 2307.656521] mOS: Configured Utility CPUs: 0,24,48,72</strong>
    <br/>
    <strong>[ 2307.661502] mOS: LWK CPU profile set to: normal</strong>
    <br/>
    <strong>[ 2307.666376] mOS-sched: set unbound workqueue cpumask to 0-2,24-26,48-50,72-74</strong>
    <br/>
    <strong>[ 2307.673507] mOS-sched: IDLE MWAIT enabled. Hints min/max=00000000/00000021. CPUID_MWAIT substates=00002020</strong>
    <br/>
    <strong>[ 2324.295122] mOS-mem: Clearing memory in parallel on NUMA domains[0-1]</strong>
    <br/>
    <strong>[ 2327.353908] mOS-mem: Clearing LWK memory[SUCCESS]</strong>
    <br/>
    <strong>[ 2327.358624] mOS: Kernel processing request: [lwkcpus=0.3-12,51-60:48.13-23,61-71:24.27-36,75-84:72.37-47,85-95 lwkmem=0:78336M,1:79616M precise=no] [SUCCESS]</strong>
  </p>
</blockquote>
<h2>Additional things to know </h2>
<p>When mOS is booted and managing resources, an obvious question is what common system tools tell you about the machine state. Here is some information.</p>
<table class="wrapped">
  <colgroup> <col/> <col/> </colgroup>
  <tbody>
    <tr>
      <th>Command / Tool</th>
      <th>Notes</th>
    </tr>
    <tr>
      <td>top, htop</td>
      <td>Behaves as expected showing CPU utilization, process placement across CPUs. The LWK CPUs may show updates less frequently than Linux CPUs.</td>
    </tr>
    <tr>
      <td>
        <p>/proc/meminfo</p>
        <p>free</p>
      </td>
      <td>
        <p>By default shows memory usage statistics on both Linux and LWK. Furthermore, the tool mosview can be used to see only LWK side usage or only Linux side usage.</p>
        <p>
          <br/>
        </p>
      </td>
    </tr>
    <tr>
      <td>dmesg</td>
      <td>mOS kernel will write information to the syslog, a good place to check for operational health</td>
    </tr>
    <tr>
      <td colspan="1">debugging and profiling tools</td>
      <td colspan="1">mOS maintains compatibility with Linux so that tools such as ptrace, strace, ftrace, and gdb continue to work as expected. In addition, Intel(R) Parallel Studio XE tools such as Intel(R) VTune(TM) Profilier and Intel(R) Advisor also work as designed. </td>
    </tr>
  </tbody>
</table>
<div class="page view">
  <p class="wiki-content">
    <br/>
  </p>
  <h2>Interrupt balancing</h2>
  <h3>LWKCPU awareness</h3>
  <p>Typically distribution of interrupts across CPUs is managed by a user space daemon called irqbalance. This daemon is typically launched at the time of bootup by systemd. mOS supports the usage of irqbalance daemon for interrupt balancing, any other similar tools may need further adaptations in the mOS tool lwkctl.</p>
  <p>In mOS the kernel tries to keep the interrupts on LWK CPUs minimal. If the balancer attempts to affinitize interrupts to LWK CPUs for interrupts not on the approved list, the request is denied by the mOS code and an informational message is printed to the console:</p>
  <p>
    <span style="color: rgb(0,0,0);">__irq_set_affinity(irq 333, mask 15) can not affinitize only to LWKCPUs ret -22</span>
  </p>
  <p>The approved devices allowed to have interrupts on the LWK CPUs are typically the high speed NICs and GPUs since these devices are directly contributing to application performance. </p>
</div>
<p class="page view" style="margin-left: 30.0px;">
  <br/>
</p>
<p class="page view">
  <br/>
</p>
