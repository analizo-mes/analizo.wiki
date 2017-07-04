## Planejamento

O processo de gestão das tarefas a serem realizadas estará diretamente vinculado a criação de _issues_ neste repositório. Algumas das _issues_ criadas possuem um escopo muito abrangente e possivelmente serão desmembradas em tarefas menores; a seguir, essas serão identificadas com um ** (duplo asterisco).

## Backlog

- [X] [#1 Investigar e documentar métricas não documentadas](../issues/1)
- [X] [#2 Remover CLANG do Analizo](../issues/2)
- [X] [#3 Rebase do doxyparse com o upstream do doxygen](../issues/3)
- [ ] [#4 Suporte a análise de código Python](../issues/4)
- [X] [#5 Construção de testes para validar a coerência da documentação das métricas](../issues/5)
- [X] [#6 Implementar métrica WMC](../issues/6)
- [ ] [#9 Empacotar para Distribuição](../issues/9)
- [x] [#14 Corrigir erros em development-setup.sh](../issues/14)
- [X] [#15 Gerar docker para o projeto](../issues/15)
- [X] [#17 Implementar Integração Contínua](../issues/17)
- [ ] [#18 Gerar Output Json em Batch](../issues/18)
- [ ] [#19 Clean Code @ Analizo](../issues/19)
- [ ] [#20 Clean Code @ Doxyparse](../issues/20)

#### Issues do upstream

- [ ] [#74 Output to JSon](https://github.com/analizo/analizo/issues/74)
- [ ] [#72 CSV report from metrics batch](https://github.com/analizo/analizo/issues/72)
- [ ] [#91 Wrong cyclomatic complexity return when C code has a ternary conditional operator](https://github.com/analizo/analizo/issues/91)
- [x] [#71 Unable to run a single acceptance test on t/features/metrics](https://github.com/analizo/analizo/issues/71)

## Sprint 1

| Issue | Status | Comentário | Dupla |
| ----- | ------ | ---------- | ----- |
| [#6 Implementar métrica WMC](../issues/6) | Cancelada | Essa issue foi fechada pois a métrica já havia sido implementada no Core | Jonathan e Bruno |
| [#2 Remover CLANG do Analizo](../issues/2) | Entrou no Upstream | Foi parcialmente anexada em um primeiro momento removendo as métricas e os testes referentes ao CLANG. Um segundo merge foi submetido com as remoção das demais referências ao CLANG. | Luan e João Paulo |
| [#1 Investigar e documentar métricas não documentadas](../issues/1) | Entrou no Upstream | Foram documentadas todas as métricas exceto Maximum Method Lines Of Code pois não foram encontrados artigos que a embasassem, além disso, a métrica Weighted Methods Per Class que seria implementada, não foi, logo não houve documentação da mesma | Igor e Izabela |
| [#3 Rebase do doxyparse com o upstream do doxygen](../issues/3) | Entrou no Upstream | issue adicionada à sprint após cancelamento da [#6 Implementar métrica WMC](../issues/6). Houve uma profunda análise da pilha de mais de 200 commits contidas no Doxygen 1.8.12 que não estão na Master do Doxyparse com o objetivo de identificar as mudanças que provocaram as falhas no add-on Doxyparse. Após diversas tentativas de correção sem sucesso, optamos por testar o DoxyApp, add-on modelo do Doxygen, e percebemos que também provoca as mesmas falhas de configuração. Com isso, optamos por iniciar o rebase de mais de 300 commits adicionais contidos no Doxygen 1.8.13, de forma a verificar se o DoxyApp funciona nesta nova versão. O resultado foi insatisfatório. | Jonathan e Bruno |

## Sprint 2

| Issue | Status | Comentário | Dupla |
| ----- | ------ | ---------- | ----- |
| [#74 Output to JSon](https://github.com/analizo/analizo/issues/74) | Aguardando MR no Upstream | Cada Tool/Command do analizo possui o seu padrão de implementação de saída. O termo _output_ atualmente é utilizado para determinar o nome do arquivo de saída (ou STDOUT como default), portanto foi escolhido o termo _format_ para a definição do formato de saída. Para o comando _metrics_, foi implementado a possibilidade de escolha do formato de saída, com as possibilidade de JSON ou YAML, tendo YAML como default, porém alguns testes já existentes passaram a "quebrar" após alterações, e falta ainda testes para a nova implementação realizada. A implementação do comando _format_ para o _metrics_ foi realizada já pensando numa possível padronização de implementação de saída para todos o analizo como um todo. | João Paulo e Bruno |
| [#5 Construção de testes para validar a coerência da documentação das métricas](../issues/5) | Merge Parcial no Upstream | Alguns problemas relacionados aos testes foram encontrados, assim como algumas limitações do analizo para lidar com diferentes cenários nos testes de aceitação. A issue [#71](https://github.com/analizo/analizo/issues/71) do upstream foi adicionada no decorrer da sprint por motivo de impacto direto no desenvolvimento de novos testes. Há também uma dificuldade de prosseguimento no desenvolvimento dessa issue pelo fato de estarmos testando a coerência da documentação de cada métrica, porém, a documentação adicionada na sprint passada ainda não foi revisada pelo upstream e pode sofrer diversas alterações, gerando retrabalho.| Luan e Izabela |
| [#3 Rebase do doxyparse com o upstream do doxygen](../issues/3) | Entrou no Upstream | Após o rebase, os caracteres especiais recebidos pelo doxyparse estavam sendo trocados por strings no formato "_X" em que X é um número inteiro, isso acabava quebrando alguns testes. Para resolver o problema, foi criada uma nova flag,  responsável por habilitar ou desabilitar essa modificação. Se a flag estiver setada como TRUE, os caracteres são trocados, caso contrário, eles permanecem os mesmos. | Jonathan e Igor |
| [#71 Unable to run a single acceptance test on t/features/metrics](https://github.com/analizo/analizo/issues/71) | Entrou no Upstream | | Luan e Izabela |
| [#91 Wrong cyclomatic complexity return when C code has a ternary conditional operator](https://github.com/analizo/analizo/issues/91) | Aguardando MR no upstream | Foi realizado um trabalho de investigação e testes foram criados para auxiliar no debug do problema. Esse merge não corrige o problema mas confere uma série de pistas para uma busca mais eficiênte pela solução ou realmente a verificação de uma limitação do Analizo | Luan e Izabela |

## Sprint 3

| Issue | Status | Comentário | Dupla |
| ----- | ------ | ---------- | ----- |
| [#14 Corrigir erros em development-setup.sh](https://github.com/analizo-mes/analizo/issues/14) | Anexada na branch `issue_15...` | Tal correção foi feita como pré-requisito para a construção do docker (e da integração contínua) | Jonathan e Luan |
| [#15 Gerar docker para o projeto](https://github.com/analizo-mes/analizo/issues/15) | Aguardando MR no Upstream | Foi desenvolvido um `Dockerfile` com o `Debian Stretch` que constrói um contêiner com o ambiente de desenvolvimento do Analizo | Jonathan e Luan |
| [#17 Implementar Integração Contínua](https://github.com/analizo-mes/analizo/issues/17) | Entrou no upstream | A integração contínua foi implementada através do Travis CI e com a utilização do Docker criado na issue [#15 Gerar docker para o projeto](https://github.com/analizo-mes/analizo/issues/15) | Igor e Izabela |
| [#18 Gerar Output em Json para o Metrics-Batch](https://github.com/analizo-mes/analizo/issues/18) | Andamento | Foi investigado uma maneira de implementar a saída em JSON para o comando batch do Analizo | Bruno e João Paulo |

## Sprint 4

| Issue | Status | Comentário | Dupla |
| ----- | ------ | ---------- | ----- |
| [#4 Suporte a análise de código python](https://github.com/analizo-mes/analizo/issues/4) | Suspenso | Dado que o Doxygen passou a analisar python e que o Analizo utiliza o Doxygen, em teoria o Analizo deveria então também fazer a análise de código python, dessa forma, foram criados testes pra certificar que esta funcionalidade estava correta, entretanto, percebeu-se que a análise do Doxygen é limitada | Jonathan e Izabela |
| [#42 Analisar código perl](https://github.com/analizo/analizo/issues/42) | Congelada para desenvolvimento de sprint clean code | A análise de código Perl no Analizo exige a utilização de uma nova ferramenta extratora, dessa forma, foram estudadas as ferramentas PIP, P5-Clang e BxRef (implementada em disciplinas anteriores) | Igor, Izabela e Luan |
| [#18 Gerar Output em Json para o Metrics-Batch](https://github.com/analizo-mes/analizo/issues/18) | Refatorações finais | Após a investigação sobre como gerar JSON no analizo chegamos a um modelo de implementação. Definimos um modelo de seleção de formato de saída e a partir desse modelo foi possível expandir o que já havia sido feito para o metrics para o metrics-batch. O João Paulo definiu e escreveu o código que gerou o formato de saída JSON para o metrics-batch geral e com isso foi possível que o Bruno implementasse as validações para o arquivo gerado e também a implementação dos detalhes dos arquivos em JSON. A issue ainda não foi fechada pois ainda precisamos de validações que o encode em json funciona tanto com metrics-batch paralelo quanto o sequencial. | Bruno e João Paulo |

## Sprint 5

| Issue | Status | Comentário | Desenvolvedor |
| ----- | ------ | ---------- | ----- |
| [#18 Gerar Output em Json para o Metrics-Batch](https://github.com/analizo-mes/analizo/issues/18) | Andamento | Realizando refatorações e aplicando técnicas de clean code | João Paulo e Bruno |
| [#19 Clean Code @ Analizo](../issues/19) | Andamento | | Luan, Izabela Cristina, Bruno |
| [#20 Clean Code @ Doxyparse](../issues/20) | Andamento | | Jonathan |