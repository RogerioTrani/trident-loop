# Antigravity CLI e Qoder como provedores (design curto, aprovado em 29/11/2026)

## Intenção
`qoder` (`qodercli`) e `antigravity` (`agy`) passam a ser opções de revisor, construtor,
inspetor e host no trident-loop, como os provedores atuais.

## Escopo
- Um perfil por provedor em `skills/trident-loop/scripts/runner.py`.
- Testes com CLI falso em `test_runner.py`.
- `install.py`, `SKILL.md`, `references/`, `README.md`, `SECURITY.md`, manifestos e `CHANGELOG.md`.

Fora do escopo: mudar os papéis padrão (os dois vão para o fim da ordem), perfil só com texto
colado, auditoria por caminho de arquivo.

## Abordagens
1. **Perfil nativo (escolhida):** saída estruturada, restrição de ferramentas pelas flags da
   CLI e auditoria do stream. A revisão lê o repositório.
2. Perfil só com texto colado: simples, mas a revisão não lê o repositório.

## Limites por provedor

| | `qoder` | `antigravity` |
|---|---|---|
| Revisão/inspeção | `--tools Read,Grep,Glob`, MCP estrito e vazio, `dont_ask` | `--mode plan --sandbox` |
| Construção | `accept_edits` | `--mode accept-edits --sandbox` |
| Auditoria | recusa ferramenta fora da lista | recusa ferramenta de escrita ou terminal |
| Retomada | `--resume` | `--conversation` |
| Esforço | `--reasoning-effort` | `--effort` |

Nenhum dos dois usa flag que ignore permissões.

**Mudança na implementação (29/11/2026):** a revisão do Antigravity usa `--mode default`, porque `plan` só está documentado para sessões remotas.

## Verificação
Suíte de testes passando. Sem chamada real, a documentação diz "não testado ao vivo".
Na data do design: Qoder 1.1.97 instalado e sem login; `agy` não instalado.

## A cargo de quem implementa
Formato exato dos eventos e nomes das ferramentas: confirmar em fonte primária (documentação
ou o próprio binário) antes de fixar no parser. O que não puder ser confirmado deve falhar
fechado e ser declarado em `references/runtime.md`.
