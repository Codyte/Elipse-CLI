# Elipse-CLI (`e3`)

Automação por linha de comando para o **Elipse E3**, com saída em JSON e simulação por padrão. Seu agente de IA lê projetos, confere alarmes e tags sem uso, compara versões e gera a prévia das telas.

- **Página do produto:** [startautomation.com.br/elipse-cli/](https://startautomation.com.br/elipse-cli/) · [English](README.md)
- **Instalação rápida (PowerShell 7, sem administrador):**

```powershell
irm https://startautomation.com.br/elipse-cli/install.ps1 | iex
```

## O que cobre (46 comandos)

- Leitura offline de projetos (`.dom`, `.prj`, `.lib`, `.e3pkg`), sem abrir o Elipse E3.
- Análise: onde é usado, rastreamento, tags sem uso, comparação, auditoria e regras.
- Telas: inspeção, prévia em PNG e geração a partir de uma especificação.
- Sessão do E3 ao vivo: status do domínio, leitura e escrita de tags, consultas e operações em lote.

Referência completa em [docs/VERBS.md](docs/VERBS.md).

## Requisitos

- Windows 10/11 x64 e PowerShell 7.
- Elipse E3 licenciado por você para os comandos ao vivo.
- Nada é gravado sem `--apply`.

## Ecossistema

Parte da lista [awesome-plc-skills](https://github.com/Codyte/awesome-plc-skills) — uma curadoria de skills para agentes de IA, CLIs determinísticas, pontes MCP e gateways de protocolo para engenharia de CLP, IHM e automação industrial.

## Licença

Software comercial proprietário da **START Automação Industrial Ltda**. Teste grátis de 14 dias. Veja [LICENSE](LICENSE) e a [EULA](https://startautomation.com.br/elipse-cli/eula).
