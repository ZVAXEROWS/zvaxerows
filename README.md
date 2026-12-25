<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:27F584,50:26FF79,100:5AF2C9&text=Ahmed%20Mohamed%20Khalaf&fontColor=ffffff&fontSize=46&fontAlignY=36&desc=AI%20Engineer%20%C2%B7%20Software%20Developer&descSize=20&descAlignY=57&animation=fadeIn" width="100%" alt="Ahmed Mohamed Khalaf: AI Engineer and Software Developer"/>
</p>

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=900&color=76B900&center=true&vCenter=true&width=680&height=40&lines=Searching+1M+vectors+on+a+4+GB+laptop+GPU;Machine+learning+from+scratch+in+C%2B%2B+and+CUDA;Bilingual+Arabic-English+document+retrieval;If+it+can+run+in+parallel%2C+it+should" alt="Searching 1M vectors on a 4 GB laptop GPU"/>
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ahmed-mohamed-2034a5316"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://zvaxerows.github.io/portfolio/index.html"><img src="https://img.shields.io/badge/Portfolio-76B900?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/></a>
  <a href="mailto:ahmedmkh1026@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://www.instagram.com/amk._.17/"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"/></a>
  <a href="https://discord.com/users/zvaxerows"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"/></a>
</p>

## `> whoami`

```cpp
struct Engineer {
    std::string_view name      = "Ahmed Mohamed Khalaf";
    std::string_view role      = "AI Engineer & Software Developer";
    std::string_view education = "4th-year CS @ Ain Shams University, Cairo";
    std::string_view community = "Vice President @ ConnectX";

    std::array<std::string_view, 4> focus = {
        "GPU programming", "vector search", "RAG & retrieval", "ML from scratch"
    };

    std::string_view building  = "RetrievAR, bilingual document retrieval";
    std::string_view learning  = "Hugging Face NLP course";
};
```

## ⚡ Spotlight: 1 million vectors on a 4 GB laptop GPU

**[cuda-vector-search](https://github.com/ZVAXEROWS/cuda-vector-search)** finds nearest neighbours directly on 16-byte compressed codes, without decompressing them. Written in CUDA/C++ and checked against a CPU reference.

| Search (SIFT1M, RTX 3050 Laptop) | Recall@10 | Queries/s | GPU memory |
|:--|--:|--:|--:|
| Exact | 100% | 341 | 640 MB |
| **Compressed, best 100 re-checked** | **97.1%** | **~10,900** | **16.5 MB** |
| | | **~32x faster** | **~39x smaller** |

## 🧠 AI & GPU Projects

| Project | What it does | Built with |
|:--|:--|:--|
| **RetrievAR** <br/> <sub>🎓 Graduation project, in progress</sub> | Retrieves information from mixed-format Arabic-English financial documents. Accepted into Finaira Talent.AI Lab's co-advising program. | `RAG` `NLP` `Agentic AI` |
| **PhysLaw-SR** <br/> <sub>🔬 Research, in progress</sub> | Genetic programming that searches data for readable physical laws. Recovered the exact law in 14 of 15 runs on five simple synthetic laws. | `Python` `SymPy` `SciPy` |
| **[cudaml](https://github.com/ZVAXEROWS/ML_CPP-CU)** | Machine learning library with custom CUDA kernels for GPU-accelerated regression training. | `C++` `CUDA` |
| **[CudaGrep](https://github.com/ZVAXEROWS/CudaGrep)** | Text search engine that tests when a GPU can beat a multicore CPU, and where the data pipeline becomes the bottleneck. | `C++20` `CUDA` |
| **[cppml](https://github.com/ZVAXEROWS/cppml)** | Zero-dependency ML library and CLI: linear and polynomial regression, with its own matrix engine. | `C++` |
| **[Wan2.1 pipeline](https://github.com/Wan-Video/Wan2.1/pull/570)** <br/> <sub>🔀 Open-source PR, open</sub> | Diffusers-compatible pipeline that generates video from a first and last frame. | `PyTorch` `Diffusers` |
| **[SimplRag](https://github.com/ZVAXEROWS/SimplRag)** | Small end-to-end RAG: chunking, embeddings, vector store and LLM answers. | `Python` `ChromaDB` `Gemini` |
| **[TUIOllama](https://github.com/ZVAXEROWS/TUIOllama)** | Terminal chat for local LLMs, with streaming Markdown replies. | `Python` `Textual` `Ollama` |
| **[PromptLens](https://github.com/ZVAXEROWS/PromptLens)** | Set up a shot in a 3D photo studio and get a structured prompt for image-generation models. | `TypeScript` `React` `Three.js` |
| **[Heart Disease Prediction](https://github.com/J3Unknown/AI-Project)** | Compares classical ML models to predict heart disease risk, served as a web app. | `scikit-learn` `Streamlit` |

## 🛠️ Software & Systems

| Project | What it does | Built with |
|:--|:--|:--|
| **[Virtual Audio Router](https://github.com/ZVAXEROWS/Virtual-Audio-Router)** | Plays one Windows audio source on several output devices at once, with no virtual driver. | `C++` `WASAPI` `Python` |
| **[Gitory](https://github.com/ZVAXEROWS/Gitory)** | Desktop Git client with an interactive commit graph and side-by-side diffs. | `Python` `PySide6` |
| **[FOS](https://github.com/BeshoyEhab/FCIS-OS)** | Educational operating system: dynamic memory allocation, insert mode and command-line fixes. | `C` `QEMU` |
| **[Chessy](https://github.com/ZVAXEROWS/Chessy)** | Local-first chess app with unlimited Stockfish game analysis. | `Python` `PySide6` |
| **[WaterCam](https://github.com/ZVAXEROWS/WaterCam)** | Underwater camera app that ignores touch and runs entirely on the volume buttons. | `Flutter` `Dart` |
| **[dot-man](https://github.com/BeshoyEhab/dot-man)** | Dotfile manager with a Git branch per config and secret redaction. | `Python` |

<details>
<summary><b>📂 More projects</b></summary>
<br/>

| Project | What it does | Built with |
|:--|:--|:--|
| **[Text Completer](https://github.com/BeshoyEhab/DS-5-Project)** | Real-time autocomplete on a custom trie. | `C++` `Qt` |
| **[Will It Rain in My Paradise?](https://github.com/ZVAXEROWS/hackthon)** | NASA Space Apps 2025: explores historical weather for a place and date. | `JavaScript` `Express` |
| **[Examination System](https://github.com/ZVAXEROWS/OOP_Project)** | Exam platform with timed delivery, grading and role-based access. | `Java` |
| **[Flexing](https://github.com/ZVAXEROWS/Flexing)** | Combines several programming languages in one application. | `TypeScript` |
| **[Medicine Tracker](https://github.com/ZVAXEROWS/MSP-SummerTraining-Midicene-Project)** | Team-built medicine tracker with local storage. | `Flutter` `Hive` |
| **[Game Jam](https://github.com/ZVAXEROWS/Game-jam)** | Game jam entry made in Godot. | `GDScript` |

</details>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ZVAXEROWS/ZVAXEROWS/output/breakout-contribution-graph-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ZVAXEROWS/ZVAXEROWS/output/breakout-contribution-graph.svg">
    <img alt="Breakout contribution graph" src="https://raw.githubusercontent.com/ZVAXEROWS/ZVAXEROWS/output/breakout-contribution-graph.svg"/>
  </picture>
</p>

## 🧰 Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,c,py,ts,js,java,bash,pytorch,sklearn,linux,git,qt&perline=12" alt="C++, C, Python, TypeScript, JavaScript, Java, Bash, PyTorch, scikit-learn, Linux, Git, Qt"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA"/>
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white" alt="SciPy"/>
  <img src="https://img.shields.io/badge/SymPy-3B5526?style=flat-square&logo=sympy&logoColor=white" alt="SymPy"/>
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest"/>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit"/>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter"/>
</p>

<details>
<summary><b>🎓 Courses & certifications</b></summary>
<br/>

**AI & machine learning**
- Machine Learning Specialization, DeepLearning.AI
- Neural Networks and Deep Learning, DeepLearning.AI
- Mathematics for Machine Learning
- Natural Language Processing with Transformers
- Hugging Face NLP Course *(in progress)*

**GPU & software**
- Introduction to CUDA C++, NVIDIA
- Advanced CUDA C++, CodeCamp *(self-study)*
- Modern C++ Programming, C++11 to C++20 *(self-study)*
- CS50, Harvard University

**Certifications**
- NASA International Space Apps Challenge, Galactic Problem Solver (2025)
- AI Fluency: Framework & Foundations, AI Fluency for Students, and Claude 101, Anthropic (2026)
- Fundamentals of Linux, OSC (2024)
- Effective Communication Skills, Almentor (2025)

</details>

## 📊 GitHub Stats

<p align="center">
  <img src="https://bishoy-github-readme-stats.vercel.app/api/top-langs/?username=ZVAXEROWS&hide=html,css,makefile,cmake,jupyter,javascript,typescript%20notebook&langs_count=8&layout=compact&hide_border=true&bg_color=0d1117&title_color=76B900&text_color=c9d1d9" height="190" alt="Most used languages"/>
  <img src="https://streak-stats.demolab.com?user=ZVAXEROWS&hide_border=true&background=0D1117&ring=76B900&fire=76B900&currStreakLabel=76B900&currStreakNum=C9D1D9&sideNums=C9D1D9&sideLabels=C9D1D9&dates=8B949E&stroke=30363D" height="190" alt="GitHub contribution streak"/>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ZVAXEROWS/ZVAXEROWS/output/pacman-contribution-graph-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ZVAXEROWS/ZVAXEROWS/output/pacman-contribution-graph.svg">
    <img alt="Pac-Man contribution graph" src="https://raw.githubusercontent.com/ZVAXEROWS/ZVAXEROWS/output/pacman-contribution-graph.svg"/>
  </picture>
</p>


<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&section=footer&height=110&color=0:27F584,50:26FF79,100:5AF2C9" width="100%" alt=""/>
</p>
