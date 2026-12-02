# Sistema Fluxograma — SEMAC / Fiscalização de Posturas

Sistema web que acompanha o processo administrativo de fiscalização de posturas e de meio
ambiente, da vistoria até o encerramento. O processo começa na Notificação Preliminar (ou no
Auto de Fiscalização, em meio ambiente), pode virar
Auto de Infração, passar pelo Jurídico e pelo Secretário e terminar em certidão,
pagamento ou arquivamento. Cada passo é uma **etapa** numerada, com um responsável
(cargo), uma tela própria e regras de avanço.

Este documento substitui a antiga pasta `etapas/` (um `.md` por etapa + `Vencimentos.docx`).
Ele descreve **o que o código faz hoje**. Onde a especificação antiga dizia outra coisa,
a diferença está anotada em [Divergências e pendências](#12-divergências-e-pendências).

## Fluxo oficial

![Fluxograma oficial do sistema](Fluxograma.png)

[`Fluxograma.png`](Fluxograma.png) é a exportação do canvas do Obsidian e é **o fluxo
oficial**. Se este documento ou o código discordarem da imagem, vale a imagem, e o código
deve ser corrigido. As diferenças conhecidas estão na [seção 12](#12-divergências-e-pendências).

---

## Sumário

1. [Como rodar](#1-como-rodar)
2. [Estrutura do projeto](#2-estrutura-do-projeto)
3. [Conceitos](#3-conceitos)
4. [Cargos e permissões](#4-cargos-e-permissões)
5. [Prazos](#5-prazos)
6. [Mapa do fluxo](#6-mapa-do-fluxo)
7. [Etapas, uma a uma](#7-etapas-uma-a-uma)
8. [Documentos gerados](#8-documentos-gerados)
9. [Telas do painel](#9-telas-do-painel)
10. [Banco de dados](#10-banco-de-dados)
11. [IA da defesa (Etapa 19)](#11-ia-da-defesa-etapa-19)
12. [Divergências e pendências](#12-divergências-e-pendências)
- [Anexo A — Catálogo de infrações](#anexo-a--catálogo-de-infrações)
- [Anexo B — Textos-padrão](#anexo-b--textos-padrão)
- [Anexo C — Pesquisa: argumentos comuns nas defesas](#anexo-c--pesquisa-argumentos-comuns-nas-defesas)

---

## 1. Como rodar

O sistema é um site estático (HTML + JavaScript puro). Não há build. O backend é o
**Supabase** (Postgres + autenticação) e os anexos ficam no **Cloudinary**.

```bash
cd "Área de Trabalho/Fluxograma"
python3 -m http.server 8000
# abrir http://localhost:8000  (index.html = login por CPF e senha)
```

| Página | Para que serve |
|---|---|
| `index.html` | Login (CPF + senha). Script: `assets/js/login.js` |
| `painel.html` | Painel: lista de processos, nova solicitação, ofícios, instruções, apuração e configurações |
| `etapa.html?processo=<id>[&notificacao=<id>]` | Tela do processo na etapa atual. Com `notificacao`, abre a notificação ou o Auto específico |

Configuração:
- **Supabase:** `assets/js/supabase-config.js`. A chave também aparece repetida em `assets/js/login.js`.
- **Cloudinary:** `assets/js/cloudinary-config.js` (cloud `dsctsogdy`, preset sem assinatura `semac_unsigned`).

Bibliotecas por CDN: supabase-js, pdf-lib, pdf.js, html2canvas, jszip e Chart.js.

---

## 2. Estrutura do projeto

```
index.html, painel.html, etapa.html
Fluxograma.png             fluxo oficial (exportado do canvas do Obsidian)
assets/
  css/style.css, painel.css
  img/                     brasão, logo, ícones
  js/
    login.js               login
    supabase-config.js     cliente Supabase
    cloudinary-config.js   upload de anexos e formatos de imagem aceitos
    solicitacoes.js        painel: lista, filtros, CSV, situação, cores por cargo
    nova-solicitacao.js    Etapa 1: assistente "Novo Processo" (5 passos)
    meio-ambiente.js       Fiscal de Meio Ambiente: infrações, Auto de Fiscalização, fiscal contribuidor
    instrucoes.js          aba Instruções do painel: índice por etapa e checklists
    etapa.js               página de etapa: todas as etapas "clássicas", PDFs, AR, prazos
    etapa19_parecer.js     Etapas 19, 21 e 22 (Jurídico e diligências)
    etapa24_despacho.js    Etapa 24 (Secretário) + PDF unificado do processo
    etapa25_fazenda.js     Etapas 25 (Gerente cumpre o despacho) e 31 (pagamento)
    ia_defesa.js           resumo da defesa com IA local (WebLLM)
    chat_juridico.js       chat com o Gerente de Interface Jurídica
    oficio-modelo.js       papel timbrado do Ofício SEMAC – GFP
    ar-nova-tentativa.js   AR esperando a nova tentativa de entrega (prazo parado; 30 dias → Etapa 30)
    painel-layout.js       Painel: menu lateral recolhível (☰) e rolagem lateral das tabelas
    prazos.js              contagem de prazos (corridos/úteis) com fins de semana, feriados e pontos facultativos
    oficio-avulso.js       ofícios avulsos (aba Ofícios do painel)
    brasao-base64.js       brasão embutido para os PDFs
banco_de_dados.sql         esquema do banco (Supabase)
```

---

## 3. Conceitos

**Processo.** Uma solicitação (tabela `processos`), com contribuinte, imóvel, dados do
fiscal e as infrações marcadas. Tem um número de protocolo único.

**Notificação.** Cada infração marcada na Etapa 1 gera **uma notificação própria**
(tabela `notificacoes`), com número, descrição e prazo próprios. A partir da Etapa 2,
**cada notificação segue o seu caminho**: num mesmo processo uma pode estar atendida,
outra em defesa e outra já virando Auto de Infração.

**Auto de Infração.** Quando a notificação não é cumprida (vencida, dilação indeferida já vencida ou defesa indeferida → Etapa 14), ela vira Auto:
o `status` passa a `auto_infracao` e o número do Auto também é gravado em `autos_infracao`.

**Painéis de etapa.** O processo "mora" num painel enquanto as notificações andam:
- **Etapa 2** é o painel do processo com Notificação Preliminar. O processo fica nela e
  cada notificação mostra em que etapa está.
- **Etapa 18** é o painel dos Autos de Infração. Cada Auto avança pelo seu card, e as
  Etapas 19, 21, 22, 24, 25 e 31 são **por Auto**: o processo continua no painel da 18.

**Dois fluxos de entrada.**
- **Fluxo da Notificação Preliminar (NP):** Etapa 1 → 16 (chamada de **Etapa 1.2** nesse
  fluxo) → 2 → …
- **Fluxo do Decreto:** quando a infração já foi notificada por decreto (ex.: Decreto
  17.326/2026, notificação geral), o processo é criado **direto na Etapa 14** (Auto de Infração).

**Etapas compartilhadas (16, 17 e 30).** O ciclo do AR serve aos dois fluxos. O número
da etapa não basta para saber se o documento é NP ou Auto. Quem decide é o histórico:
se o processo **passou pela Etapa 14**, é o ciclo do Auto (`processoVeioDaEtapa14`).

Cada ciclo guarda **o próprio AR, Edital e Etapa 30**. A Notificação Preliminar tem um AR
para o processo inteiro, em `processos.dados.campos.etapa16/17/30`. Cada Auto de uma
notificação tem o seu, em `processos.dados.campos.ciclos_ar_auto[<id da notificação>]`,
e os anexos do AR do Auto ficam em `documentos` com o `notificacao_id` dele. Use
`camposCicloAR()` nas Etapas 16/17/30 e `camposARParaLeitura()` no resto; nunca
`proc.campos.etapa16` direto.

**Situação** (`notificacoes.situacao` / `processos.status`): `notificacao_preliminar`,
`auto_fiscalizacao`, `auto_infracao`, `arquivado`, `encerrado` ou `cancelado`. Mantida pelo
banco e mostrada como etiqueta no painel.

**Histórico.** Toda mudança de etapa grava uma linha em `historico_etapas` (de, para,
condição, usuário, notificação) e uma entrada em `notificacoes.dados.historico`. É esse
histórico que vira o "Relatório de Etapas" nas Etapas 29 e 33.

**Voltar etapa.** O botão Voltar usa o histórico para achar a etapa de origem, ignorando
voltas anteriores. Ao voltar, os números reservados na etapa (relatório, certidão etc.)
são liberados. Não há Voltar na Etapa 14 de processo por decreto.

**Cancelar.** Disponível para quem pode editar a etapa, **exceto o Fiscal de Postura**.

---

## 4. Cargos e permissões

Quem pode **editar e avançar** cada etapa (`ETAPAS_POR_CARGO` em `assets/js/etapa.js`):

| Cargo | Etapas |
|---|---|
| Dev | todas |
| Fiscal de Postura | 1, 2, 3, 4, 5, 10, 13, 14, 21, 26, 29, 31 |
| Administrativo de Posturas | 15, 16, 17, 18 (a 18 não entra no filtro "Com você") |
| Gerente (de Posturas) e Diretor(a) de Meio Ambiente | 15, 16, 17, 18, 20, 22, 25, 28, 29, 30 (inclui as do Administrativo; a 16 não entra no filtro "Com você") |
| Jurídico | 18, 19 |
| Gerente de Interface Jurídica | 19 |
| Secretário | 24 |
| Fazenda | — (a Etapa 26 virou Análise de Desconto; o perfil ficou sem etapas) |

Regras extras:
- **Fiscal que não criou o processo** só vê o documento oficial (modo leitura).
- **Etapa 16**: o Administrativo de Posturas e o Gerente (ou Diretor(a) de Meio Ambiente) editam. O Fiscal do processo e os demais cargos veem a tela inteira (dados do AR, tentativas e anexos, com Visualizar), mas sem escrever, anexar, remover ou salvar. A mudança automática para a Etapa 30 (15 dias sem retorno) só roda quando quem edita abre a etapa.
- Fora das etapas do seu cargo, o usuário vê o processo em **modo visualização**, sem editar.
- **Gerente pode voltar etapa** também nas etapas do Fiscal e do Administrativo (`podeVoltarEtapaAtual`), mesmo sem poder editá-las; a regra do Auto por decreto na Etapa 14 (sem etapa anterior) continua.
- **Dev ao anexar documento assinado** (NP/AF, Relatório Fiscal, Réplica, Certidão, Auto):
  o seletor aceita qualquer formato e, se a conferência acusar outro documento ou outro número,
  aparece "[Dev] Anexar mesmo assim?" em vez do bloqueio (`usuarioEhDev`,
  `validarDocumentoAnexado`). Depois de anexar a **Réplica** ou a **Certidão**, o Dev pode
  não usar a numeração reservada: o número sai da notificação e dos documentos, volta para a
  fila (`devolver_numero`) e `dados.numeracao_dispensada` impede reservar outro
  (`oferecerNaoGastarNumeracaoDev`). O número do **Auto de Infração** não entra nisso: ele é
  obrigatório no registro do Auto (`autos_infracao.numero`).
- **Dev ao avançar sem anexo:** onde o avanço exige um anexo (NP e Relatório Fiscal assinados
  na Etapa 1, AR, Edital, Réplica, Certidão, Relatório Fiscal e Auto assinados na 14, multa na
  15, defesa marcada sem a defesa registrada, resposta ao jurídico, Despacho, nova multa da
  Fazenda), o Dev recebe o aviso com a pergunta "avançar mesmo assim, sem o anexo?" e pode
  seguir (`bloquearSemAnexo`). Os outros cargos continuam bloqueados.
- O cargo é normalizado pelo texto: "interface" ou "gerente + jurídic" = Gerente de Interface Jurídica; "admin" = Administrativo; "diretor + meio ambiente" = Gerente (mesmas opções do Gerente de Posturas: etapas, ofícios, destaque de multa, chat como Gerência); e assim por diante.
- No painel, as linhas são coloridas pelo cargo responsável pela etapa atual (Gerente, Jurídico, Administrativo, Secretário).

> O painel (`assets/js/solicitacoes.js`) tem uma cópia própria dessa tabela, usada para
> filtrar e colorir, que **não é idêntica** à de `etapa.js` (ver seção 12).

### Fiscal de Meio Ambiente

Cargo `Fiscal de Meio Ambiente` (em `profiles.cargo`). Como contém "fiscal", tem as
mesmas etapas e permissões do Fiscal de Postura. O que muda está em
`assets/js/meio-ambiente.js`:

- **Infrações:** no Novo Processo aparecem os dispositivos ambientais (códigos `MA-01`
  a `MA-28`, sem `MA-13` e `MA-14`, em `INFRACOES_MEIO_AMBIENTE`), no lugar dos de Posturas.
  Precisam estar no `infracoes_catalogo`. Não há
  Decreto de notificação. No fim da lista vem o grupo **Posturas**, com as infrações de
  Posturas: marcando uma delas, o processo é de Posturas (sem `setor = 'meio_ambiente'`,
  Notificação Preliminar, prazos, textos e multas de Posturas; os fiscais contribuidores
  continuam valendo no Relatório Fiscal).
  Posturas e Meio Ambiente não vão no mesmo processo. No filtro Responsável → "Minha
  responsabilidade", o processo de Posturas aberto pelo próprio Fiscal de Meio Ambiente
  continua aparecendo para ele.
- **Auto de Fiscalização:** é o nome do documento da Etapa 1 (no lugar da Notificação
  Preliminar), com o mesmo cabeçalho. Para cada infração o fiscal escolhe o prazo das
  providências (de imediato ou X dias úteis/corridos) e pode alterar a multa. As
  providências são fixas. No `MA-12` (efluentes) o fiscal escolhe o tipo — líquidos,
  gasosos ou resíduos sólidos — e descrição, dispositivo e providência vêm dele.
- **Dev:** escolhe no passo 3 do Novo Processo se o processo é de Posturas ou de Meio Ambiente.
- **Auto de Infração:** segue o "Modelo completo A iNFRAÇÃO" e os textos do "Textos Ai"
  (`montarCorpoAutoInfracaoMA`; textos em `ai` de cada infração). Com Auto de Fiscalização
  antes: "Na data X foi verificado: o não cumprimento das providências solicitadas no Auto
  de Fiscalização nº …"; sem: "Foi verificado na data X, o seguinte fato constitutivo da
  infração: …". A data é informada na Etapa 14 (`notificacoes.dados.data_verificacao_ai`).
- **Testemunhas:** nas Etapas 1 (Auto de Fiscalização) e 14 (Auto de Infração), "Houve
  testemunhas?". Com Sim, são duas, cada uma com nome e CPF, preenchidas a partir de outro
  Fiscal de Meio Ambiente ou à mão. Assinam logo abaixo do fiscal, lado a lado. Ficam em
  `notificacoes.dados.testemunhas_af` / `testemunhas_ai` (`{ houve, lista: [{ fiscal_id, nome, cpf }] }`).
- **Direto para o Auto de Infração:** `MA-29` a `MA-59` (`semAF`) não têm Auto de
  Fiscalização: o processo nasce na Etapa 14, como o de decreto. Não podem ser marcadas
  junto com as que têm AF. As queimadas com REDS (`MA-29` e `MA-30`) pedem o nº do REDS
  (`config_af.reds`), aceitam o anexo do REDS (documento tipo `REDS`, opcional) e perguntam
  "Fazer o Relatório Fiscal?". **Não** só pode ser escolhido com o REDS anexado. Com **Não**, o passo 5 sai do assistente, o processo não
  reserva número de relatório e fica com `dados.relatorio_fiscal.dispensado = true`: o botão
  do relatório some da etapa. O `MA-56` pede a alínea (I ou II).
- **Protocolo da defesa:** não é mais pedido no Novo processo. O fiscal digita o nº do
  protocolo na **Etapa 1**, antes de gerar o Auto de Fiscalização, ou na **Etapa 14** quando o
  processo vai direto para o Auto de Infração. Sem ele não imprime o AF/AI nem avança a etapa.
  Fica em `dados.protocolo_defesa` (um para o processo) e sai em "protocolada via protocolo
  municipal n° …" no Auto de Fiscalização e no Auto de Infração. Processos antigos continuam
  com o número por infração (`config_af.protocolo`). Equivale ao protocolo de defesa de Posturas
  (Etapas 2 e 18): acompanha o processo como **"Protocolo Nº …"** no cabeçalho da etapa, ao lado do
  número do processo, e nos textos que usam o protocolo (`obterProtocoloDoProcesso`; o da Etapa 18,
  se houver, tem prioridade). O protocolo da Etapa 2 de Posturas (`protocolo_np`) também aparece
  ali quando não há o da 18; na tela do processo, junta os das NPs dele.
- **Nome nas telas:** em processo de Meio Ambiente, tudo que a tela chama de "Notificação
  Preliminar" (nomes de etapa, avisos, botões, alerts, situação no painel) aparece como
  "Auto de Fiscalização", com a concordância ajustada (`ativarTermosAutoFiscalizacaoNaPagina`
  na página da etapa; `aplicarTermosAutoFiscalizacao` por linha no painel). É só o texto
  exibido: `documentos.tipo`, `notificacoes.situacao` e o histórico continuam com os
  nomes de sempre. Campos de digitação (`textarea`, `contenteditable`) não são alterados.
  A palavra "notificação" sozinha também vira "Auto de Fiscalização" (é o documento de
  cada infração), menos no chat, na central de notificações (sino) e em "Decreto de
  notificação" / "Edital de notificação".
  Defesa em **20 dias corridos** (Auto de Fiscalização e Auto de Infração) e instruções de protocolo próprias. Configuração em
  `dados.infracoes.config_af`; multas em `dados.campos.multas_customizadas`.
- **Fiscais contribuidores:** opcional, um ou mais Fiscais de Meio Ambiente que assinam
  **só o Relatório Fiscal** (assinaturas de 2 em 2 por linha). Ficam em
  `processos.dados.fiscais_contribuidores` (lista de `id`, `nome`, `cpf`, `matricula`, `cargo`)
  para o SEMAC pontuar todos; `dados.fiscal_contribuidor` guarda o primeiro, por
  compatibilidade. O processo continua sendo de quem criou. Vale também quando o Fiscal de
  Meio Ambiente marca uma infração de Posturas.
- **Situação:** enquanto não vira Auto de Infração, a situação de processo e notificação
  de Meio Ambiente é `auto_fiscalizacao` (não `notificacao_preliminar`), calculada pelo
  banco (função `processo_eh_meio_ambiente`).
  O filtro Situação do painel tem a opção "Auto de Fiscalização".
- O processo é marcado com `dados.setor = 'meio_ambiente'` (`processoEhMeioAmbiente`).
  O Auto de Infração desses processos usa o dispositivo ambiental, cita o Auto de
  Fiscalização e assina como Fiscal de Meio Ambiente.

---

## 5. Prazos

### 5.1 Prazo da Notificação Preliminar (por infração)

Antiga `etapas/Vencimentos.docx`, hoje em `obterPrazoNotificacao` (`etapa.js`):

| Infração | Código | Prazo |
|---|---|---|
| Falta de limpeza e conservação de imóvel não edificado | 120000232 | 15 dias |
| Inexistência de cercamento | 120000211 | 60 dias |
| Inexistência de passeio | 120000226 | 60 dias |
| Reincidência na inexistência de cercamento (e/ou passeio) | 120000228 | 30 dias, improrrogáveis (sem dilação) |
| Reincidência na inexistência de passeio | 120000227 | 30 dias, improrrogáveis (sem dilação) |
| Reconstrução e/ou reparo de muro | 120000229 | 15 dias |
| Reconstrução e/ou reparo de passeio | 120000240 | 15 dias |
| Má conservação de passeio (art. 66 da Lei 6.907/2008; multa de 15 UPFMD) | 120000241 | 8 dias |
| Limpeza de quintal | 120000233 | 8 dias |
| Obstáculos em calçadas | 120000237 | 8 dias |
| Água servida | 120000239 | 8 dias |
| Renovação de alvará ou estabelecimento sem alvará | 120000236 | 8 dias |
| Reparos por concessionárias | 120000234 | 10 dias (do fim da obra) |
| Piso tátil | 120000230 | 8 dias |
| Incompatibilidade do uso e ocupação do solo (empresa, só com o comprovante de CNPJ; antes ALVARA-PJ) | 120000242 | imediato (0) |

Todos em **dias corridos** (até 2026-11 o de 10 dias contava em úteis). Fontes: reincidência, Lei 7.174/2010, art. 2º, I e Decreto 17.326/2026; concessionárias, Lei 7.174/2010, § 3º; as de 8 dias, regra geral da NP do Código de Posturas (Lei 6.907/2008, art. 218). Sem correspondência, o padrão é 15 dias. **Depois de Edital (Etapa 17), o prazo da NP passa a ser 20 dias.**

### 5.2 Prazo de defesa do Auto de Infração

`obterPrazoDefesaAutoInfracao`: **10 dias úteis** para quintal, obstáculos em calçadas,
água servida, renovação de alvará ou estabelecimento sem alvará, reparos por concessionárias e piso tátil;
**20 dias** para as demais.

### 5.2.1 Como o vencimento é contado (`prazos.js`)

- **Dias corridos** (ex.: NP de 8 dias): início + 1 dia; caindo em dia sem expediente, avança
  até o próximo dia útil (Dia 1); soma prazo − 1 dias corridos; caindo o último dia em dia sem
  expediente, avança até o próximo dia útil.
- **Dias úteis** (ex.: defesa de 10 dias úteis): a partir do dia seguinte ao início, conta só os
  dias com expediente até completar o prazo.
- **Prazo 0** (de imediato): vence no próprio dia.
- **Dia sem expediente:** sábado, domingo, feriados nacionais (fixos, Sexta-feira Santa),
  Corpus Christi, feriados municipais de Divinópolis (01/06 e 08/12, Lei 744/1967) e os pontos
  facultativos do decreto anual (`PONTOS_FACULTATIVOS_DIVINOPOLIS`; 2026: Decreto 17.080/2025).
  **Todo ano é preciso cadastrar os pontos facultativos do novo decreto.**
- Vale para o vencimento da NP/AF, a dilação, a defesa do Auto (20 dias corridos), a data de
  defesa da Certidão, o prazo do decreto e a nova multa da Etapa 25/31. Vencimentos já gravados
  não são recalculados.

### 5.3 Quando o prazo começa (`obterInicioPrazoAR`)

Em ordem de prioridade, gravando `prazo_origem`:
1. **Data de recebimento pelo proprietário** (AR efetivado) → `recebimento`
2. **Data em que o Edital foi anexado** (Etapa 17) → `edital`. Se um AR novo for cadastrado depois do edital, vale o AR novo.
3. **Data de cadastro do número do AR** → `cadastro_ar`

Sem nenhum deles, o prazo não começou e o painel mostra "—".
Notificações `encerrada`, `atendida` ou `pagamento` não contam prazo.

### 5.4 Outros prazos

- **AR sem retorno:** 15 dias depois de cadastrado o número do AR sem data de recebimento, o processo vai **sozinho** para a Etapa 30 (verificado ao abrir a Etapa 16). Para testar, use `?teste_prazo_ar=<segundos>` na URL.
- **AR esperando a nova tentativa de entrega** (NP/AF, depois de um retorno sem sucesso): o prazo do contribuinte **não corre**. Sem o AR recebido, só a **data de publicação do Edital** inicia o prazo; a data da tentativa e a do cadastro do AR não contam (`obterInicioPrazoAR`). Parado **mais de 30 dias** (contados do registro do último retorno sem sucesso), o processo vai para a Etapa 30 e o Gerente recebe um aviso no sino. A verificação roda ao abrir a Etapa 1.2 e também no painel, no máximo a cada 6 horas por navegador (`ar-nova-tentativa.js`).
- **Volta da Etapa 30 para a 16:** quem volta a etapa dá ao AR um **prazo extra de 5 dias corridos**, contados da volta (`etapa16.prazo_extra_ar_ate`). Só depois dele o processo vai de novo, sozinho, para a Etapa 30. Vale para a espera da nova tentativa (30 dias) e para os 15 dias do cadastro do AR, tanto no AR da Notificação Preliminar quanto no do Auto. O selo da Etapa 16 mostra "prazo extra: N dias restantes".
- **NP / Auto de Fiscalização vencidos:** quando o prazo que começou pelo **recebimento do proprietário** ou pela **publicação do Edital** vence (dia seguinte ao último dia, como o "Vencido há N dias" do painel), o **fiscal que criou o processo** recebe um aviso no sino (`tipo: 'prazo_vencido'`, `destinatario_id = fiscal_id`). Não avisa NP/AF encerrados, atendidos, em pagamento ou que viraram Auto de Infração, nem processos cancelados/encerrados/arquivados. Cada vencimento avisa uma vez (`notificacoes.dados.aviso_vencimento_enviado`); se o prazo mudar, avisa de novo. Função do banco `avisar_prazos_vencidos()`, chamada pelo painel no máximo uma vez por hora por navegador (pode ser agendada no pg_cron).
- **Etapa 25:** redução de 50% e alteração de valor **reiniciam** o prazo com 30 dias (a partir da entrada na Etapa 31). Continuidade na cobrança **retoma** os dias que faltavam e nunca reinicia: se já venceu, continua vencido. Origem gravada: `prazo_origem = 'etapa25'`.
- **Dilação:** deferida pelo Fiscal (Etapa 5), soma N dias ao vencimento. A Etapa 2 deixa de oferecer "Dilação" para aquela notificação.

---

## 6. Mapa do fluxo

Diagrama do que o **código** faz hoje. O fluxo oficial é a [imagem do topo](#fluxo-oficial); as diferenças estão na seção 12.

```mermaid
flowchart TD
    N0([Painel / Nova solicitação]) -->|sem decreto| E1[1 Possui Decreto/Notificação]
    N0 -->|decreto / reincidência / MA sem AF| E14
    E1 -->|NP ou Auto de Fiscalização| E16[16 Retorno do AR<br/>'1.2' no fluxo da NP]
    E16 -->|AR efetivado, fluxo NP| E2[2 Defesa ou Dilação<br/>painel das notificações]
    E16 -->|AR efetivado, fluxo Auto| E18
    E16 -->|sem sucesso: 2 tentativas NP / 1 Auto| E17[17 Gerência gera o Edital]
    E16 -->|15 dias sem retorno / 30 dias esperando a nova tentativa| E30[30 Gerente localiza o AR]
    E30 -->|efetivado| E2
    E30 -->|efetivado, fluxo Auto| E18
    E30 -->|não efetivado| E17
    E17 -->|fluxo NP, prazo 20 dias| E2
    E17 -->|fluxo Auto| E18

    E2 -->|Defesa registrada no quadro| E13[13 Fiscal analisa a Defesa]
    E2 -->|Dilação| E4[4 Documentos da Dilação]
    E2 -->|Atendida| E29
    E2 -->|Vencida| E14[14 Auto de Infração]
    E4 --> E5[5 Análise da Dilação]
    E5 -->|defere / indefere no prazo| E2
    E5 -->|indefere vencido| E14
    E13 -->|defere| E29
    E13 -->|indefere, prazo vencido| E14
    E13 -->|indefere, no prazo| E2

    E14 --> E15[15 Gerente gera a Multa]
    E15 --> E16
    E18[18 Defesa ou Pagamento<br/>painel dos Autos] -->|Defesa| E19[19 Parecer Jurídico]
    E18 -->|Pagamento| E29
    E18 -->|Não pagou| E28[28 Certificação do Vencimento]
    E18 -->|Desconto| E26[26 Análise para dar Desconto]
    E26 -->|defere| E25
    E26 -->|indefere| E18
    E19 <-->|diligência| E21[21 Fiscal convocado]
    E19 <-->|diligência| E22[22 Gerente convocado]
    E19 -->|parecer pronto| E24[24 Secretário despacha]
    E24 --> E25[25 Gerente cumpre o despacho]
    E25 -->|redução 50% / alteração / continuidade| E31[31 Comprovante de Pagamento]
    E25 -->|cancelamento| E29
    E31 -->|pagou| E29
    E31 -->|não pagou| E28
    E28 --> E20[20 Arquivamento<br/>dívida ativa]
    E20 -->|desfazer| E18
    E29[29 Fiscal emite Certidão] -->|certidão assinada| E33([33 Encerrada])
```

### Resumo das saídas

| Etapa | Nome | Responsável | Saídas |
|---|---|---|---|
| 1 | Notificação / Auto de Fiscalização | Fiscal | → 16 |
| 2 | Andamento | Fiscal | por notificação: Defesa → 13; Dilação → 4; Atendida → 29; Vencida → 14 |
| 4 | Comprovantes | Fiscal | sempre → 5 |
| 5 | Análise Dilação de Prazo | Fiscal | defere → 2; indefere no prazo → 2; indefere vencido → 14 |
| 13 | Análise da defesa | Fiscal | defere → 29; indefere: prazo vencido → 14, no prazo → 2 |
| 14 | Auto de Infração (AI) | Fiscal | → 15 |
| 15 | Multa do AI | Gerente / Administrativo | → 16 |
| 16 | Dados do AR (1.2) | Administrativo / Gerente | → 2 / 18 / 17 / 30 |
| 17 | Publicação do edital | Gerente / Administrativo | → 2 (NP) ou 18 (Auto) |
| 18 | Andamento do AI | Gerente / Jurídico / Administrativo | por Auto: → 19 / 28 / 29 / 26 |
| 19 | Parecer Jurídico | Jurídico / Interface Jurídica | → 21, 22 (voltam à 19) ou 24 |
| 20 | Arquivamento do AI | Gerente | arquiva (encerra) ou desfaz → 18 |
| 21 | Comunicação Interna (Fiscal) | Fiscal | → 19 |
| 22 | Comunicação Interna (Gerência) | Gerente | → 19 |
| 24 | Despacho Administrativo | Secretário | → 25 |
| 25 | Encaminhamento do Despacho | Gerente | → 31 ou 29 (vem da 24 ou da 26) |
| 26 | Análise para dar Desconto | Fiscal | defere → 25; indefere → 18 |
| 28 | Certificação do Vencimento | Gerente | → 20 |
| 29 | Certidão de encerramento | Fiscal / Gerente | encerra (33) |
| 30 | AR pendente | Gerente | → 2 / 18 / 17 |
| 31 | Comprovante Pagamento | Fiscal | pagou → 29; não → 28 |

---

## 7. Etapas, uma a uma

### Etapa 0 — Processos (painel)

Primeira tela depois do login (`painel.html`, `assets/js/solicitacoes.js`).

**Filtros:** Protocolo, Nº Relatório Fiscal, Nº Auto de Infração, Nº Notificação / Auto de
Fiscalização (aceita os dois formatos de número), Nome do Solicitante, CPF/CNPJ do
contribuinte, Código reduzido do imóvel, Endereço (logradouro, número e bairro; vale o endereço do
imóvel ou o do contribuinte, os três têm de bater no mesmo endereço; logradouro e bairro palavra por
palavra, número exato), Fiscal responsável, Data início/fim, Etapa,
Situação, Decreto (todos, só por decreto ou só sem decreto), Etapa (pela etapa de cada NP/AF e Auto; o processo em si só conta quando não tem notificação, já que ele fica parado na 2), **Com você** (processos cujo trabalho está numa etapa em que o seu cargo age; regra de `etapasInternasDoProcesso`: com o processo num painel — Etapa 2 ou 18 — vale a etapa de cada NP/AF/Auto em aberto; fora deles, quem anda é o processo e vale a etapa dele, ex.: notificação parada na 14 com o processo na 15 — as mesmas etapas que liberam a edição, `ETAPAS_POR_CARGO`; o Fiscal de Posturas ou de Meio Ambiente vê só os processos que ele abriu; Dev vê todos), Tipo de infração (várias) e
Ordenar por (prazo). Acima da tabela aparece o total de processos do filtro (ex.: "Total: 42
processos por decreto"), além de quantos já foram carregados; com o filtro Responsável, que é
aplicado no navegador, só a quantidade carregada.

**Menu e rolagem:** o botão ☰ no cabeçalho abre e fecha o menu lateral (e o "‹" dentro dele fecha). Em tela grande, o menu fechado fica fechado da próxima vez (salvo no navegador). Em tela de até 768px, o menu começa fechado e abre por cima do conteúdo. Quando a tabela não cabe na tela, ela rola para os lados, com uma barra em cima e outra embaixo que andam juntas (`painel-layout.js`).

**Tabela:** Protocolo, Código reduzido, Nome do Solicitante, Data Início, Data Final, Dias p/
Vencimento, Fiscal, Situação (etiquetas por notificação), Etapa e Detalhes (abre o
processo na etapa em que parou). A etapa exibida é a mais avançada entre as notificações
ainda abertas.

**Ações:** criar nova solicitação (abre o assistente da Etapa 1) e **exportar CSV**,
respeitando os filtros. Sem filtro, exporta tudo. Ao lado de "Abrir", um botão **PA Nº NN**
por notificação / Auto abre em outra aba o PDF unificado dela, com a mesma ordem de
documentos das etapas (ver [seção 9](#9-telas-do-painel)).

### Etapa 1 — Possui Decreto/Notificação (criação do processo)

**Quem:** Fiscal de Postura ou de Meio Ambiente. **Código:** `nova-solicitacao.js` (assistente) + `etapa.js` (tela da etapa).

**Assistente "Novo Processo", em 5 passos:** Contribuinte → Imóvel → Fiscal → Infrações → Relatório Fiscal.
- **Anexo BIC** (Espelho Cadastral de Imóveis, PDF), obrigatório. No mesmo campo pode ir o **Comprovante de Inscrição no CNPJ** da Receita, reconhecido pelo texto (`ehComprovanteCnpj`), tanto em Posturas quanto em Meio Ambiente: o nome empresarial vai para o nome do contribuinte, o CNPJ para o CPF/CNPJ e para a inscrição do imóvel (sem setor/zona/quadra/lote), e o endereço do comprovante para o imóvel. Com ele, endereço do contribuinte, código reduzido, área, testada e profundidade ficam opcionais; o anexo é gravado como `Comprovante de Inscrição CNPJ`. Os campos opcionais vazios nem aparecem no formulário. Na lista de Posturas fica, para qualquer documento anexado, a infração **120000242** ("Incompatibilidade do uso e ocupação do solo"; até 2026-11 tinha o código `ALVARA-PJ`, que continua reconhecido nos processos antigos, art. 190 e seguintes da Lei 6.907/2008; multa de 50 UPFMD; providência imediata), cadastrada no `infracoes_catalogo`. Na Notificação Preliminar e no Auto de Infração, dado do contribuinte ou do imóvel que não foi preenchido não aparece.
- **Processos da mesma inscrição:** depois de importar o BIC (e ao sair do campo Inscrição, no passo 2), aparece um quadro com os processos já cadastrados com essa inscrição (`dados.imovel.inscricao`) e, em cada um, as transgressões com a situação e os dias até o vencimento. Ex.: `2026/000851: AI → Inexistência de cercamento (vencido há 25 dias); NP → Limpeza de quintal (6 dias)`. Sem prazo iniciado aparece "prazo não iniciado"; canceladas e encerradas, sem dias. O número abre o processo em outra aba (`mostrarProcessosMesmaInscricao`).
- **Contribuinte:** nome, CPF/CNPJ, logradouro, número, complemento, bairro, município, CEP e e-mail (opcional).
- **Imóvel:** código reduzido, inscrição imobiliária, logradouro, número, complemento, bairro, área total (m²), testada (m) e profundidade. A inscrição `01.036.00181.00300.00000.0` é quebrada em **Setor** (01), **Zona** (036), **Quadra** (00181) e **Lote** (00300).
- **Fiscal:** nome e matrícula (do usuário logado), data da vistoria (hoje, editável para trás), descrição da fiscalização, imagens da vistoria, **outros documentos** (quantos forem, ou nenhum; cada um com Visualizar e Excluir, gravados como `Outro documento`; no PDF do processo entram logo abaixo do Relatório Fiscal e aparecem no índice, logo depois da capa, como **Anexo N**). A pergunta **"Decorrente de Decreto de Notificação?"** está desativada (comentada em `painel.html`, com `fiscDecreto` fixo em "nao"): todo processo novo é sem decreto. Os processos por decreto já cadastrados seguem o fluxo deles.
- **Infrações:** reincidente?, "Quais dispositivos legais foram transgredidos?" (várias, ver [Anexo A](#anexo-a--catálogo-de-infrações)) e "Processo já existente?". Com **Sim**, o fiscal informa o número do processo (em branco, o sistema gera), a etapa em que ele está, as numerações que já tem (Relatório Fiscal, NP/AF e, a partir da 14, Auto) e anexa os documentos das fases já vencidas, com número e datas dos ARs. O assistente pula o passo 5 (botão **Cadastrar processo**), não gera documento e o processo nasce direto na etapa escolhida. Nas reincidências, pede o **Nº e a data do Auto de Infração anterior**, que entram no texto da observação (ver [Anexo B](#anexo-b--textos-padrão)).
- **Relatório Fiscal:** editor com o relatório gerado, que pode ser ajustado antes de salvar.

**Destino ao criar:** com decreto, reincidência ou só infrações de meio ambiente que vão direto ao Auto, o processo nasce na **Etapa 14**. Nos demais casos, na **Etapa 1** (NP ou Auto de Fiscalização).

**Tela da Etapa 1:**
1. Card de **cálculo das multas**: UPFMD (vem de `configuracoes_upfmd`), imóvel de esquina e base de cálculo. É o mesmo card da Etapa 14.
2. **2º Passo:** anexar a **Notificação Preliminar assinada** e o **Relatório Fiscal assinado**. Os dois são obrigatórios.

**Documento gerado:** Notificação Preliminar (PDF/DOC), com uma notificação por infração marcada, cada uma com número, descrição e multa próprios.

**Avanço:** com os dois anexos → **Etapa 16 (1.2)**, status `aguardando_ar`.

### Etapa 2 — Defesa ou Dilação de Prazo (painel das notificações)

**Quem:** Fiscal. As notificações são criadas ao entrar aqui (`criarNotificacoesDoProcesso`).

Um quadro por notificação, com número, descrição, vencimento e dias restantes. O fiscal
marca uma opção:
- **Atendida** → Etapa **29**, direto para a Certidão de Encerramento (não passa pela 10)
- **Defesa** → Etapa **13** (análise da defesa). Exige a defesa registrada no quadro.
- **Dilação de prazo** → Etapa 4. Fica desabilitada se a notificação já teve dilação.
- **Em branco:** fica aguardando. Vencido o prazo, pode avançar como "vencida" → direto para a **Etapa 14** (Auto de Infração).

**Protocolo e defesa no quadro:** cada notificação ainda na Etapa 2 tem o **Nº do protocolo**
(`dados.protocolo_np`) e, logo abaixo, a **defesa**: anexar arquivos (vários, com Visualizar e
Excluir) e/ou escrever o texto. Tudo é salvo na hora, em `notificacoes.dados.defesa_np`
(`{ texto, anexos: [{ documento_id, nome, url, texto_extraido, … }] }`), e os arquivos também na
tabela `documentos` (tipo `Defesa`). **Qualquer usuário** pode registrar (o bloco não é
travado para quem não é o responsável pela etapa); no dia a dia, quem faz é o Administrativo
de Posturas. Componente: `htmlBlocoDefesaNotificacao` em `etapa.js`.

Cada quadro tem o seu **"Avançar Notificação"**. O botão geral só avança quando **todas**
estão prontas. Se ainda houver notificação no prazo sem opção marcada, ele avisa.
O processo **permanece na Etapa 2**: só as notificações andam.

### Etapa 3 — Envio da 1ª Defesa (fora do fluxo)

**Não é mais usada:** a defesa é registrada no quadro da notificação, na Etapa 2, e a
notificação vai direto para a 13. A tela continua no código só para os processos antigos
que ficaram parados nela (com anexo → 13; sem anexo e vencida → 14). Os anexos antigos
(`dados.etapa3.anexos`) continuam aparecendo junto da defesa nas Etapas 13 e no PDF.

### Etapa 4 — Documentos da Dilação de Prazo

**Quem:** Fiscal. Pela Etapa 2 só chega aqui quem pediu **dilação**. A etapa aceita
três documentos — **Pedido de Dilação de Prazo** (o que o contribuinte enviou),
**Comprovante de Renda** e **Comprovante de Propriedade** — e **todos são opcionais**:
dá para avançar sem anexar nada. Cada um tem o **seu próprio campo de anexo**, e cada
campo aceita mais de um arquivo e lista só os seus.

**Avanço:** sempre → **5**, tenha anexado algum documento ou não. Como os três anexos são
opcionais, nenhum deles muda o destino.

| Situação | Destino |
|---|---|
| Dilação (com ou sem anexos) | 5 |
| Defesa (só processos antigos que ficaram parados aqui) | 3 (fora do fluxo; ver acima) |

### Etapa 5 — Análise da Dilação de Prazo

**Quem:** Fiscal. Gera uma **Réplica**.

- **Defere:** informa quantos dias. Soma ao vencimento e volta para a **Etapa 2**, sem a opção de nova dilação.
- **Indeferimento:** motivo obrigatório ("pois: …"). O destino depende do prazo da notificação:
  ainda **no prazo** → volta para a **Etapa 2** (o contribuinte continua tendo o prazo original
  para cumprir); **vencida** → direto para a **Etapa 14** (Auto de Infração).

A opção "Mandar para o gerente" foi removida: para falar com a Gerência ou com o Jurídico,
use o **chat**. Quando for esperar a resposta do Jurídico, o botão **Paralisar aguardando
o Jurídico** para a contagem do prazo e avisa os outros no painel.

Pode **adicionar imagens com legenda** à réplica. É **obrigatório anexar a Réplica assinada** antes de avançar.
Botão de topo: "Imprimir / Baixar → Réplica (.pdf)". Textos da réplica no [Anexo B](#anexo-b--textos-padrão).

### Etapa 10 — Certidão Sem Defesa / Encerramento (fora do fluxo)

**Não é mais usada:** quem antes ia para a 10 segue a regra do prazo da notificação —
**vencido → 14** (Auto de Infração); **ainda no prazo → volta para a 2**. A exceção é a defesa
deferida na Etapa 13, que vai direto para a **29**. A tela continua
só para os processos antigos que ficaram parados nela:

**Quem:** Fiscal. Gera a **Certidão** com os dados do autuado, do imóvel e da vistoria.
Campos: Nº da notificação, tipo da infração e **"O problema foi resolvido?"**.

O padrão é **Não**. Vem **Sim** quando a Etapa 13 deferiu.

Com **Sim**, a última frase da certidão passa a ser *"certificamos que houve o cumprimento da obrigação: …"*.

É **obrigatório anexar a Certidão assinada**. **Avanço:** Sim → **29**. Não → **14**.

### Etapa 13 — Fiscal Analisa a Defesa (1ª)

**Quem:** Fiscal. Mostra a defesa registrada no quadro da Etapa 2 (texto e arquivos) e os comprovantes (Etapa 4) e gera a **Réplica**.
- **Defere** → **29** (Certidão de encerramento).
- **Indefere** (motivo obrigatório): o destino depende do prazo da notificação — **vencido** →
  **14** (Auto de Infração); **ainda no prazo** → volta para a **Etapa 2**, para o contribuinte cumprir.

Imagens com legenda opcionais. **Réplica assinada obrigatória** para avançar.

### Etapa 14 — Auto de Infração

**Relatório Fiscal do Auto (2º relatório):** quando o Auto vem de uma NP ou de um AF (não vale
para decreto, Meio Ambiente direto ao Auto e reincidência, que usam o relatório do processo), a
etapa gera um relatório próprio do Auto, no mesmo modelo do Relatório Fiscal, com **número novo**
da sequência, a **data e hora da vistoria do Auto** (campo na etapa) e **fotos próprias**
(aba Editar dados, que na 14 abre só com essas fotos e salva na hora). O botão
"Imprimir / baixar" da etapa passa a gerar este relatório (ou abrir o assinado). O assinado é
**obrigatório** para avançar. Fica em `notificacoes.dados.relatorio_ai`
(`{ numero, data_vistoria, imagens, anexo }`) e em `documentos` (tipos `Relatório Fiscal do
Auto` e `Relatório Fiscal do Auto Assinado`). No PDF do processo: Relatório Fiscal → NP →
… → **Relatório Fiscal do Auto** → Auto de Infração. Processos que já passaram da 14 seguem sem
ele; no "Processo já existente" ele pode ser anexado a partir da Etapa 15.

**Quem:** Fiscal. Também é a **porta de entrada dos processos por decreto**. Ao abrir, a notificação passa a `auto_infracao`.

Campos:
- **"Autuado apresentou defesa?"** (Sim/Não). Aparece na capa do processo.
- **Card de cálculo da multa do Auto** (UPFMD, esquina, base de cálculo), que atualiza o Auto.
- **Relatório Fiscal assinado:** obrigatório só em processo **por decreto**.
- **Auto de Infração assinado:** obrigatório.

O Auto traz fundamento legal, valores e prazo de defesa ([5.2](#52-prazo-de-defesa-do-auto-de-infração)).
**Avanço:** → **15**.

### Etapa 15 — Gerente Gera a Multa

**Quem:** Gerente, Administrativo de Posturas, Gerente de Interface Jurídica ou Dev.
- **Capa do processo:** nº do PA, autuado, CPF/CNPJ, nº do Auto, situação da defesa, data e fiscal responsável.
- **Anexo da Multa:** obrigatório para avançar.
- **PDF unificado:** Capa → BIC → Relatório Fiscal → Notificação/Decreto → AR → outros → Auto de Infração.
- **Ofício SEMAC – GFP** ao Secretário Municipal de Fazenda, pedindo a guia de pagamento. Tem numeração própria, situação (sem movimentação / baixado / assinado) e destinatário editável (vale para os próximos ofícios). O assinante é escolhido na própria etapa: um Gerente de Posturas ou o(a) Diretor(a) de Meio Ambiente (fica em `processos.dados.oficio_gfp_assinante`; sem escolha, assina o Gerente de Fiscalização de Posturas). O "Ver ofício" do painel mostra o mesmo assinante.

**Avanço:** → **16** (agora no ciclo do Auto).

### Etapa 16 — Retorno do AR ("Etapa 1.2" no fluxo da NP)

**Quem:** Administrativo de Posturas ou Gerente. Os demais veem a tela sem editar, com o aviso de que o processo está com o Administrativo.

Campos:
- **Número do AR.** Ao cadastrar ou trocar, grava a data de cadastro, que inicia a contagem de 15 dias.
- **Notificação efetivada?**
  - **Sim:** data de recebimento pelo proprietário (inicia o prazo) + anexo(s) do AR.
  - **Não (retorno sem sucesso):** data da última tentativa, motivo dado pelos Correios e anexo do AR.

Tentativas sem sucesso: **3 no fluxo da NP** (nas duas primeiras o processo fica na 16 e o
aviso mostra "x de 3"). **1 no fluxo do Auto**, que vai direto ao Edital.

**Saídas:**
| Situação | Destino |
|---|---|
| Efetivado, fluxo NP | 2 (cria as notificações e aplica o prazo) |
| Efetivado, fluxo Auto | 18 (prazo de defesa do Auto) |
| Sem sucesso, esgotadas as tentativas | 17 |
| 15 dias do cadastro do AR sem recebimento | 30 (automático) |
| Mais de 30 dias esperando a nova tentativa de entrega | 30 (automático, com aviso ao Gerente) |

### Etapa 17 — Gerência Gera o Edital

**Quem:** Gerente ou Administrativo. Mostra de qual fluxo o processo veio. Anexa o
**edital** (obrigatório); a data do anexo vira o início do prazo.

O edital vai para o Cloudinary e ganha linha própria em `documentos` (tipo `Edital`).
Cada documento tem o seu edital:
- **Situação de Auto:** fica no registro do Auto (`autos_infracao.dados.edital`).
- **Situação de NP:** fica na(s) notificação(ões) do ciclo (`notificacoes.dados.edital_np`).
- **NP vinda da Etapa 1:** como as notificações só nascem na Etapa 2, o edital fica no processo.

**Avanço:** fluxo NP → **2**, com prazo de **20 dias** a partir do edital. Fluxo Auto → **18**.

### Etapa 18 — Andamento do AI (painel dos Autos)

**Quem:** Gerente de Posturas e Jurídico. Um **card por Auto de Infração**, com prazo de
defesa, situação, **Nº do protocolo** (Sistema Betha, aparece ao lado da situação no painel;
salvo ao sair do campo), logo abaixo a **defesa ou o pedido de desconto** (mesmo bloco da Etapa 2,
em `dados.defesa_ai`; qualquer usuário registra, em geral o Administrativo de Posturas) e quatro opções:

| Opção | Destino |
|---|---|
| Defesa (exige a defesa registrada) | 19 |
| Pagamento | 29 (para de contar prazo) |
| Não fez o pagamento | 28 |
| Desconto (sem pedido registrado, pede confirmação) | 26 (Análise de Desconto) |

Cada Auto avança pelo próprio botão; o processo fica no painel da 18. Os Autos que já
avançaram mostram "avançou e está na Etapa X" e abrem ao clicar.

### Etapa 26 — Análise para dar Desconto

**Quem:** Fiscal de Posturas. **Por Auto.** Chega pela opção **Desconto** da Etapa 18. No
topo, o **pedido do contribuinte** registrado no quadro do Auto (somente leitura).

A tela é a da Análise de Dilação de Prazo (Etapa 5): decisão (defere / indeferimento),
motivo obrigatório no indeferimento e a **Réplica** — mesmo modelo e mesma numeração da
réplica da 5 e da 13, com imagens opcionais. O PDF assinado da réplica é obrigatório
para avançar.

| Decisão | Destino | O que acontece |
|---|---|---|
| Defere | 25 (Gerente Cumpre o Decreto) | O valor da multa é ajustado lá, pelo desfecho escolhido |
| Indefere | 18 | O Auto volta ao painel com o card em branco, para outra opção |

**Prazo parado durante a análise:** marcada "Defesa" ou "Dilação de prazo" na Etapa 2, o
vencimento da notificação para de correr (`dados.prazo_pausado_analise`, `data_vencimento`
vazio: o painel, o sino de prazo vencido e a ida automática para o Auto deixam de contar). Na
decisão da Etapa 5 (dilação) ou da 13 (defesa), ou se a notificação volta para a Etapa 2, o
prazo é retomado com o tempo que faltava quando parou; a dilação deferida soma os dias a esse
vencimento retomado. Prazo que ainda não tinha começado (sem recebimento/Edital) não é tocado.
No **Auto de Infração**, vale para as opções "Defesa" e "Desconto" da Etapa 18: o prazo fica
parado durante o Jurídico/Secretário (19 a 24) ou a Análise de desconto (26) e é retomado na
Etapa 25 (o "retoma os dias que faltavam" conta a partir do que faltava quando parou) ou
quando o Auto volta para a Etapa 18 (desconto indeferido, volta de etapa).

**Solicitar parecer (Etapas 5 e 13):** no lugar do "Paralisar aguardando o Jurídico", o quadro
"Solicitar parecer" tem os botões **Gerente** e **Jurídico**. O pedido grava
`dados.pareceres_solicitados` na notificação, manda no chat do processo a mensagem "Solicito
parecer do Gerente" / "Solicito parecer do Jurídico" e avisa no sino o Gerente (de Posturas)
ou o Gerente de Interface Jurídica. Quem foi chamado (ou o Dev) vê, na mesma etapa, o botão
**Anexar parecer** (PDF, Word ou imagem, enviado ao Cloudinary); ao anexar, o fiscal
responsável recebe aviso no sino e no chat para voltar e gerar a Réplica. O prazo já fica
parado durante a análise (ver acima), por isso não há mais o botão de paralisar nessas etapas.

**Texto adicional do deferimento (Etapas 5, 13 e 26):** com "Defere", aparece um campo de
texto opcional. O que o fiscal escrever entra na Réplica logo abaixo da frase do deferimento
("…prorrogado por mais N dias.", "…defesa… foi deferido.", "…desconto… foi deferido.") e
fica em `dados.etapa5/13/26.observacao_deferimento`.

**Outros documentos (Etapas 5, 13 e 26):** abaixo do anexo da Réplica, o mesmo bloco da
defesa (anexar, arrastar, colar com Ctrl+V, Visualizar e Excluir), só com arquivos e opcional.
Fica em `notificacoes.dados.anexos_replica` e na tabela `documentos` com o tipo
`Anexo da Réplica`. No PDF do processo entram **logo depois da Réplica** da mesma notificação
(no índice, como "Anexo da Réplica"); se a Réplica não estiver no PDF, entram no fim.

O texto da réplica é "Após análise do pedido de desconto informamos que seu pedido foi
deferido / indeferido, pois …".

**Na Etapa 25, quando o Auto chega por aqui** (desconto deferido, sem parecer da 19 e sem
despacho da 24): o título vira "Cumprimento do Desconto Deferido", os botões *Ver parecer
jurídico* e *Ver despacho do Secretário* dão lugar a **Ver réplica assinada**, e o resumo
mostra "Análise de Desconto (Etapa 26) — Deferido" no lugar do despacho. A Etapa 31, que
vem depois da 25, herda o mesmo comportamento. No **PDF unificado** a réplica assinada
fecha o corpo do processo (depois do Auto e do AR dele), na lógica do último documento
inserido — nos fluxos das Etapas 5 e 13 ela continua na ordem de inserção, com os demais
anexos.

### Etapa 19 — Parecer Jurídico

**Quem:** Jurídico e Gerente de Interface Jurídica. **Por Auto.** Código: `etapa19_parecer.js`.

Tela:
- **Resumo do Auto:** número, infração, autuado, imóvel, inscrição e data da constatação.
- **Idas e vindas** com Fiscal e Gerência (cada rodada: pedido, resposta, anexos, autor e data).
- **Documentos do processo:** PDF oficial com capa (o mesmo da Etapa 24).
1. **Defesa:** somente leitura, como foi registrada no quadro do Auto na Etapa 18 (texto e arquivos; os antigos `etapa19.anexos` / `defesa_texto` também aparecem). O texto dos PDFs é lido no envio e guardado (`texto_extraido`), e é o que o botão **Analisar defesa com IA** usa ([seção 11](#11-ia-da-defesa-etapa-19)).
2. **Decisão:** deferido, indeferido e, conforme a infração, **redução de 50%** ou deferimento parcial; há também complementação documental. As opções vêm dos modelos cadastrados para o código da infração.
3. **Texto do parecer:** modelo preenchido e editável, com botões copiar, recarregar e editar o modelo padrão. **Trechos entre [colchetes] bloqueiam o avanço.**
4. **Encaminhamento:** 22 (Gerência), 21 (Fiscal) ou 24 (Secretário).

Regras: para **21 ou 22** (diligência) basta a defesa; o pedido escrito é opcional. Para
**24** é preciso decisão e parecer sem colchetes; sem defesa, pede confirmação. Há **Salvar rascunho**.

A redução é de **exatamente 50%** (Lei 7.174/2010, art. 2º, IV) e vale para limpeza, muro,
passeio e reconstruções, não só para limpeza.

Modelos: tabela `modelos_parecer`, `tipo = 'parecer'`.

### Etapas 21 e 22 — Comunicação Interna (Fiscal / Gerência)

**Quem:** 21 = Fiscal; 22 = Gerente. Mesma tela (`Etapa21`/`Etapa22`), por Auto.
Mostra o resumo do Auto, o **pedido do jurídico** (ou "(sem pedido escrito — analisar a
defesa)"), a defesa e as idas e vindas anteriores.

**Resposta:** texto e/ou anexos (pelo menos um dos dois). **Avanço:** volta para a **19**.
Cada rodada fica registrada como uma diligência, e a ida e volta pode se repetir.

### Etapa 24 — Secretário Despacha

**Quem:** Secretário. Por Auto. Código: `etapa24_despacho.js`. **Exige o parecer da 19**; sem ele, avisa e não avança.

1. **Documentos:** abrir ou baixar o **processo unificado** (PDF oficial com capa): documentos do banco (BIC, relatório, notificação, AR + página de dados do AR, multa, Auto), depois a **defesa** (texto colado vira página com cabeçalho da SEMAC + anexos), as **movimentações com Fiscal e Gerência** e, por último, o **parecer**. Também há botões para ver parecer, defesa e despacho separados.
2. **Decisão** (obrigatória): deferido, indeferido ou redução de 50%. Vem pré-marcada com o que o parecer opinou.
3. **Documento do despacho assinado:** opcional.
4. **Despacho Administrativo:** "Gerar resposta padrão" preenche processo, origem, interessado, CPF, Auto e data. O texto é editável e colchetes pendentes bloqueiam.

Para avançar: despacho escrito **ou** documento anexado. **Avanço:** → **25**.

Modelos: `modelos_parecer`, `tipo = 'despacho'` (`despacho_deferimento`, `despacho_indeferimento`,
`despacho_reducao_50`). Marcadores: `{{PROCESSO_NUMERO}}`, `{{CPF}}`, `{{ORIGEM_CABECALHO}}`,
`{{ORIGEM}}`. A origem é "Notificação Preliminar", "Decreto Municipal" ou o próprio Auto.

### Etapa 25 — Gerente Cumpre o Decreto (despacho)

**Quem:** Gerente. Por Auto. Código: `etapa25_fazenda.js`.

| Desfecho | Ofício à Fazenda | Anexo obrigatório | Destino | Prazo |
|---|---|---|---|---|
| Redução de 50% | Sim | Nova multa | 31 | recomeça: 30 dias |
| Alteração de valor | Sim, com justificativa escrita pelo gerente | Nova multa | 31 | recomeça: 30 dias |
| Cancelamento | Não | — | 29 (encerra) | — |
| Continuidade na cobrança | Não | — | 31 | continua de onde parou |

O **ofício** sai no papel timbrado (`oficio-modelo.js`) e é editável na tela, inclusive o
destinatário. "Restaurar texto do modelo" descarta as edições. A **mensagem para o protocolo**
é editável e tem botão de copiar. O PDF unificado já inclui o despacho.

Modelos: `modelos_parecer`, tipos `oficio_fazenda` e `mensagem_fazenda`. Marcadores:
`{{AUTO_NUMERO}}`, `{{DEFENDENTE}}`, `{{PROCESSO_NUMERO}}`, `{{TEXTO_MANUAL}}`; `**texto**` vira
negrito. Se os modelos não estiverem no banco, a tela usa uma cópia embutida dos textos e mostra um aviso.

### Etapa 28 — Certificação do Vencimento

**Quem:** Gerente. Chega pela Etapa 18 ("não fez o pagamento") ou pela 31 ("não pagou").
- **PDF completo:** capa → documentos → Auto → Multa → fotos do AR → página de dados do AR → Edital → demais anexos.
- **Resumo do AR:** número, data de recebimento ou última tentativa, motivo e data do edital.
- **Mensagem para o protocolo:** editável e copiável (a edição não é salva).

**Avanço:** → **20**.

### Etapa 20 — Arquivamento do Processo

**Quem:** Gerente. Processo enviado à **dívida ativa** pelo protocolo.
- **PDF completo:** o mesmo da 28, com uma última página registrando o envio à dívida ativa.
- **Arquivar:** a notificação fica `encerrada` e o processo `arquivado`.
- **Desfazer arquivamento:** o Auto volta a `auto_infracao` e para a **Etapa 18**.

### Etapa 29 — Fiscal Emite Certidão (encerramento)

**Quem:** Fiscal (e Gerente). Encerramento positivo: cumprimento, defesa deferida, pagamento ou cancelamento.
- **PDF completo** com a **Certidão de Encerramento no final**. Depois de anexada, a certidão assinada entra no lugar da gerada.
- **Texto adicional da Certidão** (primeiro campo da tela, opcional, só na Certidão de cumprimento da NP): entra logo abaixo de "Certifico o cumprimento da obrigação, dá-se por encerrado a Notificação Preliminar." e fica em `dados.certidao_texto_adicional`. Some depois que a notificação é encerrada (o texto continua na Certidão).
- Baixar Certidão de Encerramento, Relatório de Etapas e pacote **.ZIP** com todos os documentos.
- Anexo da **Certidão assinada** (obrigatório) e tabela com as etapas percorridas.
- **"Sim, Encerrar Definitivamente":** a notificação/Auto fica `encerrada`. Antes disso, o
  PDF completo é gerado e guardado no Cloudinary como cópia final, com linha em `documentos`
  (tipo `Processo Completo (Encerramento)`) e referência em `notificacoes.dados.processo_final`.
  Até o encerramento, o PDF completo é sempre gerado na hora.

### Etapa 30 — Gerente Localiza o AR

**Quem:** Gerente. Chega automaticamente quando o AR passa 15 dias sem retorno. Mostra a
origem do fluxo e os dados do processo, com destaque para o **Nº do AR**.
- **AR efetivado:** data de recebimento + anexo do AR, ambos obrigatórios. Inicia o prazo.
- **Não efetivado** → **17**.

**Avanço:** efetivado → **18** (fluxo Auto) ou **2** (fluxo NP).

### Etapa 31 — Comprovante de Pagamento

**Quem:** Fiscal. Por Auto. Como a Etapa 18, mas **sem a opção de defesa**.
Mostra o resumo do Auto (com o despacho), os documentos (PDF já com parecer, despacho,
ofício e resposta do protocolo), o **prazo** (dizendo se recomeçou ou continuou), o anexo
do comprovante (opcional) e **"Realizou o pagamento?"** (obrigatório).

**Avanço:** Sim → **29**. Não → **28**.

### Prévia do documento nas etapas

A prévia do documento (Notificação Preliminar, Auto de Infração, Réplica, Certidão) só
aparece embaixo do formulário nas etapas que **geram** aquele documento — **1, 5, 10, 13 e
14** (`ETAPAS_COM_PREVIA_DO_DOCUMENTO` em `etapa.js`) —, para conferir antes de baixar.
Nas demais ela não é desenhada. Logo **acima** da prévia fica o aviso de que é uma prévia
do sistema e não substitui a via assinada; ele vive **fora** do `containerDocumentoOficial`,
porque alguns PDFs são montados a partir do conteúdo desse container.

Os botões de **baixar** e **imprimir** continuam funcionando em qualquer etapa: eles montam
o documento na hora, com `renderizarDocumentoOficial(proc, { forcar: true })`.

### "Etapa 33" — Encerrada

Não existe como etapa no banco. É a visão de **notificação/Auto encerrado**: título
"Encerrado(a)", quem encerrou e quando, PDF completo com a certidão, documentos avulsos,
ZIP e o histórico de etapas. Sem botões de avançar, voltar ou cancelar.

### Etapas removidas do sistema (14/10/2026)

Saíram do código (mapas de nome, permissões por cargo, filtro do painel e lista do
"processo já existente") e do banco:

| Etapa | Nome antigo | Por que saiu |
|---|---|---|
| 6 | Defesa com Dilação | Sem tela; nada levava a ela |
| 7 | Análise da Defesa sem Dilação | Saiu do fluxo: tudo passou a ir para a 10 |
| 8 | Fiscal Analisa Defesa (Pós Dilação) | Sem tela; nada levava a ela |
| 9 | Envio Defesa sem Dilação | Sem tela; nada levava a ela |
| 11 | Gerente antes Infração | A opção "enviar para o gerente" saiu das Etapas 5 e 13 |
| 12 | Gerente antes Auto de Infração | Sem tela; nada levava a ela |
| 23 | Parecer Jurídico (antigo) | Substituída pela 19 |
| 27 | Devolvimento para o Setor | Sem tela; nada levava a ela |
| 32 | Consulta no Jurídico | Virou o chat do Jurídico |

A consulta ao Jurídico acontece pelo **chat** (`chat_juridico.js`), disponível em qualquer
etapa. Para esperar a resposta, as Etapas **5** e **13** têm o botão **Paralisar aguardando
o Jurídico**, que zera a contagem do prazo e devolve os dias que faltavam na retomada.

A **Etapa 100** não é tocada (é usada para outra coisa). A etapa que ainda tem histórico
de processos antigos não pode ser apagada — apagaria a trilha —, então fica no banco com
o nome prefixado por "(fora de uso)" e fora de toda a interface.

---

## 8. Documentos gerados

| Documento | Onde | Observação |
|---|---|---|
| Notificação Preliminar | 1 | Uma por infração. PDF/DOC no modelo oficial |
| Relatório Fiscal (de Vistoria) | 1 | Numeração própria; imagens com legenda |
| Réplica | 5, 13, 26 | Numeração própria; mesmo cabeçalho do relatório |
| Certidão (sem defesa / cumprimento) | 10 | Texto muda se o problema foi resolvido |
| Auto de Infração | 14 | Valores pela UPFMD; prazo de defesa |
| Ofício SEMAC – GFP | 15 e avulso | Sequência única entre Etapa 15 e ofícios avulsos |
| PDF unificado do processo | 15, 19, 24, 25, 28, 20, 29, 31 | Cresce conforme o processo anda |
| Parecer Jurídico | 19 | Texto, a partir de `modelos_parecer` |
| Despacho Administrativo | 24 | Texto, a partir de `modelos_parecer` |
| Ofício à Fazenda | 25 | Redução de 50% e alteração de valor |
| Certidão de Encerramento | 29 | Assinada e anexada para encerrar |
| Relatório de Etapas / ZIP | 29, 33 | Histórico e pacote com todos os documentos |

Números de documentos são reservados no banco (`reservar_numero` / `devolver_numero`,
`sequenciais_contadores`, `numeros_descartados`). Assim não há repetição, e números de
documentos descartados voltam para a fila.

---

## 9. Telas do painel

Menu lateral de `painel.html`:
- **Processos:** lista de processos ([Etapa 0](#etapa-0--solicitações-painel)). Ao lado de
  "Abrir", um botão **PA Nº NN** por notificação / Auto (NN é o número que vem depois do
  número do processo, ex.: 2026/000123/**02**) abre em outra aba o PDF unificado daquela
  notificação: o mesmo das etapas (`gerarPdfProcessoCompletoEtapa15`), com capa, índice e a
  mesma ordem de documentos; se ela já está encerrada, sai como a cópia do encerramento.
  Link: `etapa.html?processo=<id>&notificacao=<id>&pdf_unido=1`.
- **Notificações:** sino com avisos ao usuário (ex.: devolução do AR, gerente pediu certidão).
  Os avisos ficam em `processos.dados.notificacoes_menu`, para uma pessoa (`destinatario_id`)
  ou um cargo (`destinatario_cargo`). Além dos processos da lista, o sino busca os avisos
  **não lidos** da pessoa em todos os processos (`notificacoes_menu_do_usuario`, com índice GIN
  em `dados->'notificacoes_menu'`), na abertura do painel e no máximo 1 vez por minuto. Abrir
  um processo marca como lidos só os avisos de quem abriu.
- **Ofícios:** ofícios SEMAC – GFP avulsos, com número, data, origem, assunto, autor e situação. Visível e gerado por Gerente de Posturas, Diretor(a) de Meio Ambiente, Administrativo e Dev. Imagens vão para o Cloudinary.
- **Instruções:** índice com uma instrução por etapa (objetivo, passos, checklist próprio salvo no navegador e "Próxima etapa" com os caminhos possíveis), em **Lista** ou **Fluxograma** (da esquerda para a direita, em 3 faixas; cards com etapa e cargo, setas a partir de `PROXIMAS_ETAPAS`; clicar no card abre a instrução). Filtro "só as etapas do meu cargo". O "Processo já existente" tem instrução própria, só na lista. Conteúdo em `assets/js/instrucoes.js`.
- **Apuração de dados:** gráficos de processos e valor de multas por fiscal. O valor vem de
  `processos.valor_total_multas`, que é a soma dos Autos de Infração do processo. Cada Auto
  grava o próprio valor na Etapa 14 (o calculado ou o digitado pelo fiscal) sempre que é
  emitido ou alterado. Uma notificação que não virou Auto não entra na soma. Na Etapa 25 o
  desfecho muda o valor cobrado: a redução de 50% cobra metade do valor de emissão; a alteração
  de valor cobra o valor informado pelo gerente; o cancelamento zera; a continuidade mantém o
  valor de emissão. O valor de emissão fica em `autos_infracao.dados.valor_emissao` e cada
  mudança em `dados.historico_valores`.
- **Configurações:** perfil e troca de senha.

**Chat jurídico** (`chat_juridico.js`): conversa por processo entre fiscal/gerência e o
Gerente de Interface Jurídica, com anexos. Tabela `chats_interface_juridica`.

---

## 10. Banco de dados

Esquema em `banco_de_dados.sql` (Supabase/Postgres). Para atualizá-lo a partir do banco
em produção, use
`pg_dump --schema-only --schema=public --no-owner --no-privileges "<string do Session pooler>"`.

Tabelas principais:

| Tabela | Conteúdo |
|---|---|
| `profiles` | usuários (nome, CPF, matrícula, cargo) |
| `contribuintes`, `imoveis` | cadastro |
| `infracoes_catalogo`, `processo_infracoes` | infrações e vínculo com o processo |
| `processos` | o processo; JSON `dados` com campos de cada etapa (`dados.campos.etapaN`); `valor_total_multas` = soma dos Autos, mantida por trigger |
| `notificacoes` | uma por infração: etapa, status, situação, prazo (`data_inicio`, `data_vencimento`, `prazo_dias`, `prazo_origem`), JSON `dados` por etapa |
| `autos_infracao` | Autos emitidos; `valor_multa` = valor de cada Auto (memória do cálculo em `dados.calculo_multa`) |
| `etapas`, `transicoes` | cadastro das etapas (o painel mostra `etapas.nome`; renomear exige atualizar a tabela) |
| `historico_etapas` | todas as movimentações |
| `documentos` | anexos e documentos gerados (URL do Cloudinary) |
| `checklist_itens`, `checklist_respostas` | checklists |
| `sequenciais_contadores`, `numeros_descartados` | numeração |
| `oficios_gfp` | ofícios avulsos |
| `configuracoes_upfmd` | valor da UPFMD (histórico) |
| `chats_interface_juridica` | chat |
| `modelos_parecer` | modelos de parecer, despacho, ofício e mensagem |
| `decretos` | decretos de notificação |

> Anexos **nunca** devem ser gravados em base64 no banco: isso já derrubou o sistema.
> Tudo vai para o Cloudinary e o banco guarda só o link.

---

## 11. IA da defesa (Etapa 19)

`assets/js/ia_defesa.js` (`window.IADefesa`). O botão **Analisar defesa com IA** devolve um
**resumo**, as **alegações identificadas** (lista baseada no [Anexo C](#anexo-c--pesquisa-argumentos-comuns-nas-defesas))
e uma **sugestão de decisão**, com o botão "Usar esta sugestão".

- Roda **no próprio computador**, pela placa de vídeo (WebLLM + WebGPU), com Qwen2.5 1.5B (0.5B como plano B).
- Só o texto da defesa vai ao modelo: nome, CPF, endereço e inscrição ficam de fora. Nada é enviado a servidores.
- O modelo é baixado uma vez e fica guardado no navegador.
- A IA **não decide nem escreve o parecer**. O bloco só aparece em máquinas com WebGPU.
- O resultado é gravado em `etapa19.ia`.

---

## 12. Divergências e pendências

### Código × fluxo oficial (`Fluxograma.png`)

| Etapa | Fluxo oficial | Código hoje |
|---|---|---|
| 13 | Opção **Enviar para o Jurídico (32)**, com chat e possibilidade de paralisar o processo | Feito pelo chat do Jurídico + botão de paralisar |
| 1 | Sem decreto → 2 | 1 → 16 (AR) → 2. O canvas omite o ciclo do AR nesse caminho |
| 17 | Sempre → 18 | → 18 no fluxo do Auto e → 2 no fluxo da NP (Edital da Notificação Preliminar) |
| 30 | Efetivado → 18 | → 18 no fluxo do Auto e → 2 no fluxo da NP |
| 25 | Detalha só a redução de 50% | Tem também alteração de valor, cancelamento e continuidade |

Para 1, 17, 30 e 25, o código cobre casos que o canvas não desenha. Vale conferir se o
canvas deve ser completado.

### Em relação à antiga pasta `etapas/`

- **Etapa 18:** antes era um checklist → 19 / 20 ("Realizar Pagamento"). Hoje são três opções por Auto: Defesa → 19, Pagamento → 29, Não pagou → 28.
- **Etapa 20:** deixou de ser "Realizar Pagamento" e virou **Arquivamento do Processo**.
- **Etapa 19:** passou a ser o Parecer Jurídico (antes era a 23).
- **Etapa 16:** 2 tentativas valem só para a NP; no fluxo do Auto, 1 tentativa leva ao Edital.

**Pendências:**
- **Etapas sem uso:** resolvido em 14/10/2026 — 6, 7, 8, 9, 11, 12, 23, 27 e 32 saíram do código e do banco (ver "Etapas removidas do sistema"). A consulta ao Jurídico da antiga 32 virou o chat, com o botão de paralisar nas Etapas 5 e 13. A 26, que era "Fazenda Gera a Multa" sem tela, passou a ser a Análise para dar Desconto.
- **Perfil Fazenda:** ficou sem etapas quando a 26 virou Análise de Desconto. Definir o que ele faz ou removê-lo.
- **Permissões duplicadas:** `ETAPAS_POR_CARGO` existe em `solicitacoes.js` e em `etapa.js`; hoje estão iguais, mas é preciso mudar as duas juntas.
- **Chave do Supabase** repetida em `login.js` e `supabase-config.js`.
- Itens jurídicos a validar: ver o fim do [Anexo C](#anexo-c--pesquisa-argumentos-comuns-nas-defesas).

---

## Anexo A — Catálogo de infrações

"Quais dispositivos legais foram transgredidos?" (Etapa 1; pode marcar mais de uma):

| Infração | Código (subprocesso) |
|---|---|
| Falta de limpeza e conservação de imóvel não edificado | 120000232 |
| Inexistência de cercamento | 120000211 |
| Inexistência de passeio | 120000226 |
| Reincidência na inexistência de cercamento e/ou passeio | 120000228 |
| Reincidência na inexistência de passeio | 120000227 |
| Reconstrução de/ou reparo de muro | 120000229 |
| Reconstrução e/ou reparo de passeio | 120000240 |
| Má conservação de passeio | 120000241 |
| Limpeza de quintal | 120000233 |
| Obstáculos em calçadas | 120000237 |
| Água servida | 120000239 |
| Renovação de alvará ou estabelecimento sem alvará | 120000236 |
| Reparos por concessionárias | 120000234 |
| Piso tátil | 120000230 |
| Incompatibilidade do uso e ocupação do solo (antes ALVARA-PJ) | 120000242 |

---

## Anexo B — Textos-padrão

### Observação de reincidência (NP)

> Atenção: Na hipótese de reincidência, aplicar-se-á em dobro a multa
> respectivamente prevista no art. 4º da Lei 7.174/2010. Auto de Infração expedido
> anteriormente: nº [NÚMERO DO AUTO DE INFRAÇÃO] em [DATA DO AUTO DE INFRAÇÃO].

### Réplica (Etapas 5 e 13)

Igual ao Relatório de Vistoria (cabeçalho, numeração própria e imagens com legenda), com estas diferenças:
- **Não tem:** Protocolo/Denúncia/Comunicação Interna, Assunto, Processo nem campos de local da autuação.
- **Tem:** Autuado(a) (nome do contribuinte) e **PA** (obrigatório; reaproveitado do Relatório de Vistoria se já existir).

Texto inicial (dados preenchidos automaticamente):
> O contribuinte acima qualificado, com base no artigo 231 da Lei 6.907/08, diante da
> notificação XXXX, a qual afirma que o imóvel de sua propriedade, situado na Rua XX Nº XXXX,
> precisa da(s) seguinte(s) regularização(ões): (motivo, ex.: Limpeza / Inexistência de
> cercamento), cuja notificação foi enviada via Aviso de Recebimento (AR) no dia XX/XX/20XX,
> com vencimento dia XX/XX/20XX.

A data do AR vem da Etapa 16 e o vencimento, da Etapa 2. Em seguida, conforme a decisão:

| Decisão | Etapa 5 (dilação) | Etapa 13 (defesa) |
|---|---|---|
| Deferido | "Após análise da dilação informamos que seu pedido foi deferido. Sem mais para o momento, estamos à disposição para maiores esclarecimentos. Atenciosamente," | "Após análise da defesa informamos que seu pedido foi deferido. …" |
| Indeferido | "Após análise da defesa/dilação informamos que seu pedido foi indeferido, pois (motivo). Sem mais para o momento, estamos à disposição para maiores esclarecimentos. Atenciosamente," | "Após análise da defesa informamos que seu pedido foi indeferido, pois (motivo). …" |
| Para o gerente | "Senhora Gerente, Após análise da dilação informamos que não somos favoráveis à solicitação apresentada pelo contribuinte, pois (motivo). Encaminhamos o pedido para análise e resposta. Respeitosamente," | "Senhor(a) Gerente, Após análise da defesa informamos que **[não] somos favoráveis** à solicitação apresentada pelo contribuinte, pois (motivo). Encaminhamos o pedido para análise e resposta. Respeitosamente," (conforme Favorável / Não favorável) |

Depois da assinatura entram as imagens com legenda, se houver.

### Certidão (Etapa 10)

Com "O problema foi resolvido? = Sim", a última frase (depois da data da vistoria) passa a ser:
*"certificamos que houve o cumprimento da obrigação: …"*.

### Parecer, despacho, ofício à Fazenda e mensagem do protocolo

Ficam na tabela `modelos_parecer` e são editáveis
na própria tela. `texto_original` guarda a versão de fábrica, para "restaurar modelo".

---

## Anexo C — Pesquisa: argumentos comuns nas defesas

> Levantamento de 17/09/2026 (fontes públicas: jurisprudência, modelos de recurso,
> legislação e notícias de Divinópolis). **Não é orientação jurídica**: cada item precisa
> ser validado pelo jurídico da SEMAC antes de virar texto-padrão. ⚠️ = conferir o texto oficial da norma.

### C.1 Base legal

| Norma | O que diz (resumo) | Situação |
|---|---|---|
| Lei 6.907/2008 (Código de Posturas), art. 12 | Terrenos, edificados ou não, devem ser mantidos limpos, capinados e sem materiais nocivos | Texto no SAPL da Câmara |
| Lei 6.907/2008, art. 15 | "Proprietários, moradores ou ocupantes" devem manter quintais, pátios, terrenos e edificações limpos: o possuidor também responde | Texto no SAPL |
| Lei 6.907/2008, art. 18 | Multa de 4 a 10 UPFMD, em dobro na reincidência | ⚠️ confirmar a qual infração se aplica |
| Lei 7.174/2010, arts. 1º a 4º | Limpeza, cercamento e passeio de lotes; multa por metro linear de testada em UPFMD; reincidência em dobro (art. 4º) | Usada nos textos do sistema |
| **Lei 7.174/2010, art. 2º, IV** | Satisfeita a exigência da notificação/auto, a penalidade pode ser reduzida em até 50% | **Confirmado** (base dos modelos de parecer) |
| **Lei 7.174/2010, art. 2º** | Admite notificação por edital; inciso III fixa 15 dias para limpeza de imóvel não edificado | **Confirmado** |
| **Lei 7.174/2010, art. 3º, § 1º, IV** | Penalidade pela falta de limpeza adequada | **Confirmado** |
| **Decreto 17.326/2026** | Notificação geral (por publicação) dos proprietários, com o mesmo prazo da Lei; o parágrafo único do art. 1º dispensa a NP individual, sem eliminar a chance de regularizar antes da multa | **Confirmado** pelos modelos; texto oficial ainda não lido |

**Redução de 50%:** base no art. 2º, IV, da Lei 7.174/2010. Os modelos mostram que ela
**não é exclusiva da limpeza** (há modelos para limpeza, muro, passeio, reconstrução de muro
e de passeio). Definido em 22/09/2026: é de **exatamente 50%**.
A confirmar: há prazo limite para regularizar (as notícias falam em 90 dias após a autuação)?
A redução precisa ser pedida ou pode ser concedida de ofício?

### C.2 Argumentos mais comuns

🟢 costuma levar ao deferimento, se comprovado · 🟡 depende de prova ou análise · 🔴 em geral não afasta a multa

**A. Sobre os fatos**
| # | Argumento | Tendência | O que verificar | Encaminhamento típico |
|---|---|---|---|---|
| A1 | "Limpei dentro do prazo" | 🟢 se provado | Fotos/nota fiscal com data anterior ao fim do prazo; relatório do fiscal | Deferir, ou Fiscal (21) para vistoria |
| A2 | "Limpei depois do prazo / da multa" | 🔴 não anula | Data da regularização × data da autuação | Indeferir, aplicando a redução de 50% se regularizou em até 90 dias ⚠️ |
| A3 | "O terreno estava limpo, o fiscal errou" | 🟡 | Fotos do fiscal (presunção de veracidade do ato) | Fiscal (21) se houver dúvida; senão indeferir |
| A4 | "Terceiros jogaram lixo" | 🔴 | A obrigação é do responsável (art. 12) | Indeferir |
| A5 | "Chuva / mato cresce rápido" | 🔴 | — | Indeferir |

**B. Sobre quem responde**
| # | Argumento | Tendência | O que verificar | Encaminhamento típico |
|---|---|---|---|---|
| B1 | "Vendi o imóvel" | 🟡 | Matrícula. Contrato de gaveta não registrado em geral não afasta (TJPR) | Registro anterior à autuação → deferir e indicar o novo responsável; sem registro → indeferir |
| B2 | "Está alugado/cedido" | 🔴 | Art. 15 alcança proprietários, moradores e ocupantes | Indeferir |
| B3 | "O dono faleceu / inventário" | 🟡 | O espólio responde; conferir quem foi notificado | Gerência (22) para corrigir o autuado |
| B4 | "O lote não é meu / área pública / endereço errado" | 🟢 se provado | Inscrição, localização, cadastro | Deferir, ou Fiscal (21) para conferir |

**C. Sobre o processo**
| # | Argumento | Tendência | O que verificar | Encaminhamento típico |
|---|---|---|---|---|
| C1 | "Não recebi a notificação" | 🟡 | AR (16) e edital (17). Sem notificação válida, a multa é nula (TJMG) | AR efetivado → indeferir; sem prova → deferir |
| C2 | "O AR foi recebido por outra pessoa" | 🟡 | Quem assinou e em qual endereço | Caso a caso |
| C3 | "Fui notificado só por edital" | 🟡 | Edital só vale depois de tentar a notificação pessoal | Houve AR antes → indeferir; não houve → deferir |
| C4 | "O auto tem erro (metragem, valor, descrição, lei)" | 🟡 | Erro material se corrige; erro essencial pode anular | Gerência (22) para retificação |
| C5 | "O prazo foi curto" | 🔴 | Prazo previsto em norma (15 dias para limpeza ⚠️) | Indeferir |
| C6 | Defesa fora do prazo | — | Data de protocolo × prazo | Não conhecer (intempestiva) |

**D. Pessoais e de equidade**
| # | Argumento | Tendência | O que verificar | Encaminhamento típico |
|---|---|---|---|---|
| D1 | Doença, internação, idade, viagem | 🔴 legalmente | Documentos | Indeferir; mencionar redução/parcelamento se couber |
| D2 | "Não tenho dinheiro" | 🔴 | — | Indeferir; orientar sobre redução (⚠️ parcelamento) |
| D3 | "A multa é desproporcional" | 🔴 | Conferir testada e UPFMD | Erro de cálculo → Gerência (22); sem erro → indeferir |
| D4 | "Não sou reincidente" | 🟡 | Auto anterior citado no processo | Sem Auto anterior → corrigir valor (22) |
| D5 | Pedido expresso de redução de 50% | 🟢 se cumprir os requisitos | Regularização comprovada em até 90 dias ⚠️ | Deferir parcialmente (mantém a multa com redução) |

### C.3 Pendências para o jurídico validar

- [ ] Texto oficial do Decreto 17.326/2026 e regras exatas da redução.
- [ ] Prazo para apresentar defesa e a quem ela se dirige.
- [ ] Existe parcelamento da multa? Qual norma?
- [ ] A lista de argumentos cobre o que aparece na prática? O que falta?
- [ ] Os encaminhamentos (21, 22 ou 24) conferem com a prática da SEMAC?

### C.4 Fontes

- [Portal G37 — Divinópolis já aplica mais de 200 multas por lotes irregulares (Decreto 17.326/2026)](https://portalg37.com.br/divinopolis/divinopolis-ja-aplica-mais-de-200-multas-por-lotes-irregulares-penalidades-podem-chegar-a-r-11-mil/)
- [DiviNews — Prefeitura endurece fiscalização de lotes sujos (01/07/2026)](https://divinews.com/2026/07/01/prefeitura-endurece-fiscalizacao-de-lotes-sujos-e-lanca-aplicativo-para-denuncias-em-divinopolis/)
- [SAPL Câmara de Divinópolis — Lei 6.907/2008](https://sapl.divinopolis.mg.leg.br/ta/1108/text)
- [TJMG — Apelação 1.0000.23.268736-8/001](https://www5.tjmg.jus.br/jurisprudencia/relatorioEspelhoAcordao.do?inteiroTeor=true&ano=23&ttriCodigo=1&codigoOrigem=0000&numero=268736&sequencial=001&sequencialAcordao=0)
- [Conjur — Falta de limpeza de terreno após notificação dá multa (TJMT)](https://www.conjur.com.br/2009-fev-20/falta-limpeza-terreno-notificacao-prefeitura-multa/)
- [Jusbrasil — "multa limpeza de terreno"](https://www.jusbrasil.com.br/jurisprudencia/busca?q=multa+limpeza+de+terreno)
- [Jusbrasil — "limpeza de terreno - falta de notificação"](https://www.jusbrasil.com.br/jurisprudencia/busca?q=limpeza+de+terreno+-+falta+de+notifica%C3%87%C3%83o)
- [Modelo de recurso administrativo — multa por limpeza de terreno](https://recursos-modelo.com/modelo-recurso-administrativo-multa-limpeza-terreno/)
