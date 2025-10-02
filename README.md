<img src="media/image1.png" style="width:12.04583in;height:6.74931in"
alt="Uma imagem com círculo, design Os conteúdos gerados por IA poderão estar incorretos." /><img src="media/image2.png" style="width:3.44444in;height:1.3033in"
alt="Uma imagem com Tipo de letra, Gráficos, logótipo, captura de ecrã Os conteúdos gerados por IA poderão estar incorretos." />

Work Package 5

Deliverable D5.1

| **Deliverable Title**            | Open EDA Tool List                                                                                                                                                                                                                                                                                     |
|----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Due date of the Deliverable:** | M13                                                                                                                                                                                                                                                                                                    |
| **Lead Beneficiary:**            | TAU                                                                                                                                                                                                                                                                                                    |
| **Type**                         | Report                                                                                                                                                                                                                                                                                                 |
| **Authors:**                     | Joonas Multanen, TAU, <span class="mark">TODO</span>                                                                                                                                                                                                                                                   |
| **Reviewers**                    | <span class="mark">TODO: \[Name, Entity short time\]</span>                                                                                                                                                                                                                                            |
| **Dissemination Level**          | PU                                                                                                                                                                                                                                                                                                     |
| **Abstract**                     | This document provides recommendations for open-source EDA tools for three design flows in the following domains: Digital, Photonics, and Analog & Mixed Signal & RF. This document also describes a gap analysis to identify the state of the open-source software in comparison to commercial tools. |

Document Details

<span class="mark">TODO: REMOVE THIS FROM FINAL</span>

Proposed deadlines:

- TAU, document initial version complete **21<sup>st</sup> Sep. 2025**

  - flow described

  - tools listed

  - gap analysis filled

- Analog & Photonics initial version complete (see above): **12th Oct.
  2025**

  - **FOSSI chat public review here**

- (internal) Reviewer feedback: **19<sup>th</sup> Oct. 2025**

- Document 90% ready: **16<sup>th</sup> Nov**

  - **<span class="mark">All content in, sent to reviewers this
    day</span>**

- Reviewer feedback: **23rd Nov. 2025**

- Document finalized: **14th Dec. 2025**

<span class="mark">CEA, TAU, Sevilla: Digital</span>

<span class="mark">IHP, Barcelona: Analog/mixed/RF</span>

<span class="mark">TUe: Photonics, reviewers: IHP. Contact David from
CSIC (visiting TU/e now).</span>

<span class="mark">Public review in FOSSI chat</span>

Document Revision History 

| Version | Date      | Description of change | List of contributors(s) |
|---------|-----------|-----------------------|-------------------------|
| 1.0     | 29/8/2025 | Initial version       | Joonas Multanen (TAU)   |
|         |           |                       |                         |
|         |           |                       |                         |
|         |           |                       |                         |
|         |           |                       |                         |

Disclaimer** **

The information, documentation and figures available in this deliverable
are written by the "DECIDE: Democratizing European Chip Innovation and
Design Ecosystem”, from now on referred as EuroCDP, project’s consortium
under EC grant agreement 101218811, and do not necessarily reflect the
views of the European Commission. 

The European Commission is not liable for any use that may be made of
the information contained herein. 

Copyright notice 

<img src="media/image3.png" style="width:6.7625in;height:0.91458in"
alt="A group of logos on a black background AI-generated content may be incorrect." />©
2025 EuroCDP

Executive Summary

<span class="mark">Evaluation of open-source EDA tools for different
design flows.</span>

<span class="mark">The goal is to provide designers with guidelines on
the quality of open-source EDA tools compared to existing proprietary
solutions. This should help designers decide whether open-source EDA
tools are appropriate for their projects.</span>

<span class="mark">On the other hand, the gap analysis should provide
recommendations for improving the open-source EDA tool chain.</span>

<span class="mark">TODO: \[text\]</span>

Table of Contents

[1 Design Flows <span class="mark">(Describe typical flow in each
domain, explain stages)</span>
[9](#design-flows-describe-typical-flow-in-each-domain-explain-stages)](#design-flows-describe-typical-flow-in-each-domain-explain-stages)

[1.1 Digital [9](#digital)](#digital)

[**1.1.1** **Front-end Logic Design Flow**
[9](#front-end-logic-design-flow)](#front-end-logic-design-flow)

[**1.1.2** **Back-end Physical Design Flow**
[10](#back-end-physical-design-flow)](#back-end-physical-design-flow)

[1.2 Photonics [13](#photonics)](#photonics)

[1.3 Analog/Mixed Signal/RF
[14](#analogmixed-signalrf)](#analogmixed-signalrf)

[1.4 Assembly Design Kit (ADK) (<span class="mark">Should this flow be
included already in the M13 report?</span>)
[14](#assembly-design-kit-adk-should-this-flow-be-included-already-in-the-m13-report)](#assembly-design-kit-adk-should-this-flow-be-included-already-in-the-m13-report)

[<span class="mark">2</span> Tools <span class="mark">(List commercial +
OSS tools, their features/functionalities )</span>
[14](#tools-list-commercial-oss-tools-their-featuresfunctionalities)](#tools-list-commercial-oss-tools-their-featuresfunctionalities)

[2.1 Digital [14](#digital-1)](#digital-1)

[2.2 Photonics [24](#photonics-1)](#photonics-1)

[2.3 Analog/Mixed Signal/RF
[24](#analogmixed-signalrf-1)](#analogmixed-signalrf-1)

[<span class="mark">3</span> Gap Analysis <span class="mark">(Explain
how analysis was done, results. Compare a few representative cases OSS
vs. commercial)</span>
[24](#gap-analysis-explain-how-analysis-was-done-results.-compare-a-few-representative-cases-oss-vs.-commercial)](#gap-analysis-explain-how-analysis-was-done-results.-compare-a-few-representative-cases-oss-vs.-commercial)

[3.1 Digital [24](#digital-2)](#digital-2)

[3.2 Photonics [28](#photonics-2)](#photonics-2)

[3.3 Analog/Mixed Signal/RF
[28](#analogmixed-signalrf-2)](#analogmixed-signalrf-2)

[<span class="mark">4</span> Tool Recommendations
<span class="mark">(List recommended tools and arguments for
selection)</span>
[28](#tool-recommendations-list-recommended-tools-and-arguments-for-selection)](#tool-recommendations-list-recommended-tools-and-arguments-for-selection)

[4.1 Criteria [28](#criteria)](#criteria)

[4.2 Recommendations [28](#recommendations)](#recommendations)

[5 Conclusions [29](#conclusions)](#conclusions)

[5.1 Outlook [29](#outlook)](#outlook)

List of Figures

[Figure 1 -test [8](#_Toc199842546)](#_Toc199842546)

[Figure 2 - test 2 [9](#_Toc199842547)](#_Toc199842547)

List of tables

[Table 1- test [9](#_Toc199842538)](#_Toc199842538)

Glossary

<table>
<colgroup>
<col style="width: 43%" />
<col style="width: 17%" />
<col style="width: 39%" />
</colgroup>
<thead>
<tr class="header">
<th>Definition</th>
<th>Abbreviation</th>
<th>Definition</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>e.g. Design Platform</td>
<td><strong>DP</strong></td>
<td><p>A virtual platform offering easy cloud-based access to tools,
library and support services to accelerate development and reduce
time-to-market.</p>
<p>The design platform involves all key players and consists of a PCT
plus multiple DETs.</p>
<p>DP = PCT + DETs</p></td>
</tr>
<tr class="even">
<td>Application Specific Integrated Circuit</td>
<td><strong>ASIC</strong></td>
<td></td>
</tr>
<tr class="odd">
<td>Electronic Design Automation</td>
<td><strong>EDA</strong></td>
<td></td>
</tr>
<tr class="even">
<td>Hardware Description Language</td>
<td><strong>HDL</strong></td>
<td></td>
</tr>
<tr class="odd">
<td>Integrated Circuit</td>
<td><strong>IC</strong></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

# Design Flows <span class="mark">(Describe typical flow in each domain, explain stages)</span>

This section describes typical design flows in the domains of digital,
photonics and analog/mixed signal/RF design.

## Digital

<span class="mark">TODO: Describe steps/stages in a typical flow in this
domain.</span>

<span class="mark">TODO: Discuss where synthesis should go</span>

Electronic Design Automation (EDA) refers to the use of advanced
software and tools to design, simulate, and verify electronic systems
such as integrated circuits (ICs) and systems-on-chip (SoCs), including
processors and peripherals. Since modern ASICs consist of billions of
transistors, manual design is impractical and automation tool is
essential. Without EDA, the development of very large-scale integrated
circuits (VLSI) would be impossible.

Digital circuit design relies on EDA tools at every stage, from the
transistor level to system-level architectural exploration. The design
of a processing system often begins with system-level architectural
exploration, where designers evaluate different architectures and
performance tradeoffs before detailed implementation. This stage is
especially critical for designing complex, high-performance computing
systems such as graphics processors and server-class CPUs. Once the
architecture is defined, typically a Hardware Description Language (HDL)
is used to describe the hardware implementation. The implementation is
then taken through a backend physical design flow. Through a sequence of
design, verification, and optimization stages, this abstract description
is gradually transformed into a physical layout. The final deliverable
is a GDSII file, the industry standard format used by semiconductor
foundries to manufacture chips.

Chip design is broadly divided into front-end design (logic design,
including RTL development, functional verification, and synthesis) and
back-end design (synthesis, physical implementation processes such as
floorplan, placement, routing, static timing analysis and sign off).
While these domains often overlap, physical design tasks are generally
classified as back-end.

### **Front-end Logic Design Flow**

The front-end of Application Specific Integrated Circuit (ASIC) design
flow involves design steps where system architecture and functionality
are created to meet design requirements. The front-end. Whereas the
front-end does not necessarily require information about the underlying
technology, in the following physical design stage the implementation is
mapped onto fabricable components..

1.  Chip Specification/Requirements

The specification defines the chip’s intended behavior and requirements
for attributes such as performance, power efficiency, silicon area and
reliability. These requirements guide the design process and typically
the architectural exploration described in the next stage involves
methods to model the attributes of design candidates on various accuracy
levels.

2.  Early Software Development (“Left-Shifting”)

3.  Architectural Design Space Exploration (System-level
    Design/Simulation/Modeling)

<span class="mark">TODO: Keyword “left-shifting” as a use-case for
modeling</span>

System-level simulation and architectural exploration form the earliest
stage of chip design focusing on the high-level structure, components
functionality, performance, and architecture decisions. It provides
blueprint of the chip design, guiding designers on component selections,
defining instruction set architecture (ISA) in the case of programmable
devices, memory hierarchies, clocking, interfaces, communication
protocol, data paths, performance and power budget before detailed RTL
design begins. At this stage system-level view is created which details
how chip should operate, considering:

- **Component requirements:** CPUs, GPUs, accelerators, caches, memory
  hierarchy, interconnects and peripherals.

- **Clock frequencies:** Determine operating speed of each component to
  meet performance goal.

- **Power, performance and area:** Estimating power consumption,
  throughput and area to ensure design feasibility.

- **Data flow:** Defines how data flows through the chip.

During this stage architectural choices before RTL implementation is
verified and explore the tradeoffs between area, power and performance.

4.  Register Transfer Level (RTL) Design

The RTL stage is where high level specifications of a chip are
translated into hardware implementation typically in the form of an HDL
such as VHDL, Verilog or SystemVerilog. The hardware descriptions can be
produced by high-level synthesis (HLS) tools, written manually or
integrated as existing IP blocks.

<span class="mark">TODO: Mention typical languages used for HLS</span>

5.  Functional verification

Following RTL design, functional verification ensures that the RTL
design performs according to specification focusing on logic
correctness, data flow, and module interactions. Code analysis
(linting), RTL simulation (utilizing assertions and methodologies such
as UVM) and coverage analysis.

### **Back-end Physical Design Flow**

Physical design, also referred to as the back-end process, is the stage
where the actual layout of the ASIC is generated. During this phase, the
RTL or gate-level netlist is transformed into the final GDSII file for
fabrication and undergoes signoff checks to ensure the design meets all
specifications. The back-end ASIC development flow is further
sub-divided into the following sections.

1.  Synthesis

Synthesis is the process of converting a high-level RTL (Verilog,
SystemVerilog, or HLS output) description of a design into a gate-level
netlist that can be physically implemented on silicon. Synthesis takes
the RTL code (.v or .sv files) along with standard cell libraries that
include timing and other information from constraints files, physical
dimensions and metal layer details (.lef files), and other constraint
files and converts the behavioral or dataflow description into optimized
real physical standard cells.

**Key Features:**

- Logic optimization at gate level while meeting functional correctness.

- Area, power and timing trade-offs.

- Constraint driven synthesis using SDC files.

Formal Verification

Formal verification is a method of proving the correctness of a hardware
design mathematically, rather than relying solely on simulation. It
detects bugs or design errors which may not appear in simulation that
verifies critical properties like protocol compliance, timing
constraints, correct data flow and control logic.

**Methods**

- Assertion based verification, property checking.

- Logic equivalence checking (LEC): Verifies that RTL and synthesized
  gate-level netlist (or two netlists from different stages of the
  backend flow) behave identically ensuring synthesis and optimizations
  have not altered intended functionality.

2.  Static Timing Analysis (STA)

Static Timing Analysis is a timing verification technique used in
digital design to ensure that a circuit meets its timing constraints
such as if data path meet setup and hold timing requirements. It
verifies timing correctness of a design after synthesis and during
back-end (post-placement and routing). Functionalities of STA:

- Calculates propagation delay

- Checks set and hold time violations

- Check clock skew/jitter effects

- Checks multicycle and feasible paths

3.  Design for Test (DFT)

DFT insertion is performed after synthesis and before physical design.
This stage involves adding hardware components like scan chains,
compression logic, and MBIST/LBIST structures into the gate-level
netlist. This ensures the final chip can be efficiently tested for
manufacturing defects. After DFT insertion, design goes through DFT
verification:

- Scan chain verification (connectivity check).

- Automatic Test Pattern Generation (ATPG) and Fault simulation
  (generate and validate test patterns).

- Coverage analysis (measure testability quality).

- Timing/area validation (ensure DFT logic doesn’t break constraints).

- MBISt/LBIST verification (for memories and logic block).

4.  Floor Planning

> Floorplanning establishes initial high level chip layout by dividing
> the die into physical partitions, shaping them to meet area and
> data/control flow requirements, and roughly assigning pins and ports
> for later placement and routing. It:

- Define core area and I/O placement.

- Allocate space for macros, memories, and standard cells.

- Plan clock tree and power distribution.

5.  Placement

Placement positions standard cells, macros, and IP blocks within the
floorplan to minimize wire length, reduce congestion, and optimize
timing and power. No actual routing is done, but global routing
estimates wire length and congestion. Modern placement engines can use
switching activity (SAIF/VCD) information to optimize placement for
lower dynamic power.

6.  Clock Tree Synthesis (CTS)

Clock Tree Synthesis distributes the clock across the chip with minimal
skew and latency using buffers. Its goals are optimal clock timing and
reduced skew, and since clocks toggle most frequently, the clock tree
can in some designs account for over 75% of dynamic power. Its main task
is to:

- Generate clock buffers and routing.

- Balance arrival times at flip-flops

7.  Routing

Routing connects all cells and macros according to the netlist across
multiple metal layers using detailed routing algorithms. Global routing
defines rough paths, while detailed routing assigns precise metal
tracks, optimizing for timing, signal integrity, and minimal DRC
violations. Multiple iterations ensure efficient, legal routes with
minimal detours.

8.  Physical Layout Verification

While logic verification ensures correct functionality, physical
verification ensures layout is correct. Physical verification involves
checking design for manufacturability, reliability, and electrical
issues. Such checks include:

- **DRC (Design Rule Check):** It checks against rules set by chip
  foundries to ensure layout is manufacturable such as checking for
  minimum allowed spacing between metal layers.

- **Layout Versus Schematic (LVS):** It verifies the design’s
  functionality by generating a netlist from the layout and comparing it
  with the schematic netlist.

- **Electrical Rule Check (ERC):** It ensures proper power/ground
  connections and that signal transition time (slew), capacitive loads,
  and fanouts are within limits.

- **Other checks:** Electromigration, ESD, antenna violations, shorts,
  opens, floating nets, pattern match violations.

9.  Parasitic- RC (resistance-capacitance) Extraction and Timing
    Verification

RC extraction converts the layout into a resistance-capacitance network
for post-layout analysis. Static Timing Analysis (STA) use this
extracted RC networks that verifies that the chip meets its timing,
frequency, and power-performance goals, ensuring all setup and hold
constraints are satisfied.

10. Signoff / Tape-out

Signoff is the final stage of ASIC implementation that finalizes the
ASIC design for manufacturing, occurring after all physical and timing
verifications are complete. This step, also called design tape-out,
ensures the design is ready for fabrication. Its tasks include:

- Complete physical and timing verification.

- Generate the final GDSII files for the foundry.

- Confirm that the design meets all layout, electrical, and timing
  rules.

The finalized GDSII layout is handed over to the chip foundry for
fabrication, marking the end of the design phase.

## Photonics

<span class="mark">TODO: Describe steps/stages in a typical flow in this
domain.</span>

## Analog/Mixed Signal/RF

<span class="mark">TODO: Describe steps/stages in a typical flow in this
domain.</span>

## Assembly Design Kit (ADK) (<span class="mark">Should this flow be included already in the M13 report?</span>)

## PDKs

# Tools <span class="mark">(List commercial + OSS tools, their features/functionalities )</span>

<span class="mark">TODO: Describe what this section is about.</span>

## Digital

As semiconductor technology advances, design challenges such as power
optimization, efficiency, cost, and size have become increasingly
significant. To overcome such challenges, specialized EDA tools are
applied at each stage of the design flow. Over the past few decades, a
few major EDA companies have dominated the market, but due to the high
cost of licensing, open-source alternatives are increasingly gaining
popularity. Various open source and commercial tools are available in
the market which are listed below that covers complete design flow from
system level architectural exploration to tape out.

<table>
<colgroup>
<col style="width: 21%" />
<col style="width: 78%" />
</colgroup>
<thead>
<tr class="header">
<th>Tools</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td colspan="2"><ol type="1">
<li><p>System-Level</p></li>
</ol></td>
</tr>
<tr class="even">
<td colspan="2"><p>Design &amp; Architecture Exploration: Simulator,
Virtual Prototyping</p>
<blockquote>
<p>Explore architecture choices, performance, and memory hierarchy
before RTL is written.</p>
</blockquote></td>
</tr>
<tr class="odd">
<td>Gem5</td>
<td>Full-system, modular, multi-ISA computer architecture simulator for
design-space exploration.</td>
</tr>
<tr class="even">
<td>Renode</td>
<td>Generic and open source machine emulator</td>
</tr>
<tr class="odd">
<td>QEMU</td>
<td>machine &amp; userspace emulator and virtualizer.</td>
</tr>
<tr class="even">
<td>SST</td>
<td>Explore innovations in highly concurrent systems where the ISA,
microarchitecture, and memory interact with the programming model and
communications system.</td>
</tr>
<tr class="odd">
<td>Spike</td>
<td>RISC-V ISA Simulator.</td>
</tr>
<tr class="even">
<td>noxim</td>
<td>Network on Chip Simulator.</td>
</tr>
<tr class="odd">
<td>SimEng</td>
<td>HPC Simulation Engine. Fast, easily modifiable, cycle-level CPU
simulator framework</td>
</tr>
<tr class="even">
<td>muchiSim</td>
<td>Simulator framework for analysis of performance, energy consumption,
area and cost of multi-node multi-chiplet tile-based manycore
designs.</td>
</tr>
<tr class="odd">
<td>Ramulator</td>
<td>Modular, and extensible cycle-accurate DRAM simulator.</td>
</tr>
<tr class="even">
<td>Switchboard</td>
<td>HW/SW Co-sim</td>
</tr>
<tr class="odd">
<td colspan="2">Power Estimation</td>
</tr>
<tr class="even">
<td>McPAT</td>
<td>Model timing, Area and Power.</td>
</tr>
<tr class="odd">
<td colspan="2"><ol start="2" type="1">
<li><p>Front-End Design</p></li>
</ol></td>
</tr>
<tr class="even">
<td colspan="2">IP integration</td>
</tr>
<tr class="odd">
<td>Kactus2</td>
<td>Toolset for designing SoCs, easier IP reusability and integration
for both hardware and software.</td>
</tr>
<tr class="even">
<td>AMD Vivado IP integrator</td>
<td>COMMERCIAL</td>
</tr>
<tr class="odd">
<td>Arteris Magillem connectivity</td>
<td>COMMERCIAL</td>
</tr>
<tr class="even">
<td>Synopsys coreAssembler</td>
<td>COMMERCIAL</td>
</tr>
<tr class="odd">
<td colspan="2">Domain - specific Accelerator, Generator, ASIP Design,
HLS Framework / HW-SW Co-design</td>
</tr>
<tr class="even">
<td>OpenASIP</td>
<td>Application-specific instruction-set processor (ASIP) toolset</td>
</tr>
<tr class="odd">
<td>Chipyard</td>
<td>Agile RISC-V SoC Design Framework</td>
</tr>
<tr class="even">
<td>Codeasip studio</td>
<td>COMMERCIAL</td>
</tr>
<tr class="odd">
<td>Synopsys ASIP Designer</td>
<td>COMMERCIAL</td>
</tr>
<tr class="even">
<td>PandA-bambu</td>
<td>High-level synthesis HLS Framework and HW/SW co-design</td>
</tr>
<tr class="odd">
<td>PipelineC</td>
<td>HLS using C</td>
</tr>
<tr class="even">
<td>SystemC/TLM</td>
<td>System design and modeling. <mark>?</mark></td>
</tr>
<tr class="odd">
<td>XLS</td>
<td>HLS framework</td>
</tr>
<tr class="even">
<td>Siemens Catapult</td>
<td>COMMERCIAL</td>
</tr>
<tr class="odd">
<td>AMD Vitis</td>
<td>COMMERCIAL</td>
</tr>
<tr class="even">
<td>Cadence Stratus</td>
<td>COMMERCIAL</td>
</tr>
<tr class="odd">
<td>Dynamatic</td>
<td>HLS with dynamic scheduling</td>
</tr>
<tr class="even">
<td>CIRCT</td>
<td>A collection of HLS and HW generation tools.</td>
</tr>
<tr class="odd">
<td>RgGen</td>
<td>Register Generator. code generation tool for ASIC/IP/FPGA/RTL
engineers</td>
</tr>
<tr class="even">
<td>OpenRAM</td>
<td>SRAM generator for ASICs, Python framework to create the layout,
netlists, timing and power models, placement and routing models, and
other views necessary to use SRAMs in ASIC design.</td>
</tr>
<tr class="odd">
<td>bsg_fakeram</td>
<td>Generate black-boxed SRAMs</td>
</tr>
<tr class="even">
<td>Lake</td>
<td>Synthesizable memory generator</td>
</tr>
<tr class="odd">
<td>Arteris Magillem Registers</td>
<td>COMMERCIAL</td>
</tr>
<tr class="even">
<td colspan="2">HDL Design - Toolchain</td>
</tr>
<tr class="odd">
<td>Amaranth (nMigen)</td>
<td>Toolchain for developing hardware based on synchronous digital logic
using the Python</td>
</tr>
<tr class="even">
<td>Chisel</td>
<td></td>
</tr>
<tr class="odd">
<td colspan="2">RTL Simulation</td>
</tr>
<tr class="even">
<td>Verilator</td>
<td>SystemVerilog simulator and lint system</td>
</tr>
<tr class="odd">
<td>GHDL</td>
<td>VHDL analyzer, compiler, simulator and synthesizer.</td>
</tr>
<tr class="even">
<td>Icarus Verilog</td>
<td>Verilog compiler Simulator</td>
</tr>
<tr class="odd">
<td>NVC</td>
<td>VHDL compiler and simulaton</td>
</tr>
<tr class="even">
<td>Surelog</td>
<td>Linter, Simulator, Synthesis tool, Formal tools can use this
front-end</td>
</tr>
<tr class="odd">
<td>Synlig</td>
<td>SystemVerilog synthesis tool that uses Surelog as a SystemVerilog
2017 preprocessor, parser and elaborator, with Yosys as a framework for
synthesis.</td>
</tr>
<tr class="even">
<td>essent</td>
<td>High-performance RTL(FIRRTL)simulator (cycel-accurate RTL
simulators</td>
</tr>
<tr class="odd">
<td>Cadence Xcelium</td>
<td></td>
</tr>
<tr class="even">
<td>Synopsys VCS</td>
<td></td>
</tr>
<tr class="odd">
<td>Siemens Questa One Sim</td>
<td></td>
</tr>
<tr class="even">
<td>AMD Vivado simulator</td>
<td></td>
</tr>
<tr class="odd">
<td colspan="2">Waveform Viewer</td>
</tr>
<tr class="even">
<td>GtkWave</td>
<td>GTK+ based VCD waveform viewer</td>
</tr>
<tr class="odd">
<td>Surfer</td>
<td>Extensible and snappy waveform viewer, web interface.</td>
</tr>
<tr class="even">
<td>fstdumper</td>
<td>Verilog VPI module to dump FST (Fast Signal Trace) databases</td>
</tr>
<tr class="odd">
<td>d3wave</td>
<td>D3.js based wave (signal) visualizer (web interface)</td>
</tr>
<tr class="even">
<td>simview</td>
<td>Text-based SystemVerilog design browser and waveform viewer</td>
</tr>
<tr class="odd">
<td>Sooty</td>
<td>Graphical command-line tool for visualizing vdc waveforms from
hardware simulations, as a substitute for waveform visualizers like
Verdi and GTKWave</td>
</tr>
<tr class="even">
<td>Verdi</td>
<td></td>
</tr>
<tr class="odd">
<td>WaveView</td>
<td></td>
</tr>
<tr class="even">
<td>XCelium</td>
<td></td>
</tr>
<tr class="odd">
<td colspan="2">Linter</td>
</tr>
<tr class="even">
<td>SVA Lint</td>
<td>Linter for SystemVerilog Assertions (SVA)</td>
</tr>
<tr class="odd">
<td>Linty HDL Designer</td>
<td>Linter for VHDL, Verilog, SystemVerilog, Tcl</td>
</tr>
<tr class="even">
<td>PySlint</td>
<td>Python based SystemVerilog linter for testbenches, UVM, DPI and
SVA.</td>
</tr>
<tr class="odd">
<td>svlint</td>
<td>SystemVerilog linter compliant with IEEE1800-2017</td>
</tr>
<tr class="even">
<td>Verible</td>
<td>SystemVerilog developer tools, including a parser, style-linter, and
formatter.</td>
</tr>
<tr class="odd">
<td>Synopsys Spyglass</td>
<td></td>
</tr>
<tr class="even">
<td colspan="2">Verification Framework, Formal Verification</td>
</tr>
<tr class="odd">
<td>OSVVM</td>
<td>VHDL verification framework, utility library, verification component
library, and a simulator independent scripting flow.</td>
</tr>
<tr class="even">
<td>ABC</td>
<td>A System for Sequential Synthesis and Verification.</td>
</tr>
<tr class="odd">
<td>mcy</td>
<td>Mutation coverage</td>
</tr>
<tr class="even">
<td>cvc5</td>
<td>Inside Yosys or SymbiYosys</td>
</tr>
<tr class="odd">
<td>AutoSVA</td>
<td>Automatically generate formal testbenches for unit-level RTL
verification.</td>
</tr>
<tr class="even">
<td>AutoCC</td>
<td>Frontend for JG/SBY to automatically discover covert channels in
time-shared hardware.</td>
</tr>
<tr class="odd">
<td>sby</td>
<td>Front-end for Yosys-based formal verification flows.</td>
</tr>
<tr class="even">
<td>cocotb</td>
<td>Testbench environment for verifying VHDL and SystemVerilog RTL using
Python.</td>
</tr>
<tr class="odd">
<td>Synopsys VC Formal</td>
<td></td>
</tr>
<tr class="even">
<td>Cadence Jasper</td>
<td></td>
</tr>
<tr class="odd">
<td>Siemens Questa One</td>
<td></td>
</tr>
<tr class="even">
<td>Cadence Conformal</td>
<td></td>
</tr>
<tr class="odd">
<td>Synopsys Formality</td>
<td></td>
</tr>
<tr class="even">
<td>Siemens FormalPro</td>
<td></td>
</tr>
<tr class="odd">
<td>eqy</td>
<td></td>
</tr>
<tr class="even">
<td colspan="2">Testing</td>
</tr>
<tr class="odd">
<td>VUnit</td>
<td>Unit testing framework for VHDL/SystemVerilog.</td>
</tr>
<tr class="even">
<td colspan="2">DFT</td>
</tr>
<tr class="odd">
<td>Fault</td>
<td>Automatic test pattern generation for netlists, scan chain
stitching, synthesis scripts</td>
</tr>
<tr class="even">
<td>ATALANTA</td>
<td><strong>Automatic test pattern generator for stuck-at faults in
combinational circuits</strong></td>
</tr>
<tr class="odd">
<td>Fenice</td>
<td><strong>Customizable fault-simulation and gate-level editing library
for sequential circuits</strong></td>
</tr>
<tr class="even">
<td>HOPE</td>
<td><strong><u>Fault</u> simulation and test pattern generation in
digital circuits</strong></td>
</tr>
<tr class="odd">
<td colspan="2"><ol start="3" type="1">
<li><p>Back-End: Physical Design</p></li>
</ol></td>
</tr>
<tr class="even">
<td colspan="2">RTL2GDS / netlist GDS</td>
</tr>
<tr class="odd">
<td>OpenROAD FlowScript</td>
<td>Autonomous digital design flow from RTL to GDSII.</td>
</tr>
<tr class="even">
<td>LibreLane</td>
<td>Extensible digital RTL2GDS flow</td>
</tr>
<tr class="odd">
<td>Silicon Compiler</td>
<td>Modular build system for hardware.</td>
</tr>
<tr class="even">
<td>mflowgen</td>
<td>Flow management framework for digital ASIC design, automate and
orchestrate tool flows from RTL to GDSII, integrating multiple EDA tools
in a flexible, modular pipeline.</td>
</tr>
<tr class="odd">
<td>AMD Vivado Design suite</td>
<td></td>
</tr>
<tr class="even">
<td>Siemens Aprisa</td>
<td></td>
</tr>
<tr class="odd">
<td>Synopsys Fusion Compiler</td>
<td></td>
</tr>
<tr class="even">
<td>Cadence Innovus plus</td>
<td></td>
</tr>
<tr class="odd">
<td colspan="2">Synthesis</td>
</tr>
<tr class="even">
<td>Yosys</td>
<td>Verilog RTL synthesis</td>
</tr>
<tr class="odd">
<td>LSOracle</td>
<td>Framework developed on the top of EPFL logic synthesis libraries to
unlock efficient logic manipulation by using different logic optimizers.
Input:RTL (Verilog/flattened) or BLIF/gate-level netlist from Yosys</td>
</tr>
<tr class="even">
<td>Naja eda</td>
<td>Structural Netlist API for EDA post synthesis flow development</td>
</tr>
<tr class="odd">
<td>Cadence Genus</td>
<td></td>
</tr>
<tr class="even">
<td>Synopsys Design compiler</td>
<td></td>
</tr>
<tr class="odd">
<td>AMD Vivado logic synthesis</td>
<td></td>
</tr>
<tr class="even">
<td>Precision RTL</td>
<td></td>
</tr>
<tr class="odd">
<td>Oasys-RTL</td>
<td></td>
</tr>
<tr class="even">
<td colspan="2">Floorplan, Place &amp; Route</td>
</tr>
<tr class="odd">
<td>Coriolis</td>
<td>Database, placement and routing tool for VLSI design</td>
</tr>
<tr class="even">
<td>LibrEDA</td>
<td>Placement algorithms.</td>
</tr>
<tr class="odd">
<td>Qrouter</td>
<td>Multi-level, over-the-cell maze router</td>
</tr>
<tr class="even">
<td>Qflow</td>
<td>Digital synthesis flow using Verilog or VHDL.</td>
</tr>
<tr class="odd">
<td>RePIAce</td>
<td>Global placement tool</td>
</tr>
<tr class="even">
<td>DREAMPlace</td>
<td>Deep learning toolkit-enabled VLSI placement.</td>
</tr>
<tr class="odd">
<td>Synopsys IC Compiler II</td>
<td></td>
</tr>
<tr class="even">
<td>Cadence Innovus</td>
<td></td>
</tr>
<tr class="odd">
<td>AMD Vivado Implementation</td>
<td></td>
</tr>
<tr class="even">
<td colspan="2">CTS</td>
</tr>
<tr class="odd">
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td></td>
</tr>
<tr class="odd">
<td colspan="2">Layout Editor, Physical verification: Netlist (Compare,
verification)</td>
</tr>
<tr class="even">
<td>Glade</td>
<td>Glade = GTK+ Layout Design Editor, Gds, Lef And Def Editor – layout
and schematic editor, DRC, extraction, LVS.</td>
</tr>
<tr class="odd">
<td>Klayout</td>
<td>Mask layout tool</td>
</tr>
<tr class="even">
<td>Magic</td>
<td>IC layout, extraction, DRC</td>
</tr>
<tr class="odd">
<td>Synopsys Mask Solution</td>
<td></td>
</tr>
<tr class="even">
<td>IRSIM</td>
<td>Switch-level simulation.</td>
</tr>
<tr class="odd">
<td>Netgen</td>
<td>Netlist management system: LVS tool for comparing SPICE or verilog
netlists.</td>
</tr>
<tr class="even">
<td>CVC</td>
<td>Circuit Validity Checker. Voltage aware ERC checker for CDL
netlists</td>
</tr>
<tr class="odd">
<td></td>
<td></td>
</tr>
<tr class="even">
<td colspan="2">Power estimation &amp; Timing Analyzer</td>
</tr>
<tr class="odd">
<td>OpenSTA</td>
<td>Gate level static timing verifier, analyzer.</td>
</tr>
<tr class="even">
<td>OpenTimer</td>
<td>High-Performance Static Timing Analysis Tool for VLSI Systems</td>
</tr>
</tbody>
</table>

<table style="width:100%;">
<colgroup>
<col style="width: 13%" />
<col style="width: 11%" />
<col style="width: 10%" />
<col style="width: 15%" />
<col style="width: 10%" />
<col style="width: 13%" />
<col style="width: 24%" />
</colgroup>
<thead>
<tr class="header">
<th>Tool</th>
<th colspan="6">System Level: Features</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Design &amp; Architecture Exploration</td>
<td><strong>ISA Support</strong></td>
<td><strong>Full-System Simulation</strong></td>
<td><strong>Subsystem Simulation</strong></td>
<td><strong>Cycle-Accurate</strong></td>
<td><strong>Extensibility</strong></td>
<td><strong>Use Case</strong></td>
</tr>
<tr class="even">
<td>Gem5</td>
<td>✅ ARM, x86, RISC-V, SPARC, MIPS</td>
<td>✅</td>
<td>✅</td>
<td>✅</td>
<td><p>✅</p>
<p>Highly Modular</p></td>
<td>CPU/memory architecture research</td>
</tr>
<tr class="odd">
<td>Renode</td>
<td>✅<br />
ARM, RISC-V, MIPS, PPC, SPARC, OpenRISC, RX</td>
<td>✅</td>
<td>✅</td>
<td>❌ Functional only</td>
<td><p>✅</p>
<p>Can co-sim</p></td>
<td>Firmware bring-up, embedded HW/SW co-dev</td>
</tr>
<tr class="even">
<td>QEMU</td>
<td>✅ ARM, x86, RISC-V, MIPS, PPC, SPARC and more</td>
<td>✅</td>
<td>✅</td>
<td><p>❌</p>
<p>Functional, JIT based</p></td>
<td>Limited</td>
<td>OS bring-up, virtualization, fast regression</td>
</tr>
<tr class="odd">
<td>SST</td>
<td>Depends</td>
<td>✅</td>
<td>✅</td>
<td>Depends</td>
<td><p>✅</p>
<p>Highly Modular, co-sim framework</p></td>
<td>Multi-component heterogeneous system simulation</td>
</tr>
<tr class="even">
<td>SystemC/TLM</td>
<td>❌</td>
<td>✅(If modeled)</td>
<td>✅</td>
<td>Depends</td>
<td><p>✅</p>
<p>Standardized (IEEE 1666, TLM-2.0)</p></td>
<td>Virtual prototyping, IP modeling, HW/SW integration</td>
</tr>
<tr class="odd">
<td>Spike</td>
<td>✅ RISC-V only</td>
<td><p>❌</p>
<p>ISA level</p></td>
<td>Limited</td>
<td>❌</td>
<td>❌</td>
<td>RISC-V ISA compliance &amp; functional verification</td>
</tr>
<tr class="even">
<td>noxim</td>
<td>❌</td>
<td>❌</td>
<td><p>✅</p>
<p>NOC</p></td>
<td>❌</td>
<td>Limited</td>
<td>NoC research &amp; interconnect exploration</td>
</tr>
<tr class="odd">
<td>SimEng</td>
<td>✅<br />
ARM</td>
<td>❌</td>
<td><p>✅</p>
<p>CPU pipelines, caches</p></td>
<td>❌</td>
<td>Limited</td>
<td>CPU pipeline/microarchitecture studies</td>
</tr>
<tr class="even">
<td>muchiSim</td>
<td><p>✅</p>
<p>RISC-V</p></td>
<td>❌</td>
<td><p>✅</p>
<p>Multicore pipelines</p></td>
<td>❌</td>
<td>Limited</td>
<td>Multicore CPU architecture research</td>
</tr>
<tr class="odd">
<td>Ramulator</td>
<td>❌</td>
<td>❌</td>
<td><p>✅</p>
<p>DRAM standards</p></td>
<td>❌</td>
<td><p>✅</p>
<p>Used standalone or with gem5/SST</p></td>
<td>Memory controller/DRAM architecture research</td>
</tr>
<tr class="even">
<td>Switchboard</td>
<td>❌</td>
<td>❌</td>
<td><p>✅</p>
<p>Connects subsystems: FPGA, RTL, SW models</p></td>
<td>❌</td>
<td><p>✅</p>
<p>Integration framework</p></td>
<td>HW/SW co-simulation, connecting simulators/IPs</td>
</tr>
<tr class="odd">
<td>IP integration &amp; Power Estimation</td>
<td><strong>Subsystem Modeling</strong></td>
<td><strong>Power Estimation</strong></td>
<td><strong>Area &amp; TimingEstimation</strong></td>
<td><strong>GUI</strong></td>
<td><strong>IP Packaging, System Integration &amp; Doc gen</strong></td>
<td><strong>Use Case</strong></td>
</tr>
<tr class="even">
<td>Kactus2</td>
<td>✅</td>
<td>❌</td>
<td>❌</td>
<td>✅</td>
<td>✅</td>
<td>IP packaging &amp; SoC assembly</td>
</tr>
<tr class="odd">
<td>McPAT</td>
<td>✅</td>
<td>✅</td>
<td>✅</td>
<td>❌</td>
<td>❌</td>
<td>PPA analysis</td>
</tr>
</tbody>
</table>

| Tool                                                                                   | Front-End: Features         |                                           |                     |                    |             |                |                                                   |
|----------------------------------------------------------------------------------------|-----------------------------|-------------------------------------------|---------------------|--------------------|-------------|----------------|---------------------------------------------------|
| Domain - specific Accelerator, Generator, ASIP Design, HLS Framework (HW/SW Co-design) | **Input**                   | **Output**                                | **Accelerator/HLS** | **Memory Gen**     | **RTL Gen** | **Extensible** | **Use Case**                                      |
| OpenASIP                                                                               | ISA spec                    | Custom CPU RTL + compiler                 | ✅                  | ASIP generator     | ✅          | ✅             | Custom CPUs with domain-specific ISAs             |
| Chipyard                                                                               | Chisel (Scala)              | RISC-V SoC RTL (Rocket, BOOM, accel.)     | ✅                  | SoC generator      | ✅          | ✅             | Full SoC + accelerator prototyping                |
| PandA-bambu                                                                            | C/C++                       | RTL (VHDL/Verilog)                        | ✅                  | ❌                 | ✅          | Limited        | Accelerator RTL from C code                       |
| PipelineC                                                                              | Restricted C                | Verilog/VHDL                              | ✅                  | ❌                 | ✅          | Limited        | FPGA pipelines, streaming accelerators            |
| XLS                                                                                    | DSLX, C++ IR                | RTL (Verilog)                             | ✅                  | ❌                 | ✅          | ✅             | Verified HLS, accelerator design                  |
| Dynamatic                                                                              | C/C++ (LLVM IR)             | RTL (handshaking dataflow circuits)       | ✅                  | ❌                 | ✅          | Limited        | Dataflow accelerators                             |
| CIRCT                                                                                  | MLIR/LLVM IR, FIRRTL, Calyx | RTL/IR                                    | ✅                  | ❌                 | ✅          | ✅             | Build new HLS/EDA tools                           |
| RgGen                                                                                  | YAML/JSON                   | RTL, SW headers, UVM models               | ❌                  | Register generator | ✅          | ✅             | Auto-generate register blocks                     |
| OpenRAM                                                                                | Config + PDK                | SRAM GDSII, netlist, Verilog/SPICE models | ❌                  | ✅                 | ❌          | ✅             | Generate ASIC SRAM macros                         |
| bsg_fakeram                                                                            | Config                      | RTL behavioral RAM models                 | ❌                  | ✅                 | ❌          | Limited        | FPGA/verification memory stubs (Fake SRAM models) |
| Lake                                                                                   | Config                      | RTL/ macro buffers                        | ✅                  | ✅                 | ❌          | Limited        | Specialized memory/buffer IP for accelerators     |

<table>
<colgroup>
<col style="width: 10%" />
<col style="width: 10%" />
<col style="width: 13%" />
<col style="width: 19%" />
<col style="width: 10%" />
<col style="width: 11%" />
<col style="width: 9%" />
<col style="width: 15%" />
</colgroup>
<thead>
<tr class="header">
<th>Tools</th>
<th colspan="7">Features</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>HDL Toolchain</td>
<td><strong>Host Language</strong></td>
<td><strong>Generates Synthesizable Verilog</strong></td>
<td><strong>Parametric/Reusable Design</strong></td>
<td><strong>Built-in Simulation</strong></td>
<td><strong>Ecosystem Integration</strong></td>
<td><strong>Large-Scale ASIC/SoC</strong></td>
<td><strong>Use Case</strong></td>
</tr>
<tr class="even">
<td>Amaranth (nMigen)</td>
<td>Python</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td>Rapid prototyping, FPGA IP blocks, teaching, Not widely used in ASIC
flow.</td>
</tr>
<tr class="odd">
<td>Chisel</td>
<td>Scala</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td>ASIC/SoC research, parameterized CPU/accelerator design</td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 13%" />
<col style="width: 10%" />
<col style="width: 12%" />
<col style="width: 11%" />
<col style="width: 12%" />
<col style="width: 13%" />
<col style="width: 13%" />
<col style="width: 13%" />
</colgroup>
<thead>
<tr class="header">
<th>Features</th>
<th colspan="7">EDA Tools</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>RTL Simulation</td>
<td><strong>Verilator</strong></td>
<td><strong>GHDL</strong></td>
<td><strong>Icarus Verilog</strong></td>
<td><strong>NVC</strong></td>
<td><strong>Surelog</strong></td>
<td><strong>Synlig</strong></td>
<td><strong>essent</strong></td>
</tr>
<tr class="even">
<td>Verilog Support</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td>Parser only</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>SystemVerilog Support</td>
<td>Subset</td>
<td><ul>
<li></li>
</ul></td>
<td>Limited</td>
<td><ul>
<li></li>
</ul></td>
<td>Parsing via UHDM</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>VHDL Support</td>
<td><ul>
<li></li>
</ul></td>
<td>VHDL-87, -93, -2008</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>Compiled Simulation (fast)</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td>FIRRTL to C++</td>
</tr>
<tr class="even">
<td>Event-Driven Accuracy</td>
<td>Cycle accurate</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td>Cycle-accurate</td>
</tr>
<tr class="odd">
<td>Open Source</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>Primary Focus</td>
<td>Fast Verilog sim</td>
<td>VHDL sim/synth</td>
<td>Basic Verilog</td>
<td>Modern VHDL</td>
<td>SV Frontend</td>
<td>SV to Yosys synthesis</td>
<td>Chisel/FIRRTL sim</td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 16%" />
<col style="width: 8%" />
<col style="width: 9%" />
<col style="width: 9%" />
<col style="width: 10%" />
<col style="width: 9%" />
<col style="width: 12%" />
<col style="width: 7%" />
<col style="width: 8%" />
<col style="width: 9%" />
</colgroup>
<thead>
<tr class="header">
<th>Features</th>
<th colspan="7">EDA Tools</th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Waveform Viewer</td>
<td><strong>GtkWave</strong></td>
<td><strong>Surfer</strong></td>
<td><strong>fstdumper</strong></td>
<td><strong>d3wave</strong></td>
<td><strong>simview</strong></td>
<td><strong>Sooty</strong></td>
<td><strong>Verdi</strong></td>
<td><strong>WaveView</strong></td>
<td><strong>Xcelium (waves)</strong></td>
</tr>
<tr class="even">
<td>VCD Support</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td>Dump only</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td>scripts</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>FST Support</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td>Fst-dump</td>
<td><ul>
<li></li>
</ul></td>
<td>Limitation</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>FSDB Support</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>GUI Waveform Viewer</td>
<td><ul>
<li></li>
</ul></td>
<td>Modern</td>
<td>Dump only</td>
<td>Web Interface</td>
<td><ul>
<li></li>
</ul></td>
<td>Text/script based</td>
<td>Industry Std</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>Scripting/Automation</td>
<td><ul>
<li></li>
</ul></td>
<td>basic</td>
<td><ul>
<li></li>
</ul></td>
<td>limited</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>Open Source</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>Primary Focus</td>
<td>General-purpose</td>
<td>Lightweight</td>
<td>Fast dump conversion</td>
<td>Web-based visualization</td>
<td>Alternative viewer</td>
<td>Debug/logging</td>
<td>Full debug suite</td>
<td>Full debug suite</td>
<td>Simulation + debug</td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 17%" />
<col style="width: 14%" />
<col style="width: 13%" />
<col style="width: 10%" />
<col style="width: 10%" />
</colgroup>
<thead>
<tr class="header">
<th>Features</th>
<th colspan="5">Tools</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Linter</td>
<td><strong>SVA Lint</strong></td>
<td><strong>Linty HDL Designer</strong></td>
<td><strong>PySlint</strong></td>
<td><strong>svlint</strong></td>
<td><strong>Verible</strong></td>
</tr>
<tr class="even">
<td>Verilog Support</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>SystemVerilog Support</td>
<td>SVA</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>VHDL Support</td>
<td><ul>
<li></li>
</ul></td>
<td>partial</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>SVA (SystemVerilog Assertions) Linting</td>
<td><ul>
<li></li>
</ul></td>
<td>Basic</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>Style / Formatting Checks</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>Semantic Checks</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>Custom Rule Support</td>
<td>Assertion specific</td>
<td><ul>
<li></li>
</ul></td>
<td>Via python</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>Open Source</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 21%" />
<col style="width: 10%" />
<col style="width: 10%" />
<col style="width: 10%" />
<col style="width: 10%" />
<col style="width: 11%" />
<col style="width: 10%" />
<col style="width: 14%" />
</colgroup>
<thead>
<tr class="header">
<th>Features</th>
<th colspan="5">Tools</th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Verification</td>
<td><strong>OSVVM</strong></td>
<td><strong>ABC</strong></td>
<td><strong>mcy</strong></td>
<td><strong>cvc5</strong></td>
<td><strong>AutoSVA</strong></td>
<td><strong>AutoCC</strong></td>
<td><strong>sby (SymbiYosys)</strong></td>
</tr>
<tr class="even">
<td>Mixed HDL</td>
<td>VHDL</td>
<td><ul>
<li></li>
</ul></td>
<td>Verilog</td>
<td>SMT-LIB</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>Formal Property Checking</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>Simulation-Based Verification</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>Constrained Random</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>Functional Coverage</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>Automation (Property/Assertion Gen)</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>Equivalence Checking</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>Model Checking</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>Open Source</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>Integration with Open Tools</td>
<td>GHDL (VHDL sim)</td>
<td>Yosys, LSOracle, etc.</td>
<td>Yosys (mutation injection)</td>
<td>Yosys, sby, formal flows</td>
<td>Hooks into RTL + assertions</td>
<td>Hooks into C/HLS + RTL</td>
<td>Yosys, Boolector, Z3, cvc5</td>
</tr>
<tr class="even">
<td colspan="8">Testing</td>
</tr>
<tr class="odd">
<td></td>
<td colspan="4"><strong>VUnit (Unit Testing)</strong></td>
<td colspan="3"><strong>Fault (DFT)</strong></td>
</tr>
<tr class="even">
<td>HDL</td>
<td colspan="4">VHDL, Verilog(limited)</td>
<td colspan="3">Verilog</td>
</tr>
<tr class="odd">
<td>TestBench Automation</td>
<td colspan="4"><ul>
<li></li>
</ul></td>
<td colspan="3"><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>Constrained Rand Cov</td>
<td colspan="4">via OSVVM or UVVM add-ons, not native</td>
<td colspan="3"><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>DFT Insertion</td>
<td colspan="4"><ul>
<li></li>
</ul></td>
<td colspan="3"><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>Tools</td>
<td colspan="7"><strong>Back-End (Physical Design)-
features</strong></td>
</tr>
<tr class="odd">
<td>RTL2GDS / netlist GDS</td>
<td colspan="2">OpenROAD FlowScript</td>
<td colspan="2">LibreLane</td>
<td colspan="2">Silicon Compiler</td>
<td><strong>mflowgen</strong></td>
</tr>
<tr class="even">
<td>RTL → GDSII Flow</td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td>Netlist to GDS</td>
</tr>
<tr class="odd">
<td>Based on OpenROAD</td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td>Can call OpenROAD</td>
</tr>
<tr class="even">
<td>Multi-tool Support</td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>Customizable Flow</td>
<td colspan="2">Fixed</td>
<td colspan="2">Limited</td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>Dependency / Reproducibility</td>
<td colspan="2">Script Based</td>
<td colspan="2">YAML Flow</td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>Cloud/CI Friendly</td>
<td colspan="2">Manual Script</td>
<td colspan="2">Can be scripted</td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>AI/ML</td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td colspan="2"><blockquote>
<p>Possible</p>
</blockquote></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>Open Source</td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>Primary Use Case</td>
<td colspan="2">Automated Flow</td>
<td colspan="2">Configurable, ASIC Flow</td>
<td colspan="2">GDSII Framework</td>
<td>Flow construction + reproducibility infra</td>
</tr>
<tr class="odd">
<td>Synthesis</td>
<td colspan="2"><strong>Yosys</strong></td>
<td colspan="2"><strong>LSOracle</strong></td>
<td colspan="3"><strong>Naja EDA</strong></td>
</tr>
<tr class="even">
<td>Verilog Support</td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td colspan="3"><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>SystemVerilog Support</td>
<td colspan="2">Limited</td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td colspan="3">Bsic</td>
</tr>
<tr class="even">
<td>VHDL Support</td>
<td colspan="2">Via Plugin</td>
<td colspan="2">Though Yosys</td>
<td colspan="3"><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>Tech Mapping (Liberty)</td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td colspan="3"></td>
</tr>
<tr class="even">
<td>Logic Optimization (AIG/MIG, etc.)</td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td colspan="3"><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>Formal Equivalence Checking</td>
<td colspan="2">via SymbiYosys, ABC</td>
<td colspan="2">relies on Yosys/ABC</td>
<td colspan="3"><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>Extensible / Plugins</td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td colspan="3"><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>Open Source</td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td colspan="3"><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>Place &amp; Route</td>
<td colspan="2"><strong>Coriolis</strong></td>
<td><strong>LibrEDA</strong></td>
<td><strong>Qrouter</strong></td>
<td><strong>Qflow</strong></td>
<td><strong>RePlAce</strong></td>
<td><strong>DREAMPLace</strong></td>
</tr>
<tr class="odd">
<td>Placement</td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>Routing</td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>Clock Tree Synthesis</td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td>Depends</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>Timing Analysis Integration</td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td>Call STA externally</td>
<td>basic</td>
<td>basic</td>
</tr>
<tr class="odd">
<td>Tech Mapping (LEF/DEF/Liberty)</td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td>Parsing</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>Scalability</td>
<td colspan="2">Medium size</td>
<td></td>
<td>Small, medium</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>Open Source</td>
<td colspan="2"><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>Layout, STA, Netlist</td>
<td><strong>Kayout</strong></td>
<td><strong>Glade</strong></td>
<td><strong>Magic</strong></td>
<td><strong>OpenSTA</strong></td>
<td><strong>OpenTimer</strong></td>
<td><strong>Netgen</strong></td>
<td><strong>CVC</strong></td>
</tr>
<tr class="odd">
<td>Layout Edit/View</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>DRC</td>
<td>Basic</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>LVS</td>
<td>Via plugins</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>Parasitic Extraction</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>Timing Abalysis</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>Power Estimation</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td>Switiching activity input, limited</td>
<td>basic dynamic power est</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="odd">
<td>Netlist Comparison</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
<tr class="even">
<td>Open Source</td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
<td><ul>
<li></li>
</ul></td>
</tr>
</tbody>
</table>

~~<span class="mark">TODO:</span>~~

- ~~<span class="mark">List open-source and commercial tools for each
  flow step.</span>~~

<!-- -->

- <span class="mark">~~List features of tools.~~</span>

## Photonics

<span class="mark">TODO:</span>

- <span class="mark">List open-source and commercial tools for each flow
  step.</span>

<!-- -->

- <span class="mark">List features of tools.</span>

## Analog/Mixed Signal/RF

<span class="mark">TODO:</span>

- <span class="mark">List open-source and commercial tools for each flow
  step.</span>

<!-- -->

- <span class="mark">List features of tools.</span>

# Gap Analysis <span class="mark">(Explain how analysis was done, results. Compare a few representative cases OSS vs. commercial)</span> 

<span class="mark">TODO: Describe what this section is about.</span>

## Digital

<span class="mark">TODO:</span>

- <span class="mark">Describe how the analysis was done.</span>

- <span class="mark">Describe findings.</span>

The gap analysis was conducted to evaluate differences between
open-source and commercial ASIC design flows. Representative designs the
CVA6 and TTA core were implemented using the OpenROAD Flow Script (ORFS)
and a commercial EDA flow. Both flows were run from RTL to GDSII,
applying identical constraints for fairness, including timing
requirements, placement density, and core utilization targets. The
designs were evaluated using two different PDKs: ASAP7 (7 nm predictive
technology) and Sky130HD (130 nm open-source PDK). Multiple
configurations were explored, such as hierarchical vs. flat flows and
optimized vs. non-optimized runs.

The evaluated designs met timing. The flow results were analyzed across
several performance metrics, including critical path delay, design area,
utilization, and total wire length. The comparative results of these
experiments are summarized in the table below.

- <span class="mark">PLACEHOLDER: Data might be inaccurate, accurate
  data will be updated later.</span>

|                      | **Design**                            | **TTA0**         |              |                       |                    |                   |             |                 |             |
|----------------------|---------------------------------------|------------------|--------------|-----------------------|--------------------|-------------------|-------------|-----------------|-------------|
|                      | **Technology / PDK**                  | **Asap7** (ps)   |              |                       |                    | **Sky130hd** (ns) |             |                 |             |
|                      | **Synthesis**                         | **Hierarchical** |              | **Flat**              |                    | **Hierarchical**  |             | **Flat**        |             |
|                      | **EDA**                               | **OFRS**         |              | **Commercial**        |                    | **OFRS**          |             | **Commercial**  |             |
|                      | **Optimization**                      | **Opt**          | **Non-Opt**  | **CommercialNon-Opt** | **Commercial Opt** | **Opt**           | **Non-Opt** | **Opt**         | **Non-Opt** |
| **Time**             | **Critical path delay**               | **1700,8719**    | **1976,076** | **1700**              | **1500**           | **22,1283**       |             | **22,9538**     |             |
|                      | **Critical path slack**               | 515,4731         | 251,2042     | 6                     | 2                  | 1.4735            |             | 0.4655          |             |
|                      | **Density**                           | **0.10**         | **0.10**     |                       |                    | **0.02**          |             | **0.02**        |             |
| **Area**             | **Design Area**                       | **13791**        | **14182**    |                       |                    | **1583654**       |             | **1394741**     |             |
|                      | **Utilization %**                     | (42%)            | (43%)        |                       |                    | (6%)              |             | 6 %             |             |
|                      | **Total Core area**                   | **32676**        | **32754.1**  |                       |                    | **2.45796e+07**   |             | **2.45796e+07** |             |
|                      | **Total Chip/Die area**               | 33468.5          | 33526.7      |                       |                    | 2.5e+07           |             | 2.5e+07         |             |
|                      | Total area of standard cells (design) | 13898.9          | 14289.6      |                       | 5554               | 1.93538e+06       |             | 24579578,76     |             |
|                      | Tot Cell Count (design)               | 242528           | 249077       |                       |                    | 3298098           |             | 3299690         |             |
|                      | Number of cell rows                   | 669              | 670          |                       |                    | 1822              |             | 1822            |             |
| **Wire/Net**         | Total Wire Length                     | 1800809          | 1910535      |                       |                    | 44315743          |             | 43067609        |             |
|                      | Average wire length/net:              | 20,02            |              |                       |                    |                   |             |                 |             |
|                      | Number of Nets:                       | 89964            | 94285        |                       |                    | 118811            |             | 115870          |             |
|                      | Number of vias/Length(um)             | 1717322          | 1740681      |                       |                    | 1226339           |             | 1228611         |             |
|                      | HFO Nets (\>200) and Fanout amount:   | 5010             | 5028         |                       |                    | 5010              |             | 5028            |             |
|                      | **Dynamic Power**                     |                  |              |                       |                    |                   |             |                 |             |
| **Power**            | ***Estimated Power (Watts)***         |                  |              |                       |                    |                   |             |                 |             |
|                      | Internal Power                        | 2.11e-03         | 4.63e-02     |                       |                    | 1.96e-02          |             | 1.44e-01        |             |
|                      |                                       | (49.2%)          | (41.8%)      |                       |                    | 61.9%             |             | (25.5%)         |             |
|                      | Switching Power                       | 2.16e-03         | 6.44e-02     |                       |                    | 1.21e-02          |             | 4.23e-01        |             |
|                      |                                       | (50.4%)          | (58.2%)      |                       |                    | 38.1%             |             | 74.5%           |             |
|                      | Leakage Power                         | 1.78e-05         | 1.52e-05     |                       |                    | 5.88e-07          |             | 5.58e-07        |             |
|                      |                                       | (0.4%)           | (0%)         |                       |                    | 0%                |             | 0.0%            |             |
|                      | **Total Power**                       | **4.30e-03**     | **1.11e-01** |                       |                    | **3.17e-02**      |             | **5.67e-01**    |             |
|                      | **Total Run Time (s)**                | **4436**         | **4858**     |                       |                    | **4230**          |             | **5415**        |             |
| **Runtime / Memory** | **Peak Memory (**MB)                  | **23348**        | **23681**    |                       |                    | **16136**         |             | **15112**       |             |
|                      | Synthesis (s/MB)                      | 119/451          | 139/553      | 1012/2141             | 1222/1873          | 130/446           |             | 368/554         |             |
|                      | FloorPlan                             | 45/623           | 79/608       |                       |                    | 22/1454           |             | 151/1452        |             |
|                      | Place                                 | 1190/9700        | 1339/10319   |                       |                    | 788/5108          |             | 1360/5058       |             |
|                      | CTS                                   | 74/1372          | 103/1312     |                       |                    | 47/5142           |             | 86/5097         |             |
|                      | Route                                 | 2762/23348       | 2927/23681   |                       |                    | 2715/16136        |             | 2890/15112      |             |
|                      | Final                                 | 243/3734         | 262/3756     |                       |                    | 528/10669         |             | 560/10537       |             |

|                               | **Design**                            | **CVA6**         |              |                |              |               |                  |             |                |                  |
|-------------------------------|---------------------------------------|------------------|--------------|----------------|--------------|---------------|------------------|-------------|----------------|------------------|
|                               | **Technology / PDK**                  | **Asap7**        |              |                |              |               | **Sky130hd**     |             |                |                  |
|                               | **Synthesis**                         | **Hierarchical** |              | **Flat**       |              |               | **Hierarchical** |             | **Flat**       |                  |
|                               | **EDA**                               | **ORFS**         |              | **Commercial** |              |               | **ORFS**         |             | **Commercial** |                  |
|                               | **Optimization**                      | **Non-Opt**      | **Opt**      |                | **Non-Opt**  | **Opt**       | **Opt**          | **Non-Opt** | **Non-Opt**    | **Opt**          |
| **Time**                      | **Critical path delay**               | **1471,81**      | **1361,011** |                | **1361,011** | **700**       |                  | **15,6594** | **15,7606**    | **5220**         |
|                               | **Critical path slack**               | -70,95           | 0,68         |                | 0            | 0             |                  | 5,77        | 5,85           | 0                |
| **Area**                      | **Density**                           | **0,69**         | **0,69**     |                |              | **0.7**       |                  | **0,45**    | **0,45**       | **0.8**          |
|                               | **Design Area**                       | **22578**        | **17468**    |                |              |               |                  | **995146**  | 1043034        |                  |
|                               | **Utilization %**                     | 73 %             | 73 %         |                |              | 69.9%         |                  | 61 %        | 55 %           |                  |
|                               | **Total Core area**                   | **30383,2**      | **23960,2**  |                |              | **9673.111**  |                  |             |                |                  |
|                               | **Total Chip/Die area**               | 32324,8          | 25266,4      |                |              | 9758.273      |                  |             |                |                  |
|                               | Total area of standard cells (design) | 18543            | 13411,6      |                |              | 6770.733      |                  |             |                | 529281.37        |
|                               | Tot Cell Count (design)               | 153343           | 108920       |                |              | 59434         |                  |             |                |                  |
|                               | Number of cell rows                   | 1372             | 1295         |                |              | 364           |                  |             |                |                  |
| **Wire / Net**                | Total Wire Length                     | 817967           | 605383       |                |              | 326766.89     |                  |             |                |                  |
|                               | Average wire length/net:              |                  |              |                |              | 4,6           |                  |             |                |                  |
|                               | Number of Nets:                       | 152862           | 109035       |                |              | 60417         |                  |             |                | 271874           |
|                               | Number of vias/T.length(um)           | 1718777          | 1250443      |                |              | 676789/326767 |                  |             |                | 1733883/10453532 |
|                               | HFO Nets (\>200) and Fanout amount:   | 17               | 36           |                |              | 2             |                  |             |                |                  |
| **Power**                     | ***Dynamic Power***                   |                  |              |                |              |               |                  |             |                |                  |
| ***Estimated Power (Watts)*** | Internal Power                        |                  |              |                |              |               |                  |             |                |                  |
|                               | Switching Power                       |                  |              |                |              |               |                  |             |                |                  |
|                               | Leakage Power                         |                  |              |                |              |               |                  |             |                |                  |
|                               | **Total Power**                       |                  |              |                |              |               |                  |             |                |                  |
| **Runtime / Memory**          | **Total Run Time** (s)                | **19282**        | **8677**     |                |              |               |                  |             |                |                  |
|                               | **Peak Memory** (MB)                  | **41142**        | **15369**    |                |              |               |                  |             |                |                  |
|                               | Synthesis (s/MB)                      | 881/998          | 1068/1078    |                | 10132/9153   | 2987/3211     |                  |             |                | 4507/3178        |
|                               | Floorplan                             | 238/1103         | 238/1103     |                |              |               |                  |             |                |                  |
|                               | Place                                 | 1791/1980        | 1141 /1565   |                |              |               |                  |             |                |                  |
|                               | CTS                                   | 7669/41142       | 227/1379     |                |              |               |                  |             |                |                  |
|                               | Route                                 | 8011/20587       | 4474/1536    |                |              |               |                  |             |                |                  |
|                               | Final                                 | 692/4154         | 451/2946     |                |              |               |                  |             |                |                  |

## Photonics

<span class="mark">TODO:</span>

- <span class="mark">Describe how the analysis was done.</span>

- <span class="mark">Describe findings.</span>

## Analog/Mixed Signal/RF

<span class="mark">TODO:</span>

- <span class="mark">Describe how the analysis was done.</span>

- <span class="mark">Describe findings.</span>

# Tool Recommendations <span class="mark">(List recommended tools and arguments for selection)</span>

<span class="mark">TODO: Describe what this section is about.</span>

## Criteria

<span class="mark">TODO: Explain the criteria for selecting tools. There
aren’t many alternatives for many of the flow stages, so this should
also be explained.</span>

## Recommendations

<span class="mark">TODO: List best tool candidates to be used for each
flow.</span>

# Conclusions

<span class="mark">TODO: Write conclusions.</span>

## Outlook

Introduction of evaluation of Assembly Design Kits

Introduce and provide updates of document on EU Chips Design Platform
