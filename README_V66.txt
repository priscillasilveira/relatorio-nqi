NQI · v66 · 03/12/2026 · 10:23

Integração documental: relatório vigente → Diretrizes de Qualidade → Diretriz Mediotec.
Admin → Diretrizes de Qualidade → mesmo registro quality_guidelines/mediotec, sem dependência do ano ou da versão anual.
Atualizações efetivas incrementam a versão documental e registram a hora do servidor Firebase. Exibição no fuso America/Fortaleza (Natal), inclusive catálogo, cabeçalho, capa e Admin.
V2 original tem data 01/12/2026, sem horário registrado. Não inventamos horário; o anterior valor artificial de 12:00 é tratado como data histórica. A inicialização sem dados anuais prévios conserva V2 e registra activated_at separadamente. Se houver dados anuais anteriores, mantém a escolha explícita da origem; registros existentes não são sobrescritos.

PUBLICAÇÃO
1. No Firebase Console → Firestore Database → Regras, inclua dentro de match /databases/{database}/documents o bloco de acesso abaixo, se ainda não existir. O arquivo firestore.rules contém o conjunto de regras da v64 com esse bloco. Preserve outras regras que eventualmente tenham sido acrescentadas na produção.
   match /quality_guidelines/mediotec {
     allow read: if true;
     allow create, update: if request.auth != null;
     allow delete: if false;
   }
2. Publique as regras. A coleção permite leitura pública da diretriz e escrita apenas por usuário autenticado.
3. Substitua os cinco HTML principais no GitHub (index.html, admin.html, mediotec.html, diretrizes.html, diretriz-mediotec.html). O original é apenas referência. Não é necessário publicar previews, README ou firestore.rules no GitHub.
4. Entre no Admin e abra Diretrizes de Qualidade. Se solicitado, selecione a origem dos textos anteriores. Abra a diretriz pública e confirme versão e data/hora.

A v65 não incluía o arquivo firestore.rules. Esta pode ser a causa do aviso de leitura; não verificamos as permissões reais em produção. Não foi efetuada gravação no Firebase nem publicação no GitHub.
