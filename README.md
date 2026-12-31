/* Emperor animation pack. Add before </body>: <script src="enhance.js"></script> */
(() => {
  // Add your project screenshots here, e.g. {img:'images/sales.png', title:'Sales dashboard', link:'https://...'}
  const GALLERY = [];
  const calm = matchMedia('(prefers-reduced-motion: reduce)').matches;  
  const G = '#18B800', L = '#5CE000';
  const art = p => 'https://cdn.jsdelivr.net/gh/microsoft/fluentui-emoji@main/assets/' + p;
  const HERO = art('Man%20technologist/Dark/3D/man_technologist_3d_dark.png');
  const ICONS = [[/expertise|what i do/i, 'Bar%20chart/3D/bar_chart_3d.png'], [/work speaks|project/i, 'Rocket/3D/rocket_3d.png'],
    [/think with data/i, 'Robot/3D/robot_3d.png'], [/data decoded/i, 'Books/3D/books_3d.png']];
  const make = (tag, css, parent = document.body) => { const e = document.createElement(tag); e.style.cssText = css; parent.appendChild(e); return e; };
  const move = (el, frames, opt) => calm ? null : el.animate(frames, opt);

  // Scroll progress bar
  const bar = make('div', `position:fixed;top:0;left:0;height:4px;width:0;background:linear-gradient(90deg,${G},${L});z-index:9999;pointer-events:none`);
  addEventListener('scroll', () => bar.style.width = scrollY / Math.max(1, document.documentElement.scrollHeight - innerHeight) * 100 + '%', { passive: true });

  // 3D icons beside section headings
  document.querySelectorAll('h2').forEach(h => {
    const m = ICONS.find(([re]) => re.test(h.textContent));
    if (!m) return;
    const i = make('img', 'width:clamp(56px,9vw,96px);display:block;margin-bottom:8px', h.parentNode);
    i.src = art(m[1]); i.alt = ''; h.before(i);
    move(i, [{ translate: '0 0', rotate: '-4deg' }, { translate: '0 -12px', rotate: '4deg' }], { duration: 2200, iterations: Infinity, direction: 'alternate', easing: 'ease-in-out' });
  });

  // Project gallery (appears once GALLERY has items)
  if (GALLERY.length) {
    const s = make('section', 'max-width:1100px;margin:48px auto;padding:0 20px');
    const foot = document.querySelector('footer'); if (foot) foot.before(s);
    make('h2', '', s).textContent = 'Project gallery';
    const grid = make('div', 'display:grid;gap:20px;grid-template-columns:repeat(auto-fit,minmax(min(100%,300px),1fr))', s);
    GALLERY.forEach(p => {
      const a = make('a', `display:block;border:2px solid ${G};border-radius:16px;overflow:hidden;color:inherit;text-decoration:none`, grid);
      a.href = p.link || p.img; a.target = '_blank'; a.rel = 'noopener'; a.className = 'emp-card';
      const i = make('img', 'width:100%;aspect-ratio:16/9;object-fit:cover;display:block', a); i.src = p.img; i.alt = p.title;
      make('b', 'display:block;padding:12px 16px', a).textContent = p.title;
    });
  }

  // Reveal on scroll
  const seen = new IntersectionObserver(es => es.forEach(e => {
    if (!e.isIntersecting) return;
    seen.unobserve(e.target);
    move(e.target, [{ opacity: 0, translate: '0 36px' }, { opacity: 1, translate: '0 0' }], { duration: 700, easing: 'ease-out' });
  }), { threshold: .15 });
  document.querySelectorAll('h2,[class*="card"],article').forEach(e => seen.observe(e));

  // Count up figures such as 18,000+
  document.querySelectorAll('body *').forEach(el => {
    const t = el.textContent.trim();
    if (calm || el.children.length || !/^[\d,]+\+?$/.test(t) || !t.includes('+')) return;
    const end = +t.replace(/\D/g, ''), t0 = performance.now();
    const step = now => { const k = Math.min(1, (now - t0) / 1600); el.textContent = k < 1 ? Math.round(end * k).toLocaleString('en') : t; if (k < 1) requestAnimationFrame(step); };
    requestAnimationFrame(step);
  });

  // 3D tilt on cards
  let last;
  addEventListener('pointermove', e => {
    if (calm || e.pointerType !== 'mouse') return;
    const c = e.target.closest('[class*="card"],article');
    if (last && last !== c) last.style.transform = '';
    last = c; if (!c) return;
    const r = c.getBoundingClientRect(), x = (e.clientX - r.left) / r.width - .5, y = (e.clientY - r.top) / r.height - .5;
    c.style.transform = `perspective(800px) rotateX(${-y * 7}deg) rotateY(${x * 7}deg)`;
  });

  // Click burst
  addEventListener('click', e => {
    if (calm || !e.clientX) return;
    for (let n = 0; n < 14; n++) {
      const d = make('i', `position:fixed;left:${e.clientX}px;top:${e.clientY}px;width:8px;height:8px;border-radius:50%;background:${n % 2 ? G : L};pointer-events:none;z-index:9999`);
      const a = n / 14 * Math.PI * 2;
      d.animate([{ transform: 'none', opacity: 1 }, { transform: `translate(${Math.cos(a) * 60}px,${Math.sin(a) * 60}px) scale(0)`, opacity: 0 }], 600).onfinish = () => d.remove();
    }
  });

  // Cartoon guide: click for tips
  const tips = [['Hi! Click me for a tour 👋'], ['See my projects 🚀', /work speaks|portfolio/i], ['Learn data with me 📊', /think with data/i], ['Get Data Decoded 📘', /data decoded/i], ['Let’s work together 🤝', /collaborate|building the future/i]];
  let n = 0;
  const box = make('div', 'position:fixed;right:14px;bottom:14px;z-index:9998;display:flex;align-items:flex-end;gap:6px');
  const say = make('span', `background:#000;color:#fff;border:2px solid ${G};border-radius:14px;padding:8px 12px;font:600 13px sans-serif;max-width:180px`, box);
  const btn = make('button', 'background:none;border:0;padding:0;cursor:pointer', box);
  btn.setAttribute('aria-label', 'Take a tour');
  const guy = make('img', 'width:72px;display:block', btn); guy.src = HERO; guy.alt = '';
  say.textContent = tips[0][0];
  setTimeout(() => say.hidden = true, 6000);
  btn.onclick = () => {
    n = (n + 1) % tips.length;
    const [text, re] = tips[n];
    say.hidden = false; say.textContent = text;
    move(guy, [{ translate: '0 0' }, { translate: '0 -28px', rotate: '12deg' }, { translate: '0 0' }], 500);
    const h = re && [...document.querySelectorAll('h2')].find(x => re.test(x.textContent));
    if (h) h.scrollIntoView({ behavior: calm ? 'auto' : 'smooth', block: 'center' }); else if (!re) scrollTo({ top: 0, behavior: 'smooth' });
  };
})();
