## Planejamento

O processo de gestão das tarefas a serem realizadas estará diretamente vinculado a criação de _issues_ neste repositório. Algumas das _issues_ criadas possuem um escopo muito abrangente e possivelmente serão desmembradas em tarefas menores; a seguir, essas serão identificadas com um ** (duplo asterisco).

## Backlog

- [X] [#1 Investigar e documentar métricas não documentadas](../issues/1)
- [X] [#2 Remover CLANG do Analizo](../issues/2)
- [ ] [#3 Rebase do doxyparse com o upstream do doxygen](../issues/3)
- [ ] [#4 Suporte a análise de código Python](../issues/4)
- [ ] [#5 Construção de testes para validar a coerência da documentação das métricas](../issues/5)
- [X] [#6 Implementar métrica WMC](../issues/6)
- [ ] [#7 Criar Analizo REST API](../issues/7)
- [ ] [#8 Criar DSM Interativa](../issues/8)
- [ ] [#9 Empacotar para Distribuição](../issues/9)

## Sprint 1

| Issue | Status | Comentário | Dupla |
| ----- | ------ | ---------- | ----- |
| [#6 Implementar métrica WMC](../issues/6) | Cancelada | Essa issue foi fechada pois a métrica já havia sido implementada no Core | Jonathan e Bruno |
| [#2 Remover CLANG do Analizo](../issues/2) | Aguardando MR no Upstream | Foi parcialmente anexada em um primeiro momento removendo as métricas e os testes referentes ao CLANG. Um segundo merge foi submetido com as remoção das demais referências ao CLANG. | Luan e João Paulo | 
| [#1 Investigar e documentar métricas não documentadas](../issues/1) | Andamento | Todas as métricas previamente definidas foram documentadas exceto duas, a WMC que seria implementada mas foi cancelada, e a Maximum Method Lines of Code, pois não foram encontrados estudos que a embasem, então foi recomendado que a documentação desta métrica em específico, fosse prorrogada. | Igor e Izabela |
| [#3 Rebase do doxyparse com o upstream do doxygen](../issues/3) | Andamento | issue adicionada à sprint após cancelamento da [#6 Implementar métrica WMC](../issues/6). Houve uma profunda análise da pilha de mais de 200 commits contidas no Doxygen 1.8.12 que não estão na Master do Doxyparse com o objetivo de identificar as mudanças que provocaram as falhas no add-on Doxyparse. Após diversas tentativas de correção sem sucesso, optamos por testar o DoxyApp, add-on modelo do Doxygen, e percebemos que também provoca as mesmas falhas de configuração. Com isso, optamos por iniciar o rebase de mais de 300 commits adicionais contidos no Doxygen 1.8.13, de forma a verificar se o DoxyApp funciona nesta nova versão. O resultado foi insatisfatório. | Jonathan e Bruno |