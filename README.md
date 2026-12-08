# Thiago Viana Prado — Portfólio de IA e automação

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

### Contas em Dia — aplicativo Android para não esquecer contas

Cada conta (luz, água, internet...) tem 12 luzes, uma por mês: vermelha falta
pagar, verde pago. Mostra o dia do vencimento, avisa 3 dias antes e no dia,
guarda o comprovante (foto ou PDF) e faz backup de tudo em um arquivo. Os dados
ficam só no celular, sem cadastro e sem propaganda.

- Feito com o **Claude Code**.
- Passou por uma auditoria completa feita com a IA: privacidade das fotos
  (remoção da localização GPS), backup adulterado, celular sem espaço,
  acessibilidade.

| Início | Conta | Aviso no celular |
|---|---|---|
| <img src="imagens/contas-inicio.png" width="240" alt="Tela inicial com as luzes de cada conta"> | <img src="imagens/contas-conta.png" width="240" alt="Tela de uma conta com o vencimento"> | <img src="imagens/contas-aviso.png" width="240" alt="Notificação de vencimento"> |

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
