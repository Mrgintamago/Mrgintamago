<h1 align="center">Nguyễn Xuân Quang</h1>

<p align="center">
  <a href="https://github.com/Mrgintamago"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3200&pause=900&color=B57EDC&center=true&vCenter=true&width=560&lines=AI+Security+Engineer;Guardrails+for+LLM+agents+in+the+SOC;Detection+engineering+%C2%B7+Malware+analysis" alt="typing"/></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/VinSOC-AI_Intern-3a1466?style=flat-square&labelColor=1e0b36"/>
  <img src="https://img.shields.io/badge/VinUni_×_Vingroup-AI_Talent_Cohort_3-6a3093?style=flat-square&labelColor=1e0b36"/>
  <img src="https://img.shields.io/badge/PTIT-Information_Security-9b5de5?style=flat-square&labelColor=1e0b36"/>
</p>

<br/>

<table>
<tr>
<td width="58%" valign="middle">

### About

AI Intern at **VinSOC**. Alumnus of Cohort 3, **Vingroup 20,000 Applied AI Talent Program** at VinUniversity, AI Safety Engineer track.

I build guardrails for LLM agents inside the SOC, write detections in Wazuh and YARA, and attack my own lab to see which ones hold.

<img src="https://img.shields.io/badge/LangGraph-1e0b36?style=flat-square&logo=langchain&logoColor=c4a1f0"/>
<img src="https://img.shields.io/badge/Wazuh-1e0b36?style=flat-square&logo=wazuh&logoColor=c4a1f0"/>
<img src="https://img.shields.io/badge/Elastic-1e0b36?style=flat-square&logo=elastic&logoColor=c4a1f0"/>
<img src="https://img.shields.io/badge/YARA-1e0b36?style=flat-square&logo=virustotal&logoColor=c4a1f0"/>
<img src="https://img.shields.io/badge/Kali-1e0b36?style=flat-square&logo=kalilinux&logoColor=c4a1f0"/>
<img src="https://img.shields.io/badge/Python-1e0b36?style=flat-square&logo=python&logoColor=c4a1f0"/>
<img src="https://img.shields.io/badge/Docker-1e0b36?style=flat-square&logo=docker&logoColor=c4a1f0"/>

</td>
<td width="42%" align="center"><img src="assets/keqing-night.gif" width="100%"/></td>
</tr>
</table>

<table>
<tr>
<td width="34%" align="center"><img src="assets/opulent-1.gif" width="100%"/></td>
<td width="66%" valign="middle">

### Experience

**VinSOC** <sub>2026</sub><br/>
AI Intern, AI Solutions Department.

**Vingroup 20,000 Applied AI Talent Program** <sub>VinUniversity · Cohort 3 · 2026</sub><br/>
AI Safety Engineer, AI Infrastructure & Data track. Twelve weeks full time: data and feature pipelines, containerised serving, monitoring and tracing, guardrails and human in the loop.

**PTIT** <sub>2022 to now</sub><br/>
Information Security, senior year. Last semester GPA 3.5 / 4.0.

</td>
</tr>
</table>

<br/>

## Projects

<sub>🔒 private or partner owned, so the code is not public. Details below.</sub>

<table>
<tr>
<td width="68%" valign="top">

#### Agentic SOC with Guardrails 🔒
<sub>P-203 · VinUni AI Talent Program · team of 4 · [c4-app-203.io.vn](https://c4-app-203.io.vn)</sub>

A LangGraph agent investigates security alerts, but every step it takes is bounded by explicit controls, validation checkpoints and a human approver. I owned the data and control pipeline:

**G1** evidence hashing on ingest, so any change to evidence is detectable<br/>
**G2** typed parsing with a trust level on every field<br/>
**G4** a sanitisation gate that every alert, tool result and model response passes before it reaches the agent<br/>
**G5** the workflow layer, the single writer of investigation state

<sub>LangGraph · Python · Docker</sub>

</td>
<td width="32%" align="center"><img src="assets/art-2023.jpg" width="100%"/></td>
</tr>
</table>

<table>
<tr>
<td width="32%" align="center"><img src="assets/idle.gif" width="78%"/></td>
<td width="68%" valign="top">

#### Wazuh SIEM Lab with ML Detection 🔒
<sub>team of 4</sub>

Ran a full intrusion chain on an isolated lab segment: SMB brute force, privileged session, LOLBin payload, log clearing and WMI persistence. Then rebuilt the attack timeline from Wazuh alerts and mapped each step to MITRE ATT&CK. Detection survived the attacker's log wipe.

Custom Wazuh rules and decoders, Sysmon, FIM, YARA and IOC lists on the defence side.

<sub>Kali · NetExec · Impacket · Wazuh · Sysmon · YARA</sub>

</td>
</tr>
</table>

<table>
<tr>
<td width="68%" valign="top">

#### IoT Malware Classification 🔒
<sub>CIC-YNU-IoTMal 2026 dataset</sub>

Classifies IoT malware families (Mirai, Gafgyt, DarkNexus, Tsunami) from runtime behaviour instead of static signatures, across four CPU architectures: ARM, MIPS, MIPSEL and x86. Compares Random Forest, XGBoost, LightGBM and LSTM, explains the chosen model with SHAP, and tests on an architecture held out of training. Deployment target is an emulated OpenWrt router in QEMU.

<sub>XGBoost · LightGBM · LSTM · SHAP · QEMU</sub>

</td>
<td width="32%" align="center"><img src="assets/art-2020.jpg" width="100%"/></td>
</tr>
</table>

<table>
<tr>
<td width="32%" align="center"><img src="assets/opulent-3.gif" width="78%"/></td>
<td width="68%" valign="top">

#### DPDK Network Data Pipeline 🔒
<sub>team of 2</sub>

The network data pipeline behind the ML detectors. Converts PCAP traces into flow records for offline training, and uses DPDK to capture and process packets during live testing.

<sub>DPDK · PCAP · flow extraction</sub>

#### [Multi-layer NIDS](https://github.com/Mrgintamago/Multiplayer-IDS)
<sub>team of 2</sub>

Packet, flow and session level detectors running in parallel, trained across four datasets. F1 0.998 / 0.985 / 0.973. In a live red team test: 35 clean alerts, 4.8 ms mean latency, under 98 MB RAM.

<sub>LightGBM · scikit-learn · Scapy · Zeek · Wazuh</sub>

</td>
</tr>
</table>

<table>
<tr>
<td width="68%" valign="top">

#### [RAG_PENTEST](https://github.com/Mrgintamago/RAG_PENTEST)

Internal document QA with OIDC login through Auth0, a Chroma vector store and Gemini, hardened against its own security requirement checklist with automated tests.

<sub>Streamlit · Auth0 · Chroma · Ollama · Gemini</sub>

</td>
<td width="32%" align="center"><img src="assets/art-lantern.jpg" width="100%"/></td>
</tr>
</table>

<br/>

<p align="center">
  <a href="https://www.youtube.com/watch?v=rPLh5QAedUE"><img src="https://img.youtube.com/vi/rPLh5QAedUE/maxresdefault.jpg" height="220"/></a>
  <img src="assets/liyue.gif" height="220"/>
  <br/><sub>▶ Character Demo · Keqing: Yuheng of the Qixing · art and clips © HoYoverse</sub>
</p>

<br/>

<p align="center">
  <img src="assets/chibi.gif" width="56"/><br/>
  <a href="mailto:xuanquanghhh1@gmail.com"><img src="https://img.shields.io/badge/Email-1e0b36?style=for-the-badge&logo=gmail&logoColor=c4a1f0"/></a>
  <a href="https://discordapp.com/users/695651549128556654"><img src="https://img.shields.io/badge/Discord-1e0b36?style=for-the-badge&logo=discord&logoColor=c4a1f0"/></a>
  <a href="https://www.facebook.com/micu.keq.furi/"><img src="https://img.shields.io/badge/Facebook-1e0b36?style=for-the-badge&logo=facebook&logoColor=c4a1f0"/></a>
  <br/><img src="https://visitor-badge.laobi.icu/badge?page_id=Mrgintamago.Mrgintamago&left_color=%231e0b36&right_color=%23b57edc"/>
</p>
