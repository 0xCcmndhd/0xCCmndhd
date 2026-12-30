# 0xCCmndhd

Systems-focused engineer building secure, automation-first platforms and practical LLM infrastructure. I turn ambiguous requirements into documented, reproducible systems.

- Focus: LLM inference on older GPUs (V100), quantization, private cloud / Proxmox, containerized services, per-app SSO (Authelia + Caddy), acceptance-check workflows.
- Open to remote Software, Platform, or ML-infrastructure roles.

## 🚀 Featured Work

### LLM inference & quantization
- **[1CatRT-1214-hotiq-8xV100](https://github.com/0xCcmndhd/1CatRT-1214-hotiq-8xV100)** — 763B DeepSeek-V4.1-Flash-1214 on one 8×V100-32GB host: ~125 tok/s code, ~64 tok/s prose. Engine fork (1CatRT V1 + Volta sPLIt/uPLIft/AmPLIfy + hotiq-1214 overlay).
- **[DeepSeek-V4.1-Flash-1214-hotiq-unbound](https://huggingface.co/0xCcmndhd/DeepSeek-V4.1-Flash-1214-hotiq-unbound)** — the Unbound build of the above (4.6k downloads). Mixed MXFP4/IQ2_XXS hot_iq format, 8×V100.
- **[DeepSeek-V4.1-Flash-1214-PLI-V8-Unbound](https://huggingface.co/0xCcmndhd/DeepSeek-V4.1-Flash-1214-PLI-V8-Unbound)** — Unbound build of PLI Labs' V-8 (mixed MXFP4 + EXL3, 4×524K slots, DSpark 5, vLLM API): 15/15 paired probes, 19/20 GPQA, 10/10 facts, 450K needle PASS; 307 tok/s code, 7.2K tok/s prefill @113K.

### Infrastructure
- **[dev-environment-automation](https://github.com/0xCcmndhd/dev-environment-automation)** *(archived)* — Proxmox homelab + Docker stacks, per-app SSO (Authelia), reverse proxy (Caddy), acceptance checks, GPU AI profiles.
- **[setup_zsh_script](https://github.com/0xCcmndhd/setup_zsh_script)** — Zsh/Oh My Zsh/Starship setup automation.

## 🧰 Core Stack
- Languages: Python, SQL, Bash, JavaScript, C++
- LLM / inference: vLLM / OneCat, GGUF, EXL3, CUDA (V100/SM70), Hugging Face Hub, quantization & evaluation
- Cloud/DevOps: AWS, Docker/Compose, Proxmox, Linux, Git, CI/CD, Tailscale
- Security/IAM: OIDC/OAuth2, JWT, Authelia SSO, Caddy reverse proxy, zero-trust networking
- Data: Pandas, Jupyter, Tableau, ETL
- Practices: IaC-ish templating, deny-by-default, acceptance checks, clear runbooks

## 📫 Contact
- GitHub: [@0xCCmndhd](https://github.com/0xCCmndhd)
- Hugging Face: [0xCcmndhd](https://huggingface.co/0xCcmndhd)
