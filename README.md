# Distribuidor de Agenda por RA — DF

Aplicação web de arquivo único que lê a agenda diária colada em texto, separa os
compromissos por Região Administrativa do Distrito Federal e monta a mensagem de
convocação de cada coordenador para envio pelo WhatsApp.

Não tem servidor, build nem dependências: basta abrir o `index.html` no navegador.
Contatos, agenda da sessão e preferências ficam no `localStorage` do próprio
navegador — nada é enviado para fora.

## Como usar

1. **Agenda** — cole o texto da agenda do dia e clique em *Separar por RA*.
   Cada compromisso vira um card com data/horário, endereço, mapa e os demais
   dados, todos editáveis antes do envio.
2. **Coordenadores** — cadastre nome, telefone e a RA de cada responsável.
   Há ainda dois perfis especiais: *Agenda completa* (recebe o dia inteiro) e
   *Apoiador* (recebe só os compromissos que você escolher para ele).
3. **Enviar** — confira a pré-visualização e dispare pelo WhatsApp, um a um ou
   em sequência. Quem já recebeu sai da lista ativa.
4. **Relatório** — histórico das convocações do dia.

## Formatos de agenda reconhecidos

- **Agenda oficial (PDF)** — compromissos abertos por horário e título em caixa
  alta, com os campos separados por `•`. O texto colado do PDF vem quebrado em
  dezenas de linhas soltas; o parser o reconstitui antes de dividir.
  São lidos: quem convida, contato, local, endereço, link(s) de localização,
  duração, melhor horário para a chegada, público estimado, programação,
  autoridades confirmadas, representante, observação e tema/pauta, além da
  camada da agenda (principal, paralela, de conhecimento ou fechada).
- **Lista simples** — um compromisso por linha (`09:00 - Reunião no Gama`).
- **Exportação semanal** — intervalos como `08:00-10:00 | EVENTO`, em que a
  primeira hora vira o horário e o intervalo vira a duração.

## A mensagem

Cada compromisso é aberto pelo horário em negrito e a lista sai ordenada pela
hora do dia. Quando um evento não traz horário, a mensagem diz
*"⏰ Horário a confirmar"* em vez de omitir a informação.

```
*1) 08h30 — CAMINHADA DIGA NÃO À VIOLÊNCIA CONTRA A MULHER*
   ⏳ Duração: 07h30 às 12h00
   🏢 Local: Concentração na Quadra 101, no estacionamento da Caixa Econômica
   📍 Endereço: Quadra 101 - RECANTO DAS EMAS
   🗺️ Mapa: https://maps.app.goo.gl/...
   ☎️ Contato: ...
```

O painel **O que incluir em cada compromisso** (aba *Enviar*) liga e desliga
cada linha; *Só o essencial* deixa a mensagem enxuta. O horário e o nome do
compromisso vão sempre. O modelo de texto também é editável, com os campos
`{nome}`, `{ra}`, `{autoridade}`, `{data}`, `{total}` e `{eventos}`.

## Estrutura

Arquivo único: `index.html` (HTML, CSS e JavaScript embutidos, sem CDN).
As 35 RAs do DF e seus apelidos ficam na constante `RAS`, usada para detectar a
região a partir do endereço de cada compromisso.
