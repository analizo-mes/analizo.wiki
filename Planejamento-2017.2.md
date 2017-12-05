* [MES - Planejamento](#mes---planejamento)
  * [Objetivos estratégicos](#objetivos-estratégicos)                             
  * [Objetivos táticos](#objetivos-táticos)                                       
  * [Objetivos Operacionais](#objetivos-operacionais)
  * [Organização da equipe](#organização-da-equipe)
* [Contribuições aceitas](#contribuições-aceitas)
* [Brainstorm](#brainstorm)
  * [Ideias de melhorias:](#ideias-de-melhorias)                                 
    * [Analizo](#analizo)                                                                                                                                
    * [DoxyParse/Doxygen](#doxyparse/doxygen)
   
# MES - Planejamento
## Objetivos estratégicos
  * Integrar todo o código do DoxyParse ao Doxygen, para que o DoxyParse não precise mais ser utilizado
  * Aumentar o número de linguagens às quais o Analizo consegue analisar. Dentre essas linguagens, estando o Perl, para que o Analizo possa realizar análise do seu próprio código
  * Melhorias no analizo ( a ferramenta atende a uma necessidade ).
## Objetivos táticos
  * Retirar código Ruby do Analizo Metrics - [Milestone 1](https://github.com/analizo-mes/analizo/milestone/1)
  * Aumentar cobertura de testes do Analizo Metrics - [Milestone 2](https://github.com/analizo-mes/analizo/milestone/2)
  * Integrar código do DoxyParse ao Doxygen - [Milestone 3](https://github.com/analizo-mes/analizo/milestone/3)
  * Remover API's gráficas do Analizo Metrics - [Milestone 4](https://github.com/analizo-mes/analizo/milestone/4)
  * Finalizar suporte do Analizo à C# - [Milestone 5](https://github.com/analizo-mes/analizo/milestone/5)
  * Melhorias doxyparse - [Milestone 7](https://github.com/analizo-mes/analizo/milestone/7)
  * Melhorar suporte a flags - [Milestone 8](https://github.com/analizo-mes/analizo/milestone/8)

## Objetivos Operacionais

- [x] Adicionar flags para impressão de cada estatísticas individualmente - [Issue 45 - Analizo](https://github.com/analizo-mes/analizo/issues/45)
- [x] Criar arquivo de configuração para a saída default do cálculo de métrica - [Issue 42 - Analizo](https://github.com/analizo-mes/analizo/issues/42)
- [x] Substituir a média de cada métrica para uma estatística mais significativa de cada métrica - [Issue 41 - Analizo](https://github.com/analizo-mes/analizo/issues/41)
- [ ] Remover código YAML - [Issue 36 - Doxyparse ](https://github.com/analizo-mes/analizo/issues/36)
- [ ] Análise de projetos grandes - [Issue 35 - Doxyparse](https://github.com/analizo-mes/analizo/issues/35)
- ~Implementar analisador sintático no doxygen - [Issue 32 - Doxyparse](https://github.com/analizo-mes/analizo/issues/32)~
- ~Implementar analizador lexicográfico no doxygen - [Issue 31 - Analizo](https://github.com/analizo-mes/analizo/issues/31)~
- [ ] Adicionar comentários de documentação ao doxyparse - [Issue 26](https://github.com/analizo-mes/analizo/issues/26)
- [ ] Clean Code @ Analizo - [Issue 19](https://github.com/analizo-mes/analizo/issues/19)
- [ ] Gerar Output Json em Batch - [Issue 18](https://github.com/analizo-mes/analizo/issues/18)
- [ ] Empacotar para Distribuição - [Issue 9](https://github.com/analizo-mes/analizo/issues/9)
- ~Suporte a análise de código Python - [Issue 4](https://github.com/analizo-mes/analizo/issues/4)~
- [ ] Criar Dockerfile para ambiente de desenvolvimento do DoxyParse - [Issue 2 - DoxyParse](https://github.com/analizo-mes/doxyparse/issues/2)
- ~Adicionar comentários de documentação ao doxyparse - [Issue 1 - DoxyParse](https://github.com/analizo-mes/doxyparse/issues/1)~

#### _Sprint_ 1

- [x] Substituir task de versionamento do Rakefile por Dist:zilla - [Issue 25](https://github.com/analizo-mes/analizo/issues/25)
- [x] Substituir task de meta dados do Rakefile por Dist:zilla - [Issue 24](https://github.com/analizo-mes/analizo/issues/24)
- [x] Atualizar Analizo-mes:Doxygen:master com Analizo:Doxygen - [Issue 22](https://github.com/analizo-mes/analizo/issues/22)
- [x] Atualizar Analizo-Mes:devel com Analizo:master - [Issue 21](https://github.com/analizo-mes/analizo/issues/21)
- [x] Clean Code @ Doxyparse - [Issue 20](https://github.com/analizo-mes/analizo/issues/20)


#### _Sprint_ 2

- [x] Acrescentar cálculo do percentile 90 - [Issue 43 - Analizo](https://github.com/analizo-mes/analizo/issues/43)
- [x] Modificar Testes de Aceitação para Exemplos de C# - [Issue 40 - Analizo](https://github.com/analizo-mes/analizo/issues/40)
- [ ] Remover/Ajustar todos os arquivos que utilizam do comando graph - [Issue 39 - Analizo](https://github.com/analizo-mes/analizo/issues/39)
- [x] Criar testes de aceitação para a flag -a/--all - [Issue 34 - Doxyparse](https://github.com/analizo-mes/analizo/issues/34)
- [x] Consertar testes de aceitação após inserção de flag -a - [Issue 33 - Doxyparse](https://github.com/analizo-mes/analizo/issues/33)
- [x] Criação de código C# para teste - [Issue 30 - Analizo](https://github.com/analizo-mes/analizo/issues/30)
- [x] Adicionar possibilidade de uso de múltiplas flags - [Issue 29 - Analizo](https://github.com/analizo-mes/analizo/issues/29)
- [x] Inserir flag para controle de exibição de métricas - [Issue 27](https://github.com/analizo-mes/analizo/issues/27)

#### _Sprint_ 3

- [x] Adicionar flags para impressão de cada estatísticas individualmente - [Issue 45](https://github.com/analizo-mes/analizo/issues/45)
- [x] Acrescentar calculo do percentile 90 - [Issue 43](https://github.com/analizo-mes/analizo/issues/43)
- [x] Criar arquivo de configuração para a saída default do calculo de métrica - [Issue 42](https://github.com/analizo-mes/analizo/issues/42)
- [x] Substituir a média de cada métrica para uma estatística mais significativa de cada métrica - [Issue 41](https://github.com/analizo-mes/analizo/issues/41)

#### _Sprint_ 4

- [x] [CLEANCODE] Refatorar metodo listsymbols do doxyparseResults - [Issue 49](https://github.com/analizo-mes/analizo/issues/49)
- [x] [CLEANCODE] Utilizar this para distinguir doxyparse e doxygen - [Issue 48](https://github.com/analizo-mes/analizo/issues/48)
- [x] [CLEANCODE] Mellhorar nome de variáveis - [Issue 47](https://github.com/analizo-mes/analizo/issues/47)
- [x] [CLEANCODE] Melhorar códigos de poucas linhas - [Issue 46](https://github.com/analizo-mes/analizo/issues/46)

#### _Sprint_ 5

- [ ] Adicionar padrão stretegy em DoxyparseResults - [Issue 54](https://github.com/analizo-mes/analizo/issues/54)
- [ ] Output dictionary - [Issue 53](https://github.com/analizo-mes/analizo/issues/53)


### Organização da equipe
* _Stand up_ ao final do dia de trabalho (18:30+)
  * Problemas enfrentados;
  * Soluções encontradas;
* Issues em duplas feitas em sala;
* Issues individuais em sala e em casa;
* Estudo de soluções e problemas em casa;
* Comunicação de comunicação: Telegram;

# Contribuições aceitas

* [Suporte ao C#](https://github.com/analizo/analizo/commit/6cdd646d723106bddc4f9f01cbbbf9370e347925)

Foram aceitas parcialmente as contribuições dos testes na linguagem C#, porém foram encontrados erros referentes ao Doxyparse como na utilização de um método virtual.
[Milestone 5](https://github.com/analizo-mes/analizo/milestone/5)

* [Distzilla](https://github.com/analizo/analizo/pull/100)

Os códigos em _ruby_ foram removidos, mas faltou adicionar tarefas de gerar pacotes Debian automatizados.
[Milestone 1](https://github.com/analizo-mes/analizo/milestone/1)

# Brainstorm

## Ideias de melhorias:

#### Analizo

* Migrar o Rakefile para Dist::Zilla
* Finalizar suporte a C#
* Mover visualizações outro projeto
* Mover código do site analizo.org para fora do repositório principal
  * Usar um repositório para o site e concentrar nele o processo de atualização
* Empacotar o Analizo para outras distribuições (se possível também Mac OS e Windows)
* Empacotar o Analizo com flatpak
* ...

#### DoxyParse/Doxygen

* Entrar em contato com o mantenedor do Doxygen para que os MRs sejam aceitos o quanto antes. 
* Adicionar testes automatizados
* Extrair o Doxyparse para fora do Doxygen (será possível apenas se o Doxygen tiver uma API pública)
* Adicionar suporte a analisar código python
* Adicionar suporte a outras linguagens (PHP, IDL, D)
* Resolver as pendências marcadas com TODO no código do doxyparse