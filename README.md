# 🦙 Ollama CLI — Commands Cheat Sheet

**`ollama`** downloads and runs large language models on your own computer. This page covers the command line:
chat, scripts, managing models, and making your own.

*Written December 2026, checked with Ollama 0.40.19.*

Not installed yet? → [gde-ollama](https://github.com/zimindev/gde-ollama): Ubuntu, Fedora, Arch, openSUSE, GPU, settings.

---

## 🚀 Quick start

```bash
ollama run qwen3:8b
```

Downloads the model the first time (5.2 GB), then opens a chat. Exit with `/bye` or **Ctrl+D**.
Little memory? Try `llama3.2:3b` (2 GB) or `gemma3:1b` (0.8 GB).
Step by step: [Install Qwen3 8B](https://github.com/zimindev/gde-ollama#-install-qwen3-8b).

A model name is `name:tag`, where the tag is usually the size. Without a tag you get `latest`.

---

## 📋 All commands

| Command | What it does |
| --- | --- |
| `ollama` | interactive menu |
| `ollama run MODEL` | chat with a model (downloads it if needed) |
| `ollama run MODEL "question"` | one answer, then exit |
| `ollama pull MODEL` | download or update a model |
| `ollama list` (`ls`) | downloaded models |
| `ollama ps` | models in memory, GPU or CPU |
| `ollama stop MODEL` | unload from memory |
| `ollama show MODEL` | size, context length, capabilities, parameters |
| `ollama cp SOURCE NEW` | copy under a new name |
| `ollama rm MODEL [MODEL...]` | delete from disk (no confirmation!) |
| `ollama create NAME -f Modelfile` | make your own model |
| `ollama push USER/MODEL` | upload to ollama.com |
| `ollama signin` / `signout` | ollama.com account |
| `ollama launch` | start a coding tool or app with an Ollama model |
| `ollama serve` | start the server by hand (not needed if the service runs) |
| `ollama --version` | version |
| `ollama COMMAND --help` | help for a command |

---

## 💬 Inside the chat

| Type | What it does |
| --- | --- |
| `/?` | help |
| `/bye` | exit |
| `/clear` | forget the conversation |
| `/set system You are a strict editor` | role for this session |
| `/set parameter num_ctx 8192` | longer memory (uses more RAM) |
| `/set parameter temperature 0.2` | lower = more predictable answers |
| `/set think` / `/set nothink` | thinking on / off |
| `/set verbose` / `/set quiet` | speed statistics on / off |
| `/show info` | model details |
| `/save my-chat` | save the session as a model |
| `/load my-chat` | open it again |

**Several lines:** start and end the message with `"""`.

**Images:** with a vision model such as `gemma3:4b`, put the file path in the message:
`What is in this picture? /home/me/photo.jpg`

**Keys:**

| Key | Action |
| --- | --- |
| **Ctrl+C** | stop the answer |
| **Ctrl+D** | exit |
| **Ctrl+G** | write the message in your editor |
| **Ctrl+L** | clear the screen |
| **Ctrl+U** / **Ctrl+K** | delete before / after the cursor |
| **Ctrl+W** | delete a word |

---

## 🚩 Useful `run` flags

| Flag | What it does |
| --- | --- |
| `--think=false` | no thinking, faster answer (models that can think) |
| `--hidethinking` | the model thinks, but the text is hidden |
| `--verbose` | show timings; **eval rate** = tokens per second |
| `--format json` | answer in JSON |
| `--keepalive 30m` | keep the model in memory longer (default 5 minutes) |
| `--nowordwrap` | don't break long lines |

```bash
ollama run qwen3:8b --think=false --verbose "What is a symlink?"
```

---

## 🔧 Files, pipes and scripts

Text from a file or another command is added to the question:

```bash
ollama run qwen3:8b --think=false "Summarize this text:" < notes.txt
git diff | ollama run qwen3:8b --think=false "Write a short commit message:"
journalctl -p err -b | tail -n 30 | ollama run qwen3:8b --think=false "Explain these errors:"
```

Save the answer:

```bash
ollama run qwen3:8b --think=false "Write a haiku about Linux" > haiku.txt
```

JSON for other programs (say in the question which keys you want):

```bash
ollama run qwen3:8b --think=false --format json \
  'Return JSON with keys city and country for Paris' </dev/null 2>/dev/null | jq -r .city
```

> 💡 **The script hangs?** Outside a terminal (cron, scripts, CI), `ollama run` also waits for text on standard input.
> Add `</dev/null` when you don't pipe anything in. `2>/dev/null` hides the progress spinner.

Long inputs are cut to the context length, often only 4096 tokens (about 3000 English words). See it in the
**CONTEXT** column of `ollama ps`; raise it with `num_ctx`.

---

## 🧪 Your own model (Modelfile)

A Modelfile saves a role and settings on top of an existing model. Create a file named `Modelfile`:

```
FROM qwen3:8b
PARAMETER temperature 0.2
PARAMETER num_ctx 8192
SYSTEM """
You are a Linux expert. Answer briefly and show commands first.
"""
```

```bash
ollama create linux-helper -f Modelfile
ollama run linux-helper "How do I find big files?"
```

It shares the data of the base model, so it takes almost no extra disk space. To change it, edit the file and run
`ollama create` again. See how another model is made: `ollama show --modelfile qwen3:8b`

---

## 🗂️ Manage models

Update everything you have downloaded (only for models from the library, not your own):

```bash
ollama list | awk 'NR>1 {print $1}' | xargs -n1 ollama pull
```

Free the memory now:

```bash
ollama stop qwen3:8b
```

Free the disk:

```bash
ollama rm qwen3:8b
```

---

## 🌐 Another computer

Use a server on your network with the same commands:

```bash
OLLAMA_HOST=192.168.1.20:11434 ollama list
OLLAMA_HOST=192.168.1.20:11434 ollama run qwen3:8b
```

The server must listen on the network: [how to set it up](https://github.com/zimindev/gde-ollama#access-from-other-devices).

---

## 🔌 API with curl

```bash
curl -s http://localhost:11434/api/generate -d '{
  "model": "qwen3:8b",
  "prompt": "What is a symlink? One sentence.",
  "think": false,
  "stream": false
}' | jq -r .response
```

| Address | What |
| --- | --- |
| `POST /api/generate` | one answer |
| `POST /api/chat` | conversation with a message history |
| `GET /api/tags` | downloaded models |
| `GET /api/ps` | models in memory |
| `/v1` | OpenAI-compatible API |

---

## 🧩 Troubleshooting

| Problem | Fix |
| --- | --- |
| Can't connect to Ollama | `sudo systemctl start ollama` |
| Slow answers | `ollama ps`: on `100% CPU` take a smaller model; add `--think=false` |
| The computer freezes | the model doesn't fit in RAM: `ollama stop MODEL`, take a smaller one |
| The model forgets the beginning of the chat | raise the context: `/set parameter num_ctx 8192` |
| Anything else | log: `journalctl -u ollama -e` |

---

## 📚 More info

* CLI reference: [docs.ollama.com/cli](https://docs.ollama.com/cli)
* Modelfile: [docs.ollama.com/modelfile](https://docs.ollama.com/modelfile)
* API: [docs.ollama.com/api](https://docs.ollama.com/api)
* Models: [ollama.com/library](https://ollama.com/library)
