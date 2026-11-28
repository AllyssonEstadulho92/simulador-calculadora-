# Estado do projeto — 24/11/2026

Especificação 1.0; protótipo visual 0.1 expressamente aprovado pelo utilizador. Versão global de desenvolvimento: 0.2.0 (`package.json`). Não existe versão publicada confirmada.

Repositório público `simulador-calculadora-`, ramo `main`: envio da versão 0.2.0 autorizado em 24/11/2026, sem ativação de publicação. Antes do envio: GitHub Pages desativado, raiz com README.md e commit 85e4e89df20fbe2be30c1b7552683e7453d3f1ad. Não incluir dados pessoais ou salariais reais. A existência do novo commit deve ser verificada no GitHub.

Última alteração: motor independente em `src/`, API mensal e cenários, testes e demonstração sintética. `index.html` é idêntico ao protótipo aprovado (SHA-256 6f3c28295953a0d93b2ea560a0c0a1618c50451ef76d613e0b0fcd22b127669d). Sem integração da interface, persistência ou dependências de terceiros. Node.js 22.16.0: 40 testes aprovados, 0 falhas finais. Ver `TEST_REPORT.md`.

Problemas por resolver: IRS oficial integral e regras autónomas, correções novembro/dezembro 2026, bases de incidência especiais, limites de alimentação e regras contratuais, mudanças a meio do mês, integração de transitados anteriores, mudanças de hora, validação de limites laborais, previsão de dias futuros, cálculo de subsídios e baixa, importação, persistência e reconciliação. Não há certificação fiscal, teste em iPhone físico ou auditoria completa de segurança.

Próximo passo: validar regras contratuais e carregar tabelas fiscais oficiais versionadas, implementar retenções autónomas e tratamento de 2026, completar processamento mensal. Só depois ligar o motor à interface aprovada em ambiente privado. Não publicar nem alterar design sem autorização.

## Revisão visual remota — 28/11/2026

Versão global remota 0.2.1 (ramo de manutenção da base 0.2.0); revisão visual autorizada pelo utilizador e enviada em `350af5b78417ad6e7b9353ee8d4f4ace5dcfa556`. GitHub Pages ativo; conclusão da publicação não confirmada. HTML com SVG inline, alinhamento numérico, critérios expansíveis e adaptação móvel. Preservados os 5 menus, 5 painéis, 14 IDs anteriores, valores demonstrativos e script anterior, exceto atualização do texto do tema. Verificações estáticas realizadas; renderização em browser e regressão integral ainda não executadas nesta revisão. O motor remoto continua a ser o da versão 0.2.0; os desenvolvimentos locais 0.3.0 a 0.5.0 não foram integrados. Próximo passo: validar o Pages, testar a interface em browser/iPhone e integrar a revisão com a versão local mais recente sem perder alterações.
