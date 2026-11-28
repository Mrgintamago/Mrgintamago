<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Nguyễn Xuân Quang · AI Security"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/VinSOC-AI_Intern-3a1466?style=flat-square&labelColor=1e0b36"/>
  <img src="https://img.shields.io/badge/VinUni_×_Vingroup-AI_Talent_Program_Cohort_3-6a3093?style=flat-square&labelColor=1e0b36"/>
  <img src="https://img.shields.io/badge/PTIT-Information_Security-9b5de5?style=flat-square&labelColor=1e0b36"/>
  <img src="https://visitor-badge.laobi.icu/badge?page_id=Mrgintamago.Mrgintamago&left_color=%231e0b36&right_color=%23b57edc"/>
</p>

<br/>

<table>
<tr>
<td width="55%" valign="top">

### About

I work on the security side of AI: how an LLM agent should read alerts, call tools and touch state without becoming the weakest link in a SOC.

Right now I am an AI Intern in the AI Solutions Department at **VinSOC**. I am also an alumnus of Cohort 3 of the **Vingroup 20,000 Applied AI Talent Program** at VinUniversity as an AI Safety Engineer on the AI Infrastructure & Data track. I study Information Security at PTIT, Ho Chi Minh City.

Most of my lab time goes to Wazuh rules, YARA, FLARE-VM and red teaming my own detections to see what survives.

</td>
<td width="45%" align="center" valign="middle">
  <img src="https://media2.giphy.com/media/32o1C0pz7HHC32ShtI/giphy.gif" width="100%" alt="Keqing in Liyue Harbor"/>
  <sub>Keqing, Liyue Harbor · miHoYo / HOYO-MiX</sub>
</td>
</tr>
</table>

<br/>

## Experience

<table>
<tr>
<td width="30%" valign="top"><b>VinSOC</b><br/><sub>2026</sub></td>
<td valign="top">AI Intern, AI Solutions Department.</td>
</tr>
<tr>
<td valign="top"><b>Vingroup 20,000 Applied AI Talent Program</b><br/><sub>VinUniversity · Cohort 3 · 2026</sub></td>
<td valign="top">
AI Safety Engineer, AI Infrastructure & Data track. Twelve weeks full time on the 3 + 3 + 6 model: three weeks of foundations, three of applied simulation and six on a real project with an industry partner. Daily labs covered RAG, multi-agent systems, guardrails and HITL, data pipelines, lakehouse, feature stores, model serving and data governance.
<br/><br/>
On team project <b>P-203</b> I built the data and control pipeline: evidence hashing on ingest (G1), typed parsing with per field trust levels (G2), the sanitisation gate that every alert, tool result and model response passes before it reaches the agent (G4), and the workflow layer that is the single writer of state (G5).
</td>
</tr>
<tr>
<td valign="top"><b>PTIT</b><br/><sub>2022 to present</sub></td>
<td valign="top">Information Security, senior year. GPA 3.5 / 4.0 this year.</td>
</tr>
</table>

<br/>

## Selected work

Several of these are private or belong to partners, P-203 included, so they will not show up in my repositories.

| Project | What it does | Stack |
|:--|:--|:--|
| **Agentic SOC with Guardrails** · P-203 · [site](https://c4-app-203.io.vn) | Automates alert investigation while every agent action stays behind explicit controls, validation checkpoints and a human reviewer. | LangGraph, Python |
| **Wazuh SIEM Lab with ML detection** | Ran a full intrusion chain on an isolated segment (SMB brute force, privileged session, LOLBin payload, log clearing, WMI persistence), then rebuilt the timeline from Wazuh alerts and mapped it to ATT&CK. Detection survived the log wipe. | Wazuh, Sysmon, YARA, Impacket, NetExec |
| [**Multi-layer NIDS**](https://github.com/Mrgintamago/Multiplayer-IDS) | Packet, flow and session detectors in parallel. F1 0.998 / 0.985 / 0.973; in a live red team test it raised 35 clean alerts at 4.8 ms mean latency under 98 MB RAM. | LightGBM, scikit-learn, Scapy, Zeek |
| **DPDK network data pipeline** | Turns PCAP traces into flow records for training and captures live traffic with DPDK during testing. | DPDK, PCAP |
| [**RAG_PENTEST**](https://github.com/Mrgintamago/RAG_PENTEST) | Internal document QA hardened against its own security checklist: OIDC login through Auth0, with each security requirement tracked against automated tests. | Streamlit, Auth0, Chroma, Gemini |
| **IoT malware classification** | Classifies Mirai, Gafgyt, DarkNexus and Tsunami from runtime behaviour, explains with SHAP and tests on an unseen CPU architecture. | XGBoost, LightGBM, LSTM, SHAP |

<br/>

## Toolkit

<p>
<b>AI security</b><br/>
<img src="https://img.shields.io/badge/LangGraph-1e0b36?style=for-the-badge&logo=langchain&logoColor=c4a1f0"/>
<img src="https://img.shields.io/badge/Guardrails-1e0b36?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Prompt_Injection_Defense-1e0b36?style=for-the-badge"/>
</p>
<p>
<b>Detection and response</b><br/>
<img src="https://img.shields.io/badge/Wazuh-1e0b36?style=for-the-badge&logo=wazuh&logoColor=c4a1f0"/>
<img src="https://img.shields.io/badge/Elastic-1e0b36?style=for-the-badge&logo=elastic&logoColor=c4a1f0"/>
<img src="https://img.shields.io/badge/Sysmon-1e0b36?style=for-the-badge&logo=windows&logoColor=c4a1f0"/>
<img src="https://img.shields.io/badge/YARA-1e0b36?style=for-the-badge&logo=virustotal&logoColor=c4a1f0"/>
<img src="https://img.shields.io/badge/MITRE_ATT%26CK-1e0b36?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Zeek-1e0b36?style=for-the-badge&logo=wireshark&logoColor=c4a1f0"/>
</p>
<p>
<b>Offense and malware analysis</b><br/>
<img src="https://img.shields.io/badge/Kali-1e0b36?style=for-the-badge&logo=kalilinux&logoColor=c4a1f0"/>
<img src="https://img.shields.io/badge/Metasploit-1e0b36?style=for-the-badge&logo=metasploit&logoColor=c4a1f0"/>
<img src="https://img.shields.io/badge/Impacket-1e0b36?style=for-the-badge&logo=python&logoColor=c4a1f0"/>
<img src="https://img.shields.io/badge/FLARE--VM-1e0b36?style=for-the-badge"/>
</p>
<p>
<b>Code and infrastructure</b><br/>
<img src="https://img.shields.io/badge/Python-1e0b36?style=for-the-badge&logo=python&logoColor=c4a1f0"/>
<img src="https://img.shields.io/badge/C%23-1e0b36?style=for-the-badge&logo=dotnet&logoColor=c4a1f0"/>
<img src="https://img.shields.io/badge/Java-1e0b36?style=for-the-badge&logo=openjdk&logoColor=c4a1f0"/>
<img src="https://img.shields.io/badge/SQL-1e0b36?style=for-the-badge&logo=postgresql&logoColor=c4a1f0"/>
<img src="https://img.shields.io/badge/Docker-1e0b36?style=for-the-badge&logo=docker&logoColor=c4a1f0"/>
<img src="https://img.shields.io/badge/Linux-1e0b36?style=for-the-badge&logo=linux&logoColor=c4a1f0"/>
<img src="https://img.shields.io/badge/AWS-1e0b36?style=for-the-badge&logo=amazonwebservices&logoColor=c4a1f0"/>
</p>

<br/>

## Off duty

Keqing main. She is the Yuheng of the Liyue Qixing and refuses to wait for a god to sort things out, which is also how I feel about unverified alerts.

<p align="center">
  <a href="https://www.youtube.com/watch?v=rPLh5QAedUE">
    <img src="https://img.youtube.com/vi/rPLh5QAedUE/maxresdefault.jpg" width="80%" alt="Character Demo: Keqing, Yuheng of the Qixing"/>
  </a>
  <br/>
  <sub>Official character demo · <i>Keqing: Yuheng of the Qixing</i> · Genshin Impact on YouTube</sub>
</p>

<br/>

## Contact

<p>
<a href="mailto:xuanquanghhh1@gmail.com"><img src="https://img.shields.io/badge/Email-1e0b36?style=for-the-badge&logo=gmail&logoColor=c4a1f0"/></a>
<a href="https://discordapp.com/users/695651549128556654"><img src="https://img.shields.io/badge/Discord-1e0b36?style=for-the-badge&logo=discord&logoColor=c4a1f0"/></a>
<a href="https://www.facebook.com/micu.keq.furi/"><img src="https://img.shields.io/badge/Facebook-1e0b36?style=for-the-badge&logo=facebook&logoColor=c4a1f0"/></a>
</p>
