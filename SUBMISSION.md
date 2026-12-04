# HW7 — Part A: State and Action Analysis

## 1. Blackjack

### Game description
Blackjack is a card game. The player's goal is to get a card total as close to 21 as possible without going over 21.

- **Hit** — draw another card.
- **Stick** — stop drawing cards.
- The dealer plays after the player sticks.
- A player wins with a higher total than the dealer, loses with a lower total, and draws if the totals are equal.
- An Ace can count as 11 or 1. A usable Ace means that the Ace is currently counted as 11.

### State representation

The player's observation is:

`(player sum, dealer showing card, usable ace)`

We consider:
- Player sum: 12–21 → 10 possibilities.
- Dealer showing card: 1–10 → 10 possibilities.
- Usable ace: Yes or No → 2 possibilities.

Calculation:

`10 × 10 × 2 = 200`

**Answer:** There are 200 observation entries in this restricted table.

This is not the complete environment state space. It does not include player sums below 12 or terminal states. It also does not represent every detail of the cards.

### Actions and Q-table

There are two action labels:
- `0 = Stick`
- `1 = Hit`

Calculation:

`200 × 2 = 400`

**Answer:** The restricted Q-table contains 400 state-action entries.

### Same observation, different card situations

Two different card combinations can produce the same observation:

- Situation 1: 10 + 8 = 18.
- Situation 2: 9 + 9 = 18.

If the dealer shows 6 and the player has no usable Ace, both observations are:

`(18, 6, No)`

The learner should not receive the dealer's hidden card because the player cannot see it during the game. The agent must make decisions using only the information available to the player.

---

## 2. Durak

### Game description

Durak is a two-player card game using 36 cards. The ranks are 6, 7, 8, 9, 10, Jack, Queen, King and Ace.

One player attacks, and the other player defends. A defending card must be:
- A higher card of the same suit, or
- A trump card against a non-trump attack.

If the defender cannot or does not defend, they pick up the cards.

### Number of possible six-card hands

There are 36 cards, and one player receives 6 cards.

The order of cards does not matter. Therefore, we use a combination:

`C(36, 6) = 36! / (6! × 30!)`

`C(36, 6) = 1,947,792`

**Answer:** One player can receive 1,947,792 different unordered six-card hands.

A hand alone is not enough to describe the complete game state. We also need information about the opponent, the table, the trump suit, the stock, discarded cards and whose turn it is.

### Possible opponent hands

We know:
- Our hand contains 6 cards.
- One exposed trump card is outside our hand.
- The opponent has 6 cards.

Remaining unknown cards:

`36 - 6 - 1 = 29`

The opponent can receive any 6 of these 29 cards:

`C(29, 6) = 475,020`

**Answer:** There are 475,020 candidate opponent hands.

This is not the number of full hidden game states. The order of cards in the remaining stock can also affect future draws.

### Opening actions

On an empty table, the attacker must play one card.

The attacker has 6 distinct cards, so there are 6 possible opening actions.

**Answer:** 6 legal opening actions.

### Concrete defense example

Given:
- Trump suit: Hearts.
- Attack card: 10♣.
- Our hand: 6♣, 9♣, A♣, 7♥, Q♥, 8♠.

A defense must be a higher card of the same suit or a trump card.

Legal defense cards:
1. A♣ — higher than 10♣.
2. 7♥ — trump card.
3. Q♥ — trump card.

The defender can also pick up the cards.

Therefore:

`3 defense cards + 1 pick-up option = 4 actions`

**Answer:** There are 4 legal actions in this position.

### Full state and player observation

A full simulator state should store:
- Both players' hands.
- Attack and defense cards on the table.
- Trump suit and exposed trump card.
- Remaining stock and its order.
- Discarded cards.
- Current phase of the game.
- Whose turn it is.

The player can observe their own hand, the cards on the table, the trump suit and other visible information. The opponent's hand and the order of the stock remain hidden.

The same visible table can correspond to different opponent hands and different future outcomes.

---

## 3. Tic-tac-toe

### Game description

Tic-tac-toe is played on a 3×3 board.

- X moves first.
- Players alternate turns.
- A player wins by placing three marks in a row, column or diagonal.
- The game stops after the first win or when the board is full.

### Number of board encodings

Each square has 3 possible values:
- Empty.
- X.
- O.

There are 9 squares.

Calculation:

`3^9 = 19,683`

**Answer:** There are 19,683 possible board encodings.

However, this is not the exact number of legally reachable positions. Some board encodings are impossible because:
1. X and O must follow the correct turn order.
2. The game stops immediately after the first win, so positions after a win are not legal game positions.

### Actions

An implementation can use 9 action labels, one for each square.

### Given board

```text
X O X
. O .
. . .
```

There are:
- 2 X marks.
- 2 O marks.

Because X moves first and both players have made the same number of moves, it is X's turn.

The empty squares are:
- Row 2, Column 1.
- Row 2, Column 3.
- Row 3, Column 1.
- Row 3, Column 2.
- Row 3, Column 3.

Therefore:

`9 - 4 = 5`

**Answer:** It is X's turn, and there are 5 legal placements.

### Can the board determine whose turn it is?

Yes. In a legal game:
- If the number of X marks equals the number of O marks, it is X's turn.
- If X has one more mark than O, it is O's turn.

We should not simply multiply every board encoding by 2. Not every board encoding is legally reachable, and the turn is already determined by the number of marks in a legal position.

---

## 4. Nim

### Game description

Nim has three labeled piles containing 2, 3 and 4 stones at the beginning.

Players alternate turns. On each turn:
- Choose one non-empty pile.
- Remove any positive number of stones from that pile.
- The player who removes the last stone wins.

The position `(0,0,0)` is terminal because no stones remain.

### Number of pile configurations

The piles are labeled, so we count each pile separately.

Pile 1 can contain 0, 1 or 2 stones:

`3 possibilities`

Pile 2 can contain 0, 1, 2 or 3 stones:

`4 possibilities`

Pile 3 can contain 0, 1, 2, 3 or 4 stones:

`5 possibilities`

Calculation:

`3 × 4 × 5 = 60`

**Answer:** There are 60 possible pile configurations within the starting limits.

If we also record which of the two players has the next turn:

`60 × 2 = 120`

**Answer:** There are 120 possible encodings when the player to move is included.

This is an encoding count. It does not mean that all 120 encodings are reachable from the specified initial position and starting player.

### Actions at (2,3,4)

An action is represented as:

`(pile, number removed)`

Possible actions:
- Pile 1: remove 1 or 2 stones → 2 actions.
- Pile 2: remove 1, 2 or 3 stones → 3 actions.
- Pile 3: remove 1, 2, 3 or 4 stones → 4 actions.

Calculation:

`2 + 3 + 4 = 9`

**Answer:** There are 9 legal actions.

### Actions at (0,1,2)

- Pile 1 is empty → 0 actions.
- Pile 2 has 1 stone → remove 1 stone → 1 action.
- Pile 3 has 2 stones → remove 1 or 2 stones → 2 actions.

Calculation:

`1 + 2 = 3`

**Answer:** There are 3 legal actions.

### Terminal position

At `(0,0,0)`, all piles are empty.

**Answer:** There are 0 legal actions.

### Why is choosing a pile alone incomplete?

Choosing a pile does not fully describe the move. We must also specify how many stones to remove.

For example:

`(Pile 2, remove 2 stones)`

If piles were unlabeled, different arrangements of the same pile sizes would be treated as equivalent. This would change the number of configurations because pile order would no longer matter.

---

## 5. Comparison table

| Game | State representation | State-count formula | Type of count | Action representation | Example legal actions | Hidden information |
|---|---|---|---|---|---:|---|
| Blackjack | Player sum, dealer showing card, usable Ace | 10 × 10 × 2 = 200 | Restricted observation count | Hit or Stick | 2 action labels | Dealer's hidden card |
| Durak | Hands, table, trump, stock, phase and turn | C(36,6) = 1,947,792 for one hand | Component count, not full state count | Play a card, pick up, end attack | 6 opening actions; 4 in the defense example | Opponent's hand and stock order |
| Tic-tac-toe | 3×3 board | 3^9 = 19,683 | All board encodings; upper bound on legal positions | Place X or O in a square | 5 | No hidden information |
| Nim | Three labeled pile sizes and player to move | 3 × 4 × 5 × 2 = 120 | Encoding count within starting limits | (Pile, number removed) | 9 at (2,3,4) | No hidden information |

### Which games need a larger Q-table?

Durak can require an especially large Q-table because its full state includes both players' hands, the stock, the table, the trump suit and the game phase.

Tic-tac-toe also has many possible board encodings. Blackjack has 400 state-action entries in the restricted representation. Nim has 120 encodings when the player to move is included, although its action count depends on the current pile sizes.

### Why can action labels differ from legal actions?

Action labels describe all possible types of actions an agent can choose. Legal actions depend on the current position.

For example, Nim has action labels for removing stones from different piles, but a move cannot remove stones from an empty pile. In tic-tac-toe, an agent can use 9 action labels, but it cannot place a mark in an occupied square.

**Conclusion:** The number of states and actions depends on how we represent the game. We must distinguish the full game state, the player's observation, all action labels and the actions that are legal in a particular position.

## 3. Крестик-нолик (Tic-tac-toe)

### Ойын туралы түсінік

Крестик-нолик — 3×3 көлеміндегі тақтада екі ойыншы ойнайтын ойын.

- Бірінші ойыншы X (крестик) белгісін қояды.
- Екінші ойыншы O (нолик) белгісін қояды.
- Ойыншылар кезекпен жүреді.
- Көлденең, тік немесе диагональ бойынша қатарынан үш бірдей белгі қойған ойыншы жеңеді.
- Егер барлық ұяшық толып, ешкім жеңбесе, ойын тең аяқталады.
- Бір ойыншы жеңгеннен кейін ойын бірден тоқтайды.

### 1. Тақтадағы мүмкін күйлер саны

Тақтада барлығы 9 ұяшық бар. Әр ұяшықта үш түрлі жағдай болуы мүмкін:

1. Бос ұяшық.
2. X (крестик).
3. O (нолик).

Сондықтан барлық мүмкін тақта комбинацияларының саны:

\[
3^9=19683
\]

**Жауап:** Барлығы 19 683 мүмкін тақта комбинациясы бар.

Бірақ бұл сан ойын барысында заңды түрде кездесетін күйлердің нақты саны емес. Себебі:

- X пен O ойын ережесіне сәйкес кезекпен жүруі керек.
- Бір ойыншы жеңгеннен кейін ойын тоқтайды. Сондықтан жеңістен кейінгі тақталар заңды ойын күйлеріне жатпайды.

### 2. Әрекеттер саны

Бағдарламада 9 түрлі әрекет белгісін қолдануға болады. Әр әрекет тақтадағы бір ұяшыққа белгі қоюды білдіреді.

Мысалы:
- 1-ұяшыққа X қою.
- 2-ұяшыққа X қою.
- 3-ұяшыққа X қою.
- Осылайша 9 ұяшықтың әрқайсысына белгі қоюға болады.

Бірақ ойыншы тек бос ұяшыққа ғана белгі қоя алады.

**Жауап:** Барлық әрекет белгілерінің саны — 9.

### 3. Берілген тақтаны талдау

Берілген тақта:

```text
X O X
. O .
. . .
```

Мұндағы:
- X саны — 2.
- O саны — 2.
- Бос ұяшық саны — 5.

X бірінші жүретіндіктен және екі ойыншының белгілер саны бірдей болғандықтан, келесі жүріс X ойыншысына тиесілі.

Бос ұяшықтар:
1. 2-қатар, 1-баған.
2. 2-қатар, 3-баған.
3. 3-қатар, 1-баған.
4. 3-қатар, 2-баған.
5. 3-қатар, 3-баған.

Есептеу:

\[
9-4=5
\]

**Жауап:** X ойыншысының 5 заңды әрекеті бар.

### 4. Тақтаға қарап кімнің жүретінін анықтауға бола ма?

Иә, заңды ойын барысында тақтадағы X және O белгілерінің саны арқылы келесі жүретін ойыншыны анықтауға болады.

- Егер X пен O саны бірдей болса, X жүреді.
- Егер X саны O санынан біреуге артық болса, O жүреді.

Барлық тақта комбинацияларын екі ойыншының жүрісіне көбейту дұрыс емес. Себебі әр тақта заңды ойын барысында пайда бола бермейді және заңды тақтада кімнің жүретіні белгілер саны арқылы анықталады.

### Қорытынды

Крестик-нолик ойынында әр ұяшық үш түрлі мән қабылдайды: бос, X немесе O. Сондықтан барлық мүмкін тақта комбинацияларының саны — 19 683. Бағдарламада 9 әрекет белгісі бар, бірақ нақты жүріс кезінде тек бос ұяшықтарға ғана белгі қоюға болады.















# HW7 — Part B: Төрт әдісті қағаз жүзінде есептеу

## Кіріспе

Бұл бөлімде Blackjack ойынындағы төрт Reinforcement Learning әдісін қарастырамыз:

1. Model-Based Learning
2. Monte Carlo (Direct Evaluation)
3. TD(0)
4. Q-Learning

Есептеулер тапсырмада берілген төрт ойын тарихына негізделеді. Барлық әдістер бірдей бастапқы мәліметтерді қолданады.

## Бастапқы күйлер

| Күй | Ойыншы ұпайы | Дилердің ашық картасы | Usable Ace |
|---|---:|---:|---|
| A | 18 | 6 | Жоқ |
| B | 20 | 6 | Жоқ |
| C | 17 | 6 | Иә |
| D | 17 | 6 | Жоқ |
| E | 21 | 6 | Жоқ |

`END` — ойын аяқталғанын білдіретін терминалды күй. Бұл күйде келесі әрекет орындалмайды және жалғастыру мәні 0-ге тең.

## Ойын тарихтары

| Ойын | Қадам | Бастапқы күй | Әрекет | Келесі күй | Reward | Нәтиже |
|---|---:|---|---|---|---:|---|
| 1 | 1 | A | Hit | B | 0 | 2 картасы алынды |
| 1 | 2 | B | Stick | END | +1 | Дилер 19 ұпай жинады |
| 2 | 1 | A | Hit | END | -1 | Ойыншы 21-ден асып кетті |
| 3 | 1 | C | Hit | D | 0 | 10 картасы алынды, Ace енді 1 болып саналады |
| 3 | 2 | D | Hit | E | 0 | 4 картасы алынды |
| 3 | 3 | E | Stick | END | 0 | Дилер де 21 жинады, тең ойын |
| 4 | 1 | A | Hit | B | 0 | 2 картасы алынды |
| 4 | 2 | B | Stick | END | -1 | Дилер 21 ұпай жинады |

---

## 1. Model-Based Learning

### Әдістің мақсаты

Model-Based Learning ойынның қалай жұмыс істейтінін бақылау арқылы үйренеді. Ол әр күй мен әрекеттен кейін қандай нәтиже болатынын есептейді.

Бұл әдіс үш негізгі ақпаратты жинайды:
- Әрекет неше рет орындалды?
- Қандай келесі күйлер пайда болды?
- Әр нәтиже үшін орташа reward қандай?

### A күйіндегі Hit әрекеті

A күйінде Hit әрекеті үш рет орындалды:

- Бірінші рет: A → B
- Екінші рет: A → END
- Үшінші рет: A → B

Барлығы: 3 рет.

Өту ықтималдығы:

\[
P(B|A,Hit)=\frac{2}{3}
\]

\[
P(END|A,Hit)=\frac{1}{3}
\]

Орташа reward:

\[
R(A,Hit)=\frac{0+(-1)+0}{3}
\]

\[
R(A,Hit)=-\frac{1}{3}
\]

**Нәтиже:** A күйінде Hit әрекеті 3 рет байқалды. Оның 2 нәтижесі B күйіне, 1 нәтижесі END күйіне әкелді.

### Қалған күйлер бойынша бақылаулар

| Күй | Әрекет | Келесі күй | Саны | Reward |
|---|---|---|---:|---:|
| A | Hit | B | 2 | 0 |
| A | Hit | END | 1 | -1 |
| B | Stick | END | 2 | +1 және -1 |
| C | Hit | D | 1 | 0 |
| D | Hit | E | 1 | 0 |
| E | Stick | END | 1 | 0 |

B күйінде Stick әрекетінің орташа reward мәні:

\[
R(B,Stick)=\frac{(+1)+(-1)}{2}=0
\]

**Ескерту:** Бұл ықтималдықтар тек берілген ойын тарихтарынан алынған. Олар нақты Blackjack ойынының шынайы ықтималдықтарына міндетті түрде тең емес.

### Екі Policy Evaluation қадамы

Бұл есепте бастапқы мәндер нөлге тең:

\[
V_0(A)=V_0(B)=V_0(C)=V_0(D)=V_0(E)=0
\]

Discount factor:

\[
\gamma=1.0
\]

Policy:

- 20-дан төмен болса — Hit.
- 20 немесе 21 болса — Stick.

**V1 есептеу:** Бірінші қадамда бастапқы мәндер қолданылады.

**V2 есептеу:** Екінші қадамда V1 мәндері қолданылады.

Есептеулерде келесі қадамның мәні 0 болатын END күйі пайдаланылады.

| Күй | V0 | V1 | V2 |
|---|---:|---:|---:|
| A | 0 | -0.3333 | -0.3333 |
| B | 0 | 0 | 0 |
| C | 0 | 0 | 0 |
| D | 0 | 0 | 0 |
| E | 0 | 0 | 0 |

**Қорытынды:** Model-Based Learning бақылаулар арқылы өтудің ықтималдығын және орташа reward мәнін анықтайды. Кейін осы модельді пайдаланып, күйлердің мәнін есептейді.

---

## 2. Monte Carlo (Direct Evaluation)

Бұл бөлімде әр ойын аяқталғаннан кейін алынған толық reward есептеледі.

Monte Carlo әдісі ойын аяқталғанға дейінгі нәтижелерді жинайды. Әр күйге түскен кезде сол ойынның соңғы қайтарымын (return) тіркейді.

Discount factor:

\[
\gamma=1.0
\]

Әр ойынның нәтижелері:

| Ойын | Күй | Return |
|---|---|---:|
| 1 | A | +1 |
| 1 | B | +1 |
| 2 | A | -1 |
| 3 | C | 0 |
| 3 | D | 0 |
| 3 | E | 0 |
| 4 | A | -1 |
| 4 | B | -1 |

Әр күйдің орташа мәні:

\[
V(s)=\frac{\text{Return мәндерінің қосындысы}}{\text{Бақылау саны}}
\]

A күйі:

\[
V(A)=\frac{1+(-1)+(-1)}{3}=-\frac{1}{3}
\]

B күйі:

\[
V(B)=\frac{1+(-1)}{2}=0
\]

C күйі:

\[
V(C)=\frac{0}{1}=0
\]

D күйі:

\[
V(D)=\frac{0}{1}=0
\]

E күйі:

\[
V(E)=\frac{0}{1}=0
\]

### Қорытынды кесте

| Күй | Return қосындысы | Бақылау саны | Орташа мән |
|---|---:|---:|---:|
| A | -1 | 3 | -0.3333 |
| B | 0 | 2 | 0 |
| C | 0 | 1 | 0 |
| D | 0 | 1 | 0 |
| E | 0 | 1 | 0 |

**Қорытынды:** Monte Carlo әр ойынның толық нәтижесін пайдаланып, әр күйдің орташа мәнін есептейді.

---

## 3. TD(0)

TD(0) әдісі әр қадамнан кейін бірден жаңарту жасайды. Ол нақты reward пен келесі күйдің бұрынғы мәнін пайдаланады.

Формула:

\[
V(s)\leftarrow V(s)+\alpha[r+\gamma V(s')-V(s)]
\]

Параметрлер:

- Learning rate: \(\alpha=0.1\)
- Discount factor: \(\gamma=1.0\)
- Бастапқы барлық мәндер: 0
- Терминалды күйдің мәні: 0

Бұл әдісте ойындар 1-ден 4-ке дейін ретімен өңделеді. Екінші өтуде мәндер қайтадан нөлге қойылмайды.

**Әр жаңарту кезінде көрсету қажет:**
1. Ескі мән.
2. Reward.
3. Келесі күйдің мәні.
4. Target.
5. Жаңа мән.

### Қорытынды

TD(0) әр қадамнан кейін мәнді жаңартады. Сондықтан ол ойынның толық аяқталуын күтпейді. Екінші өтуде бірінші өтуден қалған мәндер сақталады.

---

## 4. Q-Learning

Q-Learning күй мен әрекеттің сапасын үйренеді. Ол әр күйде қай әрекетті таңдаған дұрыс екенін анықтауға тырысады.

Формула:

\[
Q(s,a)\leftarrow Q(s,a)+\alpha[r+\gamma\max_{a'}Q(s',a')-Q(s,a)]
\]

Параметрлер:

- Learning rate: \(\alpha=0.1\)
- Discount factor: \(\gamma=1.0\)
- Бастапқы Q мәндері: 0
- Ойын тарихы екі рет қайталанады.
- Терминалды күйдің жалғастыру мәні: 0.

Әр жаңарту кезінде мыналарды көрсету қажет:
1. Ескі Q мәні.
2. Reward.
3. Келесі күйдегі ең үлкен Q мәні.
4. Target.
5. Жаңа Q мәні.

Максимум Hit және Stick әрекеттерінің екеуінен де алынады. Бақыланбаған әрекеттердің бастапқы Q мәні 0 болып қалады.

### Қорытынды

Q-Learning күйдің ғана емес, нақты әрекеттің де мәнін есептейді. Ол болашақта ең жақсы нәтиже беретін әрекетті таңдауға үйренеді.

---

## Жалпы қорытынды

Төрт әдіс те Blackjack ойынындағы тәжірибені әртүрлі жолмен өңдейді:

- Model-Based Learning — ойын моделін және өту ықтималдығын үйренеді.
- Monte Carlo — толық ойын нәтижесін пайдаланады.
- TD(0) — әр қадамнан кейін күй мәнін жаңартады.
- Q-Learning — күй мен әрекеттің мәнін есептеп, тиімді әрекетті таңдауға үйренеді.

Олардың нәтижелері бірдей болмауы мүмкін, себебі әр әдістің есептеу тәсілі және тәжірибені өңдеу жолы әртүрлі.
