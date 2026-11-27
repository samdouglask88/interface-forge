---
name: skill-manager
description: Catalogar, documentar e revisar skills locais previamente aprovadas, sem buscar, baixar, instalar ou atualizar componentes automaticamente.
---

# Skill Manager

## Objetivo
Manter um inventário claro de skills locais e ajudar a decidir quais podem ser utilizadas em cada contexto, sem executar mudanças automáticas.

## Processo
1. Solicite ou use uma lista de skills locais já fornecida pelo usuário. Para inspecionar arquivos locais, respeite o escopo e as permissões do agente.
2. Monte uma tabela de inventário com nome, origem, versão conhecida, data e status da revisão. Quando relevante, complemente com finalidade, localização, arquivos presentes, scripts, hooks, dependências e permissões.
3. Diferencie `aprovada para uso pessoal`, `pendente de revisão` e `aprovada pela política corporativa` (esta última exige autorização real da organização).
4. Sinalize URLs externas, comandos de instalação, downloads, execução de shell, leitura de segredos, alteração de permissões e envio de dados.
5. Recomende habilitar somente o necessário para cada tarefa. Nunca confunda ausência de alerta com prova de segurança.
6. Apresente instruções de instalação ou remoção apenas quando solicitadas, explicando efeitos e oferecendo backup quando aplicável.

Ao comparar versões, destaque mudanças em instruções, dependências e permissões. Por exemplo, uma versão que passa a incluir um script de instalação precisa de nova revisão antes de herdar o status da anterior.

## Regras rígidas
- Não executar `npx`, `npm install`, `curl`, `wget`, scripts ou atualizações por iniciativa própria.
- Não descobrir nem instalar skills na internet automaticamente.
- Não modificar hooks, configurações globais, MCPs ou permissões sem aprovação explícita.
- Não abrir arquivos sensíveis ou fora do escopo para montar o inventário.
- Não enviar inventários, código ou configurações a terceiros.
- Este documento é uma política de comportamento para o agente, não um mecanismo técnico de bloqueio.
