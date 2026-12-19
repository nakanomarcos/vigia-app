# Vigia

O Vigia é um aplicativo pessoal que junta, numa tela só, a vida e o sistema de quem usa: calendário, hábitos, as dashboards que a pessoa já tem, o monitoramento das conexões e rotinas, a cota de tokens, o que roda em segundo plano e as skills.

Ele foi desenhado para quem usa a **mão esquerda para praticamente tudo**. Por isso a navegação fica no canto inferior esquerdo, ao alcance do polegar esquerdo, e todos os botões e interruptores importantes ficam do lado esquerdo da tela. Nada essencial mora na borda direita.

O nome **Vigia** é provisório. Quem instala pode trocar o nome quando quiser, nas Configurações.

## O que tem dentro

- **7 domínios**: Calendário, Hábitos, Hub, Vigia, Cota, 2º plano e Skills. O app abre no Calendário, na Semana.
- **Motorzinho** no canto inferior esquerdo: uma roda que gira com o polegar, mostra 4 ícones por vez e abre o domínio onde ela parar, sem precisar clicar.
- **Hub** com 7 dashboards separadas: Fórmula 1, UFC, Conta de Energia, Negócio de Doces, Insumos da Prefeitura, Meus Protocolos e Recuperação da Cachorra.
- **Temas** para o app inteiro, incluindo Matrix e Matrix Light, com prévia fiel antes de aplicar. Não vêm papéis de parede de imagem embutidos, mas existe a opção **Meus papéis de parede** para enviar os próprios.
- **Economia de tokens** como regra: abrir tela nunca busca dado nem acorda agente; atualizar é manual, no botão ↻, de forma determinística.

A especificação completa está em [SPEC.md](SPEC.md). Os nomes das peças da tela, em português claro, estão em [GLOSSARIO.md](GLOSSARIO.md).

## Como instalar

A instalação não é baixar um programa pronto. Quem instala cola o link deste repositório e a mensagem do [PROMPT.md](PROMPT.md) no próprio Muse, e o Muse **reconstrói o aplicativo a partir da SPEC**, na conta da pessoa, com banco de dados próprio e vazio.

Isso significa três coisas:

1. Instalar **custa tokens de quem instala**, porque é uma construção, não um download.
2. O app nasce **vazio**: nenhum dado de outra pessoa vem junto. Os dados reais são migrados depois, um por vez, a partir do que a pessoa já tem.
3. As dashboards e rotinas que a pessoa já usa **continuam existindo** até cada uma ser validada dentro do Vigia. Só depois de validar é que a antiga é arquivada.

## Fases da instalação

A construção é feita em fases, com validação no celular entre uma e outra. Não construir tudo de uma vez.

1. **Esqueleto**: motorzinho, Calendário/Semana, Hábitos, Configurações, temas e interruptores, com banco de dados próprio.
2. **Sistema**: Vigia, Cota, 2º plano e Skills de verdade, Configurações completas e a prévia do widget.
3. **Hub**: as 7 dashboards recriadas uma por vez, migrando os dados reais de cada uma, validando no celular antes de arquivar a antiga.
4. **Entrega**: avisos no WhatsApp, widget de verdade e rotinas ligadas, com o teste final usando a mão esquerda.

Critério de sucesso da primeira fase: girar o motorzinho com o polegar esquerdo, parar no domínio e ele abrir, sem clicar e sem brigar com o botão de Configurações no centro.

## Arquivos deste pacote

- `README.md` — este arquivo.
- `SPEC.md` — a especificação completa do aplicativo. É o documento que o Muse de quem instala deve seguir.
- `PROMPT.md` — a mensagem pronta para colar no Muse, com o link do repositório.
- `GLOSSARIO.md` — os nomes das peças da tela em português claro.

Nenhum arquivo deste pacote contém dado pessoal, senha, número de protocolo ou valor de conta.


## Referências e conferência

- A pasta `referencias/` traz capturas reais do protótipo em largura de celular. Compare cada tela construída com a captura correspondente. As capturas mostram dados de exemplo rotulados só como desenho: o aplicativo instalado nasce sem nenhum dado de exemplo.
- O arquivo `CONFERENCIA.md` é a lista de testes obrigatória antes de entregar cada fase, incluindo backup completo dos dados e ajustes.
- Quem instala pode fazer a própria cópia deste repositório e atualizar a especificação a cada mudança, guardando o caminho de volta a uma versão anterior.
