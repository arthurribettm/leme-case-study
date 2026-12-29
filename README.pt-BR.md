[English](README.md) · [Português](README.pt-BR.md)

# Leme

Um aplicativo de gestão para clínicas de fisioterapia, pilates e estética, feito para o celular no bolso de quem toca a clínica. Eu desenho, construo e testo o produto sozinho, e ele já está em uso pelos primeiros clientes pagantes.

![Prontuário de fisioterapia no computador, com mapa corporal e evolução por exercício](docs/img/fisio-record-desktop.png)

| Tela inicial de fisioterapia | Agenda de estética | Ficha de cliente de estética |
|---|---|---|
| ![Tela inicial de fisioterapia no celular](docs/img/fisio-home-mobile.png) | ![Agenda de estética no celular](docs/img/estetica-schedule-mobile.png) | ![Ficha de cliente de estética no celular](docs/img/estetica-record-mobile.png) |

As clínicas e os pacientes mostrados são fictícios. A interface está em português.

## O problema

Clínicas pequenas costumam rodar em cadernos de papel, mensagens de chat e planilhas. Quem é dono também atende e resolve a agenda no celular entre dois atendimentos.

## O que faz

- Agenda e presenças do dia em uma única tela
- Prontuários feitos para cada especialidade
- Pagamentos visíveis apenas para quem deve vê-los
- Confirmação de consulta em um toque, sem login do paciente

## Como eu testo

Dados de pacientes deixam pouca margem para erro, então testar faz parte de construir:

- **Uma clínica nunca vê outra.** Testes de banco tentam cruzar essa linha, e eu quebro as regras de propósito para conferir se os testes percebem.
- **Cada perfil vê só a sua parte.** Scripts entram como diferentes membros da equipe e procuram dados que não deveriam conseguir acessar.
- **Celular primeiro.** O Playwright roda os fluxos principais de telas de 360 px até desktop, incluindo uma conexão que cai no meio do caminho.

## Stack

React, TypeScript, Supabase e Playwright.

O código-fonte é privado, porque é um produto em uso real que guarda registros de saúde. Fico à disposição para conversar sobre como foi construído.

## Licença

O texto e as capturas de tela estão licenciados sob [CC BY 4.0](LICENSE).
