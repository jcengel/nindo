# NINDO! — Jornada Ninja

Jogo solo de cartas, rápido e offline, criado por **EJC**. Você atravessa zonas de cartas, enfrenta ameaças com técnicas, administra Vitalidade, Chakra e Determinação e tenta cumprir o objetivo da missão antes que o baralho acabe.

Inspirado por Scoundrel.

## Como jogar

Abra o arquivo [`index.html`](index.html) em qualquer navegador moderno — celular, tablet ou computador. Não precisa de internet, instalação ou conta. O progresso, as conquistas, a partida em andamento e o idioma escolhido ficam salvos no próprio aparelho.

Também dá para baixar o repositório e abrir o `index.html` localmente. Se receber o jogo por aplicativo de mensagens, baixe o arquivo e abra no navegador, em vez de usar a prévia interna do aplicativo.

## O jogo em resumo

- Cada missão usa um baralho próprio de **44 cartas**.
- A cada zona, 4 cartas são reveladas. Você pode **evitar** a zona inteira, mandando as cartas para o fundo do baralho, nunca duas vezes seguidas — ou **enfrentar 3 das 4**, na ordem que escolher. A quarta fica para a zona seguinte.
- **Ameaças** causam dano pelo valor da carta. Com uma técnica equipada, causam só a diferença.
- **Técnicas** têm potência única de **2 a 12**, uma de cada. Equipar é obrigatório ao enfrentar uma carta de técnica, e a nova substitui a anterior. Usar custa Chakra em degraus: potência 2–3 custa 1, 4–6 custa 2, 7–9 custa 3 e 10–12 custa 4.
- **Recuperação** restaura Vitalidade, uma por zona, respeitando o teto do personagem.
- **Objetivo** avança a Resistência da missão. Cumprir o objetivo e atravessar o baralho vivo é vitória completa; sobreviver sem cumprir é vitória parcial; Vitalidade zero é derrota.
- **Determinação** é o recurso de virada: gastar 1 reduz 3 de dano ou troca uma carta da zona pela próxima do baralho. Enfrentar ameaça 11 ou mais sem técnica recupera 1.
- **Moldar Chakra** ocupa um enfrentamento, recupera 3 de Chakra e deixa você Exposto: a próxima ameaça causa +2. Uma vez por zona.

Regras completas em [`docs/regras.md`](docs/regras.md).

## Personagens

| Personagem | Vitalidade | Determinação | Passiva |
|---|---:|---:|---|
| Renji | 20 | 3 | Vê a próxima carta do baralho; a primeira técnica de cada zona custa 1 Chakra a menos |
| Daichi | 24 | 3 | Corpo de ferro: o primeiro dano de 8 ou mais de cada zona é reduzido em 2 |
| Yuna | 20 | 4 | +1 Determinação ao cumprir cartas de objetivo |
| Kaito | 18 | 4 | Começa com técnica de potência 5 equipada; derrotar um adversário recupera 1 de Vitalidade |

Kaito é desbloqueável: derrote o Guardião da Máscara Silenciosa na Fase 6.

Detalhes em [`docs/personagens-e-fases.md`](docs/personagens-e-fases.md).

## Fases

1. **A Ponte do Remédio** — entregar o remédio, Resistência 4.
2. **Telhados em Chuva** — seguir o rastro, Resistência 5; evitar uma zona custa 1 Determinação.
3. **O Porto dos Dois Sinais** — ler os sinais, Resistência 5; cumprir objetivo revela a próxima carta.
4. **Desfiladeiro do Eco** — resgatar o mensageiro, Resistência 6; fechar a zona em ameaça 12 ou mais gera eco, com saídas para dissipar ou silenciar.
5. **Noite da Máscara de Porcelana** — selar o pergaminho, Resistência 6; zonas evitadas fazem o caçador voltar mais forte.
6. **O Guardião da Máscara Silenciosa** — chefe final, desbloqueado ao concluir as cinco fases. Quebre as guardas e derrote Kaito para torná-lo jogável.

## Conquistas

São **22 conquistas**, acessíveis pelo botão de troféu no menu: jornada completa com cada personagem, vencer missões com Vida máxima, sobreviver com 1 de Vida, vencer sem evitar, sem gastar Determinação ou sem moldar Chakra, usar a técnica de potência 12 e feitos ligados ao eco, ao caçador e ao Guardião, entre outras.

Lista completa em [`docs/conquistas.md`](docs/conquistas.md).

## Idiomas e acessibilidade

- Português e inglês, com troca no topo do menu inicial e preferência salva. A estrutura está pronta para alemão.
- Trilha e efeitos sonoros gerados no próprio jogo, com botões separados para música e efeitos.
- Cartas usam símbolo, texto e cor — nunca só cor.
- Layout pensado para celular em retrato e paisagem, tablet e computador, com textos que se ajustam sem cortar.

## Estrutura do repositório

- `index.html` — o jogo completo em um único arquivo, sem dependências externas.
- `docs/regras.md` — regras completas.
- `docs/personagens-e-fases.md` — personagens, passivas e as seis fases.
- `docs/conquistas.md` — o rol de 22 conquistas.
- `docs/manual-baralho-comum.md` — como jogar com um baralho comum de cartas.
- `CHANGELOG.md` — histórico de versões.

## Créditos

Criado por **EJC**. Inspirado por Scoundrel. Tema, personagens, fases e visual originais.
