# Hospital Flow

**Acompanhamento em tempo real do paciente cirúrgico, da Recepção à saída do leito.**

O Hospital Flow mostra onde está cada paciente, há quanto tempo ele está em cada setor e quem registrou cada passagem. O sistema roda num computador do próprio hospital, na rede interna, e os dados dos pacientes não saem de lá.

> 🔒 O código-fonte é privado, porque o Hospital Flow é um produto comercial. Este repositório apresenta o projeto. Para uma demonstração ao vivo ou para conversar sobre o código, entre em contato (veja o fim da página).

<!-- Coloque aqui um print do painel principal: ![Painel](docs/painel.png) -->

---

## O problema

No centro cirúrgico, perde-se tempo em ligações para saber onde está o paciente, em atrasos que ninguém percebe a tempo e em leitos ocupados depois da alta clínica. A hora de sala cirúrgica é um dos custos mais altos do hospital. Recuperar 15 minutos por dia em uma única sala já representa milhares de reais por mês.

Criei o Hospital Flow a partir de quase 20 anos de experiência como técnico de enfermagem: é a ferramenta que eu gostaria de ter tido no plantão.

## O que o sistema faz

| Recurso | O que resolve |
|---|---|
| **Painel com o trilho do fluxo** | Mostra quem está em cada setor e há quanto tempo |
| **Os 5 números do dia** | Pacientes em atendimento, acima da referência, 1ª cirurgia no horário, giro de sala e taxa de suspensão |
| **Alertas por tempo de referência** | O paciente fica amarelo perto do limite do setor e vermelho quando passa |
| **Vagas por setor** | Mostra a ocupação ("4 de 4") e avisa quem tenta transferir para um setor lotado |
| **Agenda cirúrgica importada** | O mapa cirúrgico entra por planilha (Excel ou CSV); na chegada, a recepção só clica em "Chegou" |
| **Tela da Recepção** | Recebe o paciente e informa a família sobre onde ele está, sem acesso ao painel completo |
| **Motivos de atraso e suspensões** | A equipe escolhe o motivo numa lista curta; as análises mostram o ranking das causas |
| **Modo TV** | Tela cheia para o corredor, atualizada a cada 30 segundos, sem o nome do paciente |
| **Análises** | Tempo médio por setor e por procedimento, gargalos e chegadas por hora; exportação para Excel e PDF |
| **Relatório do piloto** | Compara os primeiros e os últimos 30 dias de uso, com estimativa do valor do tempo de sala recuperado |
| **Fluxo configurável** | Serve para centro cirúrgico, endoscopia, hemodinâmica ou day clinic |
| **Apoio à acreditação** | Organiza as evidências do fluxo cirúrgico para ONA e Qmentum: indicadores, rastreabilidade e ciclo de melhoria |

## Telas

<!-- Substitua pelos seus prints. Sugestão: crie a pasta docs/ no repositório e envie as imagens para ela. -->

| Painel principal | Modo TV |
|---|---|
| ![Painel](docs/painel.png) | ![Modo TV](docs/modo-tv.png) |

| Tela da Recepção | Análises |
|---|---|
| ![Recepção](docs/recepcao.png) | ![Análises](docs/analises.png) |

## Segurança e LGPD

O sistema lida com dados de saúde, então a segurança veio desde o começo do projeto. Uma auditoria interna revisou o código com base na LGPD, no OWASP Top 10 e na lista de verificação de implantação do Django. O sistema passa em **24 de 26 itens**.

- **Mínimo de dados:** não guarda nome, CPF nem data de nascimento do paciente, só o código do atendimento.
- **Oito papéis pela hierarquia do hospital** (Diretor, Coordenador, Gestor, Supervisor, Enfermeiro, Técnico de Enfermagem, Recepção e Tela da TV), com permissões conferidas no servidor a cada requisição.
- **Trilha de auditoria:** cada passagem, correção (com motivo obrigatório) e consulta ao histórico fica registrada com autor e horário. Ninguém edita nem apaga esses registros.
- **Proteção de acesso:** senha forte, bloqueio após tentativas erradas, sessão única por conta e expiração por inatividade.
- **Rede e servidor:** HTTPS na rede interna, política de conteúdo (CSP) e firewall restrito à rede do hospital.
- **Backup:** cópia diária criptografada (AES-256), aviso se o backup parar e restauração guiada.

## Tecnologias

- **Back-end:** Python, Django 5.2 (versão de suporte longo), Django REST Framework
- **Banco de dados:** PostgreSQL
- **Servidor:** waitress, instalado em Windows na rede interna do hospital
- **Front-end:** web responsiva, funciona no computador e no navegador do celular, com atalho na tela inicial
- **Qualidade:** 243 testes automáticos

## Sobre mim

Sou **Roberto Fagundes**, técnico de enfermagem desde 2008, com vivência em emergência, UTI e internação. Desenvolvo sistemas para resolver problemas que vivi no dia a dia do hospital. Em 2027 começo a graduação em Análise e Desenvolvimento de Sistemas.

Também desenvolvi um app de monitoramento remoto de sintomas para pacientes oncológicos e aplicativos de controle de medicação.

## Contato

- **LinkedIn:** (https://www.linkedin.com/in/roberto-fagundesoficial/)
- **E-mail:** eu.robertolopes@gmail.com

Demonstração ao vivo sob agendamento.
