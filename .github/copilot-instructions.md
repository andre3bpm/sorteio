## Propósito

Este documento fornece instruções práticas e específicas para agentes de IA que editam este repositório "sorteio". Foco: ser imediatamente produtivo — entender a arquitetura, padrões de arquivo e fluxos de edição/execução observáveis no repositório.

## Visão geral (big picture)

- Projeto: site estático pequeno composto por páginas HTML e arquivos de texto ao lado (sidecar .txt). Exemplos: `index.html` / `index.txt`, `define_sorteio.html` / `define_sorteio.txt`, `historico.html` / `historico.txt`.
- Padrão principal: conteúdo persistente/estado parece ser mantido em arquivos `.txt` com o mesmo nome-base da página HTML. Antes de alterar comportamento relacionado a dados, verifique como cada `.html` consome seu `.txt` correspondente.

## Padrões e convenções específicas do repositório

- Pareamento HTML ↔ TXT: quando criar ou modificar uma página, procure e atualize o arquivo `.txt` de mesmo nome-base se existir. Ex.: alterar `historico.html` provavelmente exige revisar `historico.txt`.
- Cópias experimentais: há arquivos com nomes parecidos (`index.html` e `index1.html`). Trate `index1.html` como possível rascunho — confirme antes de remover ou substituir.
- Idioma: todo conteúdo e nomes de arquivo usam português (pt-BR). Preferir mensagens de commit e texto de UI em português para consistência.

## Fluxos de edição e execução (dev / debug)

- Não há scripts de build detectáveis — este é um site estático. Teste localmente abrindo o arquivo `.html` no navegador ou servindo a pasta com um servidor HTTP simples para evitar problemas de CORS/fetch.

Exemplo (no PowerShell, execute na pasta do projeto):

```powershell
python -m http.server 8000
# abra http://localhost:8000/index.html no navegador
```

- Se encontrar comportamento que depende de carregamento via fetch/XHR, usar um servidor HTTP (não `file://`) para reproduzir corretamente.

## Integrações e dependências

- Não foram encontradas dependências externas (npm/requirements/etc). Se você adicionar JS que dependa de bibliotecas, inclua um manifest (ex.: `package.json`) e documente o comando de build.

## Pontos de atenção (edge cases)

- OneDrive/Sync: o projeto está em uma pasta do OneDrive. Tenha cuidado com arquivos bloqueados/sincronização automática ao salvar; prefira commits pequenos e confirme estado de sincronização se houver conflitos.
- Codificação: mantenha arquivos em UTF-8 (acentuação em português).
- Antes de deletar arquivos parecidos (ex.: `index1.html`), confirme se não são backups/versões antigas usadas por alguém.

## Arquivos que vale inspecionar primeiro

- `index.html` e `index.txt` — ponto de entrada aparente.
- `define_sorteio.html` / `define_sorteio.txt` — onde regras/definição do sorteio podem estar.
- `historico.html` / `historico.txt` — histórico/registro de sorteios.

## Exemplos de tarefas e como abordá-las

- Adicionar nova página: criar `minha_pagina.html` e, se necessário, `minha_pagina.txt` ao lado; manter nomes base consistentes.
- Corrigir texto exibido: editar a `.html` e procurar por correspondência na `.txt` se o texto for carregado dinamicamente.

## Perguntas que um agente deve fazer quando incerto

1. Este `.html` lê um `.txt` ou incorpora o conteúdo estático? (Inspecionar o HTML/JS para identificar fetch/leitura.)
2. Arquivo duplicado (`index1.html`) é um rascunho ou produção? (ver histórico de commits ou perguntar ao mantenedor)

## Final / feedback
Por favor, revise este rascunho e indique se quer que eu:
- junte conteúdo caso você tenha um `.github/copilot-instructions.md` antigo a mesclar;
- inclua comandos adicionais para workflows específicos (por exemplo, testes automatizados, CI) se existirem;
- traduza ou expanda exemplos de edição em partes específicas do repositório.
