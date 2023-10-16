    

## Introduction

This document provides details on the implementation of DTrace on top of existing Linux kernel tracing facilities.  It is meant as a guideline for project planning, and provides (to the extent possible) the order of implementation of various components, features, and capabilities of DTrace on BPF.

The document is organized by high level features, providing more detailed implementation information for each of these features.  Generally, the implementation will follow this break-up of functionality, but it is certainly anticipated that some deviations will occur.  One concrete example would be the string datatype.  While the implementation of values of this datatype can be isolated to specific parts of the DTrace on Linux source code, support for this datatype is present in many different areas.  Therefore, the implementation of the string datatype can either be done by providing all functionality as a single deliverable, or it can be done by implementing parts of the string datatype support for features that are planned as a specific deliverable, thereby providing a partial string datatype implementation.  This document will be updated as these practical decisions about deliverables are made.

## User Visible Features
### Built-in variables

There are two approaches possible for implementing built-in variables.  We can either generate code directly from the compiler whenever a built-in variable is encountered (which makes it impossible to cache the values unless we make the generated code even more fancy), or we can implement a get_bvar() function to which the compiler will generate calls whenever a built-in variable value is needed.  That function could provide for caching of values.  The latter approach is currently preferred.
	
<table class="wrapped relative-table"><colgroup> <col style="width: 160.0px;" /> <col style="width: 117.0px;" /> <col style="width: 118.0px;" /> <col style="width: 449.0px;" /> <col style="width: 752.0px;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th>Comments</th></tr>
<tr>
<td>arg0 .. arg9</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.2</td>
<td>Raw probe argument</td>
<td>dctx.argv[0] .. dctx.argv[9]</td></tr>
<tr>
<td>args</td>
<td colspan="1"><br /></td>
<td>2.0.0-1.11<br /></td>
<td>Mapped (possibly translated) arguments</td>
<td><br /></td></tr>
<tr>
<td>caller</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
<td>Function in which the probe fired</td>
<td><br /></td></tr>
<tr>
<td>curcpu</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.2</td>
<td>CPU on which the probe fired</td>
<td>Use BPF helper: bpf_get_smp_processor_id()</td></tr>
<tr>
<td>curthread</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.2</td>
<td>Task in which the probe fired</td>
<td>Use BPF helper: bpf_get_current_task()</td></tr>
<tr>
<td>epid</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.2</td>
<td>Enabled probe ID</td>
<td>dctx-&gt;mst&rarr;epid (resolved at program load time)</td></tr>
<tr>
<td>errno</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
<td>Return code of the current system call. It will only have a non-zero value during the processing of the syscall return probe. In all other cases it is 0.</td>
<td>Ensure that the current probe is a syscall return probe, and retrieve the value as dctx-&gt;mst&rarr;argv[0]. Since it is (currently) difficult to determine which probe we're executing for, it might be easier to populate an errno field in dctx&rarr;mst from the prologue of a syscall return probe (in all other cases it needs to be 0), and just return that.<span style="color: rgb(255,0,0);"> <br /></span></td></tr>
<tr>
<td>execname</td>
<td></td>
<td>2.0.0-1.10</td>
<td>Executable name of the current task</td>
<td>Use curthread->comm</td></tr>
<tr>
<td>gid</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.2</td>
<td>Group ID of the current task</td>
<td>Use BPF helper: bpf_get_current_uid_gid()</td></tr>
<tr>
<td>id</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.3</td>
<td>Probe ID</td>
<td>dctx-&gt;mst&rarr;prid (resolved at program load time)</td></tr>
<tr>
<td>ipl</td>
<td colspan="1"><br /></td>
<td></td>
<td>Interrupt level</td>
<td>We need to be able to determine whether we are in an interrupt or not.</tr>
<tr>
<td>pid</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.2</td>
<td>Process ID of current task</td>
<td>Use BPF helper: bpf_get_current_pid_tgid()</td></tr>
<tr>
<td>ppid</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.3</td>
<td>Parent process ID of current task</td>
<td>BPF code to read task-&gt;real_parent&rarr;pid</td></tr>
<tr>
<td>probefunc</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
<td>Probe description: function name</td>
<td><span>The plan is to provide a BPF map that maps EPID to probe ID and probe description names<br /></span></td></tr>
<tr>
<td>probemod</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
<td><span>Probe description: module name</span></td>
<td><span>The plan is to provide a BPF map that maps EPID to probe ID and probe description names<br /></span></td></tr>
<tr>
<td>probename</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
<td><span>Probe description: probe name</span></td>
<td><span>The plan is to provide a BPF map that maps EPID to probe ID and probe description names<br /></span></td></tr>
<tr>
<td>
<p>probeprov</p></td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
<td><span>Probe description: provider name</span></td>
<td><span>The plan is to provide a BPF map that maps EPID to probe ID and probe description names<br /></span></td></tr>
<tr>
<td>stackdepth</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
<td><br /></td>
<td><br /></td></tr>
<tr>
<td>tid</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.2</td>
<td><br /></td>
<td><span>Use BPF helper: bpf_get_current_pid_tgid()</span></td></tr>
<tr>
<td colspan="1">timestamp</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.2</td>
<td colspan="1"><br /></td>
<td colspan="1">Use BPF helper: bpf_ktime_get_ns()</td></tr>
<tr>
<td colspan="1">ucaller</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
<td colspan="1">Userspace function calling function where probe fires</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">uid</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.2</td>
<td colspan="1"><br /></td>
<td colspan="1"><span>Use BPF helper: bpf_get_current_uid_gid()</span></td></tr>
<tr>
<td colspan="1">uregs</td>
<td colspan="1"><br /></td>
<td colspan="1">2.0.0-1.12 (from kernel 5.15 and later)<br />2.0.0-1.13 (earlier kernels)<br /></td>
<td colspan="1"><br /></td>
<td colspan="1">Newer kernels have bpf_task_pt_regs(). Older kernels would need to implement this explicitly for the architecture dtrace runs on.</td></tr>
<tr>
<td colspan="1">ustackdepth</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">vtimestamp</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">walltimestamp</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1,6</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr></tbody></table>



### DONE - Clause-local variables

<table class="relative-table wrapped" style="width: 100.0%;"><colgroup> <col style="width: 13.0017%;" /> <col style="width: 7.15532%;" /> <col style="width: 7.32984%;" /> <col style="width: 8.63874%;" /> <col style="width: 63.8743%;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th>Comments</th></tr>
<tr>
<td>
<p>Initial value</p></td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.0</td>
<td><br /></td>
<td>DTrace documentation specifies that the initial value of clause-local variables is unspecified. BPF enforces a strict store-before-load policy. In DTrace v2 clause-local variables are always initialized as 0.</td></tr>
<tr>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1">DESIGN CHANGE: No longer applicable.</td></tr>
<tr>
<td><strong>Allocate space</strong></td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td><br /></td>
<td><br /></td></tr>
<tr>
<td colspan="1">
<p>. (1) size &lt;= 8 bytes</p></td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.0</td>
<td colspan="1"><br /></td>
<td colspan="1">Clause-local variables of 8 bytes or less are allocated on the stack as a 64-bit (8 bytes) value.</td></tr>
<tr>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1">DESIGN CHANGE: Clause-local variables of any size are stored as a sequence of bytes in a BPF map value.</td></tr>
<tr>
<td colspan="1">
<p>. (2) size &gt; 8 bytes</p></td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1">Clause-local variables of more than 8 bytes are allocated as a sequence of bytes in the '<em>lvars'</em>&nbsp;BPF map value, each aligned at a 64-bit (8 byte) boundary.</td></tr>
<tr>
<td colspan="1">. Size-align data</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
<td colspan="1"><br /></td>
<td colspan="1"><span> <span style="color: rgb(255,0,0);"> <span style="color: rgb(0,0,0);">DESIGN CHANGE: Ensure that variable values are stored at their proper alignment rather than all aligned at 8-byte boundaries.</span> </span> </span></td></tr>
<tr>
<td><strong>Get value</strong></td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td><br /></td>
<td><br /></td></tr>
<tr>
<td colspan="1">. (1) by value</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.0</td>
<td colspan="1"><br /></td>
<td colspan="1">Only for values of 8 bytes or less.</td></tr>
<tr>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1">For values of any size.</td></tr>
<tr>
<td colspan="1">. (2) by reference</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<p>. . (a) size &lt;= 8</p></td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1">DESIGN CHANGE: Reference to the storage location of the clause-local variable in the 'lvars' BPF map value.</td></tr>
<tr>
<td colspan="1">. . (b) size &gt; 8</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1">Reference to the storage location of&nbsp;the clause-local variable in the' lvars' BPF map value.</td></tr>
<tr>
<td colspan="1"><strong>Set value</strong></td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">. (1) size &lt;= 8</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.0</td>
<td colspan="1"><br /></td>
<td colspan="1">Direct store to the stack location.</td></tr>
<tr>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1">DESIGN CHANGE: Direct store to the storage location of the clause-local -variable in the 'lvars' BPF<span>&nbsp;map value.</span></td></tr>
<tr>
<td colspan="1">. (2) size &gt; bytes</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1">memcpy() to the storage location of the clause-local -variable in the 'lvars' BPF<span>&nbsp;map value.</span></td></tr></tbody></table>

### DONE - Global variables

<table class="relative-table wrapped" style="width: 100.0%;"><colgroup> <col style="width: 12.8885%;" /> <col style="width: 7.31261%;" /> <col style="width: 7.76965%;" /> <col style="width: 16.0878%;" /> <col style="width: 55.9415%;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th>Comments</th></tr>
<tr>
<td>
<p>Initial value</p></td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.0</td>
<td><br /></td>
<td>DTrace documentation specifies that the initial value of clause-local variables is unspecified. BPF enforces a strict store-before-load policy. In DTrace v2 clause-local variables are always initialized as 0.</td></tr>
<tr>
<td><br /></td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td><br /></td>
<td>DESIGN CHANGE: No longer applicable.</td></tr>
<tr>
<td colspan="1"><strong>Allocate space</strong></td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<p>. (1) size &lt;= 8 bytes</p></td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.0</td>
<td colspan="1"><br /></td>
<td colspan="1">Clause-local variables of 8 bytes or less are allocated on the stack as a 64-bit (8 bytes) value.</td></tr>
<tr>
<td><br /></td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td><br /></td>
<td>DESIGN CHANGE: Clause-local variables of any size are stored as a sequence of bytes in a BPF map value.</td></tr>
<tr>
<td colspan="1">
<p>. (2) size &gt; 8 bytes</p></td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1">Clause-local variables of more than 8 bytes are allocated as a sequence of bytes in the 'g<em>vars'</em>&nbsp;BPF map value, each aligned at a 64-bit (8 byte) boundary.</td></tr>
<tr>
<td colspan="1">. Size-align data</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
<td colspan="1"><br /></td>
<td colspan="1"><span> <span style="color: rgb(255,0,0);"> <span style="color: rgb(0,0,0);">DESIGN CHANGE: Ensure that variable values are stored at their proper alignment rather than all aligned at 8-byte boundaries.</span> </span> </span></td></tr>
<tr>
<td colspan="1"><strong>Get value</strong></td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">. (1) by value</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.0</td>
<td colspan="1"><br /></td>
<td colspan="1">Only for values of 8 bytes or less.</td></tr>
<tr>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1">For values of any size.</td></tr>
<tr>
<td colspan="1">. (2) by reference</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<p>. . (a) size &lt;= 8</p></td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1">DESIGN CHANGE: Reference to the storage location of the clause-local variable in the 'gvars' BPF map value.</td></tr>
<tr>
<td colspan="1">. . (b) size &gt; 8</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1">Reference to the storage location of&nbsp;the clause-local variable in the' gvars' BPF map value.</td></tr>
<tr>
<td><strong>Set value</strong></td>
<td><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td><br /></td>
<td><br /></td></tr>
<tr>
<td>. (1) size &lt;= 8</td>
<td><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.0</td>
<td><br /></td>
<td>Direct store to the stack location.</td></tr>
<tr>
<td><br /></td>
<td><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td><br /></td>
<td>DESIGN CHANGE: Direct store to the storage location of the clause-local -variable in the 'gvars' BPF<span>&nbsp;map value.</span></td></tr>
<tr>
<td>. (2) size &gt; bytes</td>
<td><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td><br /></td>
<td>memcpy() to the storage location of the clause-local -variable in the 'gvars' BPF<span>&nbsp;map value.</span></td></tr>
<tr>
<td>Global associative arrays</td>
<td></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.10</td>
<td><br /></td>
<td></td></tr></tbody></table>


	
	
### DONE - Thread-local-storage variables


<table class="relative-table wrapped" style="width: 100.0%;"><colgroup> <col style="width: 12.6527%;" /> <col style="width: 7.4171%;" /> <col style="width: 7.24258%;" /> <col style="width: 17.0157%;" /> <col style="width: 55.6719%;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th>Comments</th></tr>
<tr>
<td colspan="1">Key calculation</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.9</td>
<td colspan="1"><br /></td>
<td colspan="1">This requires a formula that converts the tuple of key values into a unique index into the thread-local storage variable table.</td></tr>
<tr>
<td>
<p>Initial value</p></td>
<td colspan="1"></td>
<td>2.0.0-1.9</td>
<td><br /></td>
<td>Per DTrace documentation, the initial value is undefined.</td></tr>
<tr>
<td><strong>Allocate space</strong></td>
<td colspan="1"><br /></td>
<td><br /></td>
<td><br /></td>
<td><br /></td></tr>
<tr>
<td colspan="1">. (1) size &lt;= 8 bytes</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.9</td>
<td colspan="1"><br /></td>
<td colspan="1">DESIGN CHANGE: All sizes will be handled the same (see below).</td></tr>
<tr>
<td colspan="1">. (2) size &gt; 8 bytes</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.9</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td><strong>Get value</strong></td>
<td colspan="1"><br /></td>
<td><br /></td>
<td><br /></td>
<td><br /></td></tr>
<tr>
<td colspan="1">. (1) by value</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.9</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">. (2) by reference</td>
<td colspan="1"><br /></td>
<td colspan="1">2.0.0-1.9</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<p>. . (a) size &lt;= 8</p></td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.9</td>
<td colspan="1"><br /></td>
<td colspan="1">DESIGN CHANGE: All sizes will be handled the same (see below).</td></tr>
<tr>
<td colspan="1">. . (b) size &gt; 8</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.9</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1"><strong>Set value</strong></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">. (1) size &lt;= 8</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.9</td>
<td colspan="1"><br /></td>
<td colspan="1">DESIGN CHANGE: All sizes will be handled the same (see below).</td></tr>
<tr>
<td colspan="1">. (2) size &gt; bytes</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.9</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">TLS  associative arrays</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.10</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr></tbody></table>


	
### DONE - Strings:


<table class="relative-table wrapped" style="width: 99.5629%;">
  <colgroup> <col style="width: 13.619%;"/> <col style="width: 7.90724%;"/> <col style="width: 6.24451%;"/> <col style="width: 58.2546%;"/> <col style="width: 13.9746%;"/> </colgroup>
  <tbody>
    <tr>
      <th>Name</th>
      <th colspan="1">Target Release</th>
      <th>In Release</th>
      <th>Description</th>
      <th>Comments</th>
    </tr>
    <tr>
      <td>Consolidated string table</td>
      <td colspan="1">
        <br/>
      </td>
      <td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
      <td>While every DIFO (compiled clause) has its own string table, a global one is necessary to avoid duplicating string constants between BPF programs.</td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <td colspan="1">Add probe description components to string table</td>
      <td colspan="1">
        <br/>
      </td>
      <td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
      <td colspan="1">Support for probeprov, probemod, probefun, and probename requires those strings (for all enabled probes) to be added to the string table.</td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
    <tr>
      <td colspan="1">Create 'probes' BPF map</td>
      <td colspan="1">
        <br/>
      </td>
      <td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
      <td colspan="1">The mapping from probe ID to probeprov, probemod, probefun, and probename is to be stored in a BPF map so clauses can retrieve the correct values.</td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
    <tr>
      <td colspan="1">String length handling</td>
      <td colspan="1">
        <br/>
      </td>
      <td class="highlight-#e6fcff" colspan="1" data-highlight-colour="#e6fcff" title="Background color : Light teal 35%">2.0.0-1.6</td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
    <tr>
      <td colspan="1">(1) Variable-length prefix</td>
      <td colspan="1">
        <br/>
      </td>
      <td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
      <td colspan="1">String length are stored as variable-length integers ahead of the actual string data bytes.</td>
      <td colspan="1">
        <span style="color: rgb(255,0,0);"></span>
      </td>
    </tr>
    <tr>
      <td colspan="1">(2) Fixed length prefix</td>
      <td colspan="1">
        <br/>
      </td>
      <td class="highlight-#e3fcef" colspan="1" data-highlight-colour="#e3fcef" title="Background color : Light green 35%">2.0.0-1.7</td>
      <td colspan="1">DESIGN CHANGE: Using variable-length integers to store the string length as prefix to the actual string data bytes has been replaced with a fixed 2-byte length prefix to work around BPF verifier complexity issues.</td>
      <td colspan="1">
        <span style="color: rgb(255,0,0);"></span>
      </td>
    </tr>
    <tr>
      <td colspan="1">(3) No length prefix</td>
      <td></td>
      <td>2.0.0-1.10</td>
      <td colspan="1">DESIGN CHANGE: Use bpf_probe_read_str() to determine string length (copying into unused memory at the end of the string constant table).  This allows us to remove the string length prefix altogether.</td>
      <td colspan="1">
        <span style="color: rgb(255,0,0);"></span>
      </td>
    </tr>
    <tr>
      <td colspan="1">(3) No length prefix</td>
      <td></td>
      <td>2.0.0-1.10</td>
      <td colspan="1">DESIGN CHANGE: Use bpf_probe_read_str() to determine string length (copying into unused memory at the end of the string constant table).  This allows us to remove the string length prefix altogether.</td>
      <td colspan="1">
        <span style="color: rgb(255,0,0);"></span>
      </td>
    </tr>
    <tr>
      <td colspan="1">NULL strings support</td>
      <td></td>
      <td>2.0.0-1.13</td>
      <td colspan="1">DTrace strings are fixed size char arrays.  NULL (which can be assigned to a string variable) needs a representation and encoding/decoding upon store/load.</td>
      <td colspan="1">
        <span style="color: rgb(255,0,0);"></span>
      </td>
    </tr>
    <tr>
      <td colspan="1">NULL pointer support</td>
      <td></td>
      <td>2.0.0-1.13</td>
      <td colspan="1">NULL pointers for DTrace strings (see above) and kernel strings need to be supported correctly in all operations.  Where necessary, appropriate faults are to be reported.</td>
      <td colspan="1">
        <span style="color: rgb(255,0,0);"></span>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <strong>String constants</strong>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
    <tr>
      <td colspan="1">Inline constants</td>
      <td colspan="1">
        <br/>
      </td>
      <td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
      <td colspan="1">Support for string constant explicitly included in source code (i.e. "...")</td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
    <tr>
      <td colspan="1">Dynamic ref'd</td>
      <td colspan="1">
        <br/>
      </td>
      <td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
      <td colspan="1">Support for dynamically referenced string constants (e.g. probename)</td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <strong>Dynamic strings</strong>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
    <tr>
      <td colspan="1">Kernel strings</td>
      <td></td>
      <td colspan="1">
        2.0.0-1.11<br/>
      </td>
      <td colspan="1">Support to retrieve (load) strings from kernel addresses (depends on temporary strings)</td>
      <td colspan="1">
        <span style="color: rgb(255,0,0);"></span>
      </td>
    </tr>
    <tr>
      <td colspan="1">Userspace strings</td>
      <td></td>
      <td colspan="1">
       2.0.0-1.11<br/>
      </td>
      <td colspan="1">Support to retrieve (load) strings from userspace addresses (depends on temporary strings)</td>
      <td colspan="1">
        <span style="color: rgb(255,0,0);"></span>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <p>
          <strong>Functions</strong>
        </p>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
    <tr>
      <td colspan="1">index()</td>
      <td colspan="1">
        <br/>
      </td>
      <td class="highlight-#e3fcef" colspan="1" data-highlight-colour="#e3fcef" title="Background color : Light green 35%">2.0.0-1.8</td>
      <td colspan="1">Same as strstr() blocked by nested loops not accepted by BPF verifier (hard limit on # of instructions)</td>
      <td colspan="1">
        <p>
          <span style="color: rgb(255,0,0);"></span>
        </p>
      </td>
    </tr>
    <tr>
      <td colspan="1">rindex()</td>
      <td colspan="1">
        <br/>
      </td>
      <td class="highlight-#e3fcef" colspan="1" data-highlight-colour="#e3fcef" title="Background color : Light green 35%">2.0.0-1.8</td>
      <td colspan="1">Same as strstr() blocked by nested loops not accepted by BPF verifier (hard limit on # of instructions)</td>
      <td colspan="1">
        <span style="color: rgb(255,0,0);"></span>
      </td>
    </tr>
    <tr>
      <td colspan="1">strchr()</td>
      <td colspan="1">
        <br/>
      </td>
      <td class="highlight-#e3fcef" colspan="1" data-highlight-colour="#e3fcef" title="Background color : Light green 35%">2.0.0-1.8</td>
      <td colspan="1">limited functionality , needs tricks in code generation</td>
      <td colspan="1">
        <span style="color: rgb(255,0,0);"></span>
      </td>
    </tr>
    <tr>
      <td colspan="1">strjoin()</td>
      <td colspan="1">
        <br/>
      </td>
      <td class="highlight-#e3fcef" colspan="1" data-highlight-colour="#e3fcef" title="Background color : Light green 35%">2.0.0-1.7</td>
      <td colspan="1">Store sum of lengths, memcpy() 1st string (omit NUL), and memcpy() 2nd string (incl. NUL)</td>
      <td colspan="1">
        <span style="color: rgb(255,0,0);"></span>
      </td>
    </tr>
    <tr>
      <td colspan="1">strlen()</td>
      <td></td>
      <td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6 2.0.0-1.10</td>
      <td colspan="1">
        <p>2.0.0-1.6: Use dt_vint2int()</p>
        <p>2.0.0-1.10: Use bpf_probe_read_str()</p>
      </td>
      <td colspan="1">
        <span style="color: rgb(255,0,0);"></span>
      </td>
    </tr>
    <tr>
      <td colspan="1">strrchr()</td>
      <td colspan="1">
        <br/>
      </td>
      <td class="highlight-#e3fcef" colspan="1" data-highlight-colour="#e3fcef" title="Background color : Light green 35%">2.0.0-1.8</td>
      <td colspan="1">limited functionality , needs tricks in code generation</td>
      <td colspan="1">
        <span style="color: rgb(255,0,0);"></span>
      </td>
    </tr>
    <tr>
      <td colspan="1">strstr()</td>
      <td colspan="1">
        <br/>
      </td>
      <td class="highlight-#e3fcef" colspan="1" data-highlight-colour="#e3fcef" title="Background color : Light green 35%">2.0.0-1.8</td>
      <td colspan="1">Same as strstr() blocked by nested loops not accepted by BPF verifier (hard limit on # of instructions)</td>
      <td colspan="1">
        <span style="color: rgb(255,0,0);"></span>
      </td>
    </tr>
    <tr>
      <td colspan="1">strtok()</td>
      <td colspan="1">
        <br/>
      </td>
      <td class="highlight-#e3fcef" colspan="1" data-highlight-colour="#e3fcef" title="Background color : Light green 35%">2.0.0-1.9</td>
      <td colspan="1">special version of strstr, same issues w/ verifier</td>
      <td colspan="1">
        <span style="color: rgb(255,0,0);"></span>
      </td>
    </tr>
    <tr>
      <td colspan="1">substr()</td>
      <td colspan="1">
        <br/>
      </td>
      <td class="highlight-#e3fcef" colspan="1" data-highlight-colour="#e3fcef" title="Background color : Light green 35%">2.0.0-1.7</td>
      <td colspan="1">Store length of slice, memcpy() slice, and append NUL</td>
      <td colspan="1">
        <span style="color: rgb(255,0,0);"></span>
      </td>
    </tr>
  </tbody>
</table>



</p><p>Due to limitations in the BPF implementation and the strict validation rules of the BPF verifier, string handling requires custom BPF functions.  DTrace is designed around a concept of fixed length string space which makes the implementation easier but it also wastes a lot of space.  In addition, it would be very expensive to have to perform a strlen() operation as part of string manipulation operations.

</p><p>Prior to version 2.0.0-1.7, strings were stored as a variable-length integer encoding its length, followed by a 0-terminated sequence of data bytes.  This provided a compact format that eliminates the need to recalculate the length of the string.

</p><p>As of version 2.0.0-1.7, string lengths are stored as a fixed length (2-byte) prefix, followed by a 0-terminated sequence of data bytes.  This change was found to be necessary because the BPF verifier had trouble coping with the variable length prefix, causing it to re-evaluate portions of code many more times than necessary.  This caused the BPF verification process to reach the limit of 1 million evaluated instructions rather quickly.

</p><p>As of version 2.0.0-1.10, strings will no longer have their length stored as a prefix to the character data.  While the prefix was useful for more optimized operation, the need to limit it to 2 bytes imposed a limitation on strings in DTrace that is not part of the design.  In addition, it poses a complication once support is added for reading strings from kernel and userspace memory, because those strings will not have a length prefix.  The new design uses the bpf_probe_read_str() BPF helper to copy the source string into unused memory at the end of the string constant table.  The BPF helper copies bytes up to the first occurrence of a NUL character, or up to a given number of bytes, whichever is less.  Since bpf_probe_read_str() returns the number of bytes copied, including the NUL byte, the source string size is determined as the return value of the BPF helper minus 1.

### DONE - Associative arrays

The implementation of associative arrays in DTrace based on BPF can learn a lot from the legacy implementation.  The limiting conditions are near identical.  We must work with a limited storage pool that is set side ahead of time, and we need to be able to support dynamic allocation and deallocation without sleeping.  Static analysis of the D code being compiled allows us to determine the maximum element size.  The legacy implementation limits allocations for associative array elements to the calculated maximum element size so that all allocations are of the same size.

The main challenge for DTrace based on BPF is the implementation of tuples as index value for associative arrays.  Functionality must be implemented to convert a tuple into a semi-unique numeric value that can be used to index a BPF hashmap.  This means we need to implement a hash function that takes a tuple and calculates a numeric id based on the component values of the tuple.  An associative array can contain elements with index tuples of varying size.
<table class="relative-table wrapped" style="width: 100.0%;"><colgroup> <col style="width: 11.8296%;" /> <col style="width: 8.30652%;" /> <col style="width: 7.85626%;" /> <col style="width: 58.1019%;" /> <col style="width: 13.9058%;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th>Comments</th></tr>
<tr>
<td>Generic dynamic variable support</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.10</td>
<td>Dynamic variables were implemented for TLS variables.  This can be made more generic so it can be used for associative array element storage as well.  This is consistent with the legacy implementation.</td>
<td><br /></td></tr>
<tr>
<td>Tuple-to-id mapping</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.10</td>
<td>Use a BPF hash map (tuples) that uses the concatenation of the tuples elements as a key, and stores the address of the map value as the associated value.  This guarantees that the tuple is associated with a unique numeric value.  This will be used as key into the dynamic variable storage map.</td>
<td><br /></td></tr></tbody></table>


<table class="wrapped"><colgroup> <col /> </colgroup>
<tbody>
<tr>
<th class="highlight-green" data-highlight-colour="green" title="Background colour : Green"><strong title="">Done 2.0.0-1.10</strong></th></tr></tbody></table>

### DONE - Aggregations

<table class="relative-table wrapped" style="width: 100.0%;"><colgroup> <col style="width: 11.8296%;" /> <col style="width: 8.30652%;" /> <col style="width: 7.85626%;" /> <col style="width: 58.1019%;" /> <col style="width: 13.9058%;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th>Comments</th></tr>
<tr>
<td>
<p>Implement aggregations as variabes</p></td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.4</td>
<td>Aggregations were implemented as a special kind of action. In the new design, they are a special kind of variables. This requires compiler and disassembler changes.</td>
<td><br /></td></tr>
<tr>
<td>Allocate space</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.4</td>
<td><span>Aggregations are allocated as one or more 8-byte chunks (each storing a uint64_t) in the </span> <em>aggs</em> <span> BPF per-CPU map value.</span></td>
<td><br /></td></tr>
<tr>
<td colspan="1">Data update mechanism</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.4</td>
<td colspan="1">Aggregation data is to be updated on a per-CPU basis (i.e. the CPU a probe executes on) in a lock-free, wait-free manner.&nbsp; We use a latch sequence protected data-pair approach.</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Consumer processing</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.4</td>
<td colspan="1">Processing aggregation data requires retrieving the agg BPF map and aggregating the data across the active CPUs.</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1"><strong>Functions</strong></td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.4</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">. avg()</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.4</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">. count()</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.4</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">. llquantize()</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green"><span title="">2.0.0-1.4</span></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">. lquantize()</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green"><span title="">2.0.0-1.4</span></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">. max()</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green"><span title="">2.0.0-1.4</span></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">. min()</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green"><span title="">2.0.0-1.4</span></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">. quantize()</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green"><span title="">2.0.0-1.4</span></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">. stddev()</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green"><span title="">2.0.0-1.4</span></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">. sum()</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green"><span title="">2.0.0-1.4</span></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td>Implement tuple indexed aggregations</td>
<td colspan="1"></td>
<td>2.0.0-1.11<br /></td>
<td>turn tuple into unique ID and then use that to index</td>
<td></td></tr></tbody></table>


<br>Aggregations used to be implemented with their own specific per-cpu output buffer (alongside the regular per-cpu trace data output buffer).  Space was allocated in the per-cpu buffer for the different aggregation data items (one or more uint64_t values), and the execution of aggregation actions caused these values to be updated.  When the consumer retrieved the aggregation buffer for a specific cpu, a buffer swap would take place to ensure that further probe firing would record aggregation data in a cleared buffer while the consumer processed the data in the now inactive buffer.

<br>In the BPF-based design, aggregations are stored in the singleton map value of a per-CPU BPF map (index 0).  The map value will be allocated with enough space to hold all aggregations that are in use.  Aggregation actions will update the values allocated to the aggregation they operate on.  When the consumer is ready to process aggregation data, it will perform a bpf_map_lookup_elem() to retrieve the data for all CPUs at once.

<br>There is a potential complexity: the legacy implementation for DTrace could ensure that the buffer swap did not happen in the midst of probe processing on that specific CPU.  The new design needs to guard against processing incomplete data (e.g. for aggregation functions that use 2 data items, one has been updated while the other has not).


### DONE - Speculations

<table class="relative-table wrapped" style="width: 100.0%;"><colgroup> <col style="width: 13.7209%;" /> <col style="width: 7.67418%;" /> <col style="width: 7.31425%;" /> <col style="width: 48.1185%;" /> <col style="width: 23.1721%;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th colspan="1">Comments</th></tr>
<tr>
<td>Speculation buffer management</td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%"></td>
<td>2.0.0-1.8</td>
<td>New functionality for userspace.</td>
<td colspan="1"><span style="color: rgb(255,0,0);"></span></td></tr>
<tr>
<td>Speculation ID implementation</td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%"></td>
<td>2.0.0-1.8</td>
<td><br /></td>
<td colspan="1"><span style="color: rgb(255,0,0);"></span></td></tr>
<tr>
<td><strong>Speculation actions</strong></td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%"><br /></td>
<td><br /></td>
<td><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">. commit()</td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%"></td>
<td colspan="1">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1">Action <span style="color: rgb(255,0,0);"></span></td></tr>
<tr>
<td colspan="1">. discard()</td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%"></td>
<td colspan="1">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1">Action <span style="color: rgb(255,0,0);"></span></td></tr>
<tr>
<td colspan="1">. speculate()</td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%"></td>
<td colspan="1">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1">Action <span style="color: rgb(255,0,0);"></span></td></tr>
<tr>
<td colspan="1">. speculation()</td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%"></td>
<td colspan="1">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1">Subroutine <span style="color: rgb(255,0,0);"></span></td></tr></tbody></table>

<br>Speculative tracing in the legacy implementation used kernel-side buffers tracing data, and it would copy the tracing data to the main output buffer upon commit (or discard the buffer).  This model is difficult to implement without kernel modifications because of how much work is require at the kernel level.

<br>A new implementation will be used for speculative tracing where the handling of speculations is managed at the userspace level instead.  When a speculation is started, a unique tag ID will be generated and all tracing data that is generated from that point forward will be tagged with this ID.  As userspace processes the output buffer, it will append any tagged data to its respective speculation buffer.  When a commit() is encountered, the stored data will be processed as part of the main tracing data stream.  If a discard() is encountered, the stored data is dropped.

### Actions

<table class="wrapped relative-table" style="width: 100.0%;"><colgroup> <col style="width: 13.7112%;" /> <col style="width: 7.58684%;" /> <col style="width: 7.40402%;" /> <col style="width: 48.1718%;" /> <col style="width: 23.1261%;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th colspan="1">Comments</th></tr>
<tr>
<td>breakpoint()</td>
<td colspan="1"><br /></td>
<td><br /></td>
<td><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td>chill(int)</td>
<td colspan="1"><br /></td>
<td><br /></td>
<td><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td>clear(@)</td>
<td colspan="1"><br /></td>
<td>2.0.0-1.12</td>
<td><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td>commit(int)</td>
<td colspan="1"><br /></td>
<td><br />2.0.0-1.8</td>
<td><br /></td>
<td colspan="1">See Speculations.</td></tr>
<tr>
<td>denormalize(@)</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td>discard(int)</td>
<td colspan="1"><br /></td>
<td>
2.0.0-1.8</td>
<td><br /></td>
<td colspan="1">See Speculations.</td></tr>
<tr>
<td>exit(int)</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.0</td>
<td><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td>freopen(@, ...)</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.3</td>
<td><span>Variant of the printf() action.</span></td>
<td colspan="1"><br /></td></tr>
<tr>
<td>ftruncate()</td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%"></td>
<td>2.0.0-1.9</td>
<td></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">func(uintptr_t)</td>
<td colspan="1"><br /></td>
<td colspan="1">2.0.0-1.6</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td>jstack([uint32_t], [uint32_t])</td>
<td colspan="1"><br /></td>
<td><br /></td>
<td><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">mod(uintptr_t)</td>
<td colspan="1"><br /></td>
<td colspan="1">2.0.0-1.6</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td>normalize(@, [uint64])</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td><br /></td>
<td colspan="1"><span style="color: rgb(255,0,0);"></span></td></tr>
<tr>
<td>panic()</td>
<td colspan="1"><br /></td>
<td><br /></td>
<td><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td>pcap(void*, int)</td>
<td colspan="1"><br /></td>
<td><br /></td>
<td>It is unclear how we can do this without kernel support, unless BPF already provides access to this data.</td>
<td colspan="1"><br /></td></tr>
<tr>
<td>printa(@, ...)</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.4</td>
<td><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td>printf(string, ...)</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.2</td>
<td><br /></td>
<td colspan="1"></td></tr>
<tr>
<td>raise(int)</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.2</td>
<td>Send a signal to the running task. Use BPF helper: bpf_send_signal()</td>
<td colspan="1"><br /></td></tr>
<tr>
<td>setopt(const char *, [const char *])</td>
<td colspan="1"><br /></td>
<td>2.0.0-1.11<br /></td>
<td><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td>speculate(int)</td>
<td colspan="1"><br /></td>
<td><br />2.0.0-1.8</td>
<td><br /></td>
<td colspan="1">See Speculations.</td></tr>
<tr>
<td>stack([uint32_t])</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
<td><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">stop()</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">sym(uintptr_t)</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">system(@, ...)</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.3</td>
<td colspan="1"><span>Variant of the printf() action.</span></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">trace(@)</td>
<td colspan="1"></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">
<p>2.0.0-1.0</p>
<p>2.0.0-1.2</p>
<p>2.0.0-1.6</p>
<p>2.0.0-1.10</p></td>
<td colspan="1">
<p>2.0.0-1.0: Raw numeric values as signed 64-bit integers</p>
<p>2.0.0-1.2: <a href="https://bug.oraclecorp.com/pls/bug/webbug_print.showbug?c_rptno=31407534">[Orabug: 31407534]</a> Enhancement of DTrace v1 behaviour by providing consistent output based on sign and bit-width of the value.</p>
<p>2.0.0-1.6 Adding support for string.</p>
<p>2.0.0-1.10 Adding support for arrays, struct, union.</p></td>
<td colspan="1">Numeric values only.</td></tr>
<tr>
<td colspan="1">tracemem(@, size_t, [size_t])</td>
<td colspan="1"><br /></td>
<td colspan="1">2.0.0-1.12<br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">trunc(@, [uint64_t])</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">uaddr(uintptr_t)</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">ufunc(uintptr_t)</td>
<td colspan="1"><br /></td>
<td colspan="1">2.0.0-1.6</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">umod(uintptr_t)</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">ustack([uint32_t]. [uint32_t]))</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">usym(uintptr_t)</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr></tbody></table>

	
	
### Subroutines

<table class="relative-table wrapped" style="width: 100.0%;"><colgroup> <col style="width: 16.3646%;" /> <col style="width: 8.30934%;" /> <col style="width: 6.77366%;" /> <col style="width: 47.0528%;" /> <col style="width: 21.4995%;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th>Target Release</th>
<th colspan="1">In Release</th>
<th colspan="1">Description</th>
<th>Comments</th></tr>
<tr>
<td>alloca</td>
<td></td>
<td colspan="1">2.0.0-1.10</td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>basename</td>
<td><br /></td>
<td colspan="1">2.0.0-1.9</td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>bcopy</td>
<td></td>
<td colspan="1">2.0.0-1.10</td>
<td colspan="1">See BPF function memcpy(). Depends on alloca(), which depends on dynamic memory management</td>
<td><span style="color: rgb(255,0,0);"></span></td></tr>
<tr>
<td>cleanpath</td>
<td></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>copyin</td>
<td></td>
<td colspan="1">2.0.0-1.11<br /></td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>copyinstr</td>
<td></td>
<td colspan="1">2.0.0-1.11<br /></td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>copyinto</td>
<td></td>
<td colspan="1">2.0.0-1.11<br /></td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<td>copyout</td>
<td></td>
<td colspan="1">2.0.0-1.12<br /></td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>copyoutstr</td>
<td></td>
<td colspan="1">2.0.0-1.12<br /></td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>d_path</td>
<td><br /></td>
<td colspan="1"><br /></td>
<td colspan="1">Added for Linux - we need to investigate if it is still needed.</td>
<td>Linux 5.9 adds a BPF d_path helper.  See 6e22ab9da793 "bpf: Add d_path helper"

Note the limitations imposed by that d_path helper. (needs to run w/o locking, so the cases have been limited to few)</td></tr>
<tr>
<td>dirname</td>
<td><br /></td>
<td colspan="1">2.0.0-1.9</td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>getmajor</td>
<td><br /></td>
<td colspan="1">2.0.0-1.10</td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>getminor</td>
<td><br /></td>
<td colspan="1">2.0.0-1.10</td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>htonl</td>
<td class="highlight-#deebff" data-highlight-colour="#deebff" title="Background color : Light blue 35%"></td>
<td colspan="1">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>htonll</td>
<td class="highlight-#deebff" data-highlight-colour="#deebff" title="Background color : Light blue 35%"></td>
<td colspan="1">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>htons</td>
<td class="highlight-#deebff" data-highlight-colour="#deebff" title="Background color : Light blue 35%"></td>
<td colspan="1">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>index</td>
<td class="highlight-#deebff" data-highlight-colour="#deebff" title="Background color : Light blue 35%"></td>
<td colspan="1">2.0.0-1.8</td>
<td colspan="1">See #Strings</td>
<td><br /></td></tr>
<tr>
<td>inet_ntoa</td>
<td><br /></td>
<td colspan="1">2.0.0-1.10</td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>inet_ntoa6</td>
<td><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>inet_ntop</td>
<td><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>lltostr</td>
<td><br /></td>
<td colspan="1">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td colspan="1">
msgdsize</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1">Specific to Solaris - won't get implemented.</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
msgsize</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1">Specific to Solaris - won't get implemented.</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
mutex_owned</td>
<td colspan="1"><br /></td>
<td colspan="1">2.0.0-1.10</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
mutex_owner</td>
<td colspan="1"><br /></td>
<td colspan="1">2.0.0-1.10</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
mutex_type_adaptive</td>
<td colspan="1"><br /></td>
<td colspan="1">2.0.0-1.10</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
mutex_type_spin</td>
<td colspan="1"><br /></td>
<td colspan="1">2.0.0-1.10</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
ntohl</td>
<td></td>
<td colspan="1">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
ntohll</td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%"></td>
<td colspan="1">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
ntohs</td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%"></td>
<td colspan="1">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
progenyof</td>
<td colspan="1"><br /></td>
<td colspan="1">2.0.0-1.10</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
rand</td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%"></td>
<td colspan="1">2.0.0-1.9</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
rindex</td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%"></td>
<td colspan="1">2.0.0-1.8</td>
<td colspan="1">See #Strings</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
rw_iswriter</td>
<td colspan="1"><br /></td>
<td colspan="1">2.0.0-1.10</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
rw_read_held</td>
<td colspan="1"><br /></td>
<td colspan="1">2.0.0-1.10</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
rw_write_held</td>
<td colspan="1"><br /></td>
<td colspan="1">2.0.0-1.10</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
speculation</td>
<td colspan="1"><br /></td>
<td colspan="1">2.0.0-1.8</td>
<td colspan="1"><span>See Speculations<span>.</span></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
strchr</td>
<td class="highlight-blue" colspan="1" data-highlight-colour="blue" title="Background colour : Blue"></td>
<td colspan="1">2.0.0-1.8</td>
<td colspan="1">See #Strings</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">strjoin
</td>
<td colspan="1"></td>
<td class="highlight-#e3fcef" colspan="1" data-highlight-colour="#e3fcef" title="Background color : Light green 35%">2.0.0-1.7</td>
<td colspan="1">See #Strings</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
strlen</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
<td colspan="1">See #Strings</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
strrchr</td>
<td class="highlight-blue" colspan="1" data-highlight-colour="blue" title="Background colour : Blue"></td>
<td colspan="1">2.0.0-1.8</td>
<td colspan="1">See #Strings</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
strstr</td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%"></td>
<td colspan="1">2.0.0-1.8</td>
<td colspan="1">See #Strings</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
strtok</td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%"></td>
<td colspan="1">2.0.0-1.9</td>
<td colspan="1">See #Strings</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
substr</td>
<td colspan="1"><br /></td>
<td class="highlight-#e3fcef" colspan="1" data-highlight-colour="#e3fcef" title="Background color : Light green 35%">2.0.0-1.7</td>
<td colspan="1">See #Strings</td>
<td colspan="1"><br /></td></tr></tbody></table>



## DONE - Stack Traces

They are working as well as in V1. We use the kernel backtrace capability (BPF helper function).

<table class="wrapped"><colgroup> <col /> </colgroup>
<tbody>
<tr>
<th class="highlight-green" data-highlight-colour="green" title="Background colour : Green"><strong title="">DONE (2.0.0-1.6)</strong></th></tr></tbody></table>

## DONE - Management of Scratch Space

<table class="relative-table wrapped" style="width: 100.0%;"><colgroup> <col style="width: 16.3406%;" /> <col style="width: 8.30652%;" /> <col style="width: 7.31566%;" /> <col style="width: 46.4643%;" /> <col style="width: 21.5729%;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th>Target Release</th>
<th colspan="1">In Release</th>
<th colspan="1">Description</th>
<th>Comments</th></tr>
<tr>
<td>
<pre class="moz-quote-pre">stack space</pre></td>
<td><br /></td>
<td class="highlight-#e3fcef" colspan="1" data-highlight-colour="#e3fcef" title="Background color : Light green 35%">2.0.0-1.6</td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td colspan="1">string space</td>
<td colspan="1"><br /></td>
<td class="highlight-#e3fcef" colspan="1" data-highlight-colour="#e3fcef" title="Background color : Light green 35%">2.0.0-1.7</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">alloca space</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.10</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr></tbody></table>
<p>Various internal functions such as string manipulation functions and stack trace retrieval need temporary storage.&nbsp; The D language supports explicit allocation of some temporary storage (for the duration of a clause) using the alloca() function.&nbsp; This represents two distinct cases of scratch space needs.&nbsp; The legacy implementation used a rather simplistic but guaranteed approach: all storage requests were cumulative.&nbsp; This means that there was no reuse of any scratch space within the execution of an action.&nbsp; This made space management very easy but it also wasted space.</p>
<p>Since DTrace based on BPF uses entire clauses rather than actions as compilation units the waste of scratch space is more significant.&nbsp; On the other hand, the fact that strings have a known maximum size and given an upper limit for stack trace depth, we can determine a fixed storage size that is sufficient to satisfy the needs of string functions (even in the common case of nested function calls) and of stack trace retrieval functions.&nbsp; We also know that an expression cannot combine string functions and stack trace functions, so the same scratch space can be used to support both needs.</p>
<table class="wrapped"><colgroup> <col /> </colgroup>
<tbody>
<tr>
<th><strong title="">DONE (2.0.0-1.10)<br /></strong></th></tr></tbody></table>

## DONE - Output formatting
### DONE - Converting dtrace_eprobedesc_t into dtrace_datadesc_t
Description needed
<table class="wrapped"><colgroup> <col /> </colgroup>
<tbody>
<tr>
<th class="highlight-green" data-highlight-colour="green" title="Background colour : Green"><strong title="">DONE (2.0.0-1.2)</strong></th></tr></tbody></table>

### DONE - Flow indent
Description needed
<table class="wrapped"><colgroup> <col /> </colgroup>
<tbody>
<tr>
<th class="highlight-green" data-highlight-colour="green" title="Background colour : Green"><strong title="">DONE (2.0.0-1.2)</strong></th></tr></tbody></table>

## Providers
### DONE - dtrace (BEGIN, END, and ERROR)
**DONE - BEGIN and END probes**

<table class="relative-table wrapped" style="width: 100.0%;"><colgroup> <col style="width: 15.078%;" /> <col style="width: 6.93241%;" /> <col style="width: 6.93241%;" /> <col style="width: 43.6742%;" /> <col style="width: 27.383%;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th>Comments</th></tr>
<tr>
<td colspan="1">Create probes</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.0</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Determine probe info</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.0</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Implement trampoline</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.0</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Probe cleanup</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.0</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">BEGIN probe semantics</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.3</td>
<td colspan="1">BEGIN probe must fire before all other probes</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">END probe semantics</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.3</td>
<td colspan="1">END probe must fire after all other probes</td>
<td colspan="1"><br /></td></tr></tbody></table>


**DONE - ERROR probe**

<table class="relative-table wrapped" style="width: 100.0%;"><colgroup> <col style="width: 15.3565%;" /> <col style="width: 6.85558%;" /> <col style="width: 7.49543%;" /> <col style="width: 16.7276%;" /> <col style="width: 53.5649%;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th>Comments</th></tr>
<tr>
<td colspan="1">Create probe</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1"></td></tr>
<tr>
<td colspan="1">Determine probe info</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1"></td></tr>
<tr>
<td colspan="1">Implement trampoline</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1"></td></tr></tbody></table>
	
### DONE - Timer based tracing (profile and tick)
**DONE - profile probes**

<table class="relative-table wrapped" style="width: 100.0%;"><colgroup> <col style="width: 15.4479%;" /> <col style="width: 6.85558%;" /> <col style="width: 7.40402%;" /> <col style="width: 16.5448%;" /> <col style="width: 53.7477%;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th>Comments</th></tr>
<tr>
<td colspan="1">Create probe</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.2</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Determine probe info</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.2</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Implement trampoline</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.2</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr></tbody></table>
	
**DONE - tick probes**

<table class="relative-table wrapped" style="width: 100.0%;"><colgroup> <col style="width: 15.4479%;" /> <col style="width: 6.85558%;" /> <col style="width: 7.1298%;" /> <col style="width: 17.0018%;" /> <col style="width: 53.5649%;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th>Comments</th></tr>
<tr>
<td colspan="1">Create probe</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.2</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Determine probe info</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.2</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Implement trampoline</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.2</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr></tbody></table>
	
### DONE - System call tracing (syscall)

<table class="relative-table wrapped" style="width: 100.0%;"><colgroup> <col style="width: 15.5323%;" /> <col style="width: 6.80628%;" /> <col style="width: 6.9808%;" /> <col style="width: 17.103%;" /> <col style="width: 53.5777%;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th>Comments</th></tr>
<tr>
<td colspan="1">Discover probe points</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-0.8</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Create probes</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-0.8</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Determine probe info</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-0.8</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Implement trampoline</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-0.8</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr></tbody></table>

### DONE - Function Boundary Tracing (FBT)

<table class="relative-table wrapped" style="width: 100.0%;"><colgroup> <col style="width: 15.5393%;" /> <col style="width: 6.94698%;" /> <col style="width: 7.22121%;" /> <col style="width: 17.0018%;" /> <col style="width: 53.2907%;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th>Comments</th></tr>
<tr>
<td colspan="1">Discover probe points</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-0.8</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Create probes</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-0.8</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Determine probe info</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-0.8</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Implement trampoline</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-0.8</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Probe cleanup</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.0</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr></tbody></table>

### Statically Defined Tracing (SDT)

<table class="relative-table wrapped" style="width: 100.0%;"><colgroup> <col style="width: 16.2706%;" /> <col style="width: 6.94698%;" /> <col style="width: 7.67824%;" /> <col style="width: 16.1792%;" /> <col style="width: 52.925%;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th>Comments</th></tr>
<tr>
<td colspan="1">Discover probe points</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-0.8</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Create probes</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-0.8</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Determine probe info</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-0.8</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Implement trampoline</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-0.8</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Decode arguments from context based on type</td>
<td colspan="1"></td>
<td>2.0.0-1.11</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Standard DTrace probes</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1">Provide the standard set of DTrace SDT probes.</td>
<td colspan="1">This requires a kernel patch. Where DTrace v1 provided a DTrace-specific way to define SDT probes and kernel tracepoints were exposed using that same mechanism, DTrace v2 will need to do the opposite: implement the DTrace SDT probes as kernel tracepoints. It may be possible to re-use some of the existing kernel tracepoints (possibly requiring argument mapping and translators).</td></tr>
<tr>
<td colspan="1">Standard SDT providers	</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"></td>
<td colspan="1">See detailed list here: [DTrace Statically Defined Tracepoints](https://github.com/oracle/dtrace-utils/wiki/DTrace:-Statically-Defined-Tracepoints-(SDT))</td></tr>
<tr>
<td colspan="1">(1)io</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"></td>
<td colspan="1"></td></tr>
<tr>
<td colspan="1">(2)ip</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"></td>
<td colspan="1"></td></tr>
<tr>
<td colspan="1">(3)lockstat</td>
<td colspan="1"><br /></td>
<td colspan="1"><br />2.0.0-1.13 (partial)</td>
<td colspan="1"></td>
<td colspan="1"></td></tr>
<tr>
<td colspan="1">(4)nfsv3</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"></td>
<td colspan="1"></td></tr>
<tr>
<td colspan="1">(5)nfsv4</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"></td>
<td colspan="1"></td></tr>
<tr>
<td colspan="1">(6)proc</td>
<td colspan="1"><br /></td>
<td colspan="1">2.0.0-1.12 (partial)<br />2.0.0-1.13 (complete)<br /></td>
<td colspan="1"></td>
<td colspan="1"></td></tr>
<tr>
<td colspan="1">(7)sched</td>
<td colspan="1"><br /></td>
<td colspan="1">2.0.0-1.13 (partial)<br /></td>
<td colspan="1"></td>
<td colspan="1"></td></tr>
<tr>
<td colspan="1">(8)sysevent</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"></td>
<td colspan="1"></td></tr>
<tr>
<td colspan="1">(9)tcp</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"></td>
<td colspan="1"></td></tr>
<tr>
<td colspan="1">(10)udp</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"></td>
<td colspan="1"></td></tr>
<tr>
<td colspan="1">(11)sysevent</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"></td>
<td colspan="1"></td></tr>

</tbody></table>


### DONE - Raw Tracepoints (rawtp)

<table class="relative-table wrapped" style="width: 100.0%;"><colgroup> <col style="width: 16.2706%;" /> <col style="width: 6.94698%;" /> <col style="width: 7.67824%;" /> <col style="width: 16.1792%;" /> <col style="width: 52.925%;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th>Comments</th></tr>
<tr>
<td colspan="1">Discover probe points</td>
<td colspan="1"><br /></td>
<td colspan="1">2.0.0-1.12<br /></td>
<td colspan="1"></td>
<td colspan="1"></td></tr>
<tr>
<td colspan="1">Create probes</td>
<td colspan="1"><br /></td>
<td colspan="1">2.0.0-1.12<br /></td>
<td colspan="1"></td>
<td colspan="1"></td></tr>
<tr>
<td colspan="1">Determine probe info</td>
<td colspan="1"><br /></td>
<td colspan="1">2.0.0-1.12<br /></td>
<td colspan="1"></td>
<td colspan="1"></td></tr>
<tr>
<td colspan="1">Implement trampoline</td>
<td colspan="1"><br /></td>
<td colspan="1">2.0.0-1.12<br /></td>
<td colspan="1"></td>
<td colspan="1"></td></tr>
<tr>
<td colspan="1">Probe cleanup</td>
<td colspan="1"><br /></td>
<td colspan="1">2.0.0-1.12<br /></td>
<td colspan="1"></td>
<td colspan="1"></td></tr>
</tbody></table>

### Userspace Process Tracing (pid and USDT)
#### DONE - pid probes

The implementation of the PID provider (function boundary tracing for userspace and arbitrary instruction tracing for userspace) is build upon the uprobes support provided by the Linux kernel through the perf event sub-system.  Because PID probes are grouped in process-specific providers whereas the underlying uprobes are inode based, a level of indirection is needed to implement PID probes in DTrace.  This is done by associating the process-specific probes with their corresponding uprobes based "real" probe (belonging to a generic, system-wide "pid" provider).  In other words, when a pid probe is requested for pid1234:a.out:func:entry, we first create a pid-provider probe pid:0x12ab:func:entry (representing the underlying uprobe) if it does not exist yet.  We then associate the pid1234:a.out:func:entry probe with that pid:0x12ab:func:entry probe.
<br>When the final probe program for that pid:0x12ab:func:entry probe is being constructed, clauses for all associated probes are included in the program, with a conditional preceding each to ensure the correct clauses are executed based on the PID of the process that triggered the probe.
<br>Additional changes that are needed for the pid provider include changing the notification mechanism for process death to use an eventfd so that the epoll_wait() that waits for trace buffer data will also be triggered for process death notifications.

<table class="relative-table wrapped" style="width: 100.0%;"><colgroup> <col style="width: 16.0878%;" /> <col style="width: 6.94698%;" /> <col style="width: 7.22121%;" /> <col style="width: 17.0018%;" /> <col style="width: 52.7422%;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th>Comments</th></tr>
<tr>
<td colspan="1">Discover probe points</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Create probes</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<p>Implement dynamic provider creating</p></td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Implement dynamic probe creation</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<p>Implement probe and proovider cleanup upon error during compilation</p></td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Implement meta-probe support</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Determine probe info</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<p>Implement trampoline</p>
<p>Implement provider-controlled clause call code generation</p></td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Probe cleanup</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr></tbody></table>

	
#### USDT Probes
<table class="relative-table wrapped"><colgroup> <col style="width: 178.0px;" /> <col style="width: 76.0px;" /> <col style="width: 74.0px;" /> <col style="width: 186.0px;" /> <col style="width: 580.0px;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th>Comments</th></tr>
<tr>
<td colspan="1">Discover probe points</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.11<br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Create probes</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.11<br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Determine probe info</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.11<br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Implement trampoline</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.11<br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Probe cleanup</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.11<br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Is Enabled Probes</td>
<td colspan="1"></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Translated Probe args</td>
<td colspan="1"></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Blocking ioctl</td>
<td colspan="1"></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Systemwide probing</td>
<td colspan="1"></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Wildcard probes</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.13</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Ability to operate on probes inserted by other tools</td>
<td colspan="1"></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
</tbody></table>

## DONE - cpc Provider

The cpc (CPU Performance Counter) provider on Solaris allowed users to specify probes that sample hardware counters such as cache misses.  Typical usage is for understanding which executables or call stacks are responsible for important performance bottlenecks.  On Linux, it should be relatively easy to take advantage of perf_event_open() to supply such functionality.  The availability of probes is platform-specific, although there are also some cross-platform names that can be used for more generic events.

<table class="relative-table wrapped"><colgroup> <col style="width: 178.0px;" /> <col style="width: 76.0px;" /> <col style="width: 74.0px;" /> <col style="width: 186.0px;" /> <col style="width: 580.0px;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th>Comments</th></tr>
<tr>
<td colspan="1">Discover probe points</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.12<br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Create probes</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.12<br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Determine probe info</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.12<br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Implement trampoline</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.12<br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Probe cleanup</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.12<br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Probe args</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.12<br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
</tbody></table>


## Options and Tunables

<table class="wrapped relative-table" style="width: 100.0%;"><colgroup> <col style="width: 11.6531%;" /> <col /> <col style="width: 8.85276%;" /> <col style="width: 8.94309%;" /> <col style="width: 27.2809%;" /> <col style="width: 43.2701%;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Type</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th>Comments</th></tr>
<tr>
<td>aggpercpu</td>
<td>Compile-time</td>
<td><br /></td>
<td><br /></td>
<td>Aggregate per CPU.</td>
<td><br /></td></tr>
<tr>
<td>aggrate</td>
<td>Dynamic runtime</td>
<td><br /></td>
<td>2.0.0-1.13</td>
<td>Rate of aggregation reading.</td>
<td>Value type: time</td></tr>
<tr>
<td>aggsize</td>
<td>Runtime</td>
<td><br /></td>
<td>2.0.0-1.11<br /></td>
<td>Aggregation buffer size/</td>
<td>Value type: size</td></tr>
<tr>
<td>aggsortkey</td>
<td>Dynamic runtime</td>
<td><br /></td>
<td>2.0.0-1.11<br /></td>
<td>Sort aggregations by key.</td>
<td>false or true</td></tr>
<tr>
<td>aggsortkeypos</td>
<td>Dynamic runtime</td>
<td><br /></td>
<td>2.0.0-1.11<br /></td>
<td>Number of the aggregation key on which to sort.</td>
<td>Value type: scalar</td></tr>
<tr>
<td>aggsortpos</td>
<td>Dynamic runtime</td>
<td><br /></td>
<td>2.0.0-1.11<br /></td>
<td>Number of the aggregation variable on which to sort</td>
<td>Value type: scalar</td></tr>
<tr>
<td>aggsortrev</td>
<td>Dynamic runtime</td>
<td><br /></td>
<td>2.0.0-1.11<br /></td>
<td>Sort aggregations in reverse order.</td>
<td>false or true</td></tr>
<tr>
<td>amin</td>
<td>Compile-time</td>
<td><br /></td>
<td>2.0.0-1.0<br /></td>
<td>Stability attribute minimum.</td>
<td>Value type: string</td></tr>
<tr>
<td>argref</td>
<td>Compile-time</td>
<td><br /></td>
<td>2.0.0-1.0<br /></td>
<td>Do not require all macro arguments to be used.</td>
<td><br /></td></tr>
<tr>
<td colspan="1">bpflog</td>
<td colspan="1">Runtime</td>
<td colspan="1"><br /></td>
<td class="highlight-#e3fcef" colspan="1" data-highlight-colour="#e3fcef" title="Background color : Light green 35%">2.0.0-1.7</td>
<td colspan="1">Enable printing of the BPF verifier log even when loading programs was successful.</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">bpflogsize</td>
<td colspan="1">Runtime</td>
<td colspan="1"><br /></td>
<td class="highlight-#e3fcef" colspan="1" data-highlight-colour="#e3fcef" title="Background color : Light green 35%">2.0.0-1.5</td>
<td colspan="1">BPF verifier log size.</td>
<td colspan="1">Value type: size</td></tr>
<tr>
<td>bufpolicy</td>
<td>Runtime</td>
<td><br /></td>
<td><br /></td>
<td>Buffer policy.</td>
<td>fill, ring, or switch</td></tr>
<tr>
<td>bufresize</td>
<td>Runtime</td>
<td><br /></td>
<td><br /></td>
<td>Buffer resizing policy.</td>
<td>auto or manual</td></tr>
<tr>
<td>bufsize</td>
<td>Runtime</td>
<td><br /></td>
<td>2.0.0-1.2<br /></td>
<td>Principal buffer size (equivalent to the dtrace -b).</td>
<td>Value type: size</td></tr>
<tr>
<td>cleanrate</td>
<td>Runtime</td>
<td><br /></td>
<td><br /></td>
<td>Cleaning rate.</td>
<td>Value type: time</td></tr>
<tr>
<td>core</td>
<td>Compile-time</td>
<td><br /></td>
<td>2.0.0-1.0<br /></td>
<td>Enable core dumping by dtrace.</td>
<td><br /></td></tr>
<tr>
<td>cpp</td>
<td>Compile-time</td>
<td><br /></td>
<td>2.0.0-1.11<br /></td>
<td>Use cpp to pre-process the input file.</td>
<td><br /></td></tr>
<td>cpparg</td>
<td>Compile-time</td>
<td><br /></td>
<td>2.0.0-1.0<br /></td>
<td>Use cpp to pre-process the input file.</td>
<td><br /></td></tr>
<tr>
<td>cpphdrs</td>
<td>Compile-time</td>
<td><br /></td>
<td>2.0.0-1.0<br /></td>
<td>Specify the -H option to cpp to print the name of each header file that is used.</td>
<td><br /></td></tr>
<tr>
<td>cpppath</td>
<td>Compile-time</td>
<td><br /></td>
<td>2.0.0-1.0<br /></td>
<td>Specify the path name of cpp.</td>
<td>Value type: string</td></tr>
<tr>
<td>cpu</td>
<td>Runtime</td>
<td><br /></td>
<td><br /></td>
<td>CPU on which to enable tracing.</td>
<td>Value type: scalar</td></tr>
<tr>
<td>ctfpath</td>
<td>Compile time</td>
<td><br /></td>
<td>1.1.0-1<br /></td>
<td>Specify the path name of vmlinux.ctf.</td>
<td>Value type: string</td></tr>
<tr>
<td>ctypes</td>
<td>Compile-time</td>
<td><br /></td>
<td>0.1<br /></td>
<td>Write out Compact Type Format (CTF) definitions of all C types used in a program at the end of a D compilation run.</td>
<td>Value type: string</td></tr>
<tr>
<td>debug</td>
<td>Compile-time</td>
<td><br /></td>
<td>0.1<br /></td>
<td>Enable DTrace debugging mode (equivalent to setting the environment variable DTRACE_DEBUG).</td>
<td><br /></td></tr>
<tr>
<td>debugassert</td>
<td>Compile-time</td>
<td><br /></td>
<td>1.0.2<br /></td>
<td>Enable DTrace asserts. mutexes: Use error-checking mutexes.</td>
<td><br /></td></tr>
<tr>
<td>defaultargs</td>
<td>Compile-time</td>
<td><br /></td>
<td>0.1<br /></td>
<td>Allow references to unspecified macro arguments. Use 0 as the value for an unspecified argument.</td>
<td><br /></td></tr>
<tr>
<td>define</td>
<td>Compile-time</td>
<td><br /></td>
<td>0.1<br /></td>
<td>Define a macro name and optional value in the form name[=value]. (equivalent to dtrace -D).</td>
<td>Value type: string</td></tr>
<tr>
<td>destructive</td>
<td>Runtime</td>
<td><br /></td>
<td>0.1<br /></td>
<td>Allow destructive actions (equivalent to dtrace -w).</td>
<td><br /></td></tr>
<tr>
<td colspan="1">disasm</td>
<td colspan="1">Compile-time</td>
<td colspan="1"><br /></td>
<td class="highlight-#e3fcef" colspan="1" data-highlight-colour="#e3fcef" title="Background color : Light green 35%">2.0.0-1.0</td>
<td colspan="1">Specify the disassembler listings to print for dtrace-S.</td>
<td colspan="1">Value type: scalar</td></tr>
<tr>
<td>droptags</td>
<td>Compile-time</td>
<td><br /></td>
<td>2.0.0-1.13</td>
<td>Specifies that drop tags are used.</td>
<td><br /></td></tr>
<tr>
<td>dtypes</td>
<td>Compile-time</td>
<td><br /></td>
<td>0.1<br /></td>
<td>Write out CTF definitions of all D types that are used in a program at the end of a D compilation run.</td>
<td>Value type: string</td></tr>
<tr>
<td>dynvarsize</td>
<td>Runtime</td>
<td><br /></td>
<td>2.0.0-1.9<br /></td>
<td>Dynamic variable space size.</td>
<td>Value type: size</td></tr>
<tr>
<td>empty</td>
<td>Compile-time</td>
<td><br /></td>
<td>0.1<br /></td>
<td>Permit compilation of empty D source files.</td>
<td><br /></td></tr>
<tr>
<td>errtags</td>
<td>Compile-time</td>
<td><br /></td>
<td>0.1<br /></td>
<td>Prefix default error message with error tags.</td>
<td><br /></td></tr>
<tr>
<td>evaltime</td>
<td>Compile-time</td>
<td><br /></td>
<td><br /></td>
<td>
<p>Control when DTrace halts a new process after grabbing it.</p>
<p>exec: Halt the process immediately after exec().</p>
<p>main: Halt after constructor execution, immediately before main(). For stripped binaries, main and postinit are silently converted to preinit because a symbol table is required to locate main().</p>
<p>postinit: Equivalent to main.</p>
<p>preinit: Halt after initialization of the dynamic linker loader (ld.so) and before constructor invocation (default behavior).</p>
<p>For statically linked binaries, preinit is equivalent to exec, and it might not skip ld.so initialization, which can happen after main().</p>
<p>For stripped, statically linked binaries, both postinit and main are equivalent to preinit, because the main symbol cannot be looked up if there is no symbol table.</p></td>
<td>exec, main, postinit, or preinit</td></tr>
<tr>
<td>flowindent</td>
<td>Dynamic runtime</td>
<td><br /></td>
<td>2.0.0-1.2<br /></td>
<td>Indent function entry and prefix with -&gt;. Unindent function return and prefix with &lt;-. Indent system call entry and prefix with =&gt;. Unindent system call return and prefix with &lt;=. Equivalent to dtrace -F.</td>
<td><br /></td></tr>
<tr>
<td>grabanon</td>
<td>Runtime</td>
<td><br /></td>
<td><br /></td>
<td></td>
<td><br /></td></tr>
<tr>
<td>incdir</td>
<td>Compile-time</td>
<td><br /></td>
<td>2.0.0-1.12<br /></td>
<td>Add a #include directory to the preprocessor search path (equivalent to dtrace -I).</td>
<td>Value type: string</td></tr>
<tr>
<td>iregs</td>
<td>Compile-time</td>
<td><br /></td>
<td>2.0.0-1.13</td>
<td>Size of the DTrace Intermediate Format (DIF) integer register set. The default value is 8.</td>
<td>Value type: scalar</td></tr>
<tr>
<td>jstackframes</td>
<td>Runtime</td>
<td><br /></td>
<td><br /></td>
<td></td>
<td>r</td></tr>
<tr>
<td>jstackstrsize</td>
<td>Runtime</td>
<td><br /></td>
<td><br /></td>
<td></td>
<td></td></tr>
<tr>
<td>kdefs</td>
<td>Compile-time</td>
<td><br /></td>
<td>0.1<br /></td>
<td>Do not permit unresolved kernel symbols.</td>
<td><br /></td></tr>
<tr>
<td>knodefs</td>
<td>Compile-time</td>
<td><br /></td>
<td>0.1<br /></td>
<td>Permit unresolved kernel symbols.</td>
<td><br /></td></tr>
<tr>
<td>late</td>
<td>Compile-time</td>
<td><br /></td>
<td><br /></td>
<td>
<p>Specify whether references to dynamic translators are permitted:</p>
<p>dynamic: Allow references to dynamic translators.</p>
<p>static: Require translators to be statically defined.</p></td>
<td>dynamic or static</td></tr>
<tr>
<td>lazyload</td>
<td>Compile-time</td>
<td><br /></td>
<td><br /></td>
<td>Specify that the DTrace Object Format (DOF) should be lazily loaded rather than actively loaded.</td>
<td>false or true</td></tr>
<tr>
<td>ldpath</td>
<td>Compile-time</td>
<td><br /></td>
<td>2.0.0-1.12<br /></td>
<td>Specify the path of the dynamic linker loader (ld).</td>
<td>Value type: string</td></tr>
<tr>
<td>libdir</td>
<td>Compile-time</td>
<td><br /></td>
<td>2.0.0-1.12<br /></td>
<td>Add a library directory to the library search path.</td>
<td>Value type: string</td></tr>
<tr>
<td>linkmode</td>
<td>Compile-time</td>
<td><br /></td>
<td>2.0.0-1.13</td>
<td>
<p>Specify the symbol linking mode that is used by the assembler when processing external symbol references:</p>
<p>dynamic: All symbols are treated as dynamic.</p>
<p>kernel: Kernel symbols are treated as static and user symbols are treated as dynamic.</p>
<p>static: All symbols are treated as static.</p></td>
<td>dynamic, kernel, or static</td></tr>
<tr>
<td>linktype</td>
<td>Compile-time</td>
<td><br /></td>
<td>2.0.0-1.13</td>
<td>
<p>Specify the output file type:</p>
<p>dof: Produce a standalone DOF file.</p>
<p>elf: Produce an ELF file that contains DOF.</p></td>
<td>dof or elf</td></tr>
<tr>
<td>lockmem</td>
<td>Runtime</td>
<td><br /></td>
<td>2.0.0-1.11<br /></td>
<td>Locked pages limit.</td>
<td>Value type: scalar</td></tr>
<tr>
<td>maxframes</td>
<td>Runtime</td>
<td><br /></td>
<td>2.0.0-1.6<br /></td>
<td>Maximum number of stack frames reported by the kernel.</td>
<td>Value type: scalar</td></tr>
<tr>
<td>modpath</td>
<td>Compile-time</td>
<td><br /></td>
<td>2.0.0-1.12<br /></td>
<td>Module path. The default path is /lib/modules/version.</td>
<td>Value type: string</td></tr>
<tr>
<td>nolibs</td>
<td>Compile-time</td>
<td><br /></td>
<td>2.0.0-0.8<br /></td>
<td>Do not process D system libraries.</td>
<td><br /></td></tr>
<tr>
<td>noresolve</td>
<td>Runtime</td>
<td><br /></td>
<td>1.1.0-1<br /></td>
<td>Disable automatic resolution of userspace symbols.</td>
<td><br /></td></tr>
<tr>
<td>nspec</td>
<td>Runtime</td>
<td><br /></td>
<td>2.0.0-1.13</td>
<td>Number of speculations.</td>
<td>Value type: scalar</td></tr>
<tr>
<td>pcapsize</td>
<td>Runtime</td>
<td><br /></td>
<td>1.2.0-1<br /></td>
<td>Maximum packet data capture size.</td>
<td>Value type: size</td></tr>
<tr>
<td>pgmax</td>
<td>Compile-time</td>
<td><br /></td>
<td><br /></td>
<td>Limit on the number of threads that DTrace can grab for tracing. The default value is 8.</td>
<td>Value type: scalar</td></tr>
<tr>
<td>preallocate</td>
<td>Compile-time</td>
<td><br /></td>
<td>0.1<br /></td>
<td>Amount of memory to preallocate.</td>
<td>Value type: scalar</td></tr>
<tr>
<td>procfspath</td>
<td>Compile-time</td>
<td><br /></td>
<td>1.0.2<br /></td>
<td>Path to the procfs file system. The default path is /proc.</td>
<td>Value type: string</td></tr>
<tr>
<td>pspec</td>
<td>Compile-time</td>
<td><br /></td>
<td>2.0.0-1.13</td>
<td>Interpret ambiguous specifiers as probe names.</td>
<td><br /></td></tr>
<tr>
<td>quiet</td>
<td>Dynamic runtime</td>
<td><br /></td>
<td>1.0.2<br /></td>
<td>Output only explicitly traced data (equivalent to dtrace -q).</td>
<td><br /></td></tr>
<tr>
<td>quietresize</td>
<td>Dynamic runtime</td>
<td><br /></td>
<td>1.0.2<br /></td>
<td>Suppress buffer-resize messages.</td>
<td><br /></td></tr>
<tr>
<td>rawbytes</td>
<td>Dynamic runtime</td>
<td><br /></td>
<td>1.0.2<br /></td>
<td>Always print trace output in hexadecimal.</td>
<td><br /></td></tr>
<tr>
<td>scratchsize</td>
<td>Runtime</td>
<td><br /></td>
<td>2.0.0-1.10<br /></td>
<td>Scratch memory size.</td>
<td>Value type: size</td></tr>
<tr>
<td>specsize</td>
<td>Runtime</td>
<td><br /></td>
<td>2.0.0-1.8<br /></td>
<td>Speculation buffer size.</td>
<td>Value type: size</td></tr>
<tr>
<td>stackframes</td>
<td>Runtime</td>
<td><br /></td>
<td>2.0.0-1.6<br /></td>
<td>Number of stack frames.</td>
<td>Value type: scalar</td></tr>
<tr>
<td>stackindent</td>
<td>Dynamic runtime</td>
<td><br /></td>
<td>1.0.2<br /></td>
<td>Number of white space characters to use when indenting stack and ustack output.</td>
<td>Value type: scalar</td></tr>
<tr>
<td>statusrate</td>
<td>Runtime</td>
<td><br /></td>
<td><br /></td>
<td>Rate of status checking.</td>
<td>Value type: time</td></tr>
<tr>
<td>stdc</td>
<td>Compile-time</td>
<td><br /></td>
<td>2.0.0-1.13</td>
<td>Specify ISO C conformance settings for the preprocessor when invoking cpp with the -C option. The a, c, and t settings include the-std=gnu99 option (conformance with 1999 C standard including GNU extensions). The s setting includes the -traditional-cpp option (conformance with K&amp;R C).</td>
<td>a, c, s, or t</td></tr>
<tr>
<td>strip</td>
<td>Compile-time</td>
<td><br /></td>
<td>2.0.0-1.13</td>
<td>Strip non-loadable sections from the program.</td>
<td><br /></td></tr>
<tr>
<td>strsize</td>
<td>Runtime</td>
<td><br /></td>
<td>1.0.2<br /></td>
<td>String size.</td>
<td>Value type: size</td></tr>
<tr>
<td>switchrate</td>
<td>Dynamic runtime</td>
<td><br /></td>
<td><br /></td>
<td>Rate of buffer switching.</td>
<td>Value type: time</td></tr>
<tr>
<td>syslibdir</td>
<td>Compile-time</td>
<td><br /></td>
<td>1.0.2<br /></td>
<td>Path name of system libraries.</td>
<td>Value type: string</td></tr>
<tr>
<td>sysslice</td>
<td>Compile-time</td>
<td><br /></td>
<td>1.0.2<br /></td>
<td>Name of the system slice.</td>
<td>Value type: string</td></tr>
<tr>
<td>tree</td>
<td>Compile-time</td>
<td><br /></td>
<td>2.0.0-0.8<br /></td>
<td>Value of the DTrace tree dump bitmap.</td>
<td>Value type: scalar</td></tr>
<tr>
<td>tregs</td>
<td>Compile-time</td>
<td><br /></td>
<td>2.0.0-1.12<br /></td>
<td>Size of the DIF tuple register set. The default value is 8.</td>
<td>Value type: scalar</td></tr>
<tr>
<td>udefs</td>
<td>Compile-time</td>
<td><br /></td>
<td><br /></td>
<td>Do not permit unresolved user symbols.</td>
<td><br /></td></tr>
<tr>
<td>undef</td>
<td>Compile-time</td>
<td><br /></td>
<td>0.1<br /></td>
<td>Undefine a symbol when invoking the preprocessor. Equivalent to dtrace -U.</td>
<td>Value type: string</td></tr>
<tr>
<td>unodefs</td>
<td>Compile-time</td>
<td><br /></td>
<td><br /></td>
<td>Permit unresolved user symbols.</td>
<td><br /></td></tr>
<tr>
<td>useruid</td>
<td>Compile-time</td>
<td><br /></td>
<td>1.0.2<br /></td>
<td>First UID that is not in the system range.</td>
<td>Value type: scalar<br /></td></tr>
<tr>
<td>ustackframes</td>
<td>Runtime</td>
<td><br /></td>
<td>2.0.0-1.6<br /></td>
<td>Number of user-land stack frames.</td>
<td>Value type: scalar</td></tr>
<tr>
<td>verbose</td>
<td>Compile-time</td>
<td><br /></td>
<td>2.0.0-1.11<br /></td>
<td>DIF verbose mode, which shows each compiled DIF object (DIFO).</td>
<td><br /></td></tr>
<tr>
<td>version</td>
<td>Compile-time</td>
<td><br /></td>
<td>2.0.0-1.12<br /></td>
<td>Request a specific version of the native DTrace library.</td>
<td>Value type: string</td></tr>
<tr>
<td>zdefs</td>
<td>Compile-time</td>
<td><br /></td>
<td>0.1<br /></td>
<td>Permit probe definitions that match zero probes.</td>
<td><br /></td></tr></tbody></table>

## Translators

When debugging a low-level problem or measuring system performance, you might need to enable probes that are associated with internal operating system routines, such as functions in the kernel, rather than probes that are associated with more stable interfaces, such as system calls. The available data at probe locations deep within the software stack is often a collection of implementation artifacts rather than more stable data structures, such as those associated with Oracle Linux system call interfaces. To assist you with writing stable D programs, DTrace provides a facility for translating implementation artifacts into stable data structures that are accessible from your D program statements. A translator is a collection of D assignment statements provided by the supplier of an interface. Translators can be used to translate an input expression into an object of the struct type. 


<table class="wrapped relative-table" style="width: 100.0%;"><colgroup> <col style="width: 11.6531%;" /> <col /> <col style="width: 8.85276%;" /> <col style="width: 8.94309%;" /> <col style="width: 27.2809%;" /> <col style="width: 43.2701%;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th>Comments</th></tr>
<tr>
<td>Define translators</td>
<td></td>
<td></td>
<td></td>
<td></td></tr>
<tr>
<td>Translated probe arguments</td>
<td><br /></td>
<td></td>
<td><br /></td></tr>
<tr>
<td><strong>xlate operator</strong></td>
<td><br /></td>
<td></td>
<td></td>
<td><br /></td></tr>
<tr>
<td>xlate of a single member</td>
<td><br /></td>
<td></td>
<td></td>
<td><br /></td></tr>
<tr>
<td>xlate of an entire struct</td>
<td><br /></td>
<td></td>
<td></td>
<td><br /></td></tr>
<tr>
<td><strong>Translator types</strong></td>
<td><br /></td>
<td></td>
<td></td>
<td><br /></td></tr>
<tr>
<td>Static translators</td>
<td><br /></td>
<td></td>
<td></td>
<td><br /></td></tr>
<tr>
<td>Dynamic translators</td>
<td><br /></td>
<td></td>
<td></td>
<td><br /></td></tr>
</tbody></table>


## Language implementation features

<table class="relative-table wrapped" style="width: 100.0%;"><colgroup> <col style="width: 15.5393%;" /> <col style="width: 6.85558%;" /> <col style="width: 7.40402%;" /> <col style="width: 16.9104%;" /> <col style="width: 53.2907%;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th>Comments</th></tr>
<tr>
<td colspan="1">Compilation of D clauses into BPF code</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-0.1</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">BPF probe program as trampoline to compiled D clauses</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-0.1</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<p>Linking generated BPF code with pre-compiled BPF support functions</p></td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.0</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<p>Integration of the clause predicate as conditional into the main clause code</p></td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.2</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<p>Support probe specifications with wildcards</p></td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.2</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<p>Support more than one clause for a given probe</p></td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.2</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<p>Store the DTrace BPF context somewhere other than the BPF stack</p></td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.2</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1"><span>Provide correct buffer consumption semantics</span></td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.3</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Use default action only for empty clause</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.3</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Hashtab rewrite</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.9</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Read data from kernel and userspace pointers</td>
<td colspan="1"></td>
<td>2.0.0-1.11</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Generic probe aliasing</td>
<td colspan="1"></td>
<td></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Drop support</td>
<td colspan="1"></td>
<td></td>
<td colspan="1">Various cases where probe data cannot be reported should be reported as 'drops' (part of the probe status).<br /></td>
<td colspan="1">NOTE: this is just a summary of the table below.<br /></td></tr>
</tbody></table>

	
## DONE - Compilation of D clauses into BPF code

DTrace on Linux is no longer using the in-kernel support code for DTrace and instead uses existing Linux kernel tracing features such as BPF.  The D compiler (primarily the code generator and the assembler) will now generate BPF code.  Whereas before clauses were divided into actions and each action was compiled into its own D program, the entire clause is now being compiled into BPF code.

The assembler requires modifications as well to handle BPF specific relocations and to account for the compilation of complete clauses.  Also, the disassembler needs to be modified to support and output BPF code.
<table class="wrapped"><colgroup> <col /> </colgroup>
<tbody>
<tr>
<th class="highlight-green" data-highlight-colour="green" title="Background colour : Green"><strong title="">DONE (2.0.0-0.1)</strong></th></tr></tbody></table>

## DONE - BPF probe program as trampoline to compiled D clauses

BPF programs are invoked from trace event triggers with a probe type specific BPF context.  DTrace D clauses are expected to execute in a consistent context, especially because a single clause can be associated with probes of different types.  In order to support this configuration, a probe-specific trampoline is generated by the provider code, using the BPF context to populate a generic DTrace context.  Then it calls a predicate function (if the clause has a predicate), and if the predicate function returns true, the generated clause function is called.

<table class="wrapped"><colgroup> <col /> </colgroup>
<tbody>
<tr>
<th class="highlight-green" data-highlight-colour="green" title="Background colour : Green"><strong title="">DONE (2.0.0-0.1)</strong></th></tr></tbody></table>

## DONE - Linking generated BPF code with pre-compiled BPF support functions

There are common code sequences that are necessary for the implementation of D code using BPF.  Things like retrieving the value of a variable of a particular kind, setting the value of a variable of a particular kind, string manipulation functions, etc.  Many of these can be implemented in C and compiled into BPF code.  These functions are linked together into the bpf_dlib.o ELF object.  These pre-compiled BPF support functions are referenced by dynamically generated BPF code as function calls to external functions.  This means that entries are added into the BPF symbol relocation table.  These are resolved during a special linking stage that is executed prior to loading the BPF programs into the kernel.

During this linking stage the relocation records that reference external symbols are processed.  The following high level mechanism is implemented:

    1. For each relocation record, determine the pre-compiled BPF support function symbol it references
    2. If the symbol has already been seen, continue with the next relocation record (goto step 1)
    3. If the symbol is new, do the following:
       a. Mark the symbol as seen
       b. Append the executable code for the symbol to the BPF program we are processing
       c. Process the relocation records for this symbol per the algorithm described here

At the conclusion of this recursive process, there should not be any unresolved symbols left.  The BPF program will contain all executable code necessary for executing the entire program.

<table class="wrapped"><colgroup> <col /> </colgroup>
<tbody>
<tr>
<th class="highlight-green" data-highlight-colour="green" title="Background colour : Green"><strong title="">DONE (2.0.0-1.0)</strong></th></tr></tbody></table>


## DONE - Integration of the clause predicate as conditional into the main clause code

The predicate can perform most operations that the main clause code can do, including accessing variables of all three kinds and calling subroutines.  Many of these operations require access to the DTrace BPF context.  However, only the main program (dt_program) was being generated with the appropriate prologue code to ensure that BPF support functions would be able to operate in a consistent execution context.  While it would be possible to resolve this issue by generating the predicate as a function with prologue and epilogue as well, the more logical solution is to simply include the predicate in the main clause code as a conditional.  The main program becomes:

     PROLOGUE
     if (!predicate), goto exit
     MAIN PROGRAM CODE
     EPILOGUE
     exit: return 0

<table class="wrapped"><colgroup> <col /> </colgroup>
<tbody>
<tr>
<th class="highlight-green" data-highlight-colour="green" title="Background colour : Green"><strong title="">DONE (2.0.0-1.2)</strong></th></tr></tbody></table>


## DONE - Support probe specifications with wildcards

(See: DTrace D Compiler redesign)
<table class="wrapped"><colgroup> <col /> </colgroup>
<tbody>
<tr>
<th class="highlight-green" data-highlight-colour="green" title="Background colour : Green"><strong title="">DONE (2.0.0-1.2)</strong></th></tr></tbody></table>


## DONE - Support more than one clause for a given probe

(See: DTrace D Compiler redesign)
<table class="wrapped"><colgroup> <col /> </colgroup>
<tbody>
<tr>
<th class="highlight-green" data-highlight-colour="green" title="Background colour : Green"><strong title="">DONE (2.0.0-1.2)</strong></th></tr></tbody></table>


## DONE - Store the DTrace BPF context somewhere other than the BPF stack

The BPF JIT compiler generates code that depends on a single BPF stack (maximum size right now limited to 512 bytes) whereas the BPF interpreter provides a BPF stack for each function that is executing in a call chain.  So, for interpreted code, the BPF stack for each function in the call chain   The quite limited stack size for JIT-compiled code caused stack overrun conditions when executing D clauses because the DTrace BPF context (stored on the stack) was consuming too much precious stack space.

The solution is to decouple the DTrace BPF context from the DTrace machine state.  While the DTrace BPF context must still reside on the stack, the DTrace machine state can be stored elsewhere.  The choice has been made to use the 'mem' BPF map that is used to provide memory for the output buffer.  The first portion of the memory used for the map value is set aside to hole the DTrace machine state, and the remainder is for the output buffer.

<table class="wrapped"><colgroup> <col /> </colgroup>
<tbody>
<tr>
<th class="highlight-green" data-highlight-colour="green" title="Background colour : Green"><strong title="">DONE (2.0.0-1.2)</strong></th></tr></tbody></table>

## DONE - Provide correct buffer consumption semantics

The processing of the trace buffers must adhere to specific DTrace buffer consumption semantics.  The buffer that contains the BEGIN probe trace data must be processed first, so that the BEGIN probe will always be reported first in output.  This means that we need to know what CPU the BEGIN probe fired on.  Similarly, the buffer that contains the END probe trace data must be processed last, so that the END probe will always be reported last in output.  This means we need to know what CPU the END probe fired on.

When processing the buffer for the BEGIN probe trace data it is important to also process any ERROR probe firings that relate to the BEGIN probe.  On the other hand, ERROR probe trace data that is found in that same buffer but that does not correspond to the BEGIN probe firing must be processed after the BEGIN probe processing completes.

<table class="wrapped"><colgroup> <col /> </colgroup>
<tbody>
<tr>
<th class="highlight-green" data-highlight-colour="green" title="Background colour : Green"><strong title="">DONE (2.0.0-1.3)</strong></th></tr></tbody></table>

## DONE - Use default action only for empty clause

The "default action" is used for empty clauses.  After the BPF port, it was also used for clauses that were not empty but simply had no data-recording actions.  One can argue whether or not that is reasonable, but it is a significant departure from established precedent.  Rather reasonable scripts would perform very differently with the new behavior.  So, revert to the legacy behavior.  

<table class="wrapped"><colgroup> <col /> </colgroup>
<tbody>
<tr>
<th class="highlight-green" data-highlight-colour="green" title="Background colour : Green"><strong title="">DONE (2.0.0-1.3)</strong></th></tr></tbody></table>

## DONE - Hashtab rewrite

Replace a number of hand-rolled fixed-size hashtables internal to DTrace with the auto-resizing dt_htab.  The most user-visible effect of this cleanup is that symbol lookup is now many times faster: since DTrace does many symbol lookups at startup, starting DTrace is now several seconds quicker than it was. (Nick)

<table class="wrapped"><colgroup> <col /> </colgroup>
<tbody>
<tr>
<th class="highlight-green" data-highlight-colour="green" title="Background colour : Green"><strong title="">DONE (2.0.0-1.9)</strong></th></tr></tbody></table>

## DONE - Read data from kernel and userspace pointers

BPF does not allow us to read data directly from kernel and userspace addresses using a load instruction.  We need to use the bpf_probre_read() BPF helper (and possibly bpf_probe_read_kernel() and bpf_probe_read_user() for architectures that require it).

<table class="relative-table wrapped"><colgroup> <col style="width: 178.0px;" /> <col style="width: 76.0px;" /> <col style="width: 74.0px;" /> <col style="width: 186.0px;" /> <col style="width: 580.0px;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th>Comments</th></tr>
<tr>
<td colspan="1"><strong>Dynamic strings</strong></td>
<td colspan="1"></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Kernel strings</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.11<br /></td>
<td colspan="1"><br /></td>
<td colspan="1">Support to retrieve (load) strings from kernel addresses (depends on temporary strings)</td></tr>
<tr>
<td colspan="1">Userspace strings</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.11<br /></td>
<td colspan="1"><br /></td>
<td colspan="1">Support to retrieve (load) strings from userspace addresses (depends on temporary strings)</td></tr>
<tr>
<td colspan="1"><strong>Numeric values</strong></td>
<td colspan="1"></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Kernel values</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.11<br /></td>
<td colspan="1"><br /></td>
<td colspan="1">Support retrieving scalars from kernel addresses</td></tr>
<tr>
<td colspan="1">Userspace values</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.11<br /></td>
<td colspan="1"><br /></td>
<td colspan="1">Support retrieving scalars from userspace addresses</td></tr>
</tbody></table>

<table class="wrapped"><colgroup> <col /> </colgroup>
<tbody>
<tr>
<th class="highlight-green" data-highlight-colour="green" title="Background colour : Green"><strong title="">DONE (2.0.0-1.11)</strong></th></tr></tbody></table>

## Dependent probe support

The implementation of SDT probes requires a mechanism to re-use existing probes in a different DTrace context.  A given SDT probe will register itself as dependent for the underlying probe that will providing the firing mechanism (and access to data to be used as arguments),  The trampoline callback of the provider is used to generate code that transforms the argument data of the underlying probe into argument data that the SDT probe provides.  The trampoline can also be used to generate code that implements pre-conditions to determine whether the firing of the underlying probe should cause the dependent probe to be reported as firing as well.  One example of this need is found with the exec-failure and exec-success probes that both depend on the syscall::execve:return probe.

<table class="relative-table wrapped"><colgroup> <col style="width: 178.0px;" /> <col style="width: 76.0px;" /> <col style="width: 74.0px;" /> <col style="width: 186.0px;" /> <col style="width: 580.0px;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th>Comments</th></tr>
<tr>
<td colspan="1">Implement rawtp provider</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.12</td>
<td colspan="1">Make raw tracepoints available as probes in DTrace.<br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Save/restore probe arguments</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.12<br /></td>
<td colspan="1">Save/restore a copy of probe arguments so dependent probes can modify the main copy.<br /></td>
<td colspan="1"></td></tr>
<tr>
<td colspan="1">Implement dependent probes</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.12<br /></td>
<td colspan="1"><br /></td>
<td colspan="1">Dependent probes are added to a list in the underlying probe.  The trampoline for each dependent probe is generated during the program construct phase of the underlying probe.</td></tr>
<tr>
<td colspan="1">Implement dependent probe priorities</td>
<td colspan="1"></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1">Some SDT probes (dependents of the same underlying probe) must fire in a well defined order.  This requires a mechanism to know the order in which the dependent probes should be added to the underlying probe.<br /></td></tr>
</tbody></table>

<table class="wrapped"><colgroup> <col /> </colgroup>
<tbody>
<tr>
<th class="highlight-green" data-highlight-colour="green" title="Background colour : Green"><strong title="">IN PROGRESS (2.0.0-1.14)</strong></th></tr></tbody></table>

## Drop support

DTrace sometimes fails to record tracing data for a probe firing.  This could be due to the output buffer not having enough space to record the tracing data, or it could be due to running out of dynamic variables or speculations, etc.  Such failures to record tracing data are called 'record drops'.  The producer should keep track of how many records are dropped for each category and make this information available to the consumer.  The consumer will typically emit warning messages to report the record drops.

<table class="relative-table wrapped"><colgroup> <col style="width: 178.0px;" /> <col style="width: 76.0px;" /> <col style="width: 74.0px;" /> <col style="width: 186.0px;" /> <col style="width: 580.0px;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th>Comments</th></tr>
<tr>
<td colspan="1">Principal buffer drops</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.13</td>
<td colspan="1">DTrace reports this as a per-CPU counter.  The perf event output buffer provides data on events that could not be written to the buffer (drops) but we need to distinguish between principal buffer drops and speculation drops (because speculative tracing data is passed to the consumer using the principal buffer).  Therefore, we do need to keep track of these drops ourselves.<br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Aggregation buffer drops</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.13</td>
<td colspan="1">DTrace reports this as a per-CPU counter.<br /></td>
<td colspan="1"></td></tr>
<tr>
<td colspan="1">Dynamic variable drops</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.13</td>
<td colspan="1"><br /></td>
<td colspan="1"></td></tr>
<tr>
<td colspan="1">Dynamic variable drops (rinsing)</td>
<td colspan="1"></td>
<td colspan="1">N/A</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Dynamic variable drops (dirty)</td>
<td colspan="1"></td>
<td colspan="1">N/A</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Speculations drops</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.13</td>
<td colspan="1">This counter is incremented when there is no space in the principal buffer to record the speculative tracing data for a clause.<br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Speculations drops (busy)</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.13</td>
<td colspan="1">This counter is incremented when a speculation could not be allocated because all are in use and at least one of them was being committed/discarded.<br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Speculations drops (unavailable)</td>
<td colspan="1"></td>
<td colspan="1">2.0.0-1.13</td>
<td colspan="1">This counter is incremented when a speculation could not be allocated because all are in use.<br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">String table overflow</td>
<td colspan="1"></td>
<td colspan="1"><br /></td>
<td colspan="1">This reports a jstack()/ustack() string table overflow.<br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Double error (error-in-error)</td>
<td colspan="1"></td>
<td colspan="1"><br /></td>
<td colspan="1">This counter is incremented when an error occurs during ERROR probe clause execution.<br /></td>
<td colspan="1"><br /></td></tr>

</tbody></table>

<table class="wrapped"><colgroup> <col /> </colgroup>
<tbody>
<tr>
<th class="highlight-green" data-highlight-colour="green" title="Background colour : Green"><strong title="">IN PROGRESS</strong></th></tr></tbody></table>

## Stack and Ustack usage in expressions
TBD
