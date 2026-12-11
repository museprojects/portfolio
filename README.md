# Thiago Viana Prado — Portfólio de IA e automação

<img src="imagens/capa.png" width="880" alt="Portfólio de Thiago Viana Prado: os apps Tudo Verde e Dia Certo, 2 apps Android para a Google Play, mais de 900 testes automáticos e nenhum anúncio ou dado coletado">

Analista de Dados no Rio de Janeiro. Em paralelo, crio aplicativos, automações e
vídeos **trabalhando com agentes de IA**, principalmente o **Claude (Claude Code,
da Anthropic)** e o **Muse (Meta AI)**.

[LinkedIn](https://www.linkedin.com/in/thiagovprado/)

## Como eu trabalho

Eu não escrevo o código à mão: **automatizo o desenvolvimento com o Claude**.
O meu papel é o de dono do produto e de quem confere a entrega:

1. **Defino a ideia e as regras antes** (o que o app faz, o que ele nunca pode
   fazer, para quem é).
2. **Escrevo os pedidos (prompts)** em linguagem clara, com critérios de aceite.
3. **A IA planeja, programa, testa e publica** o código no GitHub.
4. **Eu uso como um usuário comum**, aponto o que está errado ou confuso e peço
   a correção.
5. Cada versão tem número, nota do que mudou e passa por uma **rotina de
   revisão** (todas as telas, celular deitado, letra grande, sem internet).

## Projetos

### Tudo Verde: Contas a Pagar — aplicativo Android (Google Play)

<img src="imagens/tudoverde-destaque.png" width="720" alt="Tudo Verde: suas contas do mês, todas em dia">

**Situação (dez/2026):** versão **1.0.0** aprovada pela Google Play e disponível
no **teste fechado** (a Play exige 12 testadores por 14 dias antes da loja aberta).
A página da loja, a classificação (Livre) e a política de privacidade estão no ar.

Abre e mostra na hora **quanto falta pagar no mês**, o que já foi pago e o que
venceu. Em "Paguei" o app pergunta se a pessoa pagou tudo ou outro valor. Débito
automático: lembra o dia e depois **pergunta** se o banco pagou (nunca marca
sozinho). Aceita compras parceladas e contas de só alguns meses (IPTU, IPVA).
Guarda o comprovante em foto ou PDF, recebido direto do app do banco pelo
"Compartilhar", e mostra quanto foi pago no ano, mês a mês. **Sem internet, sem
cadastro e sem anúncios**: os dados ficam no celular, com cópia de segurança em
um arquivo.

- Feito do zero com o **Claude Code**: a IA planejou, programou e testou; eu
  defini as regras, usei no celular e aprovei cada versão.
- **Qualidade:** 533 testes automáticos, auditoria final linha a linha antes da
  loja e conferência automática de compatibilidade com Android 8.
- **Publicação:** conta de desenvolvedor na Google Play, formulários de
  segurança dos dados, página da loja escrita para ser encontrada na busca,
  pacote assinado e teste fechado.
- [Política de privacidade (pública)](https://museprojects.github.io/tudo-verde-privacidade/)

| O mês | Pagou tudo? | Comprovantes | O ano |
|---|---|---|---|
| <img src="imagens/tudoverde-mes.png" width="200" alt="Tela do mês: quanto falta pagar, contas vencidas e próximas"> | <img src="imagens/tudoverde-pagar.png" width="200" alt="Ao tocar em Paguei, o app pergunta se pagou tudo ou outro valor"> | <img src="imagens/tudoverde-comprovantes.png" width="200" alt="Comprovantes em PDF guardados no mês"> | <img src="imagens/tudoverde-ano.png" width="200" alt="Quanto foi pago em cada mês do ano"> |

As telas usam contas de exemplo.

### Dia Certo: Lembretes e Remédio — aplicativo Android (Google Play)

<img src="imagens/diacerto-destaque.png" width="720" alt="Dia Certo: cada lembrete, no dia certo. Sem internet, sem cadastro, sem anúncios">

**Situação (dez/2026):** versão **1.0.0** pronta para o **teste fechado** da
Google Play, com a política de privacidade já publicada.

Um app só para tudo o que tem dia e hora: **remédio** (horários, dose e estoque,
com "Tomei" e "Adiar 10 min" no próprio aviso), **pílula** e outros
anticoncepcionais (cartela, aviso discreto como "Lembrete pessoal"), **ciclo
menstrual** (estimativa sempre em faixa de dias), **contas**, **vacinas** da
família e dos pets, **CNH, passaporte e garantias**, com fotos e PDFs guardados
junto. Calendário com uma cor para cada tipo, 6 temas e trava com PIN ou com o
desbloqueio do celular. **Sem internet, sem cadastro e sem anúncios**: tudo fica
só no celular.

- Feito do zero com o **Claude Code**, no mesmo método do Tudo Verde: eu defini
  as regras e o que o app nunca pode fazer; a IA planejou, programou e testou.
- **Avisos confiáveis:** aviso na hora marcada, pílula que avisa de novo até a
  pessoa tocar em "Tomei", conferência depois de reiniciar o celular e uma tela
  "Lembretes confiáveis" que mostra o que ajustar no aparelho e testa um aviso.
- **Qualidade:** 403 testes automáticos, auditoria completa com 198 defeitos
  corrigidos antes da loja e conferência automática do pacote da loja
  (assinatura, permissões e compatibilidade com Android 8).
- **Saúde e privacidade:** segue as regras da Play para apps de saúde (avisa que
  não é dispositivo médico e nunca fala em "dias férteis"); os dados de saúde
  nunca saem do celular; a tela de documentos guardados não aparece em prints;
  os textos da loja passam por um script que barra promessas médicas.
- [Política de privacidade (pública)](https://museprojects.github.io/dia-certo-privacidade/)

| Hoje | O que vai lembrar | Pílula | Lembretes confiáveis |
|---|---|---|---|
| <img src="imagens/diacerto-hoje.png" width="200" alt="Tela Hoje: semana no alto e os lembretes do dia, com os botões Paguei e Feito"> | <img src="imagens/diacerto-o-que-lembrar.png" width="200" alt="Escolha do que lembrar: remédio, pílula, ciclo, conta, vacina, documento, garantia, prova e outro"> | <img src="imagens/diacerto-pilula.png" width="200" alt="Cartela da pílula com os comprimidos tomados marcados"> | <img src="imagens/diacerto-lembretes-confiaveis.png" width="200" alt="Lembretes confiáveis: avisos ligados, aviso na hora certa e bateria liberada"> |

As telas usam dados de exemplo.

### Encontra — alertas de pessoas desaparecidas (em desenvolvimento)

**Situação:** a lista de pessoas desaparecidas depende de autorização do governo;
por enquanto os casos são exemplos fictícios. **Já ativos:** mapa de hospitais,
UPAs e Conselhos Tutelares e os números oficiais de desaparecidos por estado,
atualizados todo dia.

Aplicativo independente (não é do governo), **somente leitura**, sem conta e sem
rastreador, pensado para pessoas de idade: letra e botões grandes. A regra é usar
**só fontes oficiais**. Os casos mostrados nas telas são **fictícios**, marcados
como exemplo.

- Construído com o **Muse (Meta AI)** a partir dos meus prompts, e **conferido
  com o Claude** a cada entrega.
- **Automação:** um robô (GitHub Actions) copia todo dia as listas oficiais de
  hospitais, Conselhos Tutelares e números de desaparecidos. Esse repositório é
  público: [encontra-dados](https://github.com/museprojects/encontra-dados).

| Início | Ficha (exemplo) | Números por estado |
|---|---|---|
| <img src="imagens/encontra-inicio.png" width="240" alt="Tela inicial com casos fictícios"> | <img src="imagens/encontra-ficha.png" width="240" alt="Ficha fictícia marcada como exemplo"> | <img src="imagens/encontra-numeros.png" width="240" alt="Mapa do Brasil com casos por estado"> |

### Estúdio de animação e vídeos com IA

Produção de vídeos curtos automatizada: roteiro, personagens consistentes, vozes,
sincronia labial, animação, edição e **conferência de cada vídeo por script**
antes da entrega, com publicação no Instagram e no TikTok. Inclui vídeos lofi
gerados no meu próprio computador, comparando modelos de imagem e vídeo no
**ComfyUI** até escolher o que dava mais qualidade.

Ferramentas: Claude Code, ComfyUI, FFmpeg, Playwright, Git.

Para ver: [YouTube · Planeta Desenhos Musicais](https://www.youtube.com/@PlanetaDesenhosMusicais)
(músicas infantis) e [TikTok · @lofiplay_8](https://www.tiktok.com/@lofiplay_8)
(animações lofi).

### Central dos estúdios — painel para comandar os projetos

Uma tela, no computador ou no celular, onde escolho o projeto, escrevo o pedido e
converso com o agente de IA daquele projeto, acompanhando a fila, os últimos
vídeos e o consumo do plano de IA.

## O que eu levo disso

- Transformar uma necessidade mal definida em pedido claro para a IA.
- Automatizar tarefas repetitivas com agentes.
- Conferir o resultado em vez de confiar nele: testar, achar falhas e exigir
  correção.
- Cuidar de privacidade e segurança desde o começo.

---
O código dos aplicativos é privado. Posso mostrar em uma conversa.
