# AI Tools Manifest

| Repo | Loại | Dùng khi | Cách cài |
| :--- | :--- | :--- | :--- |
| [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice) | Desktop App / CLI / MCP | Bộ Office mã nguồn mở có AI tích hợp (Docs, Sheets, Slides, PDF, Markdown, HTML), sửa trực tiếp `.docx`/`.xlsx`/`.pptx` local (BYOK) | Tải bản cài (`.exe` / `.dmg` / `.deb`) tại [Releases](https://github.com/genspark-ai/genoffice/releases/latest) (đi kèm `genoffice` CLI, MCP server & skill) |
| [meituan-longcat/LongCat-Video](https://github.com/meituan-longcat/LongCat-Video) | AI Video Model | Model mã nguồn mở tạo video AI dài (Text-to-Video, Image-to-Video, Video-Continuation, Avatar) chạy local GPU | Cần CUDA GPU & Python 3.10; `git clone https://github.com/meituan-longcat/LongCat-Video && cd LongCat-Video && pip install torch==2.6.0+cu124 torchvision==0.21.0+cu124 torchaudio==2.6.0 --index-url https://download.pytorch.org/whl/cu124 && pip install flash_attn==2.7.4.post1 -r requirements.txt` |
| [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) | CLI | AI agent chạy Gemini trực tiếp trong terminal | `npm i -g @google/gemini-cli` (hoặc `npx @google/gemini-cli`) |
| [google-gemini/gemini-api-cli](https://github.com/google-gemini/gemini-api-cli) | CLI | CLI gọi trực tiếp Gemini API | `curl -fsSL https://raw.githubusercontent.com/google-gemini/gemini-api-cli/main/scripts/install.sh \| bash` (hoặc `go install github.com/google-gemini/gemini-api-cli/cmd/gemini-api@latest`) |
| [google-gemini/cookbook](https://github.com/google-gemini/cookbook) | Reference | Ví dụ & hướng dẫn dùng Gemini API | `git clone https://github.com/google-gemini/cookbook` |
| [GoogleCloudPlatform/agent-starter-pack](https://github.com/GoogleCloudPlatform/agent-starter-pack) | Template / CLI | Khởi tạo template agent production (CI/CD, eval, observability) lên GCP | `uvx google-agents-cli create my-agent` |
| [google/ax](https://github.com/google/ax) | Runtime / CLI | Runtime điều phối (orchestration) cho multi-agent của Google | `curl -fsSL https://github.com/google/ax/releases/latest/download/install.sh \| sh` |
| [google/agentmesh](https://github.com/google/agentmesh) | Network / CLI | Mạng riêng (mesh) kết nối các AI agent | `curl -sL https://google.github.io/agentmesh/install.sh \| bash` (hoặc `brew install agentmesh`) |
| [google/langextract](https://github.com/google/langextract) | Library | Trích xuất dữ liệu có cấu trúc từ văn bản kèm source grounding bằng LLM | `pip install langextract` |
| [google/mantis](https://github.com/google/mantis) | Toolkit / Agent | Tự động tìm, tái hiện và vá lỗ hổng bảo mật (chỉ chạy trong sandbox cách ly) | `git clone https://github.com/google/mantis` (Linux/WSL2/macOS, Python venv + LLM credentials) |
