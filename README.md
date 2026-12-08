<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1F3A,55:13315C,100:F5A623&height=210&section=header&text=Mugambi%20Isaiah&fontSize=54&fontColor=FFFFFF&fontAlignY=35&desc=Bioinformatician%20%7C%20Computational%20Genomics%20%7C%20AI%20for%20Precision%20Medicine&descSize=17&descAlignY=57&animation=fadeIn" alt="Mugambi Isaiah: Bioinformatician" width="100%"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=19&duration=3000&pause=1000&color=F5A623&center=true&vCenter=true&width=680&lines=Turning+sequencing+data+into+clinical+insight;NGS+%E2%80%A2+scRNA-seq+%E2%80%A2+GWAS+%E2%80%A2+AMR+%E2%80%A2+Machine+Learning;Reproducible+pipelines+on+HPC+%E2%80%94+from+raw+reads+to+results;Decoding+life%2C+one+gene%2C+one+code+at+a+time." alt="Turning sequencing data into clinical insight"/>
</p>

<p align="center">
  <a href="https://mugambi24.github.io"><img src="https://img.shields.io/badge/Portfolio-mugambi24.github.io-F5A623?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/mugambi-isaiah-230593150/"><img src="https://img.shields.io/badge/LinkedIn-Mugambi%20Isaiah-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:isaiahmugambi30@gmail.com"><img src="https://img.shields.io/badge/Email-Get%20in%20touch-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://x.com/IMugambiKe"><img src="https://img.shields.io/badge/X-@IMugambiKe-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"/></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Open%20to%20bioinformatics%20roles%20%26%20PhD%20opportunities-2EA043?style=flat-square" alt="Open to opportunities"/>
  <img src="https://img.shields.io/badge/Based%20in-Birmingham%2C%20UK-0B1F3A?style=flat-square" alt="Based in Birmingham, UK"/>
</p>

<br/>

<table align="center">
  <tr>
    <td align="center" width="25%"><h2>8,616</h2><sub>bacterial isolates modelled<br/>for AMR prediction</sub></td>
    <td align="center" width="25%"><h2>0.93</h2><sub>median balanced accuracy<br/>across 34 antibiotics</sub></td>
    <td align="center" width="25%"><h2>HPC</h2><sub>Seurat &amp; GWAS workflows<br/>on a SLURM cluster</sub></td>
    <td align="center" width="25%"><h2>1 of 3</h2><sub>Allan &amp; Nesta Ferguson<br/>Scholars, Africa &amp; India</sub></td>
  </tr>
</table>

---

### About

I'm a **bioinformatician with wet-lab roots**. I started in a molecular biology lab, and I'm now completing an **MSc in Bioinformatics & Genomic Medicine at Aston University** (graduating 2027) as an **Allan & Nesta Ferguson Scholar**. With a foundation in **mathematics, biology and IT**, I build **reproducible, well-documented pipelines** that take sequencing data from raw reads to results a clinician or scientist can act on.

**What I bring to a team**

- **End-to-end NGS analysis:** QC, alignment, variant calling, annotation and interpretation
- **Single-cell & population genomics:** Seurat integration and GWAS on 1000 Genomes data, run at scale on HPC
- **Machine learning done carefully:** leakage-aware validation, model cards and honest error analysis
- **Clear communication:** a trained science educator who has mentored students to national science festivals

---

### Featured work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Mugambi24/Ecoli-AMR-Genomics-ML"><b>E. coli Antimicrobial Resistance: Genomics + ML</b></a><br/>
      <sub><code>Python</code> <code>scikit-learn</code> <code>AMRFinderPlus</code> <code>QUAST</code></sub>
      <p>Screens public <i>E. coli</i> genomes for resistance genes and mutations, then predicts lab-tested resistance to 34 antibiotics from genotype.</p>
      <ul>
        <li>Trained on <b>8,616 isolates</b> with SNP-cluster-grouped CV to prevent leakage</li>
        <li><b>0.93</b> median balanced accuracy; <b>88%</b> agreement on held-out genomes</li>
        <li>Model card, error analysis and limitations documented</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <b>Human Liver Cirrhosis: Single-cell RNA-seq</b> <img src="https://img.shields.io/badge/in%20progress-F5A623?style=flat-square" alt="in progress"/><br/>
      <sub><code>R</code> <code>Seurat</code> <code>HPC / SLURM</code></sub>
      <p>Integrates healthy and cirrhotic human liver scRNA-seq data (GSE136103, Ramachandran <i>et al.</i>, 2019) to identify the cell populations that change in fibrosis.</p>
      <ul>
        <li>QC → integration → clustering → annotation → differential expression</li>
        <li>Runs end-to-end on the Aston HPC cluster</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Mugambi24/SARS_CoV2_Bioinformatics_Project"><b>SARS-CoV-2 Genomic Surveillance Pipeline</b></a><br/>
      <sub><code>FastQC</code> <code>BWA-MEM</code> <code>Samtools</code> <code>FreeBayes</code></sub>
      <p>A reproducible NGS workflow on public SRA samples: read QC, alignment to Wuhan-Hu-1, BAM processing and variant calling for viral surveillance.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Mugambi24/EDA_Protein_Consequences"><b>EDA Protein Consequences & Haplotype Phasing</b></a><br/>
      <sub><code>Python</code> <code>pytest</code> <code>Probabilistic inference</code></sub>
      <p>Transcript-aware workflows for <i>EDA</i>-A1/A2 coding consequences, calibrated RNA evidence and probabilistic phase reconstruction, with a full test suite.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Mugambi24/BLAST-Tool-Integrating-R-Python-and-Linux-Tools"><b>Comparative Protein Analysis with BLAST+</b></a><br/>
      <sub><code>BLAST+</code> <code>R / ggplot2</code> <code>Python</code> <code>Linux</code></sub>
      <p>Benchmarks NCBI Web BLASTP against a reproducible local BLAST+ workflow to compare human ectodysplasin-A with vertebrate orthologues.</p>
    </td>
    <td width="50%" valign="top">
      <b>GWAS on 1000 Genomes (East Asian)</b> <img src="https://img.shields.io/badge/coming%20soon-13315C?style=flat-square" alt="coming soon"/><br/>
      <sub><code>PLINK</code> <code>Bash</code> <code>HPC / SLURM</code></sub>
      <p>An HPC association-study workflow covering sample and variant QC, population structure and association testing.</p>
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://mugambi24.github.io"><img src="https://img.shields.io/badge/View%20full%20portfolio%20%E2%86%92-0B1F3A?style=for-the-badge" alt="View full portfolio"/></a>
</p>

---

### Technical skills

<table>
  <tr>
    <td width="24%"><b>Languages &amp; environment</b></td>
    <td><img src="https://skillicons.dev/icons?i=python,r,bash,linux,git,github,vscode,docker&theme=dark" alt="Python, R, Bash, Linux, Git, GitHub, VS Code, Docker"/></td>
  </tr>
  <tr>
    <td><b>Genomics &amp; NGS</b></td>
    <td>FastQC · MultiQC · BWA · Bowtie2 · STAR · Samtools · FreeBayes · SPAdes · QUAST · variant annotation · VCF/FASTA</td>
  </tr>
  <tr>
    <td><b>Transcriptomics &amp; population genetics</b></td>
    <td>Bulk RNA-seq · scRNA-seq (Seurat) · GWAS (PLINK) · 1000 Genomes</td>
  </tr>
  <tr>
    <td><b>Pathogen genomics</b></td>
    <td>AMRFinderPlus · NCBI Pathogen Detection · viral variant surveillance</td>
  </tr>
  <tr>
    <td><b>Protein &amp; structure</b></td>
    <td>BLAST+ · InterProScan · UniProt · MEGA · AlphaFold · PyMOL</td>
  </tr>
  <tr>
    <td><b>Machine learning &amp; data</b></td>
    <td>scikit-learn · PyTorch · TensorFlow · pandas · Matplotlib · Seaborn · ggplot2 · Jupyter</td>
  </tr>
  <tr>
    <td><b>Infrastructure</b></td>
    <td>HPC / SLURM · Conda · Git · reproducible, documented workflows</td>
  </tr>
</table>

---

### Education &amp; highlights

| | |
|---|---|
| 🎓 **MSc Bioinformatics & Genomic Medicine**, Aston University, UK | 2026 – 2027 |
| 🏅 **Allan & Nesta Ferguson Scholarship**, one of three students selected from Africa and India | 2026 |
| 🎓 **BEd Science (Mathematics, Biology, IT)**, Second Class Upper Division, Kenya | |
| 🧪 **Molecular biology laboratory experience**, the wet-lab foundation for my genomic analysis | |
| 🏆 **STEM mentor, Young Scientists Kenya**: supervised a student project at the Kenya National Research Festival | 2024 |

---

### Research interests

<p>
  <img src="https://img.shields.io/badge/Clinical%20genomics-0B1F3A?style=flat-square" alt="Clinical genomics"/>
  <img src="https://img.shields.io/badge/Variant%20effect%20prediction%20in%20African%20genomes-0B1F3A?style=flat-square" alt="Variant effect prediction in African genomes"/>
  <img src="https://img.shields.io/badge/Single--cell%20biology-0B1F3A?style=flat-square" alt="Single-cell biology"/>
  <img src="https://img.shields.io/badge/Antimicrobial%20resistance-0B1F3A?style=flat-square" alt="Antimicrobial resistance"/>
  <img src="https://img.shields.io/badge/Multi--omics%20integration-0B1F3A?style=flat-square" alt="Multi-omics integration"/>
  <img src="https://img.shields.io/badge/AI%20for%20precision%20medicine-F5A623?style=flat-square" alt="AI for precision medicine"/>
</p>

---

### GitHub activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Mugambi24&hide_border=true&background=0B1F3A&ring=F5A623&fire=F5A623&currStreakLabel=F5A623&sideLabels=FFFFFF&currStreakNum=FFFFFF&sideNums=FFFFFF&dates=C9D3E3&stroke=13315C" alt="GitHub contribution streak"/>
</p>

---

<p align="center">
  <b>Hiring in bioinformatics, genomics or computational biology?</b><br/>
  I'd be glad to talk. Reach me by <a href="mailto:isaiahmugambi30@gmail.com">email</a> or on <a href="https://www.linkedin.com/in/mugambi-isaiah-230593150/">LinkedIn</a>, or see more at <a href="https://mugambi24.github.io">mugambi24.github.io</a>.
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:F5A623,45:13315C,100:0B1F3A&height=110&section=footer" alt="" width="100%"/>
</p>
