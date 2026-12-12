# Hi, I'm Harsh

Final-year ECE student at IIIT Bhopal (CGPA 8.48). These days I spend most of my time on the security side of LLM agents: what happens when an agent can call real tools, who it is acting for, and how you stop it doing something it shouldn't. Before that I built data pipelines at Visage (Bombay Shaving Company) and embedded telemetry at DRDO.

### What I've built

| Project | What it is |
|---|---|
| [MCP Gateway on Kubernetes](https://github.com/harshgupta170704/MCP-Gateway-on-Kubernetes) | One authenticated endpoint in front of several MCP tool servers. Per-role tool allow/deny, an audit row for every tool call, a kill switch per server, an SSRF check on upstream URLs, and a [written threat model](https://github.com/harshgupta170704/MCP-Gateway-on-Kubernetes/blob/main/docs/threat-model.md). Helm chart with default-deny NetworkPolicies. |
| [JobFlow](https://github.com/harshgupta170704/Job-Flow-Automation-Engine) | Schedule and monitor HTTP jobs. C# workers on a Postgres `SKIP LOCKED` queue, retries with backoff, stale-job recovery, JWT auth, Next.js dashboard. |
| [Zero-Harm Intelligence](https://github.com/harshgupta170704/zero-harm-intelligence) | Industrial safety system from the ET AI Hackathon 2026. Raspberry Pi sensors, compound-risk rules plus a PyTorch model, and a hash-chained audit log. |
| [YouTube AI Assistant](https://github.com/harshgupta170704/youtube-ai-assistant) | Chrome extension that answers questions about the video you're watching, using RAG over the transcript, with Gemini, DeepSeek and Groq fallback. |
| [Luffy Music Player](https://github.com/harshgupta170704/Luffy-Music-Player) | Music recommendations from KNN on acoustic features plus SVD collaborative filtering, served with FastAPI. |
| [wisecow-k8s](https://github.com/harshgupta170704/wisecow-k8s) | A small app containerised and deployed on Kubernetes with TLS from cert-manager and a GitHub Actions pipeline that deploys to kind and checks HTTPS. |
| [3D Tumor Infiltration Solver](https://github.com/harshgupta170704/3D-Tumor-Infiltration-Solver) | Research with Novartis: MONAI 3D ResNet with reaction-diffusion constraints for brain tumor segmentation on BraTS MRI. |

### Security work

I run Semgrep, Bandit, Trivy and Gitleaks on my own repos and fix what they find. The last pass found API keys committed in an old project (now removed from the code), a Next.js version exposed to the middleware auth bypass CVE-2025-29927 (upgraded), and an AES-GCM decrypt that didn't enforce the tag length (fixed).

### Tools I use

Python, TypeScript, SQL, C++, C, C# · FastAPI, Express, ASP.NET Core, Next.js · PostgreSQL · Docker, Kubernetes, Helm, GitHub Actions · PyTorch, scikit-learn, LangChain, ChromaDB · Playwright, Airflow

### Elsewhere

- 1st place, Smart India Hackathon 2024 (Hardware Edition)
- [Codeforces Expert](https://codeforces.com/profile/Solo_codee) (max 1802), ICPC Regionalist 2024, 700+ on [LeetCode](https://leetcode.com/u/Solo_codee/)
- [Portfolio](https://harshgupta170704.github.io/) · [LinkedIn](https://linkedin.com/in/harsh-gupta-060771290) · harshgupta170704@gmail.com
