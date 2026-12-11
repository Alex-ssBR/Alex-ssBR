
<div id="robo-estrelas-container" style="position: relative; width: 100%; max-width: 820px; height: 280px; margin: 0 auto; border-radius: 14px; overflow: hidden; background: radial-gradient(circle at top, #0B192C 0%, #05080F 85%); border: 1px solid rgba(56, 189, 248, 0.25);">
  <canvas id="roboCanvas" style="display: block; width: 100%; height: 100%;"></canvas>
</div>

<script>
(() => {
  const container = document.getElementById("robo-estrelas-container");
  const canvas = document.getElementById("roboCanvas");
  const ctx = canvas.getContext("2d");

  let width = 0;
  let height = 0;
  let dpr = Math.min(window.devicePixelRatio || 1, 2);

  // Posição inicial do alvo (centro superior)
  const pointer = { x: 410, y: 120, active: false };

  const stars = Array.from({ length: 65 }, (_, i) => ({
    xRatio: ((i * 73) % 100) / 100,
    yRatio: ((i * 41 + 17) % 100) / 100,
    radius: (i % 3) * 0.7 + 0.8,
    phase: i * 0.65,
    speed: 0.015 + (i % 5) * 0.005
  }));

  function resize() {
    const rect = container.getBoundingClientRect();
    width = Math.max(300, rect.width);
    height = Math.max(200, rect.height);
    dpr = Math.min(window.devicePixelRatio || 1, 2);
    canvas.width = Math.floor(width * dpr);
    canvas.height = Math.floor(height * dpr);
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    if (!pointer.active) {
      pointer.x = width * 0.5;
      pointer.y = height * 0.35;
    }
  }

  function updatePointer(clientX, clientY) {
    const rect = canvas.getBoundingClientRect();
    pointer.x = clientX - rect.left;
    pointer.y = clientY - rect.top;
    pointer.active = true;
  }

  container.addEventListener("mousemove", (e) => updatePointer(e.clientX, e.clientY));
  container.addEventListener("touchmove", (e) => {
    if (e.touches.length > 0) {
      updatePointer(e.touches[0].clientX, e.touches[0].clientY);
    }
  }, { passive: true });
  container.addEventListener("mouseleave", () => {
    pointer.active = false;
  });

  function drawStars(time) {
    for (const s of stars) {
      const x = s.xRatio * width;
      const y = s.yRatio * height;
      const alpha = 0.25 + 0.75 * (0.5 + 0.5 * Math.sin(time * s.speed + s.phase));
      ctx.beginPath();
      ctx.arc(x, y, s.radius, 0, Math.PI * 2);
      ctx.fillStyle = `rgba(125, 211, 252, ${alpha.toFixed(3)})`;
      ctx.fill();
    }
  }

  function drawRobot(time) {
    const idleX = width * 0.5 + Math.cos(time * 0.015) * 35;
    const idleY = height * 0.42 + Math.sin(time * 0.025) * 8;
    const targetX = pointer.active ? pointer.x : idleX;
    const targetY = pointer.active ? pointer.y : idleY;

    const headX = width * 0.5;
    const headY = height * 0.47 + Math.sin(time * 0.03) * 3;
    const headW = Math.min(180, width * 0.26);
    const headH = 112;

    // Antena
    const antTipX = headX + (targetX - headX) * 0.06;
    const antTipY = headY - headH * 0.5 - 26;
    ctx.beginPath();
    ctx.moveTo(headX, headY - headH * 0.5);
    ctx.lineTo(antTipX, antTipY);
    ctx.strokeStyle = "#38BDF8";
    ctx.lineWidth = 2.5;
    ctx.stroke();

    ctx.beginPath();
    ctx.arc(antTipX, antTipY, 5, 0, Math.PI * 2);
    ctx.fillStyle = "#7DD3FC";
    ctx.fill();

    // Cabeça do robô
    const left = headX - headW * 0.5;
    const top = headY - headH * 0.5;
    ctx.fillStyle = "#0F172A";
    ctx.strokeStyle = "#38BDF8";
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.roundRect(left, top, headW, headH, 22);
    ctx.fill();
    ctx.stroke();

    // Visor escuro interno
    const visorPad = 14;
    const visorW = headW - visorPad * 2;
    const visorH = 54;
    const visorX = left + visorPad;
    const visorY = top + 18;
    ctx.fillStyle = "#020617";
    ctx.beginPath();
    ctx.roundRect(visorX, visorY, visorW, visorH, 14);
    ctx.fill();

    // Cálculo do olhar para o mouse
    const eyeOffsets = [-visorW * 0.23, visorW * 0.23];
    const eyeCenterY = visorY + visorH * 0.5;
    const maxShiftX = 11;
    const maxShiftY = 7;

    for (const offset of eyeOffsets) {
      const eyeBaseX = headX + offset;
      const dx = targetX - eyeBaseX;
      const dy = targetY - eyeCenterY;
      const angle = Math.atan2(dy, dx);
      const dist = Math.min(1, Math.hypot(dx, dy) / 140);

      const pupilX = eyeBaseX + Math.cos(angle) * maxShiftX * dist;
      const pupilY = eyeCenterY + Math.sin(angle) * maxShiftY * dist;

      // Brilho azul ao redor do olho
      ctx.shadowColor = "#38BDF8";
      ctx.shadowBlur = 12;

      ctx.beginPath();
      ctx.ellipse(pupilX, pupilY, 10, 12, 0, 0, Math.PI * 2);
      ctx.fillStyle = "#38BDF8";
      ctx.fill();

      ctx.shadowBlur = 0;

      // Reflexo claro
      ctx.beginPath();
      ctx.arc(pupilX - 3, pupilY - 4, 3, 0, Math.PI * 2);
      ctx.fillStyle = "#E0F2FE";
      ctx.fill();
    }

    // Boca / indicador de status minimalista
    const mouthW = 34;
    ctx.beginPath();
    ctx.moveTo(headX - mouthW * 0.5, top + headH - 18);
    ctx.lineTo(headX + mouthW * 0.5, top + headH - 18);
    ctx.strokeStyle = "rgba(125, 211, 252, 0.55)";
    ctx.lineWidth = 2.5;
    ctx.lineCap = "round";
    ctx.stroke();

    // Nome e pilares sem repetição
    ctx.fillStyle = "#E0F2FE";
    ctx.font = "600 18px system-ui, -apple-system, sans-serif";
    ctx.textAlign = "center";
    ctx.fillText("Alex Silva Santos", headX, height - 34);

    ctx.fillStyle = "#7DD3FC";
    ctx.font = "400 12px monospace";
    ctx.fillText("Software Dev • Python • AI Trainer", headX, height - 14);
  }

  let frame = 0;
  function loop() {
    frame += 1;
    ctx.clearRect(0, 0, width, height);
    drawStars(frame);
    drawRobot(frame);
    requestAnimationFrame(loop);
  }

  resize();
  window.addEventListener("resize", resize);
  loop();
})();
</script>

---

## About Me

I'm **Alex Silva Santos**, a graduate in **Information Technology Management from FATEC**, passionate about software engineering, artificial intelligence, and technology-driven solutions.

I have professional experience in **AI training and evaluation at Outlier AI**, software testing through **Testlio**, and IT support and system implementation at **Santa Isabel City Hall**.

My technical background includes Python development, backend systems, web applications, APIs, databases, and software quality assurance.

I enjoy solving complex problems, exploring emerging technologies, and building practical solutions that make a difference.

---

## Professional Experience

<table>
  <tr>
    <td width="50%">
      <h3>Artificial Intelligence</h3>
      <strong>Outlier AI — AI Trainer & Specialist</strong>
      <p>Evaluating AI-generated responses, identifying inaccuracies, analyzing technical content, and applying programming logic and prompt engineering.</p>
    </td>
    <td width="50%">
      <h3>Software Quality</h3>
      <strong>Testlio — Software Testing</strong>
      <p>Software testing, identifying issues, analyzing application behavior, and contributing to software quality.</p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <h3>IT & Software Development</h3>
      <strong>Santa Isabel City Hall — IT Support</strong>
      <p>Technical support, hardware and software maintenance, troubleshooting, and participation in the implementation of an IT project.</p>
    </td>
  </tr>
</table>

---

## Tech Stack

### Programming Languages
<div>
  <img src="https://skillicons.dev/icons?i=python,javascript,php,cs,java" />
</div>

### Frontend Development
<div>
  <img src="https://skillicons.dev/icons?i=html,css,react,vite" />
</div>

### Backend & Databases
<div>
  <img src="https://skillicons.dev/icons?i=flask,django,mysql,postgres,sqlite" />
</div>

### Tools & Environments
<div>
  <img src="https://skillicons.dev/icons?i=git,github,linux,windows,vscode" />
</div>

---

## Featured Projects

| Project | Description | Technologies |
|---|---|---|
| **SGTS** | Sustainable recycling management system. | Python, Web Development |
| **IT Support Management System** | Management of technical support requests and maintenance workflows. | Python, Django, SQL |
| **Library Management System** | Web application for organizing library collections. | Python, Django, SQLite |
| **Real-Time Libras Communication System** | AI-based communication system using Brazilian Sign Language. | Python, OpenCV, MediaPipe, TensorFlow |

---

## Areas of Interest

- Software Engineering & Backend Development
- Python Development & API Integration
- Artificial Intelligence & AI Training
- Software Quality Assurance
- Cloud Computing & Automation

---

## Let's Connect

I'm always interested in learning, collaborating, and contributing to meaningful technology projects.

<p align="center">
  <a href="https://www.linkedin.com/in/alex-silva-santos-93b805282/">
    <img src="https://img.shields.io/badge/LinkedIn-Alex%20Silva%20Santos-0A66C2?style=for-the-badge&logo=linkedin" />
  </a>
</p>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0077B6,100:0D1117&height=100&section=footer" width="100%" />
</div>
