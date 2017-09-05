## Objetivos estratégicos
  #### Integrar todo o código do DoxyParse ao Doxygen, para que o DoxyParse não precise mais ser utilizado
  #### Aumentar o número de linguagens às quais o Analizo consegue analisar.

## Objetivos táticos
  #### Retirar código Ruby do Analizo Metrics
  #### Aumentar cobertura de testes do Analizo Metrics
  #### Finalizar suporte do Analizo à C#
  #### Aumentar cobertura de testes do Analizo Metrics
  #### Remover API's gráficas do Analizo Metrics
## Objetivos Operacionais
  

idéias...

## Analizo

* Migrar o Rakefile para Dist::Zilla
* Finalizar suporte a C#
* Mover visualizações outro projeto
* Mover código do site analizo.org para fora do repositório principal
  * Usar um repositório para o site e concentrar nele o processo de atualização
* Empacotar o Analizo para outras distribuições (se possível também Mac OS e Windows)
* Empacotar o Analizo com flatpak
* ...

## Doxyarse/Doxygen

* Entrar em contato com o mantenedor do Doxygen para que os MRs sejam aceitos o quanto antes. 
* Adicionar testes automatizados
* Extrair o Doxyparse para fora do Doxygen (será possível apenas se o Doxygen tiver uma API pública)
* Adicionar suporte a analisar código python
* Adicionar suporte a outras linguagens (PHP, IDL, D)
* Resolver as pendências marcadas com TODO no código do doxyparse
* Facilitar compi...