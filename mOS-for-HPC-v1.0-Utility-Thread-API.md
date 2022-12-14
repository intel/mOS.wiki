<h1 style="">Utility Thread Application Programmer's Interface</h1>
<p style="">The Utility Thread API (UTI API) has been developed by RIKEN Advanced Institute for Computational Science - Japan, Sandia National Laboratories, and Intel Corp. with feedback from Fujitsu and Argonne National Laboratory.</p>
<h2 style="">Why use this API?</h2>
<p style="">The UTI API allows run-times and applications to control the placement of the threads which are not the primary&nbsp;computational threads within the application.</p>
<p style="">The API:</p>
<ul style="">
<li>Keeps these extra threads from interfering with computational threads.</li>
<li>Allows grouping and placing of utility threads across the ranks within a node to maximize performance.</li>
<li>Does not require the caller to have detailed knowledge of the system topology or the scheduler. Allows the kernel to&nbsp;provide intelligent placement and scheduling behavior.</li>
<li>Does not require the caller to be aware of other potentially conflicting run-time or application thread placement actions. CPU selection is managed globally across the node by&nbsp;mOS.</li></ul>
<h2 style="">Utility Thread API Compiling and Linking</h2>
<ul style="">
<li>Header file /usr/include/uti.h contains the function and macro declarations.
<ul>
<li>#include &lt;uti.h&gt;</li></ul></li>
<li>Library /usr/lib/<a href="http://libmos.so">libmos.so</a> contains the mOS implementation of the UTI API.&nbsp;&nbsp;Link using the following:
<ul>
<li>&quot;-lmos'</li></ul></li></ul>
<h2 style="">Behaviors and Locations</h2>
<p style="">The&nbsp;programmer&nbsp;can provide behavior and location hints to the kernel. The kernel will then use its knowledge of the system topology and&nbsp;available scheduling facilities to intelligently place and run the utility thread.&nbsp; The scheduler can optimize scheduling actions for the utility thread for the following behaviors: CPU intensive, e.g., constant polling, high or low scheduling priority, processes that block or yield infrequently, or processes that expect to run on a dedicated CPU.&nbsp; The scheduler can also optimize placement considering:&nbsp; L1/L2/L3/NUMA-domain, specific Linux CPU, lightweight kernel CPU, or CPUs that handle fabric interrupts.</p>
<h2 style="">Specifying a location</h2>
<p style="">There are various ways of specifying a location:</p>
<ul style="">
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
<h2 style="">Location Key Example</h2>
<p style="">This example shows the required sequence of operations to place utility threads on Linux CPUs running under the same L2 cache.</p>
<ul style="">
<li>Run-time agrees on a unique key value to use across ranks within a node.</li>
<li>Each rank creates a utility thread and specifies:
<ul>
<li>The same location key value.</li>
<li>Request&nbsp;<em>Same L2</em></li>
<li>Request<span>&nbsp;</span><em>FWK</em><span>&nbsp;</span>CPU type</li></ul></li>
<li>When the first utility thread is created, mOS will pick an appropriate Linux CPU&nbsp;and L2&nbsp;cache.</li>
<li>All subsequent utility threads created&nbsp;with the same key will be&nbsp;placed on Linux CPUs and share the same L2 cache.</li>
<li>The mOS kernel will assign&nbsp;the utility threads balanced across the available CPUs that satisfy the location requested.&nbsp;</li></ul>
<h2 style="">UTI Attribute Object</h2>
<p style="">The UTI attribute object is an opaque object that contains the behavior and location information to be used by the kernel when a pthread is created. The definition of the fields&nbsp;within the object are OS specific and purposely hidden from the user interface.&nbsp;This object is treated similarly to the pthread_attr&nbsp;object within the pthread library. This object is passed&nbsp;to the uti_pthread_create() interface,&nbsp;along with the standard arguments passed to pthread_create(). The <a href="http://libmos.so">libmos.so</a> library contains the functions&nbsp;used to prepare&nbsp;the attribute object for use.&nbsp;</p>
<h3 style="">Initializing and Destroying the Attribute Object</h3>
<p style="">The following function is provided for initializing the attribute object before use:</p>
<ul style="">
<li>int uti_attr_init(uti_attr_t *attr);</li></ul>
<p style="">The following function is provided to destroy the attribute object:</p>
<ul style="">
<li>int uti_attr_destroy(uti_attr_t *attr);</li></ul>
<h3 style="">Setting behaviors</h3>
<p style="">This is the list of library functions used to set behaviors in the attribute object:</p>
<ul style="">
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
<h3 style="">Setting locations</h3>
<p style="">This is the list of library functions used to set location in the attribute object:</p>
<ul style="">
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
<h2 class="O2" style="">Determining results</h2>
<p class="O2" style="">The uti_pthread_create interface will return EINVAL if conflicting or invalid specifications are provided in the UTI attributes. For example, EINVAL will be returned if 'Same L2' and 'Different L2' are both requested. In these cases, no thread will be created.&nbsp;In other situations when there is no obvious conflict, the thread will be created, even if the requested location&nbsp;or behavior could not be satisfied. Location and behavior results can be determined using the&nbsp;interfaces listed below. The return values are 1=true, and 0=false. The&nbsp;setting of pthread attributes&nbsp;should be used with caution since, they will&nbsp;override the&nbsp;actions/results provided by the UTI attributes.</p>
<ul style="">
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
<p>int uti_result_exclusive_cpu(uti_attr_t *attr);</p></li>
<li class="O2">
<p>int uti_result_cpu_intensive(uti_attr_t *attr);</p></li>
<li class="O2">
<p>int uti_result_high_priority(uti_attr_t *attr);</p></li>
<li class="O2">
<p>int uti_result_low_priority(uti_attr_t *attr);</p></li>
<li class="O2">
<p>int uti_result_non_cooperative(uti_attr_t *attr);</p></li>
<li class="O2">
<p>int uti_result_location(uti_attr_t *attr);</p></li>
<li class="O2">
<p>int uti_result_behavior(uti_attr_t *attr);</p></li>
<li class="O2">
<p>int uti_result(uti_attr_t *attr);</p></li></ul>
<h2 class="O2" style="">Usage Example</h2>
<p class="O2" style="">Note: if your application could be&nbsp;running concurrently&nbsp;with another application using&nbsp;the&nbsp;UTI API, you may need to&nbsp;generate a location key that does not mistakenly match the key in the other application. This example simply uses a statically defined key value.&nbsp;</p>
<blockquote style="">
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
<p style="">Interactions between pthread_attr and uti_attr</p>
<p style="">Avoid the use of pthread_attr_setaffinity_np when specifying a location with the uti_attr object. The pthread_attr_setaffinity_np directive is prioritized over the uti_attr location requests. If valid CPUs are specified, this&nbsp;action may alter the placement directives requested by the UTI attributes object. If invalid CPUs are provided, this will result in the uti_pthread_create interface returning EINVAL with no utility thread created.</p>
<p style="">Avoid the use&nbsp;of pthread_attr_set_schedparam and pthread_attr_setschedpolicy when specifying a behavior within the uti_attr_object. These attributes are prioritized over the uti_attr behavior requests.&nbsp;Usage may alter the actions that would have been taken based on the uti_attributes behavior hints. A policy or param that is invalid for an mOS process will result in the uti_pthread_create interface returning EINVAL with no utility thread created.</p>