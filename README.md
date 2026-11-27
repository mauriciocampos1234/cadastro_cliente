# Cadastro de Clientes 

## Visão geral

Repositório didático de Java que reúne diferentes etapas e exemplos de cadastro de clientes. O foco está na modelagem de domínio, no contrato DAO e na separação entre interface e acesso aos dados. Não é uma aplicação única com persistência corporativa ou serviço de backend.

## Arquitetura e fluxos

A implementação principal está em `mod14/CadastroCliente`. `App` conduz a interação por caixas de diálogo Swing (`JOptionPane`), transforma os dados informados em um objeto `Cliente` e delega operações a `IClienteDAO`. `ClienteMapDAO` implementa esse contrato usando um `HashMap<Long, Cliente>`, com CPF como chave.

```text
JOptionPane / App
        │
        ├── Cliente (domínio: identificação e endereço)
        └── IClienteDAO
                └── ClienteMapDAO ── HashMap em memória
O fluxo efetivamente conectado à interface permite cadastrar e consultar. O contrato DAO também define alteração, exclusão e listagem, embora essas ações não estejam integradas ao menu principal. Os dados permanecem apenas na memória durante a execução: não há banco, arquivo de dados, API ou integração externa.

O domínio contém nome, CPF, telefone, endereço, número, cidade e estado. CPF e telefone são convertidos para Long, e o número do endereço para Integer; isso simplifica o exercício, mas não representa adequadamente identificadores e contatos em um sistema real.

Tecnologias e padrões
Java e Swing para interação desktop.
JOptionPane para diálogos do fluxo principal.
Coleções Java (HashMap, Map, Collection) como armazenamento em memória.
DAO (IClienteDAO) para abstrair operações e permitir implementações alternativas.
Projetos e formulários NetBeans/Ant nos exemplos auxiliares.
Organização do repositório
mod14/CadastroCliente/src/br/com/rpires: aplicação principal, domínio Cliente e DAO baseado em mapa.
mod14/ExemplosMod14Professor/src: implementação de referência e alternativas de DAO com Map e Set.
mod14/ExemplosNetBeans/CadastroClienteSwing: exemplo de interface Swing e telas/formulários do NetBeans.
mod14/ExemplosNetBeans/JavaApplication1: outro projeto de demonstração de interface, domínio e DAO.
Os diretórios de exemplos são materiais paralelos de aprendizagem; não formam módulos integrados à aplicação principal.

Escopo técnico
O valor arquitetural está na demonstração de encapsulamento do acesso a dados e na comparação de estruturas em memória. Não há camada de serviço, autenticação, validação robusta, persistência durável, testes automatizados ou fronteira de API. A entrada principal é interpretada diretamente e pressupõe campos válidos no formato esperado; uma evolução para uso empresarial exigiria validação, persistência e políticas explícitas para documentos e dados pessoais.
