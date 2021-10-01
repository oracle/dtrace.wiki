    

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
<td><br /></td>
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
<td class="highlight-blue" colspan="1" data-highlight-colour="blue" title="Background colour : Blue">2.0.0-1.8</td>
<td><br /></td>
<td>Executable name of the current task</td>
<td>Use BPF helper: bpf_get_current_comm() <span> <span style="color: rgb(255,0,0);"><span style="color: rgb(0,0,0);">Depends on reading kernel structures (not implemented yet)</span> <br /></span> </span></td></tr>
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
<td><br /></td>
<td>Interrupt level</td>
<td><br /></td></tr>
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
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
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



### Clause-local variables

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

### Global variables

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
<td>memcpy() to the storage location of the clause-local -variable in the 'gvars' BPF<span>&nbsp;map value.</span></td></tr></tbody></table>


	
	
### Thread-local-storage variables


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
<td colspan="1">2.0.0-1.x</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1">This requires a formula that converts the tuple of key values into a unique index into the thread-local storage variable table.</td></tr>
<tr>
<td>
<p>Initial value</p></td>
<td colspan="1">2.0.0-1.x</td>
<td><br /></td>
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
<td colspan="1">2.0.0-1.x</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1">DESIGN CHANGE: All sizes will be handled the same (see below).</td></tr>
<tr>
<td colspan="1">. (2) size &gt; 8 bytes</td>
<td colspan="1">2.0.0-1.x</td>
<td colspan="1"><br /></td>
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
<td colspan="1">2.0.0-1.x</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">. (2) by reference</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<p>. . (a) size &lt;= 8</p></td>
<td colspan="1">2.0.0-1.x</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1">DESIGN CHANGE: All sizes will be handled the same (see below).</td></tr>
<tr>
<td colspan="1">. . (b) size &gt; 8</td>
<td colspan="1">2.0.0-1.x</td>
<td colspan="1"><br /></td>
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
<td colspan="1">2.0.0-1.x</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1">DESIGN CHANGE: All sizes will be handled the same (see below).</td></tr>
<tr>
<td colspan="1">. (2) size &gt; bytes</td>
<td colspan="1">2.0.0-1.x</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr></tbody></table>


	
### Strings:
Due to limitations in the BPF implementation and the strict validation rules of the BPF verifier, string handling requires custom BPF functions.  DTrace is designed around a concept of fixed length string space which makes the implementation easier but it also wastes a lot of space.  In addition, it would be very expensive to have to perform a strlen() operation as part of string manipulation operations.
<br>
Strings are stored as a variable-length integer encoding its length, followed by a 0-terminated sequence of data bytes.  This provides a compact format that eliminates the need to recalculate the length of the string.
<br>

<table class="relative-table wrapped" style="width: 100.0%;"><colgroup> <col style="width: 13.8141%;" /> <col style="width: 7.31566%;" /> <col style="width: 6.95432%;" /> <col style="width: 58.1019%;" /> <col style="width: 13.8141%;" /> </colgroup>
<tbody>
<tr>
<th>Name</th>
<th colspan="1">Target Release</th>
<th>In Release</th>
<th>Description</th>
<th>Comments</th></tr>
<tr>
<td>Consolidated string table</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
<td>While every DIFO (compiled clause) has its own string table, a global one is necessary to avoid duplicating string constants between BPF programs.</td>
<td><br /></td></tr>
<tr>
<td colspan="1">Add probe description components to string table</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
<td colspan="1">Support for probeprov, probemod, probefun, and probename requires those strings (for all enabled probes) to be added to the string table.</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Create 'probes' BPF map</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
<td colspan="1">The mapping from probe ID to probeprov, probemod, probefun, and probename is to be stored in a BPF map so clauses can retrieve the correct values.</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">Variable-length integers</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
<td colspan="1">String length are stored as variable-length integers ahead of the actual string data bytes.</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1"><strong>String constants</strong></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">. Inline constants</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
<td colspan="1">Support for string constant explicitly included in source code (i.e. &quot;...&quot;)</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">. Dynamic ref'd</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
<td colspan="1">Support for dynamically referenced string constants (e.g. probename)</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1"><strong>Dynamic strings</strong></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">. Kernel strings</td>
<td colspan="1">2.0.0-1.x</td>
<td colspan="1"><br /></td>
<td colspan="1">Support to retrieve (load) strings from kernel addresses</td>
<td colspan="1"><span style="color: rgb(255,0,0);"></span></td></tr>
<tr>
<td colspan="1">. Userspace strings</td>
<td colspan="1">2.0.0-1.x</td>
<td colspan="1"><br /></td>
<td colspan="1">Support to retrieve (load) strings from userspace addresses</td>
<td colspan="1">
<p><span style="color: rgb(255,0,0);"></span></p></td></tr>
<tr>
<td colspan="1">
<p><strong>Functions</strong></p></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">. index()</td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1">Same as strstr() blocked by nested loops not accepted by BPF verifier (hard limit on # of instructions)</td>
<td colspan="1">
<p><span style="color: rgb(255,0,0);"></span></p></td></tr>
<tr>
<td colspan="1">. rindex()</td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1">Same as strstr() blocked by nested loops not accepted by BPF verifier (hard limit on # of instructions)</td>
<td colspan="1"><span style="color: rgb(255,0,0);"></span></td></tr>
<tr>
<td colspan="1">. strchr()</td>
<td class="highlight-blue" colspan="1" data-highlight-colour="blue" title="Background colour : Blue">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1">limited functionality , needs tricks in code generation</td>
<td colspan="1"><span style="color: rgb(255,0,0);"></span></td></tr>
<tr>
<td colspan="1">. strjoin()</td>
<td colspan="1"><br /></td>
<td class="highlight-#e3fcef" colspan="1" data-highlight-colour="#e3fcef" title="Background color : Light green 35%">2.0.0-1.7</td>
<td colspan="1">Store sum of lengths, memcpy() 1st string (omit NUL), and memcpy() 2nd string (incl. NUL)</td>
<td colspan="1"><span style="color: rgb(255,0,0);"></span></td></tr>
<tr>
<td colspan="1">. strlen()</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
<td colspan="1">Use dt_vint2int()</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">. strrchr()</td>
<td class="highlight-blue" colspan="1" data-highlight-colour="blue" title="Background colour : Blue">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1">limited functionality , needs tricks in code generation</td>
<td colspan="1"><span style="color: rgb(255,0,0);"></span></td></tr>
<tr>
<td colspan="1">. strstr()</td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1">Same as strstr() blocked by nested loops not accepted by BPF verifier (hard limit on # of instructions)</td>
<td colspan="1"><span style="color: rgb(255,0,0);"></span></td></tr>
<tr>
<td colspan="1">. strtok()</td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1">special version of strstr, same issues w/ verifier</td>
<td colspan="1"><span style="color: rgb(255,0,0);"></span></td></tr>
<tr>
<td colspan="1">. substr()</td>
<td colspan="1"><br /></td>
<td class="highlight-#e3fcef" colspan="1" data-highlight-colour="#e3fcef" title="Background color : Light green 35%">2.0.0-1.7</td>
<td colspan="1">Store length of slice, memcpy() slice, and append NUL</td>
<td colspan="1"><span style="color: rgb(255,0,0);"></span></td></tr></tbody></table>



### Associative arrays
The implementation of associative arrays in DTrace based on BPF can learn a lot from the legacy implementation.  The limiting conditions are near identical.  We must work with a limited storage pool that is set side ahead of time, and we need to be able to support dynamic allocation and deallocation without sleeping.  Static analysis of the D code being compiled allows us to determine the maximum element size.  The legacy implementation limits allocations for associative array elements to the calculated maximum element size so that all allocations are of the same size.

### Aggregations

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
<td colspan="1"><br /></td>
<td><br /></td>
<td><br /></td>
<td><br /></td></tr></tbody></table>


<br>Aggregations used to be implemented with their own specific per-cpu output buffer (alongside the regular per-cpu trace data output buffer).  Space was allocated in the per-cpu buffer for the different aggregation data items (one or more uint64_t values), and the execution of aggregation actions caused these values to be updated.  When the consumer retrieved the aggregation buffer for a specific cpu, a buffer swap would take place to ensure that further probe firing would record aggregation data in a cleared buffer while the consumer processed the data in the now inactive buffer.

<br>In the BPF-based design, aggregations are stored in the singleton map value of a per-CPU BPF map (index 0).  The map value will be allocated with enough space to hold all aggregations that are in use.  Aggregation actions will update the values allocated to the aggregation they operate on.  When the consumer is ready to process aggregation data, it will perform a bpf_map_lookup_elem() to retrieve the data for all CPUs at once.

<br>There is a potential complexity: the legacy implementation for DTrace could ensure that the buffer swap did not happen in the midst of probe processing on that specific CPU.  The new design needs to guard against processing incomplete data (e.g. for aggregation functions that use 2 data items, one has been updated while the other has not).


### Speculations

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
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%">2.0.0-1.8</td>
<td><br /></td>
<td>New functionality for userspace.</td>
<td colspan="1"><span style="color: rgb(255,0,0);"></span></td></tr>
<tr>
<td>Speculation ID implementation</td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%">2.0.0-1.8</td>
<td><br /></td>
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
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1">Action <span style="color: rgb(255,0,0);"></span></td></tr>
<tr>
<td colspan="1">. discard()</td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1">Action <span style="color: rgb(255,0,0);"></span></td></tr>
<tr>
<td colspan="1">. speculate()</td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1">Action <span style="color: rgb(255,0,0);"></span></td></tr>
<tr>
<td colspan="1">. speculation()</td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%">2.0.0-1.8</td>
<td colspan="1"><br /></td>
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
<td><br /></td>
<td><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td>commit(int)</td>
<td colspan="1"><br /></td>
<td><br /></td>
<td><br /></td>
<td colspan="1">See <ac:link ac:anchor="Speculations" />.</td></tr>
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
<p><br /></p></td>
<td><br /></td>
<td colspan="1">See <ac:link ac:anchor="Speculations" />.</td></tr>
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
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%">2.0.0-1.8</td>
<td><br /></td>
<td><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">func(uintptr_t)</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td>jstack([uint32_t], [<ac:link><ri:page ri:content-title="uint32_t" /><ac:plain-text-link-body><![CDATA[uint32_t]]></ac:plain-text-link-body></ac:link>])</td>
<td colspan="1"><br /></td>
<td><br /></td>
<td><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">mod(uintptr_t)</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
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
<td colspan="1">Numeric values only.</td></tr>
<tr>
<td>raise(int)</td>
<td colspan="1"><br /></td>
<td class="highlight-green" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.2</td>
<td>Send a signal to the running task. Use BPF helper: bpf_send_signal()</td>
<td colspan="1"><br /></td></tr>
<tr>
<td>setopt(const char *, [<ac:link><ri:page ri:content-title="const char *" /><ac:plain-text-link-body><![CDATA[const char *]]></ac:plain-text-link-body></ac:link>])</td>
<td colspan="1"><br /></td>
<td><br /></td>
<td><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td>speculate(int)</td>
<td colspan="1"><br /></td>
<td><br /></td>
<td><br /></td>
<td colspan="1">See <ac:link ac:anchor="Speculations" />.</td></tr>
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
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">
<p>2.0.0-1.0</p>
<p>2.0.0-1.2</p></td>
<td colspan="1">
<p>2.0.0-1.0: Raw numeric values as signed 64-bit integers</p>
<p>2.0.0-1.2: <a href="https://bug.oraclecorp.com/pls/bug/webbug_print.showbug?c_rptno=31407534">[Orabug: 31407534]</a> Enhancement of DTrace v1 behaviour by providing consistent output based on sign and bit-width of the value.</p></td>
<td colspan="1">Numeric values only.</td></tr>
<tr>
<td colspan="1">tracemem(@, size_t, [<ac:link><ri:page ri:content-title="size_t" /><ac:plain-text-link-body><![CDATA[size_t]]></ac:plain-text-link-body></ac:link>])</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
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
<td colspan="1"><br /></td>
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
<td>
<pre class="moz-quote-pre">alloca</pre></td>
<td><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>
<pre class="moz-quote-pre">basename</pre></td>
<td><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>
<pre class="moz-quote-pre">bcopy</pre></td>
<td>2.0.0-1.9</td>
<td colspan="1"><br /></td>
<td colspan="1">See BPF function memcpy(). Depends on alloca(), which depends on dynamic memory management</td>
<td><span style="color: rgb(255,0,0);"></span></td></tr>
<tr>
<td>
<pre class="moz-quote-pre">cleanpath</pre></td>
<td><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>
<pre class="moz-quote-pre">copyin</pre></td>
<td><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>
<pre class="moz-quote-pre">copyinstr</pre></td>
<td><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>
<pre class="moz-quote-pre">copyinto</pre></td>
<td><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>
<pre class="moz-quote-pre">d_path</pre></td>
<td><br /></td>
<td colspan="1"><br /></td>
<td colspan="1">Added for Linux - we need to investigate if it is still needed.</td>
<td><br /></td></tr>
<tr>
<td>
<pre class="moz-quote-pre">dirname</pre></td>
<td><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>
<pre class="moz-quote-pre">getmajor</pre></td>
<td><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>
<pre class="moz-quote-pre">getminor</pre></td>
<td><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>
<pre class="moz-quote-pre">htonl</pre></td>
<td class="highlight-#deebff" data-highlight-colour="#deebff" title="Background color : Light blue 35%">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>
<pre class="moz-quote-pre">htonll</pre></td>
<td class="highlight-#deebff" data-highlight-colour="#deebff" title="Background color : Light blue 35%">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>
<pre class="moz-quote-pre">htons</pre></td>
<td class="highlight-#deebff" data-highlight-colour="#deebff" title="Background color : Light blue 35%">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>
<pre class="moz-quote-pre">index</pre></td>
<td class="highlight-#deebff" data-highlight-colour="#deebff" title="Background color : Light blue 35%">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1">See #Strings</td>
<td><br /></td></tr>
<tr>
<td>
<pre class="moz-quote-pre">inet_ntoa</pre></td>
<td><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>
<pre class="moz-quote-pre">inet_ntoa6</pre></td>
<td><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>
<pre class="moz-quote-pre">inet_ntop</pre></td>
<td><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td>
<pre class="moz-quote-pre">lltostr</pre></td>
<td><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td><br /></td></tr>
<tr>
<td colspan="1">
<pre class="moz-quote-pre">msgdsize</pre></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1">Specific to Solaris - won't get implemented.</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<pre class="moz-quote-pre">msgsize</pre></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1">Specific to Solaris - won't get implemented.</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<pre class="moz-quote-pre">mutex_owned</pre></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<pre class="moz-quote-pre">mutex_owner</pre></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<pre class="moz-quote-pre">mutex_type_adaptive</pre></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<pre class="moz-quote-pre">mutex_type_spin</pre></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<pre class="moz-quote-pre">ntohl</pre></td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<pre class="moz-quote-pre">ntohll</pre></td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<pre class="moz-quote-pre">ntohs</pre></td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<pre class="moz-quote-pre">progenyof</pre></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<pre class="moz-quote-pre">rand</pre></td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<pre class="moz-quote-pre">rindex</pre></td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1">See #Strings</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<pre class="moz-quote-pre">rw_iswriter</pre></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<pre class="moz-quote-pre">rw_read_held</pre></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<pre class="moz-quote-pre">rw_write_held</pre></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<pre class="moz-quote-pre">speculation</pre></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><span>See </span> <ac:link ac:anchor="Speculations" /> <span>.</span></td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<pre class="moz-quote-pre">strchr</pre></td>
<td class="highlight-blue" colspan="1" data-highlight-colour="blue" title="Background colour : Blue">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1">See #Strings</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<pre class="moz-quote-pre">strjoin</pre></td>
<td colspan="1"><br /></td>
<td class="highlight-#e3fcef" colspan="1" data-highlight-colour="#e3fcef" title="Background color : Light green 35%">2.0.0-1.7</td>
<td colspan="1">See #Strings</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<pre class="moz-quote-pre">strlen</pre></td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.6</td>
<td colspan="1">See #Strings</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<pre class="moz-quote-pre">strrchr</pre></td>
<td class="highlight-blue" colspan="1" data-highlight-colour="blue" title="Background colour : Blue">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1">See #Strings</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<pre class="moz-quote-pre">strstr</pre></td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1">See #Strings</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<pre class="moz-quote-pre">strtok</pre></td>
<td class="highlight-#deebff" colspan="1" data-highlight-colour="#deebff" title="Background color : Light blue 35%">2.0.0-1.8</td>
<td colspan="1"><br /></td>
<td colspan="1">See #Strings</td>
<td colspan="1"><br /></td></tr>
<tr>
<td colspan="1">
<pre class="moz-quote-pre">substr</pre></td>
<td colspan="1"><br /></td>
<td class="highlight-#e3fcef" colspan="1" data-highlight-colour="#e3fcef" title="Background color : Light green 35%">2.0.0-1.7</td>
<td colspan="1">See #Strings</td>
<td colspan="1"><br /></td></tr></tbody></table>



## Stack Traces

They are working as well as in V1. We use the kernel backtrace capability (BPF helper function).

<table class="wrapped"><colgroup> <col /> </colgroup>
<tbody>
<tr>
<th class="highlight-green" data-highlight-colour="green" title="Background colour : Green"><strong title="">DONE (2.0.0-1.6)</strong></th></tr></tbody></table>

## Management of Scratch Space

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
<td colspan="1">2.0.0-1.9</td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td>
<td colspan="1"><br /></td></tr></tbody></table>
<p>Various internal functions such as string manipulation functions and stack trace retrieval need temporary storage.&nbsp; The D language supports explicit allocation of some temporary storage (for the duration of a clause) using the alloca() function.&nbsp; This represents two distinct cases of scratch space needs.&nbsp; The legacy implementation used a rather simplistic but guaranteed approach: all storage requests were cumulative.&nbsp; This means that there was no reuse of any scratch space within the execution of an action.&nbsp; This made space management very easy but it also wasted space.</p>
<p>Since DTrace based on BPF uses entire clauses rather than actions as compilation units the waste of scratch space is more significant.&nbsp; On the other hand, the fact that strings have a known maximum size and given an upper limit for stack trace depth, we can determine a fixed storage size that is sufficient to satisfy the needs of string functions (even in the common case of nested function calls) and of stack trace retrieval functions.&nbsp; We also know that an expression cannot combine string functions and stack trace functions, so the same scratch space can be used to support both needs.</p>
<table class="wrapped"><colgroup> <col /> </colgroup>
<tbody>
<tr>
<th><strong title="">IN PROGRESS<br /></strong></th></tr></tbody></table>

## Output formatting
### Converting dtrace_eprobedesc_t into dtrace_datadesc_t
Description needed
**DONE (2.0.0-1.2)**

### Flow indent
Description needed
**DONE (2.0.0-1.2)**

## Providers
### dtrace (BEGIN, END, and ERROR)
**BEGIN and END probes**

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


**ERROR probe**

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
<td colspan="1">Kris</td></tr>
<tr>
<td colspan="1">Determine probe info</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1">Kris</td></tr>
<tr>
<td colspan="1">Implement trampoline</td>
<td colspan="1"><br /></td>
<td class="highlight-green" colspan="1" data-highlight-colour="green" title="Background colour : Green">2.0.0-1.5</td>
<td colspan="1"><br /></td>
<td colspan="1">Kris</td></tr></tbody></table>
	
### Timer based tracing (profile and tick)
**profile probes**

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
	
**tick probes**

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
	
### System call tracing (syscall)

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

### Function Boundary Tracing (FBT)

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
* Discover probe points: **DONE** in release 2.0.0-0.8	
* Create probes: **DONE** in release 2.0.0-0.8	
* Determine probe info: **DONE** in release 2.0.0-0.8	
* Implement trampoline: **DONE** in release 2.0.0-0.8	
* Standard DTrace probes: Provide the standard set of DTrace SDT probes. This requires a kernel patch. Where the first implementation of DTrace on Linux provided a DTrace-specific way to define SDT probes and kernel tracepoints were exposed using that same mechanism, DTrace in the current form will need to do the opposite: implement the DTrace SDT probes as kernel tracepoints. It may be possible to re-use some of the existing kernel tracepoints (possibly requiring argument mapping and translators).

### Userspace Process Tracing (pid and USDT)
#### pid probes

The implementation of the PID provider (function boundary tracing for userspace and arbitrary instruction tracing for userspace) is build upon the uprobes support provided by the Linux kernel through the perf event sub-system.  Because PID probes are grouped in process-specific providers whereas the underlying uprobes are inode based, a level of indirection is needed to implement PID probes in DTrace.  This is done by associating the process-specific probes with their corresponding uprobes based "real" probe (belonging to a generic, system-wide "pid" provider).  In other words, when a pid probe is requested for pid1234:a.out:func:entry, we first create a pid-provider probe pid:0x12ab:func:entry (representing the underlying uprobe) if it does not exist yet.  We then associate the pid1234:a.out:func:entry probe with that pid:0x12ab:func:entry probe.
<br>When the final probe program for that pid:0x12ab:func:entry probe is being constructed, clauses for all associated probes are included in the program, with a conditional preceding each to ensure the correct clauses are executed based on the PID of the process that triggered the probe.
<br>Additional changes that are needed for the pid provider include changing the notification mechanism for process death to use an eventfd so that the epoll_wait() that waits for trace buffer data will also be triggered for process death notifications.
* Discover probe points	**DONE** in release 2.0.0-1.5
* Create probes: **DONE** in release 2.0.0-1.5
* Implement dynamic provider creating: **DONE** in release 2.0.0-1.5
* Implement dynamic probe creation: **DONE** in release 2.0.0-1.5
* Implement probe and provider cleanup upon error during compilation: **DONE** in release 2.0.0-1.5
* Implement meta-probe support : **DONE** in release 2.0.0-1.5
* Determine probe info	: **DONE** in release 2.0.0-1.5
* Implement trampoline	: **DONE** in release 2.0.0-1.5
* Implement provider-controlled clause call code generation: **DONE** in release 2.0.0-1.5
* Probe cleanup	: **DONE** in release 2.0.0-1.5	
	
#### USDT Probes
* Discover probe points
* Create probes	
* Determine probe info	
* Implement trampoline	
* Probe cleanup

## Language implementation features
* Compilation of D clauses into BPF code: **DONE** in release 2.0.0-0.1	
* BPF probe program as trampoline to compiled D clauses: **DONE**  in release 2.0.0-0.1	
* Linking generated BPF code with pre-compiled BPF support functions: **DONE**  in release 2.0.0-1.0	
* Integration of the clause predicate as conditional into the main clause code: **DONE**  in release 2.0.0-1.2	
* Support probe specifications with wildcards: **DONE**  in release	2.0.0-1.2	
* Support more than one clause for a given probe: **DONE**  in release 2.0.0-1.2	
* Store the DTrace BPF context somewhere other than the BPF stack: **DONE**  in release 2.0.0-1.2	
* Provide correct buffer consumption semantics: **DONE** release 2.0.0-1.3	
* Use default action only for empty clause: **DONE** release 2.0.0-1.3	
	
	
## Compilation of D clauses into BPF code

DTrace on Linux is no longer using the in-kernel support code for DTrace and instead uses existing Linux kernel tracing features such as BPF.  The D compiler (primarily the code generator and the assembler) will now generate BPF code.  Whereas before clauses were divided into actions and each action was compiled into its own D program, the entire clause is now being compiled into BPF code.

The assembler requires modifications as well to handle BPF specific relocations and to account for the compilation of complete clauses.  Also, the disassembler needs to be modified to support and output BPF code.
**DONE (2.0.0-0.1)**

## BPF probe program as trampoline to compiled D clauses

BPF programs are invoked from trace event triggers with a probe type specific BPF context.  DTrace D clauses are expected to execute in a consistent context, especially because a single clause can be associated with probes of different types.  In order to support this configuration, a probe-specific trampoline is generated by the provider code, using the BPF context to populate a generic DTrace context.  Then it calls a predicate function (if the clause has a predicate), and if the predicate function returns true, the generated clause function is called.

**DONE (2.0.0-0.1)**

## Linking generated BPF code with pre-compiled BPF support functions

There are common code sequences that are necessary for the implementation of D code using BPF.  Things like retrieving the value of a variable of a particular kind, setting the value of a variable of a particular kind, string manipulation functions, etc.  Many of these can be implemented in C and compiled into BPF code.  These functions are linked together into the bpf_dlib.o ELF object.  These pre-compiled BPF support functions are referenced by dynamically generated BPF code as function calls to external functions.  This means that entries are added into the BPF symbol relocation table.  These are resolved during a special linking stage that is executed prior to loading the BPF programs into the kernel.

During this linking stage the relocation records that reference external symbols are processed.  The following high level mechanism is implemented:

    1. For each relocation record, determine the pre-compiled BPF support function symbol it references
    2. If the symbol has already been seen, continue with the next relocation record (goto step 1)
    3. If the symbol is new, do the following:
       a. Mark the symbol as seen
       b. Append the executable code for the symbol to the BPF program we are processing
       c. Process the relocation records for this symbol per the algorithm described here

At the conclusion of this recursive process, there should not be any unresolved symbols left.  The BPF program will contain all executable code necessary for executing the entire program.

**DONE (2.0.0-1.0)**


## Integration of the clause predicate as conditional into the main clause code

The predicate can perform most operations that the main clause code can do, including accessing variables of all three kinds and calling subroutines.  Many of these operations require access to the DTrace BPF context.  However, only the main program (dt_program) was being generated with the appropriate prologue code to ensure that BPF support functions would be able to operate in a consistent execution context.  While it would be possible to resolve this issue by generating the predicate as a function with prologue and epilogue as well, the more logical solution is to simply include the predicate in the main clause code as a conditional.  The main program becomes:

`PROLOGUE`
`if (!predicate), goto exit`
`MAIN PROGRAM CODE`
`EPILOGUE`
`exit: return 0`

**DONE (2.0.0-1.2)**


## Support probe specifications with wildcards

(See: DTrace D Compiler redesign)
**DONE (2.0.0-1.2)**


## Support more than one clause for a given probe

(See: DTrace D Compiler redesign)
**DONE (2.0.0-1.2)**


## Store the DTrace BPF context somewhere other than the BPF stack

The BPF JIT compiler generates code that depends on a single BPF stack (maximum size right now limited to 512 bytes) whereas the BPF interpreter provides a BPF stack for each function that is executing in a call chain.  So, for interpreted code, the BPF stack for each function in the call chain   The quite limited stack size for JIT-compiled code caused stack overrun conditions when executing D clauses because the DTrace BPF context (stored on the stack) was consuming too much precious stack space.

The solution is to decouple the DTrace BPF context from the DTrace machine state.  While the DTrace BPF context must still reside on the stack, the DTrace machine state can be stored elsewhere.  The choice has been made to use the 'mem' BPF map that is used to provide memory for the output buffer.  The first portion of the memory used for the map value is set aside to hole the DTrace machine state, and the remainder is for the output buffer.

**DONE (2.0.0-1.2)**

## Provide correct buffer consumption semantics

The processing of the trace buffers must adhere to specific DTrace buffer consumption semantics.  The buffer that contains the BEGIN probe trace data must be processed first, so that the BEGIN probe will always be reported first in output.  This means that we need to know what CPU the BEGIN probe fired on.  Similarly, the buffer that contains the END probe trace data must be processed last, so that the END probe will always be reported last in output.  This means we need to know what CPU the END probe fired on.

When processing the buffer for the BEGIN probe trace data it is important to also process any ERROR probe firings that relate to the BEGIN probe.  On the other hand, ERROR probe trace data that is found in that same buffer but that does not correspond to the BEGIN probe firing must be processed after the BEGIN probe processing completes.

**DONE (2.0.0-1.3)**

## Use default action only for empty clause

The "default action" is used for empty clauses.  After the BPF port, it was also used for clauses that were not empty but simply had no data-recording actions.  One can argue whether or not that is reasonable, but it is a significant departure from established precedent.  Rather reasonable scripts would perform very differently with the new behavior.  So, revert to the legacy behavior.  

**DONE (2.0.0-1.3)**


