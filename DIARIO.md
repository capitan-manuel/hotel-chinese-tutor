# DIARIO — Tutor de chino por voz para recepción de hotel

**Alumno:** Capi (Manuel). Chino HSK2 → HSK3. Principiante programando.
**Stack:** Python · FastAPI · Gradio · Supabase
**Regla fija:** antes del proyecto, 30 min de chino.
**Enfoque (ampliado 2026-11-26):** no solo hotel. Chino para profesionales hispanohablantes que atienden a turistas chinos: recepción + charla de viajes (de dónde vienen, qué han visitado, recomendaciones, transporte). El usuario hace de profesional; la IA hace de viajero chino.
**Competencia vista:** apps de chino con roleplay de viajes y feedback de tonos (MandaLearn, Speak Chinese, Pingo AI, LingziAI, SuperChinese) → todas desde el punto de vista del turista y en inglés. Tutores de hostelería con IA (Berlitz Hotel Tutor, Dexway, ResortLingo) → enseñan INGLÉS. Hueco: hostelería/turismo en español → chino, con tus propios apuntes y errores.
**Herramientas:** VS Code + su terminal (PowerShell). Todo se sube a GitHub desde el principio y en cada avance (commit pequeño por cada paso).
**Instalado (comprobado 2026-11-26):** VS Code 1.147 · Git 2.55 · Python 3.15.2
**Para qué es:** proyecto de PORTFOLIO. Producto = tutor de chino para recepcionistas de hotel. Capi lo construye él mismo (él escribe el código) y es su primer usuario: aprende chino y programación mientras lo hace, para poder decir "lo hice yo y aprendí". Tiene base de chino; las sesiones van a su nivel, con pinyin y traducción.

## Plan
- [ ] **S1** Chat de texto con roleplay de recepción
- [ ] **S2** RAG con apuntes y errores en Supabase
- [ ] **S3** Voz (STT/TTS)
- [ ] **S4** Feedback de tonos (servicio aparte, coste y latencia)
- [ ] Después: evaluación, despliegue, README en inglés, vídeo demo

---

## 2026-11-26 — Sesión 0 (arranque)
- Se crea la carpeta del proyecto y este diario.
- Chino: calentamiento de recepción: 你好 nǐ hǎo · 欢迎 huānyíng · 护照 hùzhào · 房卡 fángkǎ. (Mini reto "Hola, bienvenido" en pinyin: pendiente.)
- **Repo:** https://github.com/capitan-manuel/hotel-chinese-tutor (público, rama `main`)
- Usuario GitHub cambiado de `capitamanuel` a `capitan-manuel`.

**Aprendido:**
- VS Code ≠ Visual Studio. La terminal de VS Code es PowerShell.
- `python -m venv .venv` crea la caja del proyecto; `.\.venv\Scripts\Activate.ps1` la activa → sale `(.venv)`.
- `.gitignore`: lo que NO se sube (`.venv/`, `.env` con claves secretas).
- Git: `git init` → `git status` (rojo = sin seguir, verde = listo) → `git add .` → `git commit -m "..."`.
- `git branch -M main`: renombrar rama a `main`.
- `winget install --id GitHub.cli` + `gh auth login` (el código nunca se comparte).
- `gh repo create ... --public --source . --remote origin --push`: crea el repo y sube en un paso.
- Mensajes de commit claros: dicen QUÉ se hizo.

**Siguiente sesión:** S1 empieza — instalar la primera librería en el venv y escribir el primer script de Python (un saludo de recepción).
