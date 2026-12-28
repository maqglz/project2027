PROJECT 2027 — primeira versão

Conteúdo:
- index.html: aplicativo
- manifest.webmanifest: configuração PWA
- sw.js: cache básico para funcionamento offline após a primeira visita

Como testar:
1. Extraia o ZIP.
2. Abra index.html em um navegador para testar a interface e os registros locais.
3. Para instalar como PWA no iPhone, publique os arquivos em um serviço de hospedagem HTTPS.
4. Abra o endereço no Safari do iPhone > Compartilhar > Adicionar à Tela de Início.

Dados:
- Os registros são salvos no armazenamento local do navegador (localStorage).
- Isso não é sincronização em nuvem. Exporte um backup JSON regularmente, especialmente antes de trocar de aparelho ou limpar dados do Safari.
- Para sincronizar entre dispositivos, será necessário adicionar backend/autenticação em uma próxima versão.

Observação:
As metas de água e os hábitos iniciais são exemplos editáveis. Metas de treino, alimentação e suplementação devem ser personalizadas conforme o planejamento individual; o app não prescreve doses.
