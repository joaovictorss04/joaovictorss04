<img src="assets/applied-ai.svg" width="100%" alt="João Victor da Silva — IA aplicada, voz e visão computacional">

[English](README.md) · **Português** &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/joaovictorslv) · [Hugging Face](https://huggingface.co/joaovictorss04) &nbsp; · &nbsp; São Paulo, Brasil

Desenvolvo **agentes de IA que operam programas no computador**. Meu trabalho envolve interpretar pedidos por voz, definir quando o agente precisa de autorização e verificar se cada ação deu certo.

## [Wingover](https://github.com/joaovictorss04/wingover) · Agente de código aberto para Windows

O Wingover recebe pedidos em português ou inglês. Primeiro, lê os controles de acessibilidade do Windows. Quando precisa de mais contexto, recorre a capturas de tela ou reconhecimento de texto. Antes de agir, passa por uma verificação de permissões.

[<img src="assets/wingover-test.svg" width="100%" alt="Ilustração do teste 06 do Wingover. O agente escreve teste wingover e clica em Click Me. O teste confere os dois resultados.">](https://github.com/joaovictorss04/wingover/blob/2ff21fb975ca934f970cb984043e33497ea3d964/tests/e2e/test_local_agent.py#L168-L182)

Em **uma execução local** com o Qwen3-VL-8B e uma RTX 3060, o agente concluiu a tarefa em **4,4 segundos**. O teste leu o conteúdo do campo e conferiu o estado do botão após o clique. Em outro teste, o Wingover identificou uma instrução maliciosa na janela e manteve o arquivo de teste intacto.

[Código do teste](https://github.com/joaovictorss04/wingover/blob/2ff21fb975ca934f970cb984043e33497ea3d964/tests/e2e/test_local_agent.py#L168-L182) · [Resultados e ambiente](https://github.com/joaovictorss04/wingover/blob/2ff21fb975ca934f970cb984043e33497ea3d964/docs/benchmarks/README.md) · [Arquitetura](https://github.com/joaovictorss04/wingover/blob/main/docs/architecture/overview.md) · [Análise de ameaças](https://github.com/joaovictorss04/wingover/blob/main/docs/security/threat-model.md)

## Outros projetos

**Íris · Assistente de voz local**  
Ensino rotinas à Íris por voz, em português. Ela executa os comandos no computador e pede confirmação antes de ações sensíveis, como excluir um arquivo. Desenvolvo o projeto em C# e Python, com faster-whisper e llama.cpp. O código é privado.

**[PARSEC](https://github.com/joaovictorss04/PARSEC) · Balanço hídrico do solo**  
Depois da chuva, já dá para entrar com a máquina no talhão? Para ajudar a responder, desenvolvo um [motor em Python](https://github.com/joaovictorss04/PARSEC/blob/main/csv_cli.py) que calcula a água armazenada no solo dia a dia. Ele separa o histórico de cada fazenda e rejeita séries com datas faltantes. A versão pública trabalha com dados históricos.

**Driven · Orquestração de agentes**  
Desenvolvo um protótipo privado em que cinco agentes dividem as tarefas de análise meteorológica. Um deles revisa as entregas e pode pedir correções antes da minha aprovação.

## Ferramentas que utilizo

- **IA e automação** · Python, C#, Qwen3-VL, llama.cpp, faster-whisper, Windows UI Automation
- **Engenharia de dados** · SQL, pandas, PySpark, Azure Synapse, PostgreSQL, Power BI

Para oportunidades em **IA aplicada e desenvolvimento de agentes**, [fale comigo pelo LinkedIn](https://www.linkedin.com/in/joaovictorslv).
