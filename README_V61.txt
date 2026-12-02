NQI · v61 · 02/12/2026 · 09:42

DIRETRIZES DE QUALIDADE
No relatório: link na capa e na navegação. diretrizes.html é a página de consulta; Diretriz Mediotec abre diretriz-mediotec.html.
No Admin: Diretrizes de Qualidade > escolha seção > edite textos > Salvar seção. A edição selecionada no Admin controla os textos; alterações ficam em edicoes/{year}/quality_guidelines_mediotec/{section}. A diretriz original aparece quando não há alterações salvas. As regras Firestore atuais que autorizam subcoleções da edição são suficientes. Rascunhos seguem a permissão atual da edição, e anos arquivados são somente leitura no Admin.

A fonte V2 de 01/12/2026 foi mantida integralmente (conteúdo, sumário, tabelas, imagens, links, recursos de busca, impressão e acessibilidade). Os links externos continuam sujeitos às permissões originais. Editor de textos por seção, incluindo células e títulos; não altera destinos dos links, estrutura das tabelas, imagens ou layout. O sumário e busca refletem títulos e textos alterados. Textos originais não são sobrescritos no arquivo e podem ser restaurados por seção. Novas edições começam com o documento original, sem alterações copiadas automaticamente.

PUBLICAR NO GITHUB: substituir index.html, admin.html e mediotec.html e adicionar diretrizes.html, diretriz-mediotec.html e diretrizes-conteudo.js na mesma pasta. O original anexado é incluído como backup (opcional, não necessário para publicação). Previews são cópias dos HTMLs; dependem dos arquivos auxiliares e da conexão Firebase.

Validação: sintaxe JS e comparação integral do texto, links e imagens do original. Não houve teste de gravação real no Firebase nem publicação no GitHub.

Teste em Chromium com Firebase simulado: 573 trechos editáveis identificados no documento, edição de título refletida no sumário e na busca, gravação simulada de seção e restauração dos textos originais, sem erros de execução nesses fluxos.
