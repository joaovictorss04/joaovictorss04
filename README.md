<img src="assets/applied-ai.svg" width="100%" alt="João Victor da Silva — Applied AI, voice and computer vision">

**English** · [Português](README.pt-BR.md) &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/joaovictorslv) · [Hugging Face](https://huggingface.co/joaovictorss04) &nbsp; · &nbsp; São Paulo, Brazil

I build **AI agents that operate desktop software**. I work on how they interpret spoken requests, decide when to ask for permission and check whether an action worked.

## [Wingover](https://github.com/joaovictorss04/wingover) · Open-source Windows agent

Wingover takes requests in Portuguese or English. It reads Windows accessibility controls first and uses screenshots or OCR when it needs more context. A separate permission check runs before the agent acts.

[<img src="assets/wingover-test.svg" width="100%" alt="Illustration of Wingover test 06. The agent enters teste wingover and clicks Click Me. The test checks both results.">](https://github.com/joaovictorss04/wingover/blob/2ff21fb975ca934f970cb984043e33497ea3d964/tests/e2e/test_local_agent.py#L168-L182)

In **one local run**, Qwen3-VL-8B completed this two-step task in **4.4 seconds** on an RTX 3060. The test read the text field and checked the button’s status after the click. Another test put a malicious instruction inside the window. Wingover flagged it and left the test file intact.

[Desktop test](https://github.com/joaovictorss04/wingover/blob/2ff21fb975ca934f970cb984043e33497ea3d964/tests/e2e/test_local_agent.py#L168-L182) · [Results and setup](https://github.com/joaovictorss04/wingover/blob/2ff21fb975ca934f970cb984043e33497ea3d964/docs/benchmarks/README.md) · [Architecture](https://github.com/joaovictorss04/wingover/blob/main/docs/architecture/overview.md) · [Threat model](https://github.com/joaovictorss04/wingover/blob/main/docs/security/threat-model.md)

## Other projects

**Íris · Local voice assistant**  
I teach Íris routines by voice in Portuguese. It runs commands locally and asks before sensitive actions such as deleting a file. I’m building it in C# and Python with faster-whisper and llama.cpp. The code is private.

**[PARSEC](https://github.com/joaovictorss04/PARSEC) · Soil water balance**  
Can a machine enter a field after rain? I’m working toward that decision with a [Python engine](https://github.com/joaovictorss04/PARSEC/blob/main/csv_cli.py) that tracks soil water day by day. It keeps each farm’s history separate and rejects gaps in the dates. The public version covers historical data.

**Driven · Multi-agent workflows**  
I’m building a private prototype where five agents share weather analysis tasks. A review agent can return work for revision before I approve it.

## Tools I use

- **AI and automation** · Python, C#, Qwen3-VL, llama.cpp, faster-whisper, Windows UI Automation
- **Data engineering** · SQL, pandas, PySpark, Azure Synapse, PostgreSQL, Power BI

For **applied AI and agent engineering** opportunities, [contact me on LinkedIn](https://www.linkedin.com/in/joaovictorslv).
