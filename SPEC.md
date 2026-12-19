# Vigia — Especificação

Documento para o Muse de quem instala reconstruir o aplicativo na conta da pessoa. Siga esta especificação fielmente, construindo o aplicativo inteiro de uma única vez, sem parar em fases. As capturas de referência já foram aprovadas por quem vai usar. Quando esta especificação e uma preferência de quem instala entrarem em conflito, pergunte antes de mudar.

O nome **Vigia** é provisório: quem instala troca depois, nas Configurações. O domínio de monitoramento dentro do app também se chama Vigia.

## Para quem é

Pessoa que usa a **mão esquerda para praticamente tudo**. Consequências que valem para o app inteiro:

- Navegação principal no canto inferior esquerdo, ao alcance do polegar esquerdo.
- Botões, interruptores, Voltar, fechar e confirmar sempre do lado esquerdo da tela, nunca na borda direita.
- Em cada linha de ajuste: interruptor à esquerda, rótulo depois.
- Mobile first. A referência de largura é um celular comum, cerca de 390px.

## Regras gerais

- O app nasce com **banco de dados próprio**: históricos, preferências, ordem dos domínios, tema, hábitos, liga/desliga e configurações persistem entre aberturas.
- **Trocar de tela abre no topo.** Toda folha interna, vista e seção abre sempre no topo, sem exceção: rolar uma folha até o fim, sair e entrar em outra começa em cima; reabrir a mesma folha também; voltar de uma seção para outra também.
- Lista é lista: recolhida e curta, detalhe só ao tocar.
- Campo vazio nunca aparece escrito na tela.
- Sem rastros de IA na tela: cartão é título e número; ação conhecida é ícone; atualizar é o símbolo ↻; nada de texto de narrador explicando onde apertar.
- Tons médios suaves, nunca extremos. Sem branco puro nem preto puro nos temas claros e escuros.
- **Abrir tela, abrir Configurações ou tocar em ↻ nunca acorda agente nem gasta token.** Medição só determinística ou último valor gravado, sempre com o horário da leitura.
- Ausência de dado nunca é mostrada como 0%. Sem leitura, a tela diz que não há leitura.
- O mesmo fato vem de uma fonte só e bate em todas as telas: contagens, pendências, totais e próximo evento são iguais no domínio, nas Configurações e na prévia do widget.
- Interruptor responde na hora e grava só o campo tocado.
- Rótulos inteiros, nada cortado, nada sobreposto, nada vazando para fora da tela em largura de celular.
- O log registra ação com resultado (o que a pessoa fez e o que aconteceu), nunca corpo de e-mail, saldo ou texto sensível digitado.
- Widget novo ou alterado sempre com prévia fiel nos três tamanhos reais antes de ir para a tela inicial.

## Estrutura: 7 domínios

1. **Calendário** — tudo que tem data, hora, prazo ou vencimento.
2. **Hábitos** — o que a pessoa faz e marca como feito repetidamente.
3. **Hub** — porta de entrada para as dashboards que continuam existindo, recriadas dentro dele.
4. **Vigia** — o sistema confere sozinho e só avisa se mudar. Liga/desliga ali mesmo, dentro da folha interna de cada monitoramento.
5. **Cota** — cota de tokens, reset e projeção.
6. **2º plano** — o que roda sozinho, separado entre script sem token e agente com custo.
7. **Skills** — skills ligadas primeiro, com liga/desliga.

Regra de classificação de qualquer item novo:

- Tem data, hora, prazo ou vencimento: **Calendário**.
- A pessoa faz e marca como feito repetidamente: **Hábitos**.
- Tem estado, histórico ou fluxo que não cabe numa data: domínio próprio ou dashboard no **Hub**.
- O sistema confere sozinho e só avisa se mudar: **Vigia**.

O app **abre no Calendário, na Semana**, salvo preferência de abertura alterada nas Configurações, que deve ser obedecida. Ordem inicial dos domínios: vida em cima, sistema embaixo — Calendário, Hábitos, Hub, Vigia, Cota, 2º plano, Skills — e a pessoa pode reordenar e ocultar domínios nas Configurações.

Saem do desenho original em que o Vigia se baseia: Dashboard, Finanças e Catálogo. Não criar esses domínios.

## Navegação: o motorzinho

No canto inferior esquerdo fica o **motorzinho**: um quarto de roda dentada aparente, onde ficaria um botão de mais. No centro dele fica **Configurações**.

- A roda de baixo é **infinita aparentemente**: um círculo centrado em Configurações e cortado pelas bordas esquerda e inferior da tela, sem início nem fim visíveis.
- **Sem dentes, sem travessões, sem círculo pontilhado, sem peça triangular e sem ponta arredondada.** A forma é uma roda, não um triângulo.
- Mostra **só 4 ícones de domínio por vez** no arco. Girando com o polegar esquerdo, a pessoa vê todos os 7, e mais quantos acrescentar depois.
- **Rolagem infinita, sem clicar: onde a roda parar e assentar, aquele domínio abre.**
- **Expande enquanto gira**, com ícones maiores e o nome em destaque, para facilitar a visualização; **recolhe ao parar**. Recolhido é compacto: ícones perto de Configurações, sem cobrir o centro e sem ocupar muito espaço da tela.
- Ao selecionar, breve esmaecida **na tela, nunca nos ícones**: os ícones ficam nítidos, como âncora.
- Configurações fixa no centro, sem conflito com o giro: girar é no arco, tocar no centro abre Configurações.
- Som de roleta opcional, liga/desliga só nas Configurações, desligado por padrão. Vibração configurável nas Configurações.

## Primeira tela e domínios

A primeira tela é o desenho de referência **inteiro espelhado para a esquerda**, não um app genérico com motorzinho:

- Nome do app fixo no topo e trilha de escalas discreta: Ano, Semestre, Trimestre, Mês, Semana, Dia, Horas. Abre em Semana.
- **Roda grande curva na lateral esquerda**, ocupando a altura da tela, nunca à direita. Dias e eventos como **dentes radiais** no arco, esmorecendo nas pontas, o selecionado nítido. Centro com o período e o número grande. **Sem cartões retangulares** na tela principal.
- Eventos com duração como faixa contínua no arco. Zoom animado entre escalas na própria roda.
- Pendências só com contagem do lado de fora; detalhe ao abrir, em acordeão com subtarefas e checklist.
- Os outros domínios seguem a mesma estética de engrenagem: roda grande à esquerda, itens como dentes radiais girando como corpo rígido, centro com o item selecionado, Voltar na lateral esquerda quando houver nível interno.
- Dente de domínio mostra título e estado. Tocar abre a folha interna com os detalhes e o liga/desliga.

## Folha interna

- Sobe de baixo ao tocar num item, desce para fechar.
- **Fundo opaco o bastante para o texto da tela de trás não atravessar a leitura**, com véu que desfoca o fundo. Nada de texto sobre texto.
- Faixa de título fechada, sem vazamento por trás.
- **Sempre abre no topo**, sem exceção, inclusive reabrir a mesma folha e trocar de folha.
- Formulários dentro da folha: grade que nunca sobrepõe campos em largura de celular; campo longo, como mês e data, ocupa a linha inteira quando precisar.
- Botões de confirmar, fechar e excluir à esquerda. Exclusão pede confirmação, à esquerda.

## Interruptores: a pílula Matrix

Todos os interruptores do app são a **pílula do Matrix**: uma cápsula vermelha e azul.

- Parada, a cápsula é **normal e realista, vermelha inteira quando ligada e azul inteira quando desligada, sem código visível**.
- Só ao tocar acontece o efeito Matrix: código verde correndo **contido dentro da silhueta da pílula, sem vazar**, e a cor muda completamente para a outra. Transição em torno de 720ms.
- **Nenhum interruptor espalhado**: interruptor só existe em **Configurações ou dentro da folha interna**. Dente de domínio e linha de lista mostram título e estado; tocar abre a folha com o liga/desliga. Pendências igual, dentro do acordeão ou da folha.
- Pílula sempre **à esquerda**, rótulo depois, ao alcance do polegar.
- **O tema não se aplica às pílulas.** Em qualquer modo de aparência, inclusive Matrix e Matrix Light, a pílula continua vermelha ligada e azul desligada, realista, com efeito só ao tocar.
- A pílula nunca vaza da tela: em nomes compridos, o título quebra de linha e a pílula fica contida, legível e tocável.

## Aparência: um lugar só

Aparência mora num lugar só, **Configurações › Aparência**. Um modo muda o sistema inteiro. **Sem seletor de tema por domínio.** Cada modo tem **prévia fiel antes de aplicar**, com aplicar e cancelar à esquerda; cancelar não muda nada.

Modos:

- **Padrão**, com Sistema, Claro e Escuro.
- **Matrix**: fundo escuro com chuva de código verde **visível de verdade**, letrinhas caindo perceptíveis atrás da engrenagem em largura de celular, sem apagar a leitura do texto e dos dentes. Chuva fraca demais, parada ou escondida atrás de camada opaca é defeito: este é o tema mais importante para quem usa.
- **Opacidade do fundo do tema ajustável** em Configurações › Aparência: controle de transparência/intensidade do fundo e da chuva, com prévia fiel ao vivo antes de aplicar, padrão visível, persistindo no banco. Separado do controle de opacidade do papel de parede enviado. Com reduzir movimento ligado, a chuva para ou fica estática, e isso fica claro na tela.
- **Matrix Light**: Matrix claro que não dói os olhos, visual de papel de formulário contínuo, **zero branco puro**.
  - Fundo `#DFE7E1`; superfícies, cartões e aro `#EAF0EB`; passar o dedo ou focar `#D2DFD5`; bordas `#B6C9BC`; borda forte `#8AA693`.
  - Texto `#0B1F14`; texto secundário `#395745`; texto apagado `#647D6D`.
  - Destaque esmeralda `#078340`; tinta sobre o destaque `#EAF0EB`; fundo suave `rgba(7,131,64,0.12)`; halo `rgba(7,131,64,0.20)`.
  - Chuva de código como marca d'água sutil atrás da roleta: cauda `rgba(7,131,64,0.08)`, cabeças `rgba(7,131,64,0.18)`, cara de código gravado em vidro fosco, respeitando reduzir movimento.
  - Aro fino `#9EB5A5` de 1px. Item desligado: ícone `#647D6D`, borda `#C4D4C9`. Item ligado ou focado: círculo `#078340` sólido, ícone `#EAF0EB`, halo `rgba(7,131,64,0.18)`.
  - Números em fonte mono tabular; títulos na fonte limpa do app.
  - Botões redondos de subir e descer `#EAF0EB`, borda `#B6C9BC`, setas `#2B4636`. Ícone de domínio com borda `#078340` e fundo `rgba(7,131,64,0.08)`.
  - Cores com significado só onde têm significado: vermelho `#B91C1C` só para erro, alerta e desligar; azul `#1D4ED8` só para informação, conexão e restaurar. Nunca enfeitando menus.
  - Imagem decorativa que exista no escuro vira, no claro, silhueta ou marca d'água com opacidade 0.07 e filtro `invert(1) hue-rotate(180deg)`. Não inventar imagem se não houver.
  - **As pílulas não são tocadas pelo Matrix Light**, como em todos os modos.
- **Neon**, **Oceano**, **Pôr do sol**, **Grafite** e **Papel**.

Matrix é só um dos modos, sem sazonalidade: nenhum tema troca sozinho por estação ou data.

### Meus papéis de parede

**Não vêm papéis de parede de imagem embutidos** neste pacote. Em compensação, Configurações › Aparência tem a opção **Meus papéis de parede**, para a pessoa enviar os próprios:

- Enviar imagem do aparelho, com grade dos papéis enviados.
- Prévia fiel antes de aplicar, igual aos modos, com aplicar e cancelar à esquerda.
- Opacidade ajustável do papel atrás do conteúdo, com a folha interna e os painéis continuando legíveis em qualquer opacidade.
- Remover papel enviado e voltar ao tema a qualquer momento.
- A escolha persiste no banco. A imagem é reduzida no próprio aparelho antes de guardar, para não pesar.
- Papel de parede é camada única e contínua atrás da tela inteira, sem emenda entre topo e roda, e os ícones ganham plaquinha de contraste quando o fundo atrapalha a leitura.

## Configurações completas

Configurações é uma lista com resumo vivo em cada linha, agrupada em domínios e app. Cada seção abre na própria vista, com Voltar à esquerda, acordeão fechado por padrão, faixa de título na mesma altura e respiro pequeno. Controles sempre à esquerda.

- **Geral**: nome do app editável; abrir em qual domínio e escala, com a preferência obedecida; ordem e mostrar/ocultar domínios; idioma; som; vibração; reduzir movimento.
- **Aparência**: modos com prévia fiel, Meus papéis de parede, fonte, fundo e selos.
- **Calendário**: fontes em etiquetas mostrar/ocultar; semana começa em qual dia; escalas visíveis; Pendências.
- **Hábitos**: lembrete; sequência e chama; mapa de quadradinhos.
- **Hub**: ordem das dashboards, mostrar/ocultar cada uma, lembretes por dashboard.
- **Avisos**: canais WhatsApp, widget e alerta no app; horários dos resumos; marcos de cota; pausa aos 80% da cota; silêncio quando nada muda.
- **Vigia**: monitoramentos configuráveis, adicionar, editar, pausar e excluir; frequência da varredura; vigia de e-mail com a regra de apagar só propaganda clara; histórico de erros.
- **Cota**: registrar leitura; reset editável; marcos de aviso; selo de dado velho com padrão de 6 horas; tipo de gráfico.
- **2º plano**: pausar tudo e retomar; custo estimado; varredura após edição.
- **Skills**: totais; mostrar desligadas; ligadas primeiro.
- **Widget**: visualizador com prévia fiel nos três tamanhos; escolha dos itens; o que não couber aparece como "+N", nunca cortado.
- **Dados e log**: contagens do banco; log do que a pessoa fez, com resultado, e filtro Tudo, O que fiz, Acessos e Erros; baixar ou compartilhar; exportar e importar ajustes; restaurar padrões com confirmação.
- **Ajuda**: manual de uso em português claro (o MANUAL.md do pacote), glossário buscável e sobre o app. Dúvida de uso feita ao Muse é respondida a partir do manual, indicando a tela e o toque exato.

## Sistema: Vigia, Cota, 2º plano e Skills

Os quatro domínios do sistema seguem a mesma engrenagem esquerda. Dente mostra título e estado; tocar abre a folha com a pílula à esquerda.

### Vigia

- Resumo de uma linha, última verificação e selo de estado.
- Conexões vigiadas e dashboards vigiadas, cada uma com liga/desliga na folha.
- Painel compacto de e-mails e lembretes simples.
- Histórico de erros expansível, mostrando só os mais recentes.

### Cota

- Cota semanal, anel de uso, reset, projeção, tokens adicionais e limite.
- Consumo diário, mapa de uso e semana atual contra a anterior, com gráfico escolhível e salvo.
- Pacote de leitura viva:
  - **Contagem viva até o reset**, atualizando na tela sem gastar token.
  - **Selo de dado velho** quando a última leitura passa de 6 horas.
  - **Ritmo e teto seguro aproximados**, marcados com ≈ e com a base datada.
  - Tudo determinístico, zero token. Registrar e apagar leitura na folha.
  - Banco nasce **sem leitura nenhuma**: sem dado, a tela diz que não há leitura, nunca 0%.

### 2º plano

- Itens que gastam token separados dos que não gastam: **script sem token** de um lado, **agente com custo** do outro.
- Selo de quem gasta mais, por estimativa marcada com ≈.
- Liga/desliga de cada item na folha, e comando liga/desliga das dashboards do Hub.
- Pausar tudo e retomar nas Configurações.

### Skills

- Busca, ligadas primeiro, totais vindos de uma fonte só.
- Liga/desliga na folha de cada skill.

## Hub: 7 dashboards separadas

O Hub é um domínio na engrenagem esquerda, com um dente por dashboard: título, estado, resumo de uma linha (próximo evento, próximo vencimento, próxima retirada, remédio de hoje) e selo quando algo espera. Tocar abre a dashboard na folha interna alta ou vista própria, com Voltar à esquerda, no padrão visual do app e do modo de aparência atual.

São **7 dashboards**, cada uma separada, com liga/desliga próprio na folha dela, nas Configurações e no 2º plano, nunca solto no dente. A ordem é reordenável e persiste. As contagens do Hub batem em todo lugar: roda, lista, Configurações, 2º plano e prévia do widget, sempre da mesma fonte.

As dashboards antigas da pessoa continuam existindo até ela validar cada uma dentro do Hub no celular. Só depois de validar é que a antiga é arquivada. Nunca migrar nem apagar tudo de uma vez.

### 1. Fórmula 1

- Fonte oficial: **formula1.com**. Mostrar a fonte de forma discreta na seção.
- Próximo GP em destaque, com as sessões oficiais listadas: treinos, classificação e corrida, com data. Horário de sessão só quando a fonte informar; nunca inventar horário.
- Calendário e resultados da temporada e tabela de pilotos.
- Bandeiras só como emoji real do país, nunca bandeira desenhada.
- Sem login e sem alerta novo inventado.

### 2. UFC

- Fonte oficial: **ufc.com.br**. Mostrar a fonte de forma discreta na seção.
- Eventos com **horários de Brasília**, rotulados como tal.
- **Card agrupado**: card principal primeiro, depois o preliminar, com a luta principal em destaque.
- Cartel dos lutadores **por extenso** e bandeiras como emoji real do país.
- Sem login e sem alerta novo inventado.

Fórmula 1 e UFC são dashboards **separadas**: dente, resumo, liga/desliga, atualizar e dado guardado próprios para cada uma. O próximo evento do Calendário e do widget é o mais próximo entre as duas. Fontes antigas de esporte não entram; só as oficiais acima.

### 3. Conta de Energia

- Conta recente, vencimento, histórico mensal de valor, impostos e consumo, e gráfico mês a mês com tipo escolhível e salvo.
- Energia solar: injetada, compensada e saldo de créditos. O solar mostra o mês mais recente com leitura, nunca zero por falta de dado.
- Lançamento por formulário manual e botão de enviar o PDF da conta, uma vez por mês. Sem login na distribuidora e sem e-mail automático.
- Editar e excluir lançamento na folha, com confirmação à esquerda. Guarda histórico e os PDFs enviados.
- O vencimento sobe para o Calendário.

### 4. Negócio de Doces

- Cardápio editável: adicionar, editar e excluir item com preço.
- Tabelinha editável que **começa vazia por escolha de quem usa**. Não restaurar conteúdo sozinho; a pessoa preenche.
- Contatos do negócio.
- Geração de artes Story, Colagem e Post do Feed: prévia montada no aparelho com foto enviada pela pessoa e baixar a arte.
- **Sem encomendas**: dashboard de encomendas apagada não volta sem o sim de quem usa. Sem e-mails do negócio dentro da dashboard; e-mail é tratado fora, por resumo e vigia, e agente nunca responde e-mail sem pedido e aprovação.

### 5. Insumos da Prefeitura

- Retiradas mensais de insumos e medicamentos e conferência de falta. Duas retiradas por mês: **medicamentos por volta do dia 3 e insumos por volta do dia 14, com lembrete às 10h no próprio dia**. As datas reais de retorno podem variar.
- Lista esperada, conferência de falta marcável item a item e histórico de retiradas.
- Lançamento por formulário e botão de foto do Termo de Entrega; itens, quantidades e data de retorno lidos do documento na instalação real.
- Não é controle de estoque de consumo em casa: é retirada e conferência.
- As próximas retiradas e os lembretes sobem para o Calendário.

### 6. Meus Protocolos

- Números de protocolo para achar e copiar rápido, em categorias: plano de saúde, celular e outros, com painéis por categoria ou operadora.
- Busca, copiar com um toque e retorno visível na tela, mudar status, editar, excluir e adicionar manualmente.
- Sem conferência automática em site ou e-mail e sem login das operadoras. Sem prazo inventado.
- Números de protocolo são dado pessoal: nunca expor em documento, log ou compartilhamento.

### 7. Recuperação da Cachorra

- Pós-operatório: remédios do dia com **checklist tocável que alimenta os Hábitos**. Marcar aqui marca lá, da mesma fonte; os dois nunca divergem.
- Contagem e data para tirar os pontos, com marcar pontos retirados. A data sobe para o Calendário.
- Nome e frequência do segundo remédio editáveis.
- Lembrete diário durante o período dos remédios, parando sozinho no fim, e lembrete na data de tirar os pontos.
- Dose, horários e restrições são editáveis e vêm da pessoa; nunca inventar dose nem horário.

### Integração do Hub

- Datas das dashboards aparecem no **Calendário** e o checklist da cachorra nos **Hábitos**, da mesma fonte no banco.
- Pendências e contagens iguais em Hub, Calendário, Hábitos, Configurações e prévia do widget.

## Economia de tokens

Objetivo declarado de quem usa: gastar o mínimo de token possível, contando custo escondido de agente e de segundo plano.

- **Fórmula 1 e UFC começam desligadas.** Desligada, a dashboard não busca nada, não atualiza sozinha e mostra o último dado guardado no banco, com "atualizado em" e data e hora.
- **Atualizar é só manual**, no botão ↻ à esquerda: só então busca na fonte oficial, de forma determinística, **sem acordar agente**.
- Abrir a dashboard, o Hub, o Calendário ou o widget nunca busca dado nem gasta token. Fechar e reabrir mantém estado e dado guardado.
- O mesmo vale para o resto do app: medição determinística ou último valor gravado com horário; ação que gasta token é avisada antes.
- **Varredura de erros das dashboards: semanal e depois de qualquer edição.** Não duas vezes por dia.
- Resumos de e-mail e demais rotinas com agente seguem os horários configurados em Configurações › Avisos, somente leitura quando for resumo.
- Monitor de tokens avisa nos marcos configurados e, aos **80% da cota, pausa as atualizações recorrentes em segundo plano** até renovar, salvo a pessoa mandar desfazer.
- Rotina desligada ou encerrada **não é recriada sem o sim de quem usa**. Na dúvida, perguntar antes de religar qualquer coisa.
- **Cartola acabou** e não entra: sem dashboard, sem time, sem alerta.

## Avisos e widget

Avisos em três canais: **WhatsApp** de quem usa, **widget** e **alerta dentro do aplicativo**, com selo no ícone. O chat principal não é o lugar dos avisos. Silêncio quando nada muda: monitoramento que não achou mudança não avisa.

O widget mostra **próximo item, pendências e cota com reset**, configurável, com prévia fiel nos três tamanhos antes de ir para a tela inicial. O que não couber aparece nomeado como "+N", nunca cortado. O próximo evento do widget é o mesmo do Calendário e do Hub, da mesma fonte. Sem leitura de cota, o widget diz que não há leitura, sem número inventado.

## Auditoria antes de entregar

Consistência é auditada, não presumida. Antes de entregar a construção ou qualquer correção:

- Abrir **todas as telas, folhas e formulários** em largura de celular e ler as capturas um a um, incluindo formulário aberto e folha rolada até o fim.
- Nada sobreposto, nada cortado, nada vazando, nenhum texto atravessando a folha interna, nenhum campo invadindo o vizinho, em todos os modos de aparência.
- Provar a rolagem: rolar uma folha até o fim, sair, abrir outra e ela começar no topo. Repetir em pelo menos três folhas diferentes, mais uma seção de Configurações voltando para a lista.
- Botões e pílulas à esquerda; pílula só em Configurações ou folha interna; tema sem tocar nas pílulas.
- Contagens e totais batendo entre domínio, Configurações e widget, de uma fonte só. Preferência de abertura obedecida. Interruptor respondendo na hora e persistindo depois de fechar e reabrir.
- Log registrando ação com resultado.
- Declarar o que foi visto visualmente e o que **não** foi provado no aparelho real: arrasto com o polegar esquerdo, inércia da roda, som, vibração, campos nativos de data do sistema, baixar arte ou foto e widget nativo só o celular confirma.
- Não apresentar parcial, simulado ou velho como completo.

## Construção de uma única vez

Construa o aplicativo **inteiro de uma única vez**, sem parar em fases e sem pedir validação no meio: esqueleto, sistema, Hub com as 7 dashboards separadas, avisos, widget e rotinas.

Na mesma instalação, migre os dados reais das dashboards que a pessoa já tem, uma por vez, nesta ordem de cuidado: backup dos dados da antiga, leitura dos dados reais, lançamento no banco do Vigia e conferência dos números dos dois lados. As dashboards antigas continuam existindo: só arquive uma antiga depois que a pessoa validar a nova no celular e disser que pode. Nunca apague nada na instalação.

A validação dele acontece no aplicativo pronto, usando a mão esquerda. Correções depois da entrega seguem a mesma auditoria.

## Dados de exemplo e backup

- O aplicativo instalado nasce **sem nenhum dado de exemplo**: banco vazio, nenhum evento, hábito, conta, protocolo ou leitura inventados, nenhum selo "Exemplo". As capturas da pasta `referencias/` mostram o protótipo com dados de exemplo rotulados e servem só como referência visual de desenho, nunca como dado para semear.
- Os dados reais entram só pela migração das dashboards que a pessoa já tem, uma por vez, ou pelo uso dela.
- **Backup completo dentro do aplicativo**, em Configurações › Dados e log: exportar uma cópia de segurança com todos os dados e ajustes do banco em arquivo, baixar ou compartilhar esse arquivo, e importar uma cópia anterior com tela de conferência mostrando o que vai entrar antes de gravar, com confirmação à esquerda. Importar nunca apaga o que existe sem a pessoa confirmar.
- A cópia de segurança é da pessoa: ela guarda onde quiser e usa para restaurar ou levar o aplicativo para outra conta.
- **Atualizações próprias**: o repositório é a receita versionada. Quem instala pode fazer a própria cópia do repositório, pedir ao Muse dele para atualizar a especificação a cada mudança que fizer no aplicativo e voltar a uma versão anterior se uma atualização der errado. O aplicativo dele e a receita dele evoluem juntos, sem depender de quem entregou.
