# Desafio SENAI — API e Infraestrutura AWS

Projeto acadêmico que reúne uma aplicação web em Flask e arquivos de infraestrutura como código para apoiar a configuração e a implantação de recursos na AWS.

## Componentes do projeto

- **Flask:** aplicação web/API em Python.
- **Swagger:** documentação interativa da API.
- **Terraform:** definição de recursos de infraestrutura na AWS.
- **Docker:** empacotamento da aplicação.
- **GitHub Actions:** automações relacionadas ao fluxo do projeto.

## Estrutura principal

```text
.
├── app/
│   ├── app.py
│   └── requirements.txt
├── AWS-EC2.tf
├── Dockerfile
└── workflows/
```

## Documentação da API

A aplicação disponibiliza rotas relacionadas à documentação Swagger, incluindo o endpoint `/swagger.json` e a interface configurada em `/api/aws`.

## Infraestrutura e segurança

A configuração de nuvem deve ser revisada antes de qualquer implantação. Em especial:

- Restrinja o acesso SSH às redes e aos endereços IP necessários.
- Evite regras de entrada abertas para toda a internet quando não forem indispensáveis.
- Não armazene chaves, senhas ou credenciais AWS no repositório.
- Utilize variáveis e secrets protegidos para dados de implantação.
- Revise permissões, CORS e comandos executados pela aplicação antes de disponibilizá-la publicamente.

## Objetivo

Praticar integração entre desenvolvimento de APIs, containers, infraestrutura como código e automação de implantação em nuvem.
