# TRA Global

**Transportation & Logistics Management** — plataforma web para gestão de frotas, feita para atender várias transportadoras. Cada empresa cadastrada tem os próprios dados, isolados das demais.

Projeto escolar do Ensino Técnico de Informática (Projeto Tecnológico II).

## O que o sistema faz

- Cadastro de empresas, usuários, caminhões, motoristas e pneus
- Manutenção com anexos, viagens e abastecimento
- Alertas e notificações
- Relatórios com exportação

## Acesso de demonstração

- Nome da empresa: Tra Global
- Usuário: Marcus Pacheco
- E-mail: marcus@tra.com
- Senha: Tra12345

## Tecnologias

- **Front-end:** HTML, CSS e JavaScript
- **Back-end:** Node.js e Express
- **Banco de dados:** MySQL

## Como rodar (PowerShell)

Pré-requisitos: Node.js 20 ou superior e acesso a um banco MySQL já criado com o arquivo `database/schema.sql`.

1. Extraia o `tra-global-vFinal.zip` e entre na pasta:
```powershell
cd "C:\caminho\da\pasta\tra-global-vFinal"
```
2. Crie o arquivo de configuração a partir do modelo `.env.example` e preencha os dados do banco:
```powershell
Copy-Item .env.example .env
notepad .env
```
3. Instale as dependências e inicie:
```powershell
npm install
npm start
```
4. Abra `http://localhost:3000` no navegador.

## Dados para a demonstração

A pasta [`apresentacao-dados`](apresentacao-dados) tem dados prontos para copiar e colar: caminhões, pneus, inspeções, testes de erro e o roteiro da demonstração.
