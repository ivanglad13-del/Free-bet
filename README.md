# Free-bet
Приложение для бесплатных ставок в телеграмме
:root {
--bg-color: var(--tg-theme-bg-color, #f2f4f7);
--secondary-bg: var(--tg-theme-secondary-bg-color, #ffffff);
--text-color: var(--tg-theme-text-color, #111827);
--hint-color: var(--tg-theme-hint-color, #6b7280);
--accent-green: #16a34a;
--accent-green-dark: #15803d;
--accent-green-soft: rgba(22, 163, 74, 0.14);
--border-color: rgba(128, 128, 128, 0.18);
--danger-color: #dc2626;
}
* {
box-sizing: border-box;
margin: 0;
padding: 0;
-webkit-tap-highlight-color: transparent;
}
body {
font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
background-color: var(--bg-color);
color: var(--text-color);
overflow-x: hidden;
padding-bottom: 110px;
}
.header {
background: linear-gradient(135deg, #064e3b 0%, #15803d 60%, #16a34a 100%);
color: #ffffff;
padding: 16px;
border-bottom-left-radius: 20px;
border-bottom-right-radius: 20px;
box-shadow: 0 4px 14px rgba(0, 0, 0, 0.15);
position: relative;
overflow: hidden;
}
.header::after {
content: "⚽";
position: absolute;
right: -10px;
bottom: -18px;
font-size: 84px;
opacity: 0.12;
pointer-events: none;
}
.header-top {
display: flex;
justify-content: space-between;
align-items: center;
gap: 10px;
}
.user-info {
display: flex;
flex-direction: column;
}
.app-title {
font-size: 13px;
opacity: 0.9;
font-weight: 800;
letter-spacing: 0.6px;
}
.user-name {
font-size: 18px;
font-weight: 700;
margin-top: 2px;
}
.balance-badge {
background: rgba(0, 0, 0, 0.28);
backdrop-filter: blur(6px);
padding: 8px 14px;
border-radius: 999px;
font-weight: 700;
font-size: 16px;
display: flex;
align-items: center;
gap: 6px;
border: 1px solid rgba(255, 255, 255, 0.2);
white-space: nowrap;
}
.tabs {
display: flex;
gap: 8px;
padding: 14px 16px 8px;
}
.tab-btn {
flex: 1;
padding: 12px;
border-radius: 12px;
border: 1px solid var(--border-color);
background: var(--secondary-bg);
color: var(--text-color);
font-weight: 600;
font-size: 15px;
cursor: pointer;
transition: all 0.15s ease;
}
.tab-btn.active {
background: var(--accent-green);
color: #ffffff;
border-color: var(--accent-green);
}
.league-filter {
padding: 6px 16px 10px;
}
.league-select {
width: 100%;
padding: 12px 14px;
border-radius: 12px;
border: 1px solid var(--border-color);
background: var(--secondary-bg);
color: var(--text-color);
font-size: 15px;
font-weight: 500;
outline: none;
}
.container {
padding: 4px 16px 16px;
display: flex;
flex-direction: column;
gap: 12px;
}
.match-card {
background: var(--secondary-bg);
border-radius: 16px;
padding: 14px;
border: 1px solid var(--border-color);
box-shadow: 0 2px 6px rgba(0, 0, 0, 0.04);
}
.match-meta {
display: flex;
justify-content: space-between;
align-items: center;
font-size: 12px;
color: var(--hint-color);
margin-bottom: 10px;
font-weight: 600;
}
.teams {
display: flex;
flex-direction: column;
gap: 6px;
margin-bottom: 12px;
}
.team-row {
display: flex;
justify-content: space-between;
align-items: center;
font-size: 16px;
font-weight: 700;
}
.odds-grid {
display: grid;
grid-template-columns: repeat(3, 1fr);
gap: 8px;
}
.odd-btn {
background: var(--bg-color);
border: 1.5px solid var(--border-color);
border-radius: 12px;
padding: 10px 6px;
display: flex;
flex-direction: column;
align-items: center;
justify-content: center;
cursor: pointer;
color: var(--text-color);
transition: all 0.15s ease;
}
.odd-btn.selected {
background: var(--accent-green);
border-color: var(--accent-green);
color: #ffffff;
}
.odd-label {
font-size: 12px;
opacity: 0.75;
margin-bottom: 2px;
font-weight: 600;
}
.odd-value {
font-size: 16px;
font-weight: 800;
}
.slip-bar {
position: fixed;
bottom: 0;
left: 0;
right: 0;
background: var(--secondary-bg);
border-top: 1px solid var(--border-color);
padding: 12px 16px;
box-shadow: 0 -4px 16px rgba(0, 0, 0, 0.1);
display: flex;
justify-content: space-between;
align-items: center;
gap: 12px;
z-index: 50;
}
.slip-bar.hidden {
display: none;
}
.slip-summary {
display: flex;
flex-direction: column;
}
.slip-type {
font-size: 13px;
color: var(--hint-color);
font-weight: 600;
}
.slip-total-odd {
font-size: 18px;
font-weight: 800;
color: var(--accent-green);
}
.open-slip-btn {
background: var(--accent-green);
color: #ffffff;
border: none;
border-radius: 14px;
padding: 14px 20px;
font-size: 15px;
font-weight: 700;
cursor: pointer;
}
.modal-backdrop {
position: fixed;
inset: 0;
background: rgba(0, 0, 0, 0.55);
z-index: 100;
display: flex;
align-items: flex-end;
}
.modal-backdrop.hidden {
display: none;
}
.modal-sheet {
width: 100%;
max-height: 88vh;
overflow-y: auto;
background: var(--secondary-bg);
border-top-left-radius: 22px;
border-top-right-radius: 22px;
padding: 18px 16px 24px;
}
.modal-header {
display: flex;
justify-content: space-between;
align-items: center;
margin-bottom: 14px;
}
.modal-title {
font-size: 19px;
font-weight: 800;
}
.close-btn {
background: var(--bg-color);
border: none;
color: var(--text-color);
width: 34px;
height: 34px;
border-radius: 50%;
font-size: 18px;
cursor: pointer;
}
.slip-items {
display: flex;
flex-direction: column;
gap: 8px;
margin-bottom: 14px;
}
.slip-item {
background: var(--bg-color);
padding: 10px 12px;
border-radius: 12px;
display: flex;
justify-content: space-between;
align-items: center;
gap: 8px;
}
.slip-item-info {
font-size: 14px;
}
.slip-item-match {
color: var(--hint-color);
font-size: 12px;
margin-top: 2px;
}
.remove-item-btn {
background: none;
border: none;
color: var(--danger-color);
font-size: 18px;
font-weight: 700;
padding: 4px 8px;
cursor: pointer;
}
.stake-box {
margin-bottom: 14px;
}
.stake-label {
font-size: 13px;
color: var(--hint-color);
margin-bottom: 6px;
display: flex;
justify-content: space-between;
}
.stake-input {
width: 100%;
padding: 14px;
border-radius: 12px;
border: 1.5px solid var(--border-color);
background: var(--bg-color);
color: var(--text-color);
font-size: 18px;
font-weight: 700;
margin-bottom: 8px;
}
.quick-stakes {
display: grid;
grid-template-columns: repeat(4, 1fr);
gap: 6px;
}
.quick-btn {
padding: 10px 4px;
border-radius: 10px;
border: 1px solid var(--border-color);
background: var(--bg-color);
color: var(--text-color);
font-weight: 700;
font-size: 13px;
cursor: pointer;
}
.payout-row {
display: flex;
justify-content: space-between;
align-items: center;
padding: 12px;
background: var(--accent-green-soft);
border-radius: 12px;
margin-bottom: 14px;
font-weight: 700;
}
.place-bet-btn {
width: 100%;
padding: 16px;
border-radius: 14px;
border: none;
background: var(--accent-green);
color: #ffffff;
font-size: 16px;
font-weight: 800;
cursor: pointer;
}
.place-bet-btn:disabled {
opacity: 0.45;
cursor: not-allowed;
}
.error-msg {
color: var(--danger-color);
font-size: 13px;
font-weight: 600;
margin-bottom: 10px;
text-align: center;
}
.bet-card {
background: var(--secondary-bg);
border-radius: 16px;
padding: 14px;
border: 1px solid var(--border-color);
}
.bet-header {
display: flex;
justify-content: space-between;
align-items: center;
margin-bottom: 8px;
font-weight: 700;
font-size: 14px;
}
.status-pill {
padding: 4px 10px;
border-radius: 999px;
font-size: 12px;
font-weight: 700;
}
.status-pending { background: rgba(234, 179, 8, 0.18); color: #ca8a04; }
.status-won { background: rgba(22, 163, 74, 0.18); color: #16a34a; }
.status-lost { background: rgba(220, 38, 38, 0.18); color: #dc2626; }
.simulate-btn {
width: 100%;
padding: 14px;
border-radius: 14px;
border: 1.5px dashed var(--accent-green);
background: var(--accent-green-soft);
color: var(--accent-green);
font-weight: 700;
font-size: 15px;
cursor: pointer;
margin-bottom: 6px;
}
.empty-state {
text-align: center;
padding: 36px 16px;
color: var(--hint-color);
font-size: 15px;
}
.disclaimer {
text-align: center;
font-size: 12px;
color: var(--hint-color);
padding: 12px 16px 0;
}


⚽ FREE BET
Игрок


1000 ⚽


Линия матчей
Мои купоны (0)
🌍 Все топ-лиги (Топ-80 мира)




Free Bet: игра ведётся исключительно на виртуальные «мячи». Пополнение и вывод реальных средств невозможны.

⏱ Рассчитать активные матчи (демо-симуляция)



Ординар (1 событие)
Коэф. 1.00

Купон
Оформление купона
✕
Сумма ставки (мин. 100 ⚽)
Доступно: 1000 ⚽



100 ⚽
250 ⚽
500 ⚽
Ва-банк

Общий коэф: 1.00
Выигрыш: 100 ⚽
Сделать прогноз

const tg = window.Telegram && window.Telegram.WebApp ? window.Telegram.WebApp : null;
if (tg) {
tg.ready();
tg.expand();
const user = tg.initDataUnsafe && tg.initDataUnsafe.user;
if (user) {
const fullName = [user.first_name, user.last_name].filter(Boolean).join(' ');
document.getElementById('userName').textContent = fullName || user.username || 'Игрок';
}
}
function haptic(type = 'light') {
if (tg && tg.HapticFeedback) {
if (type === 'success' || type === 'error') {
tg.HapticFeedback.notificationOccurred(type);
} else {
tg.HapticFeedback.impactOccurred(type);
}
}
}
const TOP_LEAGUES = [
"🇪🇺 Лига Чемпионов УЕФА",
"🏴󠁧󠁢󠁥󠁮󠁧󠁿 Англия. Премьер-лига",
"🇪🇸 Испания. Ла Лига",
"🇮🇹 Италия. Серия А",
"🇩🇪 Германия. Бундеслига",
"🇫🇷 Франция. Лига 1",
"🇷🇺 Россия. Премьер-лига (РПЛ)",
"🇳🇱 Нидерланды. Эредивизи",
"🇵🇹 Португалия. Примейра-лига",
"🇧🇷 Бразилия. Серия А",
"🇦🇷 Аргентина. Профессиональная лига",
"🇹🇷 Турция. Суперлига",
"🇸🇦 Саудовская Аравия. Про-лига",
"🇺🇸 США. МЛС"
];
const MATCHES = [
{ id: 1, league: "🇪🇺 Лига Чемпионов УЕФА", time: "Сегодня, 23:00", home: "Реал Мадрид", away: "Бавария", odds: { "1": 2.15, "X": 3.65, "2": 3.20 } },
{ id: 2, league: "🇪🇺 Лига Чемпионов УЕФА", time: "Сегодня, 23:00", home: "Арсенал", away: "Интер", odds: { "1": 1.95, "X": 3.50, "2": 3.90 } },
{ id: 3, league: "🏴󠁧󠁢󠁥󠁮󠁧󠁿 Англия. Премьер-лига", time: "Завтра, 18:00", home: "Ливерпуль", away: "Манчестер Сити", odds: { "1": 2.45, "X": 3.55, "2": 2.75 } },
{ id: 4, league: "🇪🇸 Испания. Ла Лига", time: "Завтра, 22:00", home: "Барселона", away: "Атлетико Мадрид", odds: { "1": 1.85, "X": 3.70, "2": 4.10 } },
{ id: 5, league: "🇮🇹 Италия. Серия А", time: "Завтра, 20:45", home: "Ювентус", away: "Милан", odds: { "1": 2.30, "X": 3.25, "2": 3.15 } },
{ id: 6, league: "🇩🇪 Германия. Бундеслига", time: "Завтра, 17:30", home: "Байер 04", away: "Боруссия Дортмунд", odds: { "1": 1.90, "X": 3.80, "2": 3.75 } },
{ id: 7, league: "🇷🇺 Россия. Премьер-лига (РПЛ)", time: "Завтра, 19:30", home: "Зенит", away: "Краснодар", odds: { "1": 1.88, "X": 3.60, "2": 4.05 } },
{ id: 8, league: "🇷🇺 Россия. Премьер-лига (РПЛ)", time: "Вс, 16:30", home: "Спартак Москва", away: "ЦСКА", odds: { "1": 2.40, "X": 3.35, "2": 2.95 } },
{ id: 9, league: "🇫🇷 Франция. Лига 1", time: "Вс, 22:45", home: "ПСЖ", away: "Монако", odds: { "1": 1.62, "X": 4.30, "2": 4.90 } },
{ id: 10, league: "🇧🇷 Бразилия. Серия А", time: "Вс, 01:00", home: "Фламенго", away: "Палмейрас", odds: { "1": 2.25, "X": 3.20, "2": 3.30 } }
];
const STORAGE_KEY = 'freebet_state_v1';
let state = loadState();
let slip = [];
function loadState() {
try {
const saved = JSON.parse(localStorage.getItem(STORAGE_KEY));
if (saved && typeof saved.balance === 'number') {
return saved;
}
} catch (e) {}
return { balance: 1000, bets: [] };
}
function saveState() {
localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
updateBalanceUI();
}
function updateBalanceUI() {
document.getElementById('balanceAmount').textContent = state.balance;
document.getElementById('modalBalance').textContent = state.balance;
document.getElementById('betsCount').textContent = state.bets.length;
}
function initLeagues() {
const select = document.getElementById('leagueSelect');
TOP_LEAGUES.forEach(league => {
const opt = document.createElement('option');
opt.value = league;
opt.textContent = league;
select.appendChild(opt);
});
}
function renderMatches() {
const selectedLeague = document.getElementById('leagueSelect').value;
const list = document.getElementById('matchesList');
list.innerHTML = '';
const filtered = selectedLeague === 'ALL'
? MATCHES
: MATCHES.filter(m => m.league === selectedLeague);
if (filtered.length === 0) {
list.innerHTML = <div class="empty-state">В этой лиге сейчас перерыв. Выберите другую лигу из списка выше.</div>;
return;
}
filtered.forEach(match => {
const selectedPick = slip.find(item => item.matchId === match.id)?.pick;
const card = document.createElement('div');
card.className = 'match-card';
card.innerHTML = <div class="match-meta"> <span>${match.league}</span> <span>${match.time}</span> </div> <div class="teams"> <div class="team-row"><span>${match.home}</span></div> <div class="team-row"><span>${match.away}</span></div> </div> <div class="odds-grid"> <button class="odd-btn ${selectedPick === '1' ? 'selected' : ''}" onclick="toggleSelection(${match.id}, '1')"> <span class="odd-label">П1</span> <span class="odd-value">${match.odds['1'].toFixed(2)}</span> </button> <button class="odd-btn ${selectedPick === 'X' ? 'selected' : ''}" onclick="toggleSelection(${match.id}, 'X')"> <span class="odd-label">Ничья</span> <span class="odd-value">${match.odds['X'].toFixed(2)}</span> </button> <button class="odd-btn ${selectedPick === '2' ? 'selected' : ''}" onclick="toggleSelection(${match.id}, '2')"> <span class="odd-label">П2</span> <span class="odd-value">${match.odds['2'].toFixed(2)}</span> </button> </div>;
list.appendChild(card);
});
}
function toggleSelection(matchId, pick) {
haptic('light');
const match = MATCHES.find(m => m.id === matchId);
const existingIndex = slip.findIndex(item => item.matchId === matchId);
if (existingIndex !== -1) {
if (slip[existingIndex].pick === pick) {
slip.splice(existingIndex, 1);
} else {
slip[existingIndex] = { matchId, pick, odd: match.odds[pick] };
}
} else {
slip.push({ matchId, pick, odd: match.odds[pick] });
}
renderMatches();
updateSlipBar();
}
function getTotalOdd() {
return slip.reduce((acc, item) => acc * item.odd, 1);
}
function updateSlipBar() {
const bar = document.getElementById('slipBar');
if (slip.length === 0) {
bar.classList.add('hidden');
return;
}
bar.classList.remove('hidden');
const isExpress = slip.length > 1;
document.getElementById('slipTypeLabel').textContent = isExpress
? Экспресс (${slip.length} события)
: Ординар (1 событие);
document.getElementById('slipTotalOdd').textContent = getTotalOdd().toFixed(2);
}
function openSlipModal() {
haptic('medium');
document.getElementById('betError').textContent = '';
renderSlipItems();
updatePotentialWin();
document.getElementById('slipModal').classList.remove('hidden');
}
function closeSlipModal(e) {
if (!e || e.target.id === 'slipModal') {
document.getElementById('slipModal').classList.add('hidden');
}
}
function renderSlipItems() {
const container = document.getElementById('slipItemsContainer');
container.innerHTML = '';
const isExpress = slip.length > 1;
document.getElementById('modalSlipTitle').textContent = isExpress
? Экспресс-купон (${slip.length})
: Одиночный прогноз;
slip.forEach(item => {
const match = MATCHES.find(m => m.id === item.matchId);
const pickText = item.pick === '1' ? Победа: ${match.home}
: item.pick === '2' ? Победа: ${match.away}
: 'Ничья (Х)';
const el = document.createElement('div');
el.className = 'slip-item';
el.innerHTML = <div class="slip-item-info"> <div><strong>${pickText}</strong> — <strong>${item.odd.toFixed(2)}</strong></div> <div class="slip-item-match">${match.home} — ${match.away}</div> </div> <button class="remove-item-btn" onclick="removeSlipItem(${item.matchId})">✕</button>;
container.appendChild(el);
});
}
function removeSlipItem(matchId) {
slip = slip.filter(item => item.matchId !== matchId);
renderMatches();
updateSlipBar();
if (slip.length === 0) {
closeSlipModal();
} else {
renderSlipItems();
updatePotentialWin();
}
}
function setStake(val) {
haptic('light');
document.getElementById('stakeInput').value = val;
updatePotentialWin();
}
function setMaxStake() {
haptic('light');
document.getElementById('stakeInput').value = state.balance;
updatePotentialWin();
}
function updatePotentialWin() {
const stake = Number(document.getElementById('stakeInput').value) || 0;
const totalOdd = getTotalOdd();
const win = Math.round(stake * totalOdd);
document.getElementById('modalTotalOdd').textContent = totalOdd.toFixed(2);
document.getElementById('potentialWin').textContent = win;
const errorEl = document.getElementById('betError');
const btn = document.getElementById('placeBetBtn');
if (stake < 100) {
errorEl.textContent = 'Минимальная ставка — 100 мячей ⚽';
btn.disabled = true;
} else if (stake > state.balance) {
errorEl.textContent = 'Недостаточно мячей на балансе';
btn.disabled = true;
} else {
errorEl.textContent = '';
btn.disabled = false;
}
}
function placeBet() {
const stake = Number(document.getElementById('stakeInput').value);
if (stake < 100 || stake > state.balance || slip.length === 0) return;
const totalOdd = Number(getTotalOdd().toFixed(2));
const potentialWin = Math.round(stake * totalOdd);
const newBet = {
id: Date.now(),
type: slip.length > 1 ? Экспресс (${slip.length}) : 'Ординар',
items: slip.map(s => {
const m = MATCHES.find(x => x.id === s.matchId);
return {
matchTitle: ${m.home} — ${m.away},
pick: s.pick,
odd: s.odd
};
}),
stake,
totalOdd,
potentialWin,
status: 'pending'
};
state.balance -= stake;
state.bets.unshift(newBet);
saveState();
slip = [];
renderMatches();
updateSlipBar();
closeSlipModal();
haptic('success');
switchTab('mybets');
}
function switchTab(tab) {
haptic('light');
const isMatches = tab === 'matches';
document.getElementById('matchesView').style.display = isMatches ? 'block' : 'none';
document.getElementById('myBetsView').style.display = isMatches ? 'none' : 'block';
document.getElementById('tabMatches').classList.toggle('active', isMatches);
document.getElementById('tabMyBets').classList.toggle('active', !isMatches);
if (!isMatches) {
renderMyBets();
}
}
function renderMyBets() {
const list = document.getElementById('myBetsList');
list.innerHTML = '';
if (state.bets.length === 0) {
list.innerHTML = <div class="empty-state">У вас пока нет купонов. Выберите исходы в линии матчей!</div>;
return;
}
state.bets.forEach(bet => {
const statusMap = {
pending: { text: 'Ожидает расчёта', cls: 'status-pending' },
won: { text: Выигрыш +${bet.potentialWin} ⚽, cls: 'status-won' },
lost: { text: 'Не сыграл', cls: 'status-lost' }
};
const st = statusMap[bet.status];
const itemsHtml = bet.items.map(i => <div style="font-size: 13px; margin-top: 4px; color: var(--hint-color);"> • ${i.matchTitle} — <strong style="color: var(--text-color);">Исход ${i.pick} (${i.odd.toFixed(2)})</strong> </div>).join('');
const card = document.createElement('div');
card.className = 'bet-card';
card.innerHTML = <div class="bet-header"> <span>${bet.type} • Коэф. ${bet.totalOdd.toFixed(2)}</span> <span class="status-pill ${st.cls}">${st.text}</span> </div> ${itemsHtml} <div style="margin-top: 10px; padding-top: 8px; border-top: 1px solid var(--border-color); display: flex; justify-content: space-between; font-size: 13px;"> <span>Ставка: <strong>${bet.stake} ⚽</strong></span> <span>Возможный выигрыш: <strong>${bet.potentialWin} ⚽</strong></span> </div>;
list.appendChild(card);
});
}
function simulateResults() {
const pendingBets = state.bets.filter(b => b.status === 'pending');
if (pendingBets.length === 0) {
haptic('error');
return;
}
pendingBets.forEach(bet => {
const winChance = Math.min(0.85, 0.92 / bet.totalOdd);
const isWon = Math.random() < winChance;
bet.status = isWon ? 'won' : 'lost';
if (isWon) {
state.balance += bet.potentialWin;
}

});
saveState();
renderMyBets();
haptic('success');
}
initLeagues();
updateBalanceUI();
renderMatches();
