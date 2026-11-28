# Transport Empire Brasil — versão 0.2

Simulador estático, sem dependências, sem APIs e sem instalação. Abra `index.html` no navegador. Para publicar, envie todos os arquivos à raiz de um repositório GitHub e habilite Settings > Pages > Deploy from a branch > main / (root). Não precisa de build.

Arquitetura: `engine.js` contém regras e estado; `app.js` contém interface, relógio e persistência; `style.css` contém estilos responsivos. Execute `node test.cjs` para os testes básicos de regras. O arquivo HTML independente é uma alternativa para jogar sem extrair a pasta.

Implementado: quatro dificuldades, múltiplos saves locais, importação/exportação JSON, mercado, negociação, intermediação, terceirização, frota, motoristas, financiamento, manutenção, recebimentos, despesas, evolução, contratos simples, equipe comercial automatizada, filiais, evento de parceria, mapa esquemático, tema claro/escuro. Os valores são fictícios e distâncias são aproximadas.

Limitações: versão inicial, não todos os requisitos do documento. Não há concorrência simulada, licitações, aquisição de empresas, seguros, impostos, simulação completa de jornada, retorno de carga, especializações ou infraestrutura detalhada. Contratos geram ofertas semanais, não multas ou metas obrigatórias. Não há teste automatizado de interface, balanceamento de longo prazo ou validação completa de saves externos. O caixa pode ficar negativo por despesas obrigatórias; não existe recuperação judicial simulada. Salvos dependem da origem e das permissões do navegador; faça exportações periódicas. Use somente saves confiáveis.

## Atualização V0.2
Painel com mapa geográfico estilizado, seleção de cidades, rotas ativas e marcadores animados conforme a velocidade da simulação, ilustração da sede conforme os estágios, garagem e concessionária com veículos desenhados, cartões de fretes e viagens redesenhados e eventos destacados. A economia e as regras do motor foram preservadas. O formato e a chave de salvamento são os mesmos da V0.1. Faça backup antes da publicação; mantendo o mesmo site e navegador, os saves devem permanecer disponíveis.

Testes: motor executado em 10 rodadas; Chromium headless verificou criação, mapa, intermediação, entrega, catálogo de veículos, tema, carregamento por meio de armazenamento simulado e largura móvel. A política do navegador de teste bloqueou navegação local/externa, portanto a interface foi carregada diretamente e localStorage simulado. Não é teste de publicação no GitHub ou persistência real.

Para atualizar um repositório existente, substitua os arquivos index.html, app.js, engine.js e style.css na raiz; não envie a pasta como subdiretório. Alternativamente, use a versão HTML independente renomeada para index.html.
