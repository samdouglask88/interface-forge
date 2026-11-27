# Interface Forge

[![Licença Apache-2.0](assets/apache-2.0.svg)](LICENSE) · [English](README.md)

Interface Forge reúne skills em Markdown para agentes de programação que trabalham com interfaces digitais. Sua principal skill, a **Design Pro 2.0**, orienta o trabalho da direção artística e das decisões de UX à implementação, à inspeção no navegador e à crítica.

## Design Pro 2.0

A Design Pro aciona os guias pertinentes ao pedido, entre eles direção artística, composição, tipografia, cores, UX, design systems, visualização de dados, movimento, acessibilidade, responsividade, engenharia e segurança. Ela distingue um redesign completo de uma correção pontual e transforma feedback visual em intervenções concretas.

Para uma interface completa ou um redesign significativo, o método segue oito fases.

1. Entender o público, o contexto, a marca e a tarefa principal.
2. Diagnosticar a interface existente ou as restrições da nova interface.
3. Definir a direção artística antes de escrever código.
4. Em redesigns significativos, comparar pelo menos três conceitos visualmente distintos com o mesmo conteúdo.
5. Implementar a direção escolhida preservando regras de negócio, permissões e contratos.
6. Inspecionar a interface renderizada em desktop, notebook, tablet e celular.
7. Criticar o resultado à luz do pedido e, quando disponível, da versão anterior.
8. Refinar e verificar novamente os cenários afetados.

A [rubrica ponderada](design-pro/references/visual-critique.md) tem nove critérios e exige evidências observáveis. Falhas críticas de acessibilidade, segurança ou funcionamento bloqueiam a aprovação.

## Instalação

Com uma cópia extraída do Interface Forge no Windows, execute os comandos no PowerShell a partir da raiz do projeto.

```powershell
$skillRoot = Join-Path $env:USERPROFILE '.agents\skills'
$destination = Join-Path $skillRoot 'design-pro'
if (Test-Path -LiteralPath $destination) {
    throw 'A Design Pro já existe. Faça backup e mova a pasta para fora do diretório de skills antes de instalar.'
}
New-Item -ItemType Directory -Force -Path $skillRoot | Out-Null
Copy-Item -LiteralPath '.\design-pro' -Destination $skillRoot -Recurse
```

Inicie uma nova sessão do Codex e invoque `$design-pro`. Se a lista de skills estiver desatualizada, reinicie o Codex. Mantenha a pasta `references/` junto ao `SKILL.md`. Os arquivos da skill dispensam instalação de pacotes.

**Compatibilidade verificada.** A Design Pro 2.0 foi exercitada no Windows com Codex CLI 0.171.0 por invocação explícita e leitura dos guias locais. Os quatro pilotos produziram respostas textuais. Seleção automática, renderização no navegador, outros agentes e outras plataformas ficaram fora do piloto. Consulte as [notas da avaliação](evaluations/design-pro.md).

## Exemplos de uso

- “Use `$design-pro` para redesenhar nossa fila de conciliação de pagamentos. Compare três conceitos antes de implementar.”
- “Use `$design-pro` para definir a direção visual da página de inscrição de uma oficina de xilogravura.”
- “Use `$design-pro` para encontrar perda de dados e feedback ambíguo neste cadastro. Faça apenas a revisão.”

## Estrutura do repositório

| Caminho | Função |
|---|---|
| [design-pro/SKILL.md](design-pro/SKILL.md) | Entrada, seleção de referências e fluxo de design |
| [design-pro/references/](design-pro/references/) | 16 guias consultados conforme a tarefa |
| [motion-pro/](motion-pro/) | Orientações de movimento e interação |
| [code-guardian/](code-guardian/) | Revisão estática de segurança, privacidade e manutenção |
| [skill-manager/](skill-manager/) | Inventário e revisão de skills locais |
| [evaluations/](evaluations/) | Briefs reproduzíveis e resultados do piloto |

Os guias das skills são escritos em português brasileiro.

## Autoria, licença e contribuições

Sam Douglas Francisco dos Santos é o autor e titular dos direitos sobre as contribuições originais do Interface Forge (2026). As quatro skills estão disponíveis sob a [Apache License 2.0](LICENSE) (`Apache-2.0`). Consulte o [NOTICE](NOTICE) para os créditos das fontes.

Contribuições com melhorias nos guias, traduções e casos de avaliação são bem-vindas. Leia o [guia de contribuição](CONTRIBUTING.md), o [código de conduta](CODE_OF_CONDUCT.md) e a [política de segurança](SECURITY.md). O [changelog](CHANGELOG.md) registra a evolução da Design Pro 1.0 para a 2.0.
