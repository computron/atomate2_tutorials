# Learn atomate2: video tutorials and notebooks

[atomate2](https://github.com/materialsproject/atomate2) is an open-source library of computational materials science workflows, such as phonons, elastic constants and band structures. It runs them with machine-learned interatomic potentials (MLIPs) or with DFT codes such as VASP.

The course has four parts. You start by installing atomate2 on your laptop, and by the end you run MLIP and DFT jobs on a supercomputer. Each part has a video and a Jupyter notebook, so you can watch first and then run the same steps yourself.

**[Watch the full playlist on YouTube](https://www.youtube.com/playlist?list=PL7gkuUui8u7_r9bbgdjezqL-6DEfus10_)**

<table>
<tr>
<td width="48%" valign="top">
<a href="https://youtu.be/FqRqsFWf8Dw"><img src="https://img.youtube.com/vi/FqRqsFWf8Dw/maxresdefault.jpg" alt="Part 1 video: Install and run locally"></a>
</td>
<td valign="top">
<h3>Part 1: Install and run locally</h3>
<ul>
<li>Install atomate2 on your own computer</li>
<li>Run thermal and mechanical property simulations with MLIPs</li>
</ul>
<a href="https://youtu.be/FqRqsFWf8Dw"><b>Watch the video</b></a> &nbsp;|&nbsp; <a href="Part_1-Install_Run_MLIPs/Part_1-Install_And_Run_Locally.ipynb">Open the notebook</a>
</td>
</tr>
<tr>
<td valign="top">
<a href="https://youtu.be/ld3wV_Ms3BM"><img src="https://img.youtube.com/vi/ld3wV_Ms3BM/maxresdefault.jpg" alt="Part 2 video: MongoDB and high-throughput"></a>
</td>
<td valign="top">
<h3>Part 2: MongoDB and high-throughput</h3>
<ul>
<li>Connect atomate2 to a local MongoDB and to a free cloud database (MongoDB Atlas)</li>
<li>Run MLIP simulations on 16 structures and explore the results in MongoDB Compass</li>
</ul>
<a href="https://youtu.be/ld3wV_Ms3BM"><b>Watch the video</b></a> &nbsp;|&nbsp; <a href="Part_2-MongoDB_High_Throughput/Part_2-MongoDB_And_High_Throughput.ipynb">Open the notebook</a>
</td>
</tr>
<tr>
<td valign="top">
<a href="https://youtu.be/dRknShlZtMQ"><img src="https://img.youtube.com/vi/dRknShlZtMQ/maxresdefault.jpg" alt="Part 3 video: Workflow management with jobflow-remote"></a>
</td>
<td valign="top">
<h3>Part 3: Workflow management with jobflow-remote</h3>
<ul>
<li>Submit phonon workflows for the 16 structures (several hundred jobs) to a queue in MongoDB</li>
<li>Let a background runner execute them in parallel, and track, pause, resume and fix jobs</li>
<li>Find which structures are dynamically stable at 0 K</li>
</ul>
<a href="https://youtu.be/dRknShlZtMQ"><b>Watch the video</b></a> &nbsp;|&nbsp; <a href="Part_3-Workflow_Management/Part_3-Workflow_Management_With_Jobflow_Remote.ipynb">Open the notebook</a>
</td>
</tr>
<tr>
<td valign="top">
<a href="https://youtu.be/Ql1QbM3_81o"><img src="https://img.youtube.com/vi/Ql1QbM3_81o/maxresdefault.jpg" alt="Part 4 video: Running on a supercomputer"></a>
</td>
<td valign="top">
<h3>Part 4: Running on a supercomputer (MLIP &amp; DFT jobs)</h3>
<ul>
<li>Submit jobs from your notebook to a supercomputer over SSH and SLURM (NERSC Perlmutter as the example)</li>
<li>Run an MLIP relaxation, then VASP band structures and densities of states for AlN, AgCl and Al3V</li>
<li>Appendices cover passwordless login, running the runner on the supercomputer, and troubleshooting</li>
</ul>
<a href="https://youtu.be/Ql1QbM3_81o"><b>Watch the video</b></a> &nbsp;|&nbsp; <a href="Part_4-Running_On_A_Supercomputer/Part_4-Running_On_A_Supercomputer.ipynb">Open the notebook</a>
</td>
</tr>
</table>

## What you need

- A laptop with Python 3.12 or newer for Parts 1 to 3
- For Part 4, an account on a supercomputer with a SLURM queue, and a VASP license for the DFT section

Each part builds on the one before it, so start with Part 1.

## More resources

- [atomate2 documentation](https://materialsproject.github.io/atomate2/)
- [jobflow-remote documentation](https://matgenix.github.io/jobflow-remote/)
- [atomate2 school videos (March 2025)](https://lhumos.org/collection/0/680bb4d3e4b0f0d2028027c9)
- Questions: the [atomate2 support forum](https://matsci.org/c/atomate)
