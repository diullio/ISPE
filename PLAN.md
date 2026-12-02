# Central de Arquivos no Power Apps + SharePoint

## O que vamos construir

Um aplicativo interno com login pela conta corporativa Microsoft 365. A equipe navega por pastas e subpastas e pesquisa arquivos dentro do **Power Apps**. Ao abrir um documento, o **SharePoint** permite visualizar e baixar conforme a permissão do usuário. Os gestores publicam documentos e liberam ou revogam o acesso no SharePoint. O Comparador de Bulas fica separado.

## Como vou montar

- **SharePoint.** Criar um site privado chamado **Central de Arquivos** e uma biblioteca nova chamada **Documentos**. O grupo de usuários do app pode listar a raiz da biblioteca, que será usada só para organizar pastas. Antes de carregar documentos, os gestores configuram a permissão de cada pasta de área, removem o acesso geral herdado e adicionam o grupo daquela área com permissão de leitura. Subpastas e arquivos herdam essa configuração por padrão. [Herança e permissões no SharePoint](https://support.microsoft.com/pt-br/sharepoint/lists/sharepoint-sharing-and-permissions/customize-permissions-for-a-sharepoint-list-or-library)
- **Liberações individuais.** O gestor usa **Gerenciar acesso** para conceder leitura a uma pessoa em um arquivo ou subpasta específicos. Ao revogar, confere se ainda existe acesso por grupo, pasta pai ou outro link. Quando um arquivo ganha permissão própria, o gestor precisa revisá-la se os acessos da pasta mudarem. [Compartilhamento e acesso efetivo](https://support.microsoft.com/pt-br/sharepoint/sharepoint-sharing-and-permissions/share-sharepoint-files-or-folders)
- **Power Apps.** Criar um aplicativo Canvas responsivo, em português, com duas vistas. **Pastas** exibe o conteúdo da pasta atual e permite entrar e voltar dentro do app. **Todos os itens** permite buscar pelo início do nome em toda a biblioteca, inclusive quando a pessoa recebeu só um arquivo avulso. A lista mostra nome, tipo e data de modificação. Ao abrir um arquivo, o SharePoint verifica o acesso pelo link direto.
- **Power Automate.** Usar um fluxo de consulta com o conector padrão do SharePoint, executado com **a conexão de quem está usando o app**. O fluxo consulta somente a biblioteca configurada, recebe a pasta ou o termo de busca e retorna os resultados em páginas de 50 itens. Assim, a busca passa pela biblioteca inteira, inclusive além da primeira página. O app diferencia pasta vazia, busca sem resultado e erro de acesso ou conexão. [Consultas paginadas no SharePoint](https://learn.microsoft.com/en-us/sharepoint/dev/sp-add-ins/working-with-lists-and-list-items-with-rest) · [Conexão fornecida pelo usuário](https://learn.microsoft.com/en-us/power-automate/create-team-flows)

## Piloto e critérios de aceite

Começar com documentos fictícios, um gestor e duas contas comuns de áreas diferentes. O teste principal é liberar **um único PDF da Área A** para alguém da Área B. Essa pessoa deve encontrá-lo em **Todos os itens**, abrir e baixar o PDF, e continuar sem acesso aos demais arquivos da Área A, inclusive por link direto. Após revogar a liberação, o PDF deve sumir ao atualizar o app e o link direto deve ser bloqueado.

Também vou testar a navegação em subpastas, a busca com acentos, um resultado além da primeira página e a consulta com volume próximo dos **1.000 itens** previstos. A biblioteca recebe os documentos reais e o app é compartilhado com a equipe após a validação do piloto.

## O que precisamos para construir

- **Ambiente Microsoft 365.** Identificar o ambiente do Power Platform aprovado pela TI e confirmar as licenças dos usuários para Power Apps, Power Automate e SharePoint. A primeira versão usa o conector padrão do SharePoint. A montagem requer uma conta autorizada a criar apps e fluxos no ambiente e um responsável com permissão para configurar o site, a biblioteca e os acessos. [Conector SharePoint](https://learn.microsoft.com/en-us/connectors/sharepoint/) · [Permissões no ambiente](https://learn.microsoft.com/power-platform/admin/environments-overview)
- **Matriz de acesso inicial.** Definir as primeiras pastas de área, o grupo de leitura de cada uma, os responsáveis pela central e as duas contas corporativas do piloto. Uma tabela com **Pasta · Grupo ou pessoa · Nível de acesso** basta para começar.
- **Entrega.** Aplicativo publicado, fluxo vinculado, biblioteca configurada e um guia curto para os gestores adicionarem documentos, concederem e revogarem acesso.
