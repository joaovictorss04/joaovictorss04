# Applied AI and data

I build voice assistants and agents that run on your own computer and operate Windows. My background is in data (SQL, pipelines, Power BI), so I measure what I build and publish the results, including the targets I miss.

[Português](README.pt-BR.md) | [LinkedIn](https://www.linkedin.com/in/joaovictorslv) | [Hugging Face](https://huggingface.co/joaovictorss04)

## [Íris](https://github.com/joaovictorss04/iris-windows)

A voice assistant for Windows that takes requests in Brazilian Portuguese. Written in C# and Python, open source under MIT, currently in beta.

<a href="https://github.com/joaovictorss04/iris-windows"><img src="https://raw.githubusercontent.com/joaovictorss04/iris-windows/main/imagens/painel.png" width="100%" alt="Íris dashboard with reminders, music, weather and calendar, shown with sample data"></a>

```text
voice -> faster-whisper -> rule engine (416 skills) -> Windows action
                                |
                                | no match
                                v
                           Qwen3-VL 8B -> tool call -> Windows action
                                ^                           |
                                +---------- result ---------+
```

- Known requests go through rules and get the same answer every time. The local model only handles what the rules don't recognise.
- It reads buttons and fields through Windows UI Automation and uses images only when it needs them.
- Deleting, uninstalling and sending email need a yes from the user. The program enforces this, not the model.
- It cleans a spreadsheet, builds Excel files with working formulas and sets up a Power BI dashboard.
- GitHub Actions builds the installer and tests it on a clean Windows machine.

[Source code](https://github.com/joaovictorss04/iris-windows) | [Download the beta](https://github.com/joaovictorss04/iris-windows/releases)

## [Wingover](https://github.com/joaovictorss04/wingover)

A voice and screen agent for Windows in Portuguese and English. Written in Python, open source under Apache 2.0, at v0.1 preview. It checks whether each action had the expected effect. All results below come from a local model. Cloud providers are supported but not yet tested live.

| Measured locally, v0.1.0 | Result |
|---|---|
| Two-step desktop task, both steps verified | 4.4 s |
| Speech to text, about 4 s of audio on GPU | 145 to 359 ms |
| Agent stopped after an emergency stop | 5 ms |
| Idle CPU with voice loaded | 0.69% |
| Idle memory with Whisper on GPU | 797 MB (target was 350 MB, missed) |
| Default test suite | 126 passed, 19 opt-in tests skipped |

One development PC with an RTX 3060 12 GB, running Qwen3-VL-8B on llama.cpp.

[All results](https://github.com/joaovictorss04/wingover/blob/main/docs/benchmarks/README.md) | [Architecture](https://github.com/joaovictorss04/wingover/blob/main/docs/architecture/overview.md) | [Threat model](https://github.com/joaovictorss04/wingover/blob/main/docs/security/threat-model.md)

## Stack

| Area | Tools |
|---|---|
| Languages | Python, C#, SQL |
| AI | Qwen3-VL, llama.cpp, faster-whisper, tool calling, Windows UI Automation |
| Data | PySpark, pandas, Azure Synapse, PostgreSQL, Power BI |

For applied AI and data opportunities, [message me on LinkedIn](https://www.linkedin.com/in/joaovictorslv).
