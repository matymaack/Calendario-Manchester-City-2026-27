<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Calendario Manchester City - Premier League</title>
  <style>
    :root {
      --mc-sky-blue: #6CABDD;
      --mc-navy: #1C2C5B;
      --mc-bg: #0b1120;
      --mc-card: #152238;
      --mc-cell: #1e293b;
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    }

    body {
      background-color: var(--mc-bg);
      color: var(--text-main);
      padding: 24px 16px;
      display: flex;
      justify-content: center;
    }

    .container {
      width: 100%;
      max-width: 900px;
      background-color: var(--mc-card);
      border-radius: 16px;
      padding: 24px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.5);
      border: 1px solid rgba(108, 171, 221, 0.2);
    }

    header {
      display: flex;
      align-items: center;
      gap: 16px;
      margin-bottom: 24px;
      border-bottom: 1px solid rgba(255,255,255,0.1);
      padding-bottom: 16px;
    }

    header img {
      width: 48px;
      height: 48px;
    }

    h1 {
      font-size: 1.4rem;
      font-weight: 700;
      color: var(--mc-sky-blue);
    }

    /* Selector de meses */
    .month-selector {
      display: flex;
      gap: 8px;
      overflow-x: auto;
      padding-bottom: 12px;
      margin-bottom: 20px;
      scrollbar-width: thin;
      scrollbar-color: var(--mc-sky-blue) transparent;
    }

    .month-btn {
      background-color: var(--mc-cell);
      color: var(--text-muted);
      border: 1px solid transparent;
      padding: 8px 16px;
      border-radius: 8px;
      cursor: pointer;
      font-weight: 600;
      white-space: nowrap;
      transition: all 0.2s ease;
    }

    .month-btn:hover {
      background-color: #27374d;
      color: var(--text-main);
    }

    .month-btn.active {
      background-color: var(--mc-sky-blue);
      color: var(--mc-navy);
      border-color: var(--mc-sky-blue);
    }

    /* Estructura del calendario */
    .calendar-header {
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      text-align: center;
      font-weight: bold;
      color: var(--mc-sky-blue);
      margin-bottom: 8px;
      font-size: 0.85rem;
    }

    .calendar-grid {
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      gap: 8px;
    }

    .day-cell {
      min-height: 95px;
      background-color: var(--mc-cell);
      border-radius: 8px;
      padding: 6px;
      position: relative;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      border: 1px solid rgba(255,255,255,0.03);
      transition: opacity 0.3s ease;
    }

    .day-cell.empty {
      background-color: transparent;
      border: none;
    }

    .day-num {
      font-size: 0.8rem;
      font-weight: 700;
      color: var(--text-muted);
    }

    /* Día de partido */
    .day-cell.has-match {
      background: linear-gradient(145deg, #1e293b, #172554);
      border: 1px solid var(--mc-sky-blue);
    }

    .match-content {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      gap: 4px;
      margin-top: 2px;
    }

    .match-content img {
      width: 28px;
      height: 28px;
      object-fit: contain;
    }

    .match-details {
      font-size: 0.7rem;
      line-height: 1.1;
    }

    .match-time {
      color: #38bdf8;
      font-weight: bold;
    }

    .match-tag {
      font-size: 0.6rem;
      text-transform: uppercase;
      color: var(--text-muted);
    }

    /* Estados dinámicos por fecha */
    .day-cell.past {
      opacity: 0.35;
      filter: grayscale(80%);
    }

    .day-cell.past.has-match {
      opacity: 0.45;
    }

    .day-cell.today {
      border: 2px solid #38bdf8;
      box-shadow: 0 0 10px rgba(56, 189, 248, 0.4);
    }

    .day-cell.today .day-num {
      color: #38bdf8;
    }
  </style>
</head>
<body>

<div class="container">
  <header>
    <img src="https://media.api-sports.io/football/teams/50.png" alt="Manchester City">
    <div>
      <h1>Manchester City • Premier League</h1>
      <p style="font-size: 0.85rem; color: var(--text-muted);">Horarios locales y fixture</p>
    </div>
  </header>

  <div class="month-selector" id="monthSelector"></div>
  <div class="calendar-header">
    <div>LUN</div><div>MAR</div><div>MIÉ</div><div>JUE</div><div>VIE</div><div>SÁB</div><div>DOM</div>
  </div>
  <div class="calendar-grid" id="calendarGrid"></div>
</div>

<script>
  // Calendario de partidos del Manchester City
  const matches = {
    "2026-08-23": { opponent: "Bournemouth", logo: "https://media.api-sports.io/football/teams/35.png", time: "09:00", type: "L" },
    "2026-08-28": { opponent: "Crystal Palace", logo: "https://media.api-sports.io/football/teams/52.png", time: "15:00", type: "V" },
    "2026-09-05": { opponent: "Coventry City", logo: "https://media.api-sports.io/football/teams/1346.png", time: "10:00", type: "L" },
    "2026-09-13": { opponent: "Manchester United", logo: "https://media.api-sports.io/football/teams/33.png", time: "12:30", type: "V" },
    "2026-09-19": { opponent: "Sunderland", logo: "https://media.api-sports.io/football/teams/746.png", time: "11:00", type: "L" },
    "2026-10-11": { opponent: "Liverpool", logo: "https://media.api-sports.io/football/teams/40.png", time: "12:30", type: "V" },
    "2026-10-17": { opponent: "Ipswich Town", logo: "https://media.api-sports.io/football/teams/57.png", time: "11:00", type: "L" },
    "2026-10-24": { opponent: "Aston Villa", logo: "https://media.api-sports.io/football/teams/66.png", time: "08:30", type: "V" },
    "2026-10-31": { opponent: "Brighton", logo: "https://media.api-sports.io/football/teams/51.png", time: "12:00", type: "L" },
    "2026-11-07": { opponent: "Nottingham Forest", logo: "https://media.api-sports.io/football/teams/65.png", time: "12:00", type: "V" },
    "2026-11-21": { opponent: "Fulham", logo: "https://media.api-sports.io/football/teams/36.png", time: "12:00", type: "L" },
    "2026-11-28": { opponent: "Arsenal", logo: "https://media.api-sports.io/football/teams/42.png", time: "12:00", type: "V" },
    "2026-12-02": { opponent: "Leeds United", logo: "https://media.api-sports.io/football/teams/63.png", time: "17:00", type: "L" },
    "2026-12-05": { opponent: "Brentford", logo: "https://media.api-sports.io/football/teams/55.png", time: "12:00", type: "V" },
    "2026-12-12": { opponent: "Chelsea", logo: "https://media.api-sports.io/football/teams/49.png", time: "12:00", type: "L" },
    "2026-12-19": { opponent: "Hull City", logo: "https://media.api-sports.io/football/teams/68.png", time: "12:00", type: "L" },
    "2026-12-26": { opponent: "Newcastle", logo: "https://media.api-sports.io/football/teams/34.png", time: "12:00", type: "V" },
    "2026-12-30": { opponent: "Everton", logo: "https://media.api-sports.io/football/teams/45.png", time: "17:00", type: "V" },
    "2027-01-02": { opponent: "Tottenham", logo: "https://media.api-sports.io/football/teams/47.png", time: "12:00", type: "L" },
    "2027-01-06": { opponent: "Leeds United", logo: "https://media.api-sports.io/football/teams/63.png", time: "17:00", type: "V" },
    "2027-01-16": { opponent: "Nottingham Forest", logo: "https://media.api-sports.io/football/teams/65.png", time: "12:00", type: "L" },
    "2027-01-23": { opponent: "Brighton", logo: "https://media.api-sports.io/football/teams/51.png", time: "12:00", type: "V" },
    "2027-01-30": { opponent: "Arsenal", logo: "https://media.api-sports.io/football/teams/42.png", time: "12:00", type: "L" },
    "2027-02-06": { opponent: "Fulham", logo: "https://media.api-sports.io/football/teams/36.png", time: "12:00", type: "V" },
    "2027-02-10": { opponent: "Tottenham", logo: "https://media.api-sports.io/football/teams/47.png", time: "17:00", type: "V" },
    "2027-02-20": { opponent: "Newcastle", logo: "https://media.api-sports.io/football/teams/34.png", time: "12:00", type: "L" },
    "2027-02-27": { opponent: "Hull City", logo: "https://media.api-sports.io/football/teams/68.png", time: "12:00", type: "V" },
    "2027-03-03": { opponent: "Everton", logo: "https://media.api-sports.io/football/teams/45.png", time: "17:00", type: "L" },
    "2027-03-13": { opponent: "Coventry City", logo: "https://media.api-sports.io/football/teams/1346.png", time: "12:00", type: "V" },
    "2027-03-20": { opponent: "Manchester United", logo: "https://media.api-sports.io/football/teams/33.png", time: "12:00", type: "L" },
    "2027-04-10": { opponent: "Bournemouth", logo: "https://media.api-sports.io/football/teams/35.png", time: "10:00", type: "V" },
    "2027-04-17": { opponent: "Crystal Palace", logo: "https://media.api-sports.io/football/teams/52.png", time: "10:00", type: "L" },
    "2027-04-24": { opponent: "Chelsea", logo: "https://media.api-sports.io/football/teams/49.png", time: "10:00", type: "V" },
    "2027-05-01": { opponent: "Brentford", logo: "https://media.api-sports.io/football/teams/55.png", time: "10:00", type: "L" },
    "2027-05-08": { opponent: "Liverpool", logo: "https://media.api-sports.io/football/teams/40.png", time: "10:00", type: "L" },
    "2027-05-15": { opponent: "Ipswich Town", logo: "https://media.api-sports.io/football/teams/57.png", time: "10:00", type: "V" },
    "2027-05-23": { opponent: "Aston Villa", logo: "https://media.api-sports.io/football/teams/66.png", time: "10:00", type: "L" },
    "2027-05-30": { opponent: "Sunderland", logo: "https://media.api-sports.io/football/teams/746.png", time: "11:00", type: "V" }
  };

  const months = [
    { name: "Agosto 2026", year: 2026, month: 7 },
    { name: "Septiembre 2026", year: 2026, month: 8 },
    { name: "Octubre 2026", year: 2026, month: 9 },
    { name: "Noviembre 2026", year: 2026, month: 10 },
    { name: "Diciembre 2026", year: 2026, month: 11 },
    { name: "Enero 2027", year: 2027, month: 0 },
    { name: "Febrero 2027", year: 2027, month: 1 },
    { name: "Marzo 2027", year: 2027, month: 2 },
    { name: "Abril 2027", year: 2027, month: 3 },
    { name: "Mayo 2027", year: 2027, month: 4 }
  ];

  const today = new Date();
  today.setHours(0, 0, 0, 0);

  const monthSelector = document.getElementById("monthSelector");
  const calendarGrid = document.getElementById("calendarGrid");

  function renderMonthButtons() {
    months.forEach((m, index) => {
      const btn = document.createElement("button");
      btn.className = `month-btn ${index === 0 ? "active" : ""}`;
      btn.textContent = m.name;
      btn.addEventListener("click", () => {
        document.querySelectorAll(".month-btn").forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        renderCalendar(m.year, m.month);
      });
      monthSelector.appendChild(btn);
    });
  }

  function renderCalendar(year, month) {
    calendarGrid.innerHTML = "";

    const firstDay = new Date(year, month, 1);
    const lastDay = new Date(year, month + 1, 0);
    
    // Ajustar para iniciar en Lunes (0 = Lunes, 6 = Domingo)
    let startDayIndex = firstDay.getDay() - 1;
    if (startDayIndex === -1) startDayIndex = 6;

    const totalDays = lastDay.getDate();

    // Días vacíos previos
    for (let i = 0; i < startDayIndex; i++) {
      const emptyCell = document.createElement("div");
      emptyCell.className = "day-cell empty";
      calendarGrid.appendChild(emptyCell);
    }

    // Días del mes
    for (let day = 1; day <= totalDays; day++) {
      const cell = document.createElement("div");
      cell.className = "day-cell";

      const currentDate = new Date(year, month, day);
      const dateString = `${year}-${String(month + 1).padStart(2, '0')}-${String(day).padStart(2, '0')}`;

      // Opacar si ya pasó la fecha
      if (currentDate < today) {
        cell.classList.add("past");
      } else if (currentDate.getTime() === today.getTime()) {
        cell.classList.add("today");
      }

      const dayNum = document.createElement("div");
      dayNum.className = "day-num";
      dayNum.textContent = day;
      cell.appendChild(dayNum);

      // Si hay partido programado
      if (matches[dateString]) {
        cell.classList.add("has-match");
        const match = matches[dateString];

        const matchDiv = document.createElement("div");
        matchDiv.className = "match-content";
        matchDiv.innerHTML = `
          <img src="${match.logo}" alt="${match.opponent}" title="${match.opponent}">
          <div class="match-details">
            <span class="match-time">${match.time}</span>
            <div class="match-tag">${match.type === 'L' ? 'Local' : 'Visita'}</div>
          </div>
        `;
        cell.appendChild(matchDiv);
      }

      calendarGrid.appendChild(cell);
    }
  }

  // Inicializar
  renderMonthButtons();
  renderCalendar(months[0].year, months[0].month);
</script>

</body>
</html>
