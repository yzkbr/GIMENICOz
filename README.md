# GIMENICO'Z Barber Shop — Front-end demonstrativo

**GIM-UI-001 · Black & White Signature · Somente front-end**

Protótipo funcional para avaliação de UX/UI. Não utiliza backend, Supabase, Firebase, APIs privadas, gateway financeiro ou autenticação real. Os registros demonstrativos são mantidos exclusivamente no armazenamento do navegador (`localStorage`).

> **ATENÇÃO:** Ambiente de demonstração com clientes, funcionários, produtos, imagens e transações fictícios. Os preços e planos de referência são os informados no Documento Mestre V1.0, sujeitos à configuração/homologação. Nunca utilize esta aplicação como sistema de produção.

## Executar

Esta primeira versão foi criada sem bibliotecas e sem dependências: HTML, CSS e JavaScript.

1. Baixe o repositório ou clone com `git clone https://github.com/yzkbr/GIMENICOz.git`.
2. Abra o diretório em um terminal.
3. Execute `python -m http.server 8080` ou outro servidor HTTP estático.
4. Acesse `http://localhost:8080`.

Também é possível usar um servidor estático de desenvolvimento no VS Code.

## Módulos testáveis

- Site público responsivo, catálogo de serviços, planos, equipe, parceiros, contato e portfólio.
- Cliente: agendamento demonstrativo, histórico, favoritos, assinatura, cupons e pedidos.
- Loja: produtos fictícios, carrinho, cupom, checkout local com mensagem preparada (sem enviar).
- Colaborador: agenda, jornada/ponto, comissão e portfólio demonstrativos.
- Recepção: agenda, clientes, assinantes e pedidos, alteração de status e mensagens.
- Administrador: dashboard, serviços, preços, duração, planos, clientes, equipe, produtos, estoque, pedidos, despesas, parceiros, cupons, site e módulos.
- Laboratório de homologação: inventário das **68 telas previstas**; avaliação individual, notas, design system e exportação/importação de dados.

**Importante:** as 68 telas constam no inventário, mas **não são 68 módulos integralmente implementados**. Alguns caminhos apresentam conteúdo demonstrativo ou indicam explicitamente que a funcionalidade ainda está pendente.

## Acesso

Selecione `Entrar` no cabeçalho e escolha **Cliente, Assinante, Funcionário, Recepção ou Administrador**. Não existem senhas. Os controles de acesso são apenas simulações de interface.

Para explorar diretamente todos os componentes, utilize `#/demo`.

## Persistência e privacidade

- Chave: `gimenicoz_prototype_v1`.
- Os dados sobrevivem à atualização da página no **mesmo navegador/origem**.
- Exporte JSON em `#/demo/dados` antes de limpar o armazenamento.
- A importação substitui os dados após confirmação.
- Imagens ilustrativas de serviços e produtos são carregadas de URLs externas e podem não estar disponíveis offline.
- A marca original foi incluída em `logo.svg` como miniatura em preto e branco, baseada no arquivo fornecido pelo cliente.
- Não coloque dados de clientes reais, senhas, tokens ou chaves nesta aplicação.
- Sem envio real de WhatsApp, e-mail, PIX ou cobrança.

## Fluxos demonstrados

Agendar -> recepção e agenda do profissional; atualizar status -> histórico e comissões; assinar -> recepção aprova; comprar -> pedido na recepção/ERP -> estoque na conclusão; editar o site -> altera Home; alterar serviços/preços -> catálogo atualizado.

## Verificação

- JavaScript sem dependências; `node --check app.js`.
- Visualizações verificadas por simulação de DOM em múltiplas rotas.
- **Ainda não homologado em navegador real, nem testado integralmente em dispositivos.**
- Sem testes E2E automatizados nesta entrega.

## Padrão de desenvolvimento obrigatório

- **GitHub**: fonte oficial do código.
- **Quipu/Codex**: responsáveis por desenvolver, corrigir e testar.
- **Lovable**: exclusivamente para prévia/publicação do código proveniente do GitHub; **não pode criar, editar ou remover código**.
- O projeto Lovable precisa ser conectado manualmente ao repositório pelo mecanismo oficial de integração; o conector do Lovable atualmente disponibilizado cria projetos por um agente que também gera código, então ele não foi utilizado neste pacote.

## Próximas etapas

Homologar visualmente as principais telas, terminar telas pendentes, substituir fotografias demonstrativas por ativos oficiais, implementar a arquitetura de produção com Supabase e autenticação Google somente mediante autorização posterior.