# MOSFET Carrier Flow

Interactive animation of how MOS transistors work, for learners.

**Live:** https://sinliongtoo.github.io/mosfet-carrier-flow/

## Transistor tab
- NMOS / PMOS toggle
- 5 stages: Off → Depletion → Inversion → Linear (triode) → Saturation, with a guided tour
- VGS / VDS sliders, live current equation with substituted numbers
- Sweep mode: sweep VDS (at fixed VGS) or VGS (at fixed VDS) and watch the operating point trace the I–V curve
- Output (ID–VDS) and transfer (ID–VGS) plots
- **Channel effects:** channel length L, body bias, and toggles for channel-length modulation, body effect, DIBL and velocity saturation, compared against the ideal model

## CMOS inverter tab (`#inverter`)
- Schematic with animated supply current, plus live PMOS and NMOS cross-sections
- Vin slider / sweep, PMOS:NMOS width ratio
- Voltage transfer curve with operating regions A–E and switching point VM, supply-current plot
- Channel effects (L, CLM, DIBL, velocity saturation) with the ideal curve dashed for comparison
- No body effect: each source sits at its body's voltage (VSB = 0)

## Body effect tab (`#body-effect`)
Circuits where a source is *not* tied to its body, with the body effect switchable and an adjustable γ:
- **NAND2** – top NMOS of the stack sits on node X (VSB = VX)
- **NOR2** – lower PMOS of the stack sits on node Y (VBS = VDD − VY)
- **Pass transistor** – animated charging of CL to a weak 1 = VDD − Vth(Vout); optional transmission gate
- **Source follower** – level shift grows with Vin, gain Av = 1/(1 + η)

Each shows the schematic, cross-sections of the affected transistor vs a reference, the response with/without body effect, and Vth vs VSB.

## Current mirror tab (`#current-mirror`)
- **Basic mirror** – diode-connected M1 sets VGS, M2 copies Iref × W2/W1; live cross-sections of both, Iout vs Vout with compliance, output resistance 1/(λ·Iout), channel length, ΔVth mismatch
- **Cascode mirror** – four transistors, node X held still: Rout ≈ gm·ro² vs basic, and the extra headroom it costs
- **Current DAC** – one reference driving 1×/2×/4×/8× branches of unit transistors with random Vth (seeded "new chip"), common-centroid layout view, staircase, INL / DNL

## Variability tab (`#variability`)
- **Mismatch (Pelgrom)** – random dopants in two matched transistors, live Monte Carlo of ΔVt, σ = A_Vt/√(WL) for four technologies, offset and area cost
- **Process corners (PVT)** – die-to-die scatter with TT/FF/SS/FS/SF corners, delay and leakage per corner vs supply and temperature, temperature inversion at low voltage
- **SRAM sigma** – read butterfly curves with Monte Carlo cells, static noise margin, cell sigma, required sigma and yield for arrays from 1 kb to 8 Gb

## Design flow & DFT tab (`#design-flow`)
- **RTL to GDS** – nine stages for a 4-bit counter: specification, Verilog, simulation waveforms, synthesized netlist, placement, clock tree, routing, sign-off checks and tape-out to masks; effort per stage and mask count per node
- **Timing closure (STA)** – long and short register paths, setup and hold slack with clock skew, Vt flavour and hold buffers, slack histogram of 3000 paths, speed vs leakage
- **Test: scan and ATPG** – scan shift/capture/compare animation with a stuck-at fault, fault coverage vs patterns, test time vs number of chains, Williams–Brown defect level in DPPM

## Power tab (`#power`) – how a chip's supply voltage is set
- **LDO** – error amplifier drives a pass PMOS (live cross-section): Vout = Vref·(1 + R1/R2); animated load-step transient on a scope, dropout and efficiency ≈ Vout/Vin
- **Buck (DC-DC)** – high-side PMOS / low-side NMOS switching (live cross-sections), Vout = D·Vin, PWM ramp/SW/iL/ripple waveforms, efficiency vs load
- **PMIC + DVFS** – two bucks and an LDO in one chip; the CPU writes a VSEL code over I²C and the core rail slews to the new voltage; power breakdown per rail

## 77 GHz radar tab (`#radar`) – frequency synthesizer for ADAS
- **PLL synthesizer** – XO → PFD → CP → LF → VCO (19–20 GHz) → ×4 → 76–81 GHz; ramp generator + ΣΔ change the fractional divide ratio N to make the chirp; MOS-varactor cross-section with C–V and f–V curves; chirp tracking error and phase-noise budget (ref/CP, ΣΔ, VCO) vs loop bandwidth, fref and ΣΔ order
- **FMCW radar** – TX chirp and delayed echo, beat frequency fb = 2RS/c, IF signal, FFT range spectrum (two-target resolution), ΔR = c/2B, Rmax, Doppler

## RF passives tab (`#rf-passives`)
- **S-parameters** – a line section (Zl, θ) between two 50 Ω ports: animated incident / reflected / transmitted waves, standing wave and VSWR, power balance, |S11| and |S21| vs frequency, Smith chart
- **Coupler** – coupled-line directional coupler: four ports with live dB values, backward coupled wave, even / odd-mode cross-sections (Z0e, Z0o), 90° between through and coupled, response vs frequency and output phasors
- **Balun** – LC lattice balun (single-ended → differential): V+ / V− waveforms and phasors, amplitude and phase balance, common mode, match vs load and capacitor error
- **Antenna** – centre-fed dipole: current standing wave, radiating wavefronts, E-plane pattern, induced-EMF input impedance, directivity, S11 vs frequency
- **Waveguide TE / TM** – WR-90 with TE10, TE20, TE01, TE11, TM11, TM21: cross-section E / H fields, side view (propagating or evanescent), ray picture, cutoff, λg, vp / vg, dispersion and mode chart
- **Filters** – LC ladder low-pass / high-pass, Butterworth or Chebyshev 0.5 dB, order 1–7: schematic with element values, input / output waveforms, power transmitted / reflected / lost, |S21| and |S11| vs frequency, group delay, inductor Q; **transmission-line** version: stepped-impedance microstrip low-pass and short-circuited λ/8 stub high-pass (Richards), with their spurious passband / notch; **cavity / waveguide** version: air-filled coaxial rod-and-disc low-pass and a TE10 waveguide high-pass (evanescent below cutoff); **band-pass** in all three: LC resonators, λ/4 short-circuited stubs, and a coupled-cavity filter (coupling-matrix model with k, Qe, unloaded Qu and the field in each cavity)

## MIMO & beams tab (`#mimo`)
- **Beam steering** – N-element phased array: live wavefront field, steering angle, element spacing (grating lobes), phase-shifter bits, Hann taper; beam pattern and element phases
- **Beam switching** – fixed codebook (Butler-matrix-like) vs continuous steering with a car crossing the field of view: selected beam, crossover loss, sweep time
- **MIMO virtual array** – Ntx × Nrx → virtual array (TDM animation), angle spectrum of two close targets with RX only vs MIMO, resolution vs channels
- **Car: one module vs many** – cascaded imaging radar vs five standard radars vs imaging + corners: coverage, front resolution (two cars side by side), chips, modules, rough cost

## PN junction & MOS cap tab (`#pn-junction`)
- **PN junction** – cross-section with fixed ions, majority carriers and injected minority carriers, aligned energy-band diagram (Ec, Ev, split Fermi levels), diode I–V with avalanche/Zener breakdown, junction capacitance
- **MOS capacitor** – accumulation / depletion / inversion, band bending ψs, low- and high-frequency C–V (the curve the radar VCO varactor uses), threshold voltage
- **MOS capacitor 3D** – the same device as a see-through block: gate, oxide and p-type silicon with fixed acceptor ions (cubes) and holes, the depletion layer growing with V_G (to scale: the silicon block is 1 µm deep), the accumulation or inversion sheet at the surface and the gate charge; step bar (accumulation → flat band → depletion → inversion) with a gate-voltage gauge marking V_FB and V_th, callouts for each layer
- **Sweep** – ▶ buttons sweep bias, NA or ND (PN) and VG, tox or substrate NA (MOS) back and forth; sweeping a doping or tox also draws faint curves at fixed values so the trend is visible

## Leakage & FinFET tab (`#leakage-finfet`)
- **Subthreshold leakage** – source–drain barrier with the Boltzmann tail of electrons, 60 mV/dec limit, DIBL, temperature, LVT/SVT/HVT, Ion/Ioff, leakage power
- **Planar → FinFET → GAA** – 3D structures, gate-control map in the channel cross-section, scale length λ, SS and DIBL vs gate length

## Memory tab (`#memory`)
- **SRAM 6T** – read / write / hold cycle with waveforms, read disturb, butterfly curve and SNM, cell and pull-up ratios
- **DRAM 1T1C** – leaking storage capacitor, refresh, charge sharing ΔV = (Vcell − VDD/2)·Cs/(Cs + Cbl), retention vs temperature
- **Flash** – floating-gate cell, Fowler-Nordheim ISPP programming, erase, SLC/MLC/TLC Vth distributions with read references, wear and retention
- **Auto-play (SRAM)** – write 1 → read → hold → write 0 → read → hold, looping, with a stored-bit readout
- **Sweep** – ▶ buttons auto-sweep a slider back and forth while the cell runs: β or pull-up ratio (SRAM), temperature, refresh interval, Cs or Cbl (DRAM), P/E cycles or retention time (flash)

## Radar receiver tab (`#radar-receiver`)
- **Chain & noise** – antenna → LNA → mixer → IF → ADC, level diagram, Friis noise figure, radar equation, SNR vs range and detection range (car, motorbike, pedestrian)
- **Mixer & IF filter** – LO × echo → beat frequency, high-pass that compensates 1/R⁴, low-pass that sets Rmax
- **SAR ADC** – capacitive DAC and comparator binary search, LSB, SQNR = 6.02N + 1.76 dB, radar dynamic range

## Radar DSP tab (`#radar-dsp`)
- **Range-Doppler map** – data cube, beat signal and range FFT, Doppler FFT across 16–128 chirps, live map of a road scene (two cars, pedestrian, motorbike, truck, guardrail, road clutter), Hann vs rectangular window, integration gain
- **CFAR detection** – CA-CFAR window sliding along a range cut (training and guard cells, threshold factor α), peak grouping, false alarms vs P_fa, P_d vs SNR and CFAR loss
- **Angle & point cloud** – virtual MIMO array (4–64 channels), angle FFT of the two-car cell (resolved or merged), bird's-eye point cloud coloured by velocity, angular and cross-range resolution

## High-speed links tab (`#high-speed-links`)
- **Eye diagram** – skin-effect channel with adjustable loss at Nyquist, pulse response and cursors, TX FFE, RX CTLE and DFE, NRZ vs PAM4 eyes from a PRBS stream, eye height/width and BER
- **Jitter and bathtub** – dual-Dirac random and deterministic jitter, bathtub curve, total jitter and eye width at the target BER
- **Chiplet links (UCIe)** – standard vs advanced package, bump pitch and bump-field depth, shoreline bandwidth, energy per bit and power vs other link types

## MOS breakdown tab (`#mos-breakdown`)
- **Drain breakdown (I–V sweep)** – play or drag a drain-voltage sweep: channel conduction, avalanche multiplication at the drain corner, substrate current, snapback of the parasitic NPN, or punch-through for short channels; log-scale I–V for V_GS 0–3 V, BV and V_PT vs body doping
- **Gate oxide breakdown** – gate-voltage ramp with direct and Fowler–Nordheim tunnelling, trap build-up, hard breakdown at ≈ 12 MV/cm, band diagram with the tunnelling distance, J–V curve and V_BD vs oxide thickness

## Miller effect tab (`#miller`)
- **Switching and the Miller plateau** – turn-on of a Si, SiC or GaN power transistor into an inductive load, four phases with the gate-voltage plateau, gate charge curve, dV/dt and turn-on loss vs gate resistance
- **Amplifier Miller effect** – common-source stage with C_in = C_gs + (1 + A)·C_gd, Bode plot and bandwidth vs gain, cascode for comparison
- **Parasitic turn-on** – half-bridge switch-node dV/dt pushing current through C_gd into the off transistor, gate spike vs hot threshold, negative off voltage and Miller clamp

## BJT & SiGe HBT tab (`#bipolar`)
- **BJT operation** – emitter injection, base transport, collector sweep, β, gm, Early effect, saturation, Gummel plot
- **SiGe HBT** – Ge-graded base drift field and band diagrams vs Si, base transit time, fT and fmax vs IC, technologies for 77 GHz

## Analog tab (`#analog`)
- **Bandgap reference** – CTAT VBE + K·PTAT ΔVBE, temperature sweep, drift in ppm/°C, best K
- **Differential pair & op-amp** – tail-current steering, mirror load, gain, GBW, Miller compensation, phase margin and step response
- **Digital vs analog MOS** – a minimum-length core logic transistor (Vth flavours ULVT/LVT/SVT/HVT with relative Ion and Ioff) next to an analog matched pair in common centroid (A B B A, dummies, guard ring), as a core or thick-oxide I/O device; sliders for L / Lmin, W and inversion level; gm/Id (EKV), intrinsic gain gm/gds vs L, Pelgrom mismatch σ(ΔVth) = A_Vt/√(W·L) with the offset distribution of the analog pair against a minimum logic pair, and signal headroom; values are illustrative

## Latch-up & ESD tab (`#latchup-esd`)
- **Latch-up** – parasitic PNPN thyristor in CMOS, trigger and positive feedback, loop gain, guard rings and spacing, power cycle
- **ESD protection** – human-body-model zap into a pin, diodes to the rails and a power clamp vs gate-oxide breakdown

## Process flow tab (`#process-flow`)
- Every technology runs as a full flow from the bare wafer to passivation (15–22 key steps: FinFET 18, GAA 18, FD-SOI 16, BiCMOS 19, BCD 17, GaN 15, SiC 16, LDMOS 16, bulk CMOS 22), including its MOL/BEOL metal stack
- **Whole flow / Front end (FEOL) / Back end (BEOL)** selector for every technology: the step list is split into a front-end section (transistors: isolation, wells, gate, source/drain, anneal, silicide) and a back-end section (contacts / MOL, copper wiring, pads, passivation, back-side steps); choosing one part limits play, previous/next and the slider to it, the cross-section is tagged FRONT END or BACK END, and a note explains what each part does (temperatures, masks)
- Technology selector: **Bulk CMOS (planar)** (the full flow below), **GAA nanosheet** (Si/SiGe superlattice, stack patterning, inner spacers, S/D epi, channel release, gate all around, backside power; W_eff vs sheet width), **SiC MOSFET** (4H-SiC drift epi, hot Al implants, 1700 °C activation, NO-annealed gate oxide, thick Al, back-side drain, animated vertical current path), **FinFET** (fin patterning with SAQP/EUV, STI recess and fin reveal, dummy gate, S/D recess + SiP/SiGe epitaxy, replacement metal gate, MOL; views across and along the fin), **FD-SOI** (Smart Cut wafer, BOX, back-gate wells and back bias, raised S/D), **SiGe BiCMOS** (n+ buried layer, epi, deep trench, sinker, SiGe base epitaxy, poly emitter, extrinsic base, plus CMOS), **BCD** (NBL, epi, deep p+ isolation, p-body and n-drift, field oxide, field-plate gate, thick power metal), **GaN HEMT on Si** (MOCVD buffer/GaN/AlGaN, 2DEG, SiN, isolation implant, ohmic contacts, gate, field plate) and **LDMOS (discrete RF / power)** (p+ substrate and p− epi, p+ sinker that takes the source to the back side, poly gate, self-aligned p-body and drive-in that set the DMOS channel, n− LDD drift, n+ source/drain, p+ body contact, Faraday shield, thick metal fingers, back-grind and back-side metal); each with its own steps, readouts, equations and a comparison plot (W_eff vs fin height, Vth vs back bias, fT vs base width, R_on,sp vs BV for Si/SiC/GaN), and a technology comparison table
- 22 animated steps from a bare wafer to a CMOS inverter: FEOL (STI, wells, gate, LDD/spacers, source/drain, anneal, silicide, contacts, M1), then the BEOL seen zoomed out: six dual-damascene loops (low-k dielectric, via + trench etch, Cu plating, CMP) for M2–M7 with 1×/2×/4× pitches and a thick top metal, aluminium pad and passivation; 24 masks; implant depth profiles and junction depth, Deal-Grove oxidation, wire RC of thin vs thick metal

## Process nodes tab (`#process-nodes`)
- **Compare nodes** – TSMC N7 / N5 / N3 (N3B) / N3E / N2, Samsung 5LPE / SF3E / SF3, Intel 18A: gate pitch (CPP) and metal pitch (MMP) drawn to the same scale with a real 5 nm bar, FinFET or GAA cross-section, density, SRAM cell, density vs year and CPP vs MMP, and the foundry's published PPA claim for the pair
- **5 nm → 3 nm: FinFlex vs GAA** – N3E 2-1 / 2-2 / 3-2 fin cells against N5 2-2 cells at TSMC's published area / speed / energy range, whole-fin FinFET drive width against a nanosheet drawn to fit, published claims side by side
- **Physical structure (IRDS)** – 5 nm and 3 nm FinFET and 2 nm nanosheet cut across the gate and along the channel, all six at one scale: fin pitch / width / height, sheet thickness / pitch / width (HP 30 or HD 15 nm), gate length, spacer and contact, the pitch budget CPP = Lg + 2·spacer + contact, and channel width per device. Dimensions from IEEE IRDS 2021 More Moore Table MM-7 (roadmap reference values, not foundry measurements)
- **Planar → FinFET → GAA (3D)** – isometric 3D drawings of a planar MOSFET, a FinFET and a gate-all-around nanosheet transistor (gate, source, drain, channel) with a cut through the gate showing the 1, 3 or 4 gate-controlled sides; gate-length slider with a scale-length model for subthreshold swing and DIBL (illustrative λ); explanation of why the industry moved from planar to FinFET to GAA and how nanosheets are built (Si/SiGe superlattice, inner spacers, channel release, ALD gate fill, self-heating and PVT monitoring); links to open sources (Synopsys Taiwan blog on PVT monitoring for GAA, EDN Taiwan on GAA manufacturing, Wikipedia FinFET and Multigate device, IEEE IRDS)
- Figures as listed in Wikipedia's 7 / 5 / 3 / 2 nm process articles (densities mostly WikiChip / TechInsights estimates); fin and sheet geometry in the width comparison is illustrative

## Reliability tab (`#reliability`)
- **Electromigration** – electron wind drifting copper atoms, void at the cathode and hillock at the anode, Black's equation (n = 2, Ea = 0.9 eV), Blech product j·L and immortal short lines; MTTF vs current density and temperature
- **Transistor aging** – NBTI interface traps, HCI damage near the drain, TDDB oxide traps; ΔVth vs time, ring-oscillator slowdown, Weibull TDDB and the maximum VDD for 10 years / 100 ppm
- **Qualification** – HTOL oven with a burn-in board, Arrhenius and voltage acceleration, chi-square FIT bound at 60/90/95 % confidence, MTTF, Weibull plot with β, AEC-Q100 grades

## Layout tab (`#layout`)
- **Layout ↔ cross-section** – CMOS inverter standard cell in λ (n-well, active, n+/p+, poly, contacts, metal 1, VDD/VSS rails, well taps); drag a horizontal or vertical cut line and the wafer cross-section along it is computed live from the layers; layer visibility toggles
- **Design rules (DRC, LVS)** – λ rules (poly width and endcap, contact-to-gate, metal spacing, enclosures), switchable layout errors flagged on the layout, LVS net extraction compared with the schematic; transistor density and number of design rules vs node

## Lithography tab (`#lithography`)
- **Aerial image & resolution** – diffraction orders through the lens pupil (KrF, ArF immersion, EUV, High-NA EUV), partially coherent 1D imaging, resist threshold and printed CD, k1, smallest pitch λ/(NA(1+σ)), depth of focus; contrast vs pitch and Bossung curves
- **Multiple patterning** – single exposure, LELE, SADP and SAQP step by step, pitch walking from overlay or mandrel CD error, relative cost per layer
- **OPC & EUV stochastics** – 2D optical blur of a layout with and without OPC (serifs, hammerheads, bias, line-end shortening); EUV photon shot noise in contact holes, 3σ CD noise and missing-contact probability vs dose

## Unit processes tab (`#unit-processes`)
- **Crystal to wafer** – Czochralski growth (seed, neck, shoulder, body), Voronkov v/G defect regimes, Scheil dopant segregation for B, P, As, Sb; wire-saw slicing, lapping and polishing, epitaxy reactor and step-flow growth, Smart Cut SOI in five steps
- **Deposition** – film profile in a trench for PVD (line of sight, overhang, void), CVD (Thiele modulus, sticking coefficient) and ALD (self-limiting cycle), step coverage vs aspect ratio
- **Etch** – ion vs radical etching, RIE lag (ARDE) across four trench widths, undercut, mask selectivity and erosion
- **CMP** – Preston law, copper overburden clearing, over-polish, dishing of wide lines, erosion of dense arrays, dummy fill

## SiC power tab (`#sic`)
- **Crystal and wafer** – physical vapour transport (PVT) growth furnace, 150/200 mm wafer map with killer defects, Poisson die yield and cost per good die vs die area
- **Drift layer design** – drift thickness and doping vs breakdown voltage drawn to scale for Si and SiC, Baliga limit for Si, SiC and GaN, SiC MOSFET on-resistance split into channel, JFET, drift and substrate
- **Gate oxide and reliability** – interface traps near E_C for dry oxidation, NO anneal and phosphorus, channel mobility, threshold drift, bipolar degradation from basal plane dislocations and the recombination buffer

## Metrology & SPC tab (`#metrology-spc`)
- **Metrology tools** – CD-SEM image with live shot noise, linescan edge detection, LWR and precision vs frames; scatterometry (OCD) spectrum with library fit and χ²; overlay wafer map with translation, rotation and magnification fit and residuals
- **SPC charts** – X̄ chart with phase I limits from the moving range, zones A/B/C, the four Western Electric rules, process events (shift, drift, more variation, outlier), R chart, Cp/Cpk and ppm out of spec
- **Run-to-run control** – EWMA feedback of exposure dose against tool drift, metrology delay, σ and Cpk with and without control, σ vs λ trade-off

## Packaging tab (`#packaging`)
- **Wire bond** – back-grinding, dicing, die attach (epoxy, pick-and-place, cure), thermosonic ball/stitch wire bonding with capillary and free-air ball, molding, marking, singulation, final test
- **Flip-chip (RDL + bumps)** – passivation, polyimide, RDL copper plating, UBM, Cu pillar + solder cap, flip and place, reflow, underfill
- **Fan-out WLP (eWLB)** – dies on a carrier, compression molding, debond, fan-out RDL with antenna-in-package, solder balls, singulation
- **2.5D / 3D (CoWoS, HBM)** – silicon interposer with TSVs and fine RDL, chip-on-wafer with micro-bumps, TSV reveal, C4 + substrate, inside an HBM stack, Cu–Cu hybrid bonding; connection density and energy per bit compared from wire bond to hybrid bond
- **Antenna in package (AiP)** – eWLB cross-section with RDL feed and patch antennas radiating through the mold over a λ/4 PCB reflector; top view of how many patches fit around the die at λ0/2 for 3 TX + 4 RX vs package size and frequency
- **Launcher in package (LiP)** – launcher in the RDL coupling into a metallized plastic waveguide antenna with slot radiators, animated TE10 wave; WR-12 cross-section with cutoff, λg and single-mode band
- AiP and LiP views compare antennas on the PCB, AiP and LiP: loss budget (transition, line, antenna efficiency), realized gain and relative radar range vs elements per antenna and chip-to-antenna distance
- **Interconnects at 77 GHz** – bond-wire inductance vs bump: reactance, |S21| vs frequency, I/O count of edge pads vs area bumps

## Thermal tab (`#thermal`)
- **Thermal network** – package cross-section coloured by temperature, heat flow up through TIM1, lid, TIM2 and heat sink and down through the board, resistor network with node temperatures, four cooling options and three TIMs, Tj vs power
- **Die heat map** – 2D heat-spreading solution on a CPU floorplan (cores, cache, GPU, I/O) for four workloads, hot spot vs die thickness, on-die sensors reading below the true peak
- **Transient & throttling** – Foster RC model, live Tj, power and clock under burst or sustained load, leakage feedback, DVFS throttling, thermal trip at 125 °C, Zth(t) and sustained clock per cooling solution

## Yield & WAT tab (`#yield`)
- **Wafer map & WAT sites** – CP bin map of every die next to 5/9/13/21 WAT sites; eight failure signatures (random, edge ring, donut, center, gradient, reticle repeat, scratch, probe-card site); right-hand map of the true ΔVth, the WAT surface fit, a ring-oscillator proxy calibrated on WAT, or the inline defect scan; radial profile, RO calibration, and a diagnosis with edge / per-tester-site / per-reticle-position yields
- **Yield models** – clustered random defects on a wafer vs Poisson, Murphy and negative binomial; dies per wafer and good dies vs die size
- **Screening** – GDBN with a neighbourhood close-up, PAT on IDDQ with robust limits, latent defects caught vs escaped, yield loss vs DPPM
- **Latent defects from the fab** – foreign-material drop, gate-oxide thin spot, via void, etch residue, CMP micro-scratch, mobile ions and plasma (antenna) damage, each animated in three acts (how it forms in the fab, why it passes the wafer test, how it fails in the field); the life of one die through test, burn-in and use; burn-in acceleration AF_T·AF_V (Arrhenius, voltage), bathtub curve with and without burn-in, parameter drift vs the test limit, first-year field ppm
- **Front end vs back end** – die yield as the product of a parametric yield (Vth spread vs a ±30 mV limit) and negative-binomial yields per layer: four front-end modules (isolation, gate stack, S/D epitaxy, implant/anneal/silicide) and five back-end modules (contacts, local vias, local wires, intermediate/global metals, top metal); separate front-end and back-end D0 sliders, a layer-by-layer waterfall, the share of the loss, the three biggest detractors with suggested fixes, yield vs die area for each part, and six improvement toggles (redundant vias, self-aligned contacts + vias, wire spreading + dummy fill, front-end defect reduction, APC/SPC, SRAM repair) with their gain in good dies per wafer; the module split is illustrative
- **WAT / PCM parameters** – 10 front-end parameters (Vth,lin N/P, Idsat, Ioff, Tinv, gate-oxide Vbd, N+ silicided Rs, junction leakage, STI isolation leakage, ring-oscillator stage delay) and 9 back-end parameters (contact and via-1 chain resistance, M1 sheet resistance and electrical line width, comb leakage, serpentine resistance, line-to-line capacitance, intermetal dielectric breakdown, top-metal Rs), plus 14 analog / passive parameters (Vth mismatch σ(ΔVth), current-factor mismatch σ(Δβ/β), intrinsic gain gm/gds, thick-oxide I/O Vth, 1/f noise, high-R resistor Rs and TCR, MIM capacitance density, voltage coefficient, leakage and breakdown, MOM capacitance density, capacitor mismatch σ(ΔC/C), poly–poly capacitance density); each with its animated PCM test structure in the scribe line (transistor, gate capacitor, Kelvin cross / line, contact or via chain, combs, serpentine, large diode, ring oscillator, common-centroid matched pair, Kelvin resistor, MIM capacitor, MOM finger capacitor, poly–poly capacitor), how it is measured, its spec and the yield module it watches; 25 wafers × 9 sites with a histogram against the spec, Cpk, a 9-site wafer map, and an x̄ SPC chart that flags a process shift from wafer 13; values are illustrative

## Capacitors tab (`#capacitors`)
- **MIM capacitor** – back-end cross-section (top plate, dielectric, bottom plate, vias, parasitic C to substrate) with charges and field; SiO₂ / SiN / Al₂O₃ / HfO₂, thickness, plate size and bias; ΔC/C₀ versus voltage (α₁, α₂ growing as 1/t, 1/t²) with breakdown; Q and C_eff versus frequency with the self-resonance
- **MOS varactor** – accumulation-mode n+ poly / n-well finger with the accumulation layer or depletion region; C–V with V_FB, depletion capped at 2φF and fringe C; Q versus frequency, tuning ratio and the VCO tuning range of a tank with 600 fF fixed C
- **Capacitor types compared** – MOS, poly–poly (PIP), MIM and MOM (finger) side by side: animated cross-sections, density, silicon area for a target capacitance, matching σ(ΔC/C) = A_C/√C, |ΔC/C₀| versus bias up to each type's rated voltage (log plot), bottom-plate parasitic, extra masks, Q and leakage; node selector 180 nm (poly gate) / 28 nm (HKMG) / 3 nm (FinFET / GAA) shows that poly–poly disappears with the metal gate and MOM gets denser with finer metal pitch; values are illustrative
- **Sweep** – ▶ buttons sweep bias, thickness, size, frequency, V_tune, t_ox, well doping or finger length; size and material sweeps draw faint curves at fixed values to show the trend

## Smith chart tab (`#smith-chart`)
- **Network builder** – add up to six series or shunt L, R and C elements to a resistive, inductive (R + L) or capacitive (R + C) load; each element draws its path on the chart (constant-R / constant-G circles for L and C, constant-X / constant-B arcs for R) with the impedance at every node, the schematic and a value slider per element
- Click or drag on the chart to move the load; Z₀ = 50 or 75 Ω; impedance, admittance or both grids; r = 1 and g = 1 circles, VSWR circle and the Z_in trace from 0.7 f to 1.4 f
- **Auto L-match** – two-element L-network that brings the load to the centre (press again for the other solution)
- **Source impedance** – Z_S = Z₀, or a resistive, R + L or R + C source; the target becomes the conjugate Z_S* (marked on the chart, with the r and g circles through it), Auto L-match solves Z_L → Z_S*, and |Γ_S|, the node table and the power share are referred to the source
- Return loss versus frequency with and without the network, and the share of the available power delivered to the load, reflected or burnt in resistors

## Latch-up & antenna effect tab (`#latchup-antenna`)
- **Latch-up (SCR simulation)** – CMOS cross-section with the lateral NPN, vertical PNP, R_sub and R_well, plus the equivalent circuit; two tests: a V_DD ramp up and down (S-shaped I–V, trigger and holding points, hysteresis) and a current pulse injected at the operating V_DD (does the latch hold after the pulse?); R_sub, R_well, spacing, temperature and guard rings set β_n·β_p, I_trig, V_trig, I_hold and V_hold
- **Antenna effect (plasma charging)** – metal etch in a plasma: bulk etch, then the line is isolated and charges; the gate rises until Fowler–Nordheim and direct tunnelling carry the collected current; charge through the oxide, ΔV_th and hard breakdown versus antenna ratio, oxide thickness and plasma current, with no protection, an antenna diode or a jumper, and the ratio ≤ 400 rule

## ESD models & EOS tab (`#esd-eos`)
- **ESD: HBM · MM · CDM** – slow-motion zap: a charged person (100 pF / 1.5 kΩ), a charged machine (200 pF, ringing) or the charged chip itself (CDM, ~1 ns) discharges into a pin; exact series-RLC current, animated current path through the primary diodes, RC power clamp and secondary R + clamp to the input gate; pad and gate-oxide voltage, pass/fail and the passing level; all three waveforms on one log-time axis; switch protection stages off to see HBM fail on current and CDM fail on gate-oxide voltage
- **EOS (electrical overstress)** – hot-plug spike, inductive kickback, wrong 12 V supply or slow overvoltage through a source resistance: RC clamp for ~1 µs, then core snapback; three-regime thermal impedance (adiabatic, √t, steady) heats the clamp until aluminium (660 °C) or silicon (1414 °C) melts, with a persistent crater; Wunsch–Bell failure-power curve and temperature versus time; optional board TVS diode that burns open beyond 0.6 J

## Transmission lines tab (`#transmission-lines`)
- **Microstrip, stripline, coplanar waveguide** – animated cross-section with E-field lines that reverse every half cycle and H-field loops, and the voltage wave travelling along the line with its guided wavelength, attenuation envelope and radiation from open lines
- Z₀ and ε_eff from Hammerstad (microstrip, with Kirschning-type dispersion), the exact thin-strip conformal map for stripline (b = 2h) and the elliptic-integral CPW formulas; conductor, dielectric and radiation loss estimates and the higher-order-mode cutoff
- Substrates FR-4, RO4350B, alumina, high-resistivity Si, GaAs; width, height, gap and frequency sliders, frequency and width sweeps, “Make it 50 Ω”; Z₀ versus width for all three lines, and loss versus frequency with all three sized to the same Z₀

## Serial interfaces tab (`#serial-interfaces`)
- Animated bus topology (wires coloured by level, bits in flight, shift registers filling) above a logic analyzer with decoded fields, sample points and a moving cursor
- **UART** – full-duplex TX/RX, 8 data bits LSB first, parity and stop bits, baud 9600 / 115200 / 1 M; a receiver clock error makes the sample points drift into framing or data errors
- **I²C** – START, 7-bit address + R/W, ACK or NACK (0x50 has no device), data, STOP; open-drain lines rise as 1 − e^(−t/RC) with the pull-up and bus capacitance, slow edges are misread; pull-up window plot
- **SPI** – four CPOL/CPHA modes, two chip selects, master and slave shift registers swapping bytes, MISO delayed by clock-to-out and the trace round trip until the master samples too early
- **CAN** – real frame with CRC-15 and bit stuffing, CAN_H / CAN_L levels, two nodes arbitrating on the wired-AND bus (lower ID wins), ACK slot and acceptance filters 0x100–0x3FF; bus-length and frame-length plots

## Digital modulation tab (`#modulation`)
- **ASK, FSK, PSK (BPSK / QPSK / 8PSK), QAM (16 / 64)** – data bits grouped into Gray-coded symbols drive the carrier; the waveform plays symbol by symbol with each symbol's amplitude, frequency or phase, plus noise
- I/Q constellation (FSK: f₀/f₁ correlators) with the current phasor, a cloud of noisy received symbols and wrong decisions in red; the receiver compares sent and decided bits and measures the bit error rate by Monte Carlo against the textbook formula
- Eb/N0 and carrier-cycles sliders, new random data; spectrum at the same bit rate (main lobe 2 R_b / k, ASK carrier line, FSK two tones) and BER versus Eb/N0 for all schemes

## OFDM tab (`#ofdm`)
- **Build an OFDM symbol** – 2–16 subcarriers, each with a QPSK or 16-QAM symbol, drawn one by one and summed into the OFDM symbol with its cyclic prefix (the periodic extension), envelope and PAPR; animated head-to-tail phasor chain; subcarrier spectra peaking on each other's nulls; PAPR CCDF
- **Multipath and cyclic prefix** – 64-point IFFT/FFT burst through a two-path channel (echo delay, strength, SNR); direct and echo symbol blocks with the FFT window and the ISI region when the echo exceeds the prefix; |H(k)| across subcarriers with deep fades; constellation after the FFT with or without the one-tap equalizer, EVM and symbol errors; EVM versus echo delay

## Optoelectronics tab (`#optoelectronics`)
- **Photodiode / solar cell** – Si, GaAs, Ge or InGaAs; photons absorbed at the depth set by the measured absorption coefficient α(λ), electron-hole pairs collected from the depletion region or lost to recombination; band diagram with absorption and separation; single wavelength or sunlight (black-body AM1.5), solar cell with a load or photodiode under reverse bias, temperature, anti-reflection coating; J–V curve with power and load line (V_oc, FF, efficiency), quantum efficiency versus wavelength with the cutoff λ_c = 1240/E_g
- **LED / laser** – GaN, InGaN blue and green, AlGaInP, GaAs and indirect Si; carriers recombining in the quantum wells and emitting photons of the band-gap colour (Si: phonons, heat); laser mirrors, threshold and coherent beam; emission spectrum (≈ 1.8 kT wide, or a narrow laser line) and light output versus current

## Semiconductor basics tab (`#semiconductor-basics`)
- **Bands and Fermi level** – Si, Ge or GaAs, intrinsic, n-type (P) or p-type (B), doping and temperature; band diagram with E_c, E_v, E_i, E_F, donor/acceptor levels and their ionization, next to g(E), f(E) and the electron and hole distributions on the same energy axis; E_F versus doping and n, p versus doping (n·p = n_i²)
- **Carriers versus temperature** – animated lattice with dopants (bound when frozen out, free in the extrinsic range) and thermally broken bonds; charge neutrality with incomplete ionization; n versus 1000/T with freeze-out, extrinsic and intrinsic regions, E_F versus T
- **Hall effect and mobility** – Hall bar with carriers deflected by B and the charge piling up on one edge, sign of V_H for n- and p-type; Hall coefficient, carrier density, conductivity, mobility (Caughey–Thomas with lattice scattering)

## GaN HEMT tab (`#gan-hemt`)
- **How the 2DEG forms** – Al fraction, AlGaN barrier thickness, gate voltage, Schottky (normally on) or p-GaN (normally off) gate; layer stack with the ±σ polarization charges and the animated electron sheet, conduction band along the depth with the triangular well below E_F; n_s versus barrier thickness with the critical thickness, n_s versus V_GS and the threshold
- **HEMT I–V and Si / SiC / GaN** – cross-section with source, gate, drain, SiN passivation and optional field plate, 2DEG electrons depleted under the gate; I_D–V_DS family (velocity saturation plus access resistances); off-state lateral field at 400 V against the 3.3 MV/cm critical field and the resulting breakdown voltage; specific on-resistance versus breakdown voltage with the Si, SiC and GaN limits and this device
- **GaN-on-Si substrate** – substrate (Si(111), SiC or sapphire), buffer on silicon (none, AlN only, step-graded AlGaN or AlN/GaN superlattice), cool-down temperature from 1050 °C, epi thickness, substrate thickness and wafer diameter; epitaxial stack with AlN nucleation, transition layers and C-doped buffer, threading dislocations that bend over in the buffer, melt-back pits when GaN is grown directly on Si, stress arrows and cracks; wafer bow from the Stoney equation drawn exaggerated against the ±50 µm fab limit; table of substrates (lattice misfit, thermal conductivity, wafer size, cost, use) with channel heating at 5 W/mm; film stress versus temperature for Si, SiC and sapphire, bow versus substrate thickness for several diameters; readouts for stress, bow, crack-free thickness and vertical buffer breakdown (or channel heating on insulating substrates)

## Power integrity tab (`#power-integrity`)
- **Impedance versus frequency** – regulator, bulk 330 µF, 1 µF and 100 nF ceramic banks (count sliders, each R-L-C), package inductance and on-die capacitance; |Z(f)| seen from the die from 1 kHz to 1 GHz against the target impedance V·5 %/ΔI with the violations shaded; a sweeping cursor shows in the circuit which element delivers the current at each frequency; impedance of each bank alone and peak |Z| below and above 10 MHz versus the number of 1 µF capacitors
- **Load step and voltage droop** – transient of the same ladder (backward Euler, geometric time step) for a 1 ns load step on a log time axis: first, second and third droop against the tolerance, the hand-over of the current from the die to the 100 nF, 1 µF, bulk capacitors and the regulator, worst droop versus on-die capacitance

## SiGe HBT process tab (`#sige-hbt-process`)
- **Cross-section** – finished SiGe BiCMOS HBT with 13 numbered layers (n+ poly emitter, nitride spacers, p+ poly extrinsic base, SiGe:C base, STI, SIC, n− collector, n+ buried layer, sinker, deep trench, substrate, silicide/W/M1, oxide), animated electron path from emitter to collector contact with density ∝ I_C; V_BE slider, doping profile and Gummel plot
- **Base profile and anneal** – peak Ge, SiGe thickness, carbon on/off, anneal temperature and time, collector doping; As, B (as grown and annealed, D_B Arrhenius with ×4 transient-enhanced diffusion without carbon), C and the graded Ge on a depth axis, the E–B and B–C junctions and W_B; conduction band with the Ge drift field or the parasitic barrier when boron leaves the SiGe; f_T (Kroemer τ_B, τ_BC) and W_B versus anneal temperature with and without carbon
- **Strain and critical thickness** – lattice picture (pseudomorphic or relaxed with a misfit dislocation), stable / metastable / relaxed map with the Matthews–Blakeslee and People–Bean curves and your layer; h_c and ΔE_g (strained versus relaxed) versus Ge fraction
- **Self-aligned geometry → f_max** – double-poly self-aligned emitter–base with emitter width, collector doping and current density: R_bi, R_link, R_bx, C_CB depletion, C_BE and Kirk push-out drawn to scale, R_B and delay budgets; f_T and f_max versus J_C with J_K, peak f_max versus W_E

## Quiz and glossary
- **Quiz** (? button in the header) – multiple-choice questions generated from the "Explain the terms" list of the open tab, or of all tabs; score, feedback and a link to the term in its tab
- **Learning path** (route button) – suggested order of all tabs in seven stages, from semiconductor basics to communications and radar; click a tab to open it, a tab is ticked after a few seconds in it (stored in the browser), with progress, a "continue with" shortcut and a reset
- **Glossary** (book button) – every term explained on the site (about 565, including IRDS, subthreshold swing and mV/dec, the 60 mV/dec limit, DIBL, short-channel effect, GAA process steps, gm/Id, intrinsic gain, Vth flavours, PIP and MOS capacitors, Kelvin, TCR, 1/f noise) in one filterable alphabetical list, each linked to its tab; works in English and Chinese

Tabs are grouped into five topics (Devices · Circuits · Power & RF · Fab & yield · Package & reliability); the topic selector in the header shows that topic's tabs.

**Find** (magnifier button in the header, Ctrl+K or /) searches every tab at once, open or not: tab and view names, the "How it works" text of every view, glossary terms, tables, lists and controls, in English and 繁體中文 whichever language is shown. Picking a result opens that tab and view, opens the glossary if needed, and highlights the match.

The footer shows when the site was last updated (the deploy time of the page).

Every tab has hover/tap explanations on its readouts and equations, plus an **Explain the terms** panel: a step-by-step walkthrough, live tables computed from the current settings, and a glossary.

Light / dark theme toggle (follows the system by default).

Every plot and animation has a zoom button in its top-right corner.

English / 繁體中文 toggle (globe button in the header, remembered per browser). The `I18N_ZH` table and the small switcher in the head of `index.html` swap the page text, tooltips and canvas labels, so equations and numbers stay live.
