1. Justificativa
Mudamos o foco de "Pagar Contas" (que gera ansiedade) para "Gerir Ativos e Sonhos" (que gera motivação). O Flutter foi escolhido para permitir uma interface mais rica e animada que o Android nativo.

2. Decisões Técnicas
Linguagem: Flutter/Dart.

Arquitetura: MVVM com Provider (simples e eficiente).

Banco de Dados: Arquivos JSON locais (rápido e dispensa configuração de servidor).

3. Funcionalidades Extras
Cálculo de Viabilidade: O app diz se você pode comprar um item da lista de desejos baseado no seu saldo total.

Ordenação: Filtros por Nome, Valor ou Data.

Links Externos: Campo de observação vira link clicável para a loja do produto.

4. Dificuldades e Soluções
Menu Circular: A biblioteca antiga não funcionava. Solução: Atualizamos para a versão 4.0.0 e ajustamos o código.

Teclado: O teclado cobria os campos de digitação. Solução: Adicionamos rolagem automática e Padding dinâmico nos formulários.

5. Melhorias Futuras
Sincronização na nuvem (Firebase).

Gráficos de evolução patrimonial.

Exportação de relatório em PDF.