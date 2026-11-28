# Evidências do estudo com APIs públicas

Capturas de tela das avaliações feitas no estudo com APIs públicas do Trabalho de Conclusão de Curso sobre o Specping,
auditor black-box de APIs REST que avalia uma API a partir da especificação OpenAPI e da URL base, em três pilares:
contrato, desempenho e segurança.

- Código da ferramenta: [tcc-backend](https://github.com/guilherme-hap/tcc-backend) e
  [tcc-frontend](https://github.com/guilherme-hap/tcc-frontend)
- Versão do backend: [63a136c](https://github.com/guilherme-hap/tcc-backend/tree/63a136c519aa01b846726158f2786d2a2c5e72d4)
  nas avaliações de 12/11, exceto ohsome e REST Countries, feitas antes, no
  [2cee114](https://github.com/guilherme-hap/tcc-backend/tree/2cee114); e
  [4169b6e](https://github.com/guilherme-hap/tcc-backend/tree/4169b6e3f35b4bdc5db56e6e61fdc8871c407df5)
  na avaliação do Bitbucket, de 15/11
- Especificações: PRAB (Public REST API Benchmark), versão fixa no commit
  [a64dc90](https://github.com/alixdecr/PRAB/tree/a64dc90d27b03d901635345a37deed7d8e67349f)
- Avaliações feitas na instância publicada no Railway (região leste dos Estados Unidos), com uma conta de teste
- Teste de carga: até duas operações GET por API, 2 conexões, 5 requisições por segundo, 25 segundos por endpoint,
  três execuções com intervalo de 5 segundos e tempo-alvo T de 1 segundo

Cada arquivo mostra uma seção inteira da página de resultado da avaliação, com 2560 pixels de largura. As APIs ohsome e
REST Countries passaram só pela análise do contrato e pela verificação de segurança, em avaliações separadas. As
avaliações de Disease.sh, GBIF Species e PayPal Invoicing terminaram como parciais, porque a especificação tem erro
estrutural, e a seção de desempenho mostra o pilar pulado. As credenciais das APIs com autenticação foram informadas
só no pedido de cada avaliação, sem ser salvas junto da API, e não aparecem nas capturas.

| Nº | API | Autenticação | Data | Capturas |
|---|---|---|---|---|
| 01 | An API of Ice and Fire | nenhuma | 12/11/2026 | [visão geral](prints/01-an-api-of-ice-and-fire-1-visao-geral.png) · [contrato](prints/01-an-api-of-ice-and-fire-2-contrato.png) · [segurança](prints/01-an-api-of-ice-and-fire-3-seguranca.png) · [desempenho](prints/01-an-api-of-ice-and-fire-4-desempenho.png) |
| 02 | CheapShark | nenhuma | 12/11/2026 | [visão geral](prints/02-cheapshark-1-visao-geral.png) · [contrato](prints/02-cheapshark-2-contrato.png) · [segurança](prints/02-cheapshark-3-seguranca.png) · [desempenho](prints/02-cheapshark-4-desempenho.png) |
| 03 | Disease.sh | nenhuma | 12/11/2026 | [visão geral](prints/03-disease-sh-1-visao-geral.png) · [contrato](prints/03-disease-sh-2-contrato.png) · [segurança](prints/03-disease-sh-3-seguranca.png) · [desempenho](prints/03-disease-sh-4-desempenho.png) |
| 04 | enviroCar | nenhuma | 12/11/2026 | [visão geral](prints/04-envirocar-1-visao-geral.png) · [contrato](prints/04-envirocar-2-contrato.png) · [segurança](prints/04-envirocar-3-seguranca.png) · [desempenho](prints/04-envirocar-4-desempenho.png) |
| 05 | GBIF Species | nenhuma | 12/11/2026 | [visão geral](prints/05-gbif-species-1-visao-geral.png) · [contrato](prints/05-gbif-species-2-contrato.png) · [segurança](prints/05-gbif-species-3-seguranca.png) · [desempenho](prints/05-gbif-species-4-desempenho.png) |
| 06 | Genome Nexus | nenhuma | 12/11/2026 | [visão geral](prints/06-genome-nexus-1-visao-geral.png) · [contrato](prints/06-genome-nexus-2-contrato.png) · [segurança](prints/06-genome-nexus-3-seguranca.png) · [desempenho](prints/06-genome-nexus-4-desempenho.png) |
| 07 | Open Brewery DB | nenhuma | 12/11/2026 | [visão geral](prints/07-open-brewery-db-1-visao-geral.png) · [contrato](prints/07-open-brewery-db-2-contrato.png) · [segurança](prints/07-open-brewery-db-3-seguranca.png) · [desempenho](prints/07-open-brewery-db-4-desempenho.png) |
| 08 | Random User Generator | nenhuma | 12/11/2026 | [visão geral](prints/08-random-user-generator-1-visao-geral.png) · [contrato](prints/08-random-user-generator-2-contrato.png) · [segurança](prints/08-random-user-generator-3-seguranca.png) · [desempenho](prints/08-random-user-generator-4-desempenho.png) |
| 09 | Refuge Restrooms | nenhuma | 12/11/2026 | [visão geral](prints/09-refuge-restrooms-1-visao-geral.png) · [contrato](prints/09-refuge-restrooms-2-contrato.png) · [segurança](prints/09-refuge-restrooms-3-seguranca.png) · [desempenho](prints/09-refuge-restrooms-4-desempenho.png) |
| 10 | ohsome | nenhuma | 12/11/2026 | [contrato](prints/10-ohsome-1-contrato.png) · [segurança](prints/10-ohsome-2-seguranca.png) |
| 11 | REST Countries | nenhuma | 12/11/2026 | [contrato](prints/11-rest-countries-1-contrato.png) · [segurança](prints/11-rest-countries-2-seguranca.png) |
| 12 | GitLab | cabeçalho próprio | 12/11/2026 | [visão geral](prints/12-gitlab-1-visao-geral.png) · [contrato](prints/12-gitlab-2-contrato.png) · [segurança](prints/12-gitlab-3-seguranca.png) · [desempenho](prints/12-gitlab-4-desempenho.png) |
| 13 | ReqRes | cabeçalho próprio | 12/11/2026 | [visão geral](prints/13-reqres-1-visao-geral.png) · [contrato](prints/13-reqres-2-contrato.png) · [segurança](prints/13-reqres-3-seguranca.png) · [desempenho](prints/13-reqres-4-desempenho.png) |
| 14 | Bitbucket | Basic | 15/11/2026 | [visão geral](prints/14-bitbucket-1-visao-geral.png) · [contrato](prints/14-bitbucket-2-contrato.png) · [segurança](prints/14-bitbucket-3-seguranca.png) · [desempenho](prints/14-bitbucket-4-desempenho.png) |
| 15 | Openverse | Bearer (OAuth) | 12/11/2026 | [visão geral](prints/15-openverse-1-visao-geral.png) · [contrato](prints/15-openverse-2-contrato.png) · [segurança](prints/15-openverse-3-seguranca.png) · [desempenho](prints/15-openverse-4-desempenho.png) |
| 16 | PayPal Invoicing (sandbox) | Bearer (OAuth) | 12/11/2026 | [visão geral](prints/16-paypal-invoices-1-visao-geral.png) · [contrato](prints/16-paypal-invoices-2-contrato.png) · [segurança](prints/16-paypal-invoices-3-seguranca.png) · [desempenho](prints/16-paypal-invoices-4-desempenho.png) |
| 17 | CoinCap | Bearer | 12/11/2026 | [visão geral](prints/17-coincap-1-visao-geral.png) · [contrato](prints/17-coincap-2-contrato.png) · [segurança](prints/17-coincap-3-seguranca.png) · [desempenho](prints/17-coincap-4-desempenho.png) |

## Teste de integração contínua

Artefatos das duas execuções do workflow do repositório
[tcc-ci-teste](https://github.com/guilherme-hap/tcc-ci-teste), feitas em 16/11/2026 com o backend no commit
[4169b6e](https://github.com/guilherme-hap/tcc-backend/tree/4169b6e3f35b4bdc5db56e6e61fdc8871c407df5). Cada arquivo é o
artefato `auditoria` baixado do GitHub Actions, sem alteração, com o relatório completo da avaliação do Petstore em JSON
(`auditoria.json`) e o log do auditor (`auditor/auditor.log`).

| Execução | Nota mínima | Resultado | Artefato |
|---|---|---|---|
| [#6](https://github.com/guilherme-hap/tcc-ci-teste/actions/runs/43795463572) | 50 | aprovada | [execucao-6-aprovada.zip](teste-ci/execucao-6-aprovada.zip) |
| [#7](https://github.com/guilherme-hap/tcc-ci-teste/actions/runs/43795486597) | 100 | reprovada | [execucao-7-reprovada.zip](teste-ci/execucao-7-reprovada.zip) |
