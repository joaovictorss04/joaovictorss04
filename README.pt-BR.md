# IA aplicada e dados

Desenvolvo assistentes de voz e agentes que rodam no próprio computador e operam o Windows. Minha base é em dados (SQL, pipelines, Power BI), por isso meço o que construo e publico os resultados, inclusive as metas que não bati.

[English](README.md) | [LinkedIn](https://www.linkedin.com/in/joaovictorslv) | [Hugging Face](https://huggingface.co/joaovictorss04)

## [Íris](https://github.com/joaovictorss04/iris-windows)

Assistente de voz para Windows que recebe pedidos em português. Feita em C# e Python, com código aberto sob licença MIT, em versão beta.

<a href="https://github.com/joaovictorss04/iris-windows"><img src="https://raw.githubusercontent.com/joaovictorss04/iris-windows/main/imagens/painel.png" width="100%" alt="Painel da Íris com lembretes, música, clima e calendário, com dados de exemplo"></a>

```text
voz -> faster-whisper -> motor de regras (416 habilidades) -> ação no Windows
                                |
                                | não reconheceu
                                v
                           Qwen3-VL 8B -> ferramenta -> ação no Windows
                                ^                             |
                                +--------- resultado ---------+
```

- Pedidos conhecidos passam pelas regras e têm sempre a mesma resposta. O modelo local só entra no que elas não reconhecem.
- Lê botões e campos pelo Windows UI Automation e usa imagem só quando precisa.
- Excluir, desinstalar e enviar e-mail exigem o sim do usuário. Quem garante isso é o programa, não o modelo.
- Limpa uma planilha, cria arquivos do Excel com fórmulas e monta um painel no Power BI.
- O GitHub Actions gera o instalador e testa em um Windows limpo.

[Código-fonte](https://github.com/joaovictorss04/iris-windows) | [Baixar a beta](https://github.com/joaovictorss04/iris-windows/releases)

## [Wingover](https://github.com/joaovictorss04/wingover)

Agente de voz e tela para Windows, em português e inglês. Feito em Python, com código aberto sob licença Apache 2.0, em prévia v0.1. Ele confere se cada ação teve o efeito esperado. Todos os resultados abaixo são de um modelo local. Os provedores em nuvem são aceitos, mas ainda não foram testados ao vivo.

| Medição local, v0.1.0 | Resultado |
|---|---|
| Tarefa de duas etapas no computador, ambas verificadas | 4,4 s |
| Transcrição de cerca de 4 s de áudio na GPU | 145 a 359 ms |
| Agente parado após a parada de emergência | 5 ms |
| CPU em repouso com a voz carregada | 0,69% |
| Memória em repouso com o Whisper na GPU | 797 MB (a meta era 350 MB, não atingida) |
| Testes da execução padrão | 126 aprovados, 19 opcionais não executados |

Um computador de desenvolvimento com RTX 3060 de 12 GB, rodando o Qwen3-VL-8B no llama.cpp.

[Todos os resultados](https://github.com/joaovictorss04/wingover/blob/main/docs/benchmarks/README.md) | [Arquitetura](https://github.com/joaovictorss04/wingover/blob/main/docs/architecture/overview.md) | [Análise de ameaças](https://github.com/joaovictorss04/wingover/blob/main/docs/security/threat-model.md)

## Ferramentas

| Área | Ferramentas |
|---|---|
| Linguagens | Python, C#, SQL |
| IA | Qwen3-VL, llama.cpp, faster-whisper, tool calling, Windows UI Automation |
| Dados | PySpark, pandas, Azure Synapse, PostgreSQL, Power BI |

Para oportunidades em IA aplicada e dados, [fale comigo pelo LinkedIn](https://www.linkedin.com/in/joaovictorslv).
