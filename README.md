<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<title>Calendario del hogar</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
  html, body { margin: 0; padding: 0; background: #101418; color: #f2f4f7;
    font-family: Roboto, "Droid Sans", Arial, sans-serif; }
  body { padding: 14px; }
  #izq { float: left; width: 63%; }
  #der { float: right; width: 35%; }
  .caja { background: #1a2027; border-radius: 10px; padding: 12px 16px; margin-bottom: 12px; }

  /* Calendario */
  #cabecera { overflow: hidden; margin-bottom: 6px; }
  #titulo { float: left; font-size: 32px; font-weight: 300; line-height: 44px; }
  #nav { float: right; }
  #nav span { display: inline-block; min-width: 44px; text-align: center; font-size: 26px; line-height: 40px;
    margin-left: 6px; padding: 0 10px; background: #2a323b; border-radius: 6px; cursor: pointer; }
  table#cal { width: 100%; table-layout: fixed; border-collapse: collapse; }
  table#cal th { font-size: 15px; font-weight: 400; color: #7a8896; padding: 2px 0 6px 0; text-align: center; }
  table#cal th.fin { color: #8e8aa8; }
  table#cal td { height: 64px; vertical-align: top; text-align: left; padding: 4px 6px; overflow: hidden;
    border-top: 1px solid #2a323b; cursor: pointer; }
  td .n { font-size: 22px; line-height: 26px; color: #f2f4f7; }
  td .fl { font-size: 12px; line-height: 14px; color: #ff9b8a; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  td .ev { font-size: 13px; line-height: 15px; color: #ffd54f; }
  td.fin .n { color: #b3b0cc; }
  td.fer .n { color: #ff8a80; }
  td.otro .n { color: #4a5560; }
  td.otro .fl { color: #7a4a45; }
  td.otro .ev { color: #7a6a30; }
  td.hoy { background: #2b7bb9; }
  td.hoy .n { color: #ffffff; font-weight: bold; }
  td.hoy .fl { color: #ffe0db; }
  td.hoy .ev { color: #fff59d; }
  #leyenda { font-size: 13px; color: #8a97a4; margin-top: 8px; line-height: 18px; }
  #leyenda .rojo { color: #ff9b8a; }
  #leyenda .amar { color: #ffd54f; }
  #proximo { font-size: 15px; color: #f2f4f7; margin-top: 6px; }

  /* Lateral */
  #hora { font-size: 84px; line-height: 88px; font-weight: 300; letter-spacing: -1px; }
  #hora .seg { font-size: 26px; color: #7a8896; letter-spacing: 0; margin-left: 6px; }
  #fecha { font-size: 19px; color: #b9c3cd; margin-top: 2px; }
  h2 { margin: 0 0 4px 0; font-size: 17px; font-weight: 400; color: #7fc8ff; }
  #temp { font-size: 58px; line-height: 62px; font-weight: 300; }
  #desc { font-size: 21px; }
  #viento, #hoyinfo { font-size: 15px; color: #b9c3cd; margin-top: 3px; }
  table#prox { width: 100%; border-collapse: collapse; margin-top: 8px; table-layout: fixed; }
  table#prox th { font-size: 11px; font-weight: 400; color: #6d7a87; text-align: left; padding: 0 2px 3px 2px; }
  table#prox th.d { width: 24%; }
  table#prox th.c { width: 31%; }
  table#prox th.r { width: 17%; }
  table#prox th.t { width: 28%; text-align: right; }
  table#prox td { padding: 4px 2px; border-top: 1px solid #2a323b; font-size: 13px; color: #b9c3cd;
    vertical-align: middle; white-space: nowrap; overflow: hidden; }
  table#prox td.d { font-size: 15px; color: #f2f4f7; }
  table#prox td.c { white-space: normal; font-size: 12px; line-height: 14px; }
  table#prox td.r { color: #8ab4d6; }
  table#prox td.t { text-align: right; font-size: 15px; color: #7fc8ff; }
  #act { font-size: 12px; color: #6d7a87; margin-top: 6px; line-height: 16px; }

  /* Ventana de un dia */
  #vel { display: none; position: fixed; left: 0; top: 0; right: 0; bottom: 0; background: rgba(0,0,0,0.78); z-index: 10; }
  #vbox { width: 520px; max-width: 92%; margin: 16px auto 0 auto; background: #1a2027; border-radius: 10px;
    padding: 14px 20px; max-height: 88%; overflow: auto; box-sizing: border-box; }
  #vtit { font-size: 24px; font-weight: 300; }
  #vfer { display: none; font-size: 16px; color: #ff9b8a; margin-top: 4px; }
  #vlista { list-style: none; margin: 10px 0 0 0; padding: 0; }
  #vlista li { padding: 8px 0; border-top: 1px solid #2a323b; font-size: 19px; overflow: hidden; }
  #vlista li .x { float: right; color: #8a97a4; font-size: 28px; padding: 0 8px; cursor: pointer; }
  #vlista li .hh { color: #7fc8ff; }
  #vvacio { color: #6d7a87; font-size: 16px; padding: 8px 0; }
  #vbox input { width: 96%; font-size: 18px; padding: 8px; margin-top: 6px; background: #101418;
    color: #f2f4f7; border: 1px solid #3a4550; border-radius: 6px; }
  #vbox button { font-size: 18px; padding: 8px 18px; margin: 10px 8px 0 0; background: #2b7bb9; color: #fff; border: 0; border-radius: 6px; }
  #vbox button.sec { background: #2a323b; }
  #v_err { color: #ff9b8a; font-size: 14px; margin-top: 6px; }
  #v_estado { color: #8aa0b3; font-size: 13px; margin-top: 6px; }
  #v_caja { width: 96%; font-size: 13px; background: #101418; color: #e6edf3; border: 1px solid #2a323b; margin-top: 6px; }

  @media (max-width: 700px) {
    #izq, #der { float: none; width: auto; }
  }
</style>
</head>
<body>

<div id="izq">
  <div class="caja">
    <div id="cabecera">
      <div id="titulo">&nbsp;</div>
      <div id="nav"><span id="ant">&lsaquo;</span><span id="hoyb">Hoy</span><span id="sig">&rsaquo;</span></div>
    </div>
    <table id="cal"></table>
    <div id="proximo"></div>
    <div id="leyenda"></div>
  </div>
</div>

<div id="der">
  <div class="caja">
    <div id="hora">--:--</div>
    <div id="fecha">&nbsp;</div>
  </div>
  <div class="caja">
    <h2>Hoy en Santiago</h2>
    <div id="temp">--&deg;</div>
    <div id="desc">Cargando clima...</div>
    <div id="viento"></div>
    <div id="hoyinfo"></div>
    <table id="prox"></table>
    <div id="act"></div>
  </div>
</div>

<div id="vel">
  <div id="vbox">
    <div id="vtit"></div>
    <div id="vfer"></div>
    <ul id="vlista"></ul>
    <div id="vvacio">No hay eventos este d&iacute;a.</div>
    <input id="v_hora" type="text" placeholder="Hora HH:MM (opcional)">
    <input id="v_texto" type="text" placeholder="Qu&eacute; hay que hacer">
    <div>
      <button id="v_ok">Agregar</button><button id="v_cerrar" class="sec">Cerrar</button>
    </div>
    <div id="v_err"></div>
    <div id="v_estado"></div>
    <button id="v_resp" class="sec">Respaldo</button><button id="v_rest" class="sec" style="display:none">Restaurar</button>
    <textarea id="v_caja" rows="3" style="display:none"></textarea>
  </div>
</div>

<script>
(function () {
  var DIAS = ['domingo','lunes','martes','miércoles','jueves','viernes','sábado'];
  var DIAS_C = ['Dom','Lun','Mar','Mié','Jue','Vie','Sáb'];
  var MESES = ['enero','febrero','marzo','abril','mayo','junio','julio','agosto','septiembre','octubre','noviembre','diciembre'];
  var CLAVE = 'calendarioHogarEventos';

  /* Clima: se pide directo a Open-Meteo (sin servidor ni PC). */
  var URL_DIRECTA = 'https://api.open-meteo.com/v1/forecast?latitude=-33.4489&longitude=-70.6693' +
    '&current_weather=true&daily=weathercode,temperature_2m_max,temperature_2m_min,precipitation_probability_max' +
    '&timezone=America%2FSantiago&forecast_days=7';

  function $(id) { return document.getElementById(id); }
  function p2(n) { return (n < 10 ? '0' : '') + n; }
  function mayus(s) { return s.charAt(0).toUpperCase() + s.slice(1); }
  function esc(s) {
    return String(s).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;');
  }

  /* ---------- Hora de Chile ----------
     No depende de la zona horaria de la tablet: toma la hora universal (UTC) y le suma el desfase de Chile.
     Usa el reloj de la tablet: si esta mal puesto, se corrige en Ajustes > Fecha y hora (hora automatica). */
  var deltaMs = 0;            // sin servidor: se usa el reloj de la tablet

  // dia del mes del primer sabado de un mes (mes 0-11)
  function primerSabado(anio, mes) {
    var dow = new Date(Date.UTC(anio, mes, 1)).getUTCDay();   // 0 domingo ... 6 sabado
    return 1 + ((6 - dow + 7) % 7);
  }
  // Regla vigente: horario de verano (UTC-3) desde el primer sabado de septiembre a las 24:00
  // hasta el primer sabado de abril a las 24:00; el resto del anio rige UTC-4.
  function offsetRegla(utcMs) {
    var y = new Date(utcMs - 4 * 3600000).getUTCFullYear();
    var finVerano = Date.UTC(y, 3, primerSabado(y, 3) + 1, 3, 0, 0);      // domingo 03:00 UTC
    var inicioVerano = Date.UTC(y, 8, primerSabado(y, 8) + 1, 4, 0, 0);   // domingo 04:00 UTC
    if (utcMs >= finVerano && utcMs < inicioVerano) return -240;
    return -180;
  }
  function offsetChile(utcMs) { return offsetRegla(utcMs); }
  // Devuelve un Date cuyos campos UTC (getUTCHours, getUTCDate...) son la hora de pared de Chile.
  function ahoraChile() {
    var u = new Date().getTime() + deltaMs;
    return new Date(u + offsetChile(u) * 60000);
  }
  function fechaStr(d) { return d.getUTCFullYear() + '-' + p2(d.getUTCMonth() + 1) + '-' + p2(d.getUTCDate()); }
  function aFecha(f) {
    var p = f.split('-');
    return new Date(Date.UTC(parseInt(p[0], 10), parseInt(p[1], 10) - 1, parseInt(p[2], 10)));
  }
  function hoyStr() { return fechaStr(ahoraChile()); }

  /* ---------- Feriados nacionales de Chile (se calculan para cualquier anio) ----------
     Fijos: 1 ene, 1 may, 21 may, 16 jul, 15 ago, 18 y 19 sep, 1 nov, 8 dic, 25 dic.
     Moviles: Viernes y Sabado Santo (segun la Pascua); 29 jun y 12 oct (Ley 19.668); 31 oct (Ley 20.299);
     17 y 20 sep (Leyes 20.215 y 20.983); 2 ene (Ley 20.983); Pueblos Indigenas = dia del solsticio de
     invierno en Chile (Ley 21.357).
     No incluyen elecciones, feriados regionales (Arica, Chillan) ni el feriado bancario. */
  var CACHE_FER = {};

  // Terminos periodicos de Meeus (Astronomical Algorithms, cap. 27) para el solsticio de junio: [A, B, C]
  var SOL_TERMINOS = [
    [485, 324.96, 1934.136], [203, 337.23, 32964.467], [199, 342.08, 20.186], [182, 27.85, 445267.112],
    [156, 73.14, 45036.886], [136, 171.52, 22518.443], [77, 222.54, 65928.934], [74, 296.72, 3034.906],
    [70, 243.58, 9037.513], [58, 119.81, 33718.147], [52, 297.17, 150.678], [50, 21.02, 2281.226],
    [45, 247.54, 29929.562], [44, 325.15, 31555.956], [29, 60.93, 4443.417], [18, 155.12, 67555.328],
    [17, 288.79, 4562.452], [16, 198.04, 62894.029], [14, 199.76, 31436.921], [12, 95.39, 14577.848],
    [12, 287.11, 31931.756], [12, 320.81, 34777.259], [9, 227.73, 1222.114], [8, 15.45, 16859.074]
  ];

  // instante (ms UTC) del solsticio de junio, con precision de unos pocos minutos
  function solsticioJunioUTC(anio) {
    var Y = (anio - 2000) / 1000;
    var jde0 = 2451716.56767 + 365241.62603 * Y + 0.00325 * Y * Y + 0.00888 * Y * Y * Y - 0.00030 * Y * Y * Y * Y;
    var T = (jde0 - 2451545.0) / 36525;
    var rad = Math.PI / 180;
    var W = (35999.373 * T - 2.47) * rad;
    var dl = 1 + 0.0334 * Math.cos(W) + 0.0007 * Math.cos(2 * W);
    var S = 0;
    var i, t;
    for (i = 0; i < SOL_TERMINOS.length; i++) {
      t = SOL_TERMINOS[i];
      S += t[0] * Math.cos((t[1] + t[2] * T) * rad);
    }
    var jde = jde0 + 0.00001 * S / dl;
    var jd = jde - 69 / 86400;                  // de tiempo dinamico a tiempo universal (~69 s)
    return Math.round((jd - 2440587.5) * 86400000);
  }

  // Domingo de Pascua (calendario gregoriano): devuelve [mes 1-12, dia]
  function pascua(a) {
    var b = Math.floor(a / 100), c = a % 100;
    var aa = a % 19;
    var d = Math.floor(b / 4), e = b % 4;
    var f = Math.floor((b + 8) / 25);
    var g = Math.floor((b - f + 1) / 3);
    var h = (19 * aa + b - d - g + 15) % 30;
    var i = Math.floor(c / 4), k = c % 4;
    var l = (32 + 2 * e + 2 * i - h - k) % 7;
    var m = Math.floor((aa + 11 * h + 22 * l) / 451);
    var mes = Math.floor((h + l - 7 * m + 114) / 31);
    var dia = ((h + l - 7 * m + 114) % 31) + 1;
    return [mes, dia];
  }

  function dowDe(a, m, d) { return new Date(Date.UTC(a, m, d)).getUTCDay(); }      // 0 domingo ... 6 sabado
  function claveFecha(a, m, d) { return fechaStr(new Date(Date.UTC(a, m, d))); }   // m: 0-11; admite dias fuera de mes

  // Ley 19.668: martes, miercoles o jueves -> lunes anterior; viernes -> lunes siguiente; lunes, sabado y domingo no se mueven
  function diaTrasladado(a, m, d) {
    var w = dowDe(a, m, d);
    if (w >= 2 && w <= 4) return d - (w - 1);
    if (w === 5) return d + 3;
    return d;
  }

  function feriadosDe(a) {
    if (CACHE_FER[a]) return CACHE_FER[a];
    var f = {};
    function poner(m, d, nombre) { f[claveFecha(a, m, d)] = nombre; }
    var p = pascua(a);
    var d18 = dowDe(a, 8, 18);
    var w31 = dowDe(a, 9, 31);
    var ms, local;

    poner(0, 1, 'Año Nuevo');
    if (a >= 2017 && dowDe(a, 0, 1) === 0) poner(0, 2, 'Año Nuevo (adicional)');           // Ley 20.983
    poner(p[0] - 1, p[1] - 2, 'Viernes Santo');
    poner(p[0] - 1, p[1] - 1, 'Sábado Santo');
    poner(4, 1, 'Día del Trabajo');
    poner(4, 21, 'Glorias Navales');
    if (a >= 2022) {                                                                              // Ley 21.357
      ms = solsticioJunioUTC(a);
      local = new Date(ms + offsetRegla(ms) * 60000);
      f[fechaStr(local)] = 'Pueblos Indígenas';
    }
    poner(5, (a >= 2000 ? diaTrasladado(a, 5, 29) : 29), 'San Pedro y San Pablo');              // Ley 19.668
    poner(6, 16, 'Virgen del Carmen');
    poner(7, 15, 'Asunción de la Virgen');
    if (a >= 2008 && d18 === 2) poner(8, 17, 'Fiestas Patrias (adicional)');                    // Ley 20.215: 18 martes
    if (a >= 2008 && d18 === 3) poner(8, 20, 'Fiestas Patrias (adicional)');                    // Ley 20.215: 18 miercoles
    if (a >= 2017 && d18 === 6) poner(8, 17, 'Fiestas Patrias (adicional)');                    // Ley 20.983: 18 sabado
    poner(8, 18, 'Independencia Nacional');
    poner(8, 19, 'Glorias del Ejército');
    poner(9, (a >= 2000 ? diaTrasladado(a, 9, 12) : 12), 'Encuentro de Dos Mundos');             // Ley 19.668
    if (a >= 2009) {                                                                              // Ley 20.299
      poner(9, (w31 === 2 ? 27 : (w31 === 3 ? 33 : 31)), 'Iglesias Evangélicas');
    }
    poner(10, 1, 'Todos los Santos');
    poner(11, 8, 'Inmaculada Concepción');
    poner(11, 25, 'Navidad');
    CACHE_FER[a] = f;
    return f;
  }
  function nombreFeriado(f) { return feriadosDe(parseInt(f.substring(0, 4), 10))[f]; }

  function tick() {
    var d = ahoraChile();
    $('hora').innerHTML = p2(d.getUTCHours()) + ':' + p2(d.getUTCMinutes()) +
      '<span class="seg">' + p2(d.getUTCSeconds()) + '</span>';
    $('fecha').innerHTML = mayus(DIAS[d.getUTCDay()]) + ', ' + d.getUTCDate() + ' de ' + MESES[d.getUTCMonth()] + ' de ' + d.getUTCFullYear();
  }
  tick();
  setInterval(tick, 1000);

  /* ---------- Eventos (se guardan en la propia tablet) ----------
     Se escriben en dos lugares (localStorage y window.name), se verifican al guardar y se leen
     del que tenga la version mas nueva. Ademas hay respaldo manual por texto. */
  var memoria = null;          // copia en memoria: {t: instante, ev: [...]}
  var estadoGuardado = '';
  try { localStorage.setItem(CLAVE + '_prueba', '1'); localStorage.removeItem(CLAVE + '_prueba'); estadoGuardado = 'ok'; } catch (eP) { estadoGuardado = 'parcial'; }

  function esLista(x) { return Object.prototype.toString.call(x) === '[object Array]'; }
  function empaquetar(dato) {
    if (esLista(dato)) return { t: 0, ev: dato };                                  // formato antiguo
    if (dato && typeof dato === 'object' && esLista(dato.ev)) return { t: dato.t || 0, ev: dato.ev };
    return null;
  }
  function leerLS() {
    try { var s1 = localStorage.getItem(CLAVE); return s1 ? empaquetar(JSON.parse(s1)) : null; } catch (e) { return null; }
  }
  function leerWN() {
    try {
      var n = window.name || '';
      if (n.indexOf(CLAVE + '=') !== 0) return null;
      return empaquetar(JSON.parse(n.substring(CLAVE.length + 1)));
    } catch (e) { return null; }
  }
  function leerEventos() {
    if (memoria === null) {
      var a = leerLS(), b = leerWN();
      memoria = (a && b) ? (b.t > a.t ? b : a) : (a || b || { t: 0, ev: [] });
    }
    return memoria.ev.slice(0);
  }
  function guardarEventos(lista) {
    var paq = { t: new Date().getTime(), ev: lista };
    var txt = JSON.stringify(paq);
    var okLS = false, okWN = false;
    memoria = paq;
    try { localStorage.setItem(CLAVE, txt); okLS = (localStorage.getItem(CLAVE) === txt); } catch (e1) {}
    try { window.name = CLAVE + '=' + txt; okWN = true; } catch (e2) {}
    if (okLS) estadoGuardado = 'ok';
    else if (okWN) estadoGuardado = 'parcial';
    else estadoGuardado = 'error';
    pintarEstado();
    return okLS || okWN;
  }
  function pintarEstado() {
    var n = memoria ? memoria.ev.length : 0;
    var txt;
    if (estadoGuardado === 'ok') txt = 'Eventos guardados en la tablet (' + n + ').';
    else if (estadoGuardado === 'parcial') txt = '\u26a0 La tablet no deja guardar de forma permanente: los eventos se pierden si cierras el navegador. Usa Respaldo.';
    else if (estadoGuardado === 'error') txt = '\u26a0 No se pudo guardar el evento. Usa Respaldo para no perderlo.';
    else txt = '';
    $('v_estado').innerHTML = txt;
  }

  /* Respaldo manual: texto que se copia y se pega para restaurar */
  $('v_resp').onclick = function () {
    var caja = $('v_caja');
    caja.style.display = 'block';
    $('v_rest').style.display = 'inline-block';
    caja.value = JSON.stringify(leerEventos());
    try { caja.focus(); caja.select(); } catch (e) {}
    $('v_err').innerHTML = 'Copia este texto y guárdalo. Para restaurar, pégalo aquí y toca Restaurar.';
  };
  $('v_rest').onclick = function () {
    var dato = null;
    try { dato = JSON.parse($('v_caja').value); } catch (e) {}
    var p = empaquetar(dato);
    if (!p) { $('v_err').innerHTML = 'Ese texto no es un respaldo válido.'; return; }
    var actuales = leerEventos(), ids = {}, i, agregados = 0;
    for (i = 0; i < actuales.length; i++) ids[actuales[i].id] = true;
    for (i = 0; i < p.ev.length; i++) {
      var e = p.ev[i];
      if (e && e.id && e.f && e.t && !ids[e.id]) { actuales.push({ id: String(e.id), f: String(e.f), h: e.h ? String(e.h) : '', t: String(e.t) }); agregados++; }
    }
    guardarEventos(actuales);
    $('v_err').innerHTML = 'Restaurados ' + agregados + ' evento(s).';
    pintarDia();
    pintarCal();
  };

  function eventosDe(f) {
    var todos = leerEventos();
    var res = [];
    var i;
    for (i = 0; i < todos.length; i++) { if (todos[i].f === f) res.push(todos[i]); }
    res.sort(function (a, b) {
      var ka = a.h || '99:99';
      var kb = b.h || '99:99';
      return ka < kb ? -1 : (ka > kb ? 1 : 0);
    });
    return res;
  }

  /* ---------- Calendario mensual (semana desde el lunes) ---------- */
  var hoy0 = ahoraChile();
  var vistaA = hoy0.getUTCFullYear();
  var vistaM = hoy0.getUTCMonth();
  var ultimoDia = fechaStr(hoy0);

  function pintarCal() {
    var hoyS = hoyStr();
    var primero = new Date(Date.UTC(vistaA, vistaM, 1));
    var desfase = (primero.getUTCDay() + 6) % 7;            // lunes = 0
    var diasMes = new Date(Date.UTC(vistaA, vistaM + 1, 0)).getUTCDate();
    var nombres = ['Lun','Mar','Mié','Jue','Vie','Sáb','Dom'];
    var todosEv = leerEventos();
    var cuenta = {};
    var i, n;
    for (i = 0; i < todosEv.length; i++) { cuenta[todosEv[i].f] = (cuenta[todosEv[i].f] || 0) + 1; }

    var html = '<tr>';
    for (i = 0; i < 7; i++) { html += '<th' + (i >= 5 ? ' class="fin"' : '') + '>' + nombres[i] + '</th>'; }
    html += '</tr>';
    var celdas = Math.ceil((desfase + diasMes) / 7) * 7;
    var d, f, clases, fer, ne;
    for (n = 0; n < celdas; n++) {
      if (n % 7 === 0) html += '<tr>';
      d = new Date(Date.UTC(vistaA, vistaM, 1 - desfase + n));
      f = fechaStr(d);
      clases = [];
      if (n % 7 >= 5) clases.push('fin');
      if (d.getUTCMonth() !== vistaM) clases.push('otro');
      fer = nombreFeriado(f);
      if (fer) clases.push('fer');
      if (f === hoyS) clases.push('hoy');
      ne = cuenta[f] || 0;
      html += '<td class="' + clases.join(' ') + '" data-f="' + f + '"><div class="n">' + d.getUTCDate() + '</div>' +
        (fer ? '<div class="fl">' + esc(fer) + '</div>' : '') +
        (ne ? '<div class="ev">&#9679; ' + ne + '</div>' : '') + '</td>';
      if (n % 7 === 6) html += '</tr>';
    }
    $('cal').innerHTML = html;
    $('titulo').innerHTML = mayus(MESES[vistaM]) + ' ' + vistaA;
    pintarLeyenda();
  }

  function pintarLeyenda() {
    var hs = hoyStr();
    var anio = parseInt(hs.substring(0, 4), 10);
    var claves = [];
    var k, a, fa;
    for (a = anio; a <= anio + 1; a++) {
      fa = feriadosDe(a);
      for (k in fa) { if (fa.hasOwnProperty(k)) claves.push(k); }
    }
    claves.sort();
    var sig = null;
    var i;
    for (i = 0; i < claves.length; i++) { if (claves[i] >= hs) { sig = claves[i]; break; } }
    var texto = '';
    if (sig) {
      var fd = aFecha(sig);
      var dif = Math.round((fd.getTime() - aFecha(hs).getTime()) / 86400000);
      if (dif === 0) texto = 'Hoy es feriado: ' + esc(nombreFeriado(sig));
      else texto = 'Próximo feriado: ' + esc(nombreFeriado(sig)) + ', ' + DIAS_C[fd.getUTCDay()] + ' ' + fd.getUTCDate() +
        ' de ' + MESES[fd.getUTCMonth()] + ' (' + (dif === 1 ? 'mañana' : 'en ' + dif + ' días') + ')';
    }
    $('proximo').innerHTML = texto;
    $('leyenda').innerHTML = '<span class="rojo">Rojo: feriado</span> &middot; <span class="amar">&#9679;</span> evento &middot; toca un día para ver o agregar eventos' +
      '<br>Feriados nacionales según la ley; no incluyen elecciones ni feriados regionales.';
  }

  function mover(delta) {
    vistaM += delta;
    while (vistaM < 0) { vistaM += 12; vistaA--; }
    while (vistaM > 11) { vistaM -= 12; vistaA++; }
    pintarCal();
  }
  function irHoy() {
    var h = ahoraChile();
    vistaA = h.getUTCFullYear();
    vistaM = h.getUTCMonth();
    pintarCal();
  }
  $('ant').onclick = function () { mover(-1); };
  $('sig').onclick = function () { mover(1); };
  $('hoyb').onclick = irHoy;

  // al cambiar el dia (medianoche en Chile) vuelve al mes actual y marca el nuevo dia
  function revisarDia() {
    var k = hoyStr();
    if (k !== ultimoDia) { ultimoDia = k; irHoy(); }
  }
  setInterval(revisarDia, 30 * 1000);

  /* ---------- Ventana de un dia ---------- */
  var diaSel = null;

  function pintarDia() {
    var d = aFecha(diaSel);
    $('vtit').innerHTML = mayus(DIAS[d.getUTCDay()]) + ', ' + d.getUTCDate() + ' de ' + MESES[d.getUTCMonth()] + ' de ' + d.getUTCFullYear();
    var fer = nombreFeriado(diaSel);
    $('vfer').innerHTML = fer ? 'Feriado: ' + esc(fer) : '';
    $('vfer').style.display = fer ? 'block' : 'none';
    var evs = eventosDe(diaSel);
    var html = '';
    var i;
    for (i = 0; i < evs.length; i++) {
      html += '<li><span class="x" data-id="' + esc(evs[i].id) + '">&times;</span>' +
        (evs[i].h ? '<span class="hh">' + esc(evs[i].h) + ' &middot; </span>' : '') + esc(evs[i].t) + '</li>';
    }
    $('vlista').innerHTML = html;
    $('vvacio').style.display = html ? 'none' : 'block';
  }

  function abrirDia(f) {
    leerEventos(); pintarEstado();
    diaSel = f;
    $('v_hora').value = '';
    $('v_texto').value = '';
    $('v_err').innerHTML = '';
    pintarDia();
    $('vel').style.display = 'block';
  }
  function cerrarDia() {
    $('vel').style.display = 'none';
    diaSel = null;
  }

  $('cal').onclick = function (ev) {
    var el = ev.target || ev.srcElement;
    var f;
    while (el && el !== this) {
      f = el.getAttribute ? el.getAttribute('data-f') : null;
      if (f) { abrirDia(f); return; }
      el = el.parentNode;
    }
  };
  $('v_cerrar').onclick = cerrarDia;
  $('vel').onclick = function (ev) {
    var el = ev.target || ev.srcElement;
    if (el === $('vel')) cerrarDia();
  };

  $('vlista').onclick = function (ev) {
    var el = ev.target || ev.srcElement;
    var id = el && el.getAttribute ? el.getAttribute('data-id') : null;
    if (!id) return;
    var todos = leerEventos();
    var nuevos = [];
    var i;
    for (i = 0; i < todos.length; i++) { if (todos[i].id !== id) nuevos.push(todos[i]); }
    guardarEventos(nuevos);
    pintarDia();
    pintarCal();
  };

  $('v_ok').onclick = function () {
    var hora = $('v_hora').value.replace(/^\s+|\s+$/g, '');
    var texto = $('v_texto').value.replace(/^\s+|\s+$/g, '');
    if (hora) {
      var mh = /^(\d{1,2}):(\d{2})$/.exec(hora);
      if (!mh || parseInt(mh[1], 10) > 23 || parseInt(mh[2], 10) > 59) {
        $('v_err').innerHTML = 'La hora debe verse así: 18:30';
        return;
      }
      hora = p2(parseInt(mh[1], 10)) + ':' + mh[2];
    }
    if (!texto) { $('v_err').innerHTML = 'Escribe qué hay que hacer.'; return; }
    var todos = leerEventos();
    todos.push({ id: String(new Date().getTime()) + String(Math.floor(Math.random() * 1000)), f: diaSel, h: hora, t: texto });
    guardarEventos(todos);
    $('v_hora').value = '';
    $('v_texto').value = '';
    $('v_err').innerHTML = '';
    pintarDia();
    pintarCal();
  };

  pintarCal();

  /* ---------- Clima (Open-Meteo.com: gratis, sin clave, uso personal no comercial) ----------
     Se pide directo a Open-Meteo cada 30 minutos; si falla, reintenta cada minuto. */
  var timerClima = null;
  var hayClima = false;

  function descClima(c) {
    if (c === 0) return 'Despejado';
    if (c === 1) return 'Mayormente despejado';
    if (c === 2) return 'Parcialmente nublado';
    if (c === 3) return 'Nublado';
    if (c === 45 || c === 48) return 'Niebla';
    if (c >= 51 && c <= 55) return 'Llovizna';
    if (c === 56 || c === 57) return 'Llovizna helada';
    if (c === 61) return 'Lluvia débil';
    if (c === 63) return 'Lluvia';
    if (c === 65) return 'Lluvia fuerte';
    if (c === 66 || c === 67) return 'Lluvia helada';
    if (c >= 71 && c <= 75) return 'Nieve';
    if (c === 77) return 'Granizo fino';
    if (c >= 80 && c <= 82) return 'Chubascos';
    if (c === 85 || c === 86) return 'Chubascos de nieve';
    if (c === 95) return 'Tormenta';
    if (c === 96 || c === 99) return 'Tormenta con granizo';
    return 'Sin descripción';
  }

  // descripcion corta para la tabla de dias siguientes
  function cortaClima(c) {
    if (c === 0) return 'Despejado';
    if (c === 1) return 'Poco nublado';
    if (c === 2) return 'Parc. nublado';
    if (c === 3) return 'Nublado';
    if (c === 45 || c === 48) return 'Niebla';
    if (c >= 51 && c <= 57) return 'Llovizna';
    if (c === 61) return 'Lluvia débil';
    if (c === 63) return 'Lluvia';
    if (c === 65) return 'Lluvia fuerte';
    if (c === 66 || c === 67) return 'Lluvia helada';
    if ((c >= 71 && c <= 77) || c === 85 || c === 86) return 'Nieve';
    if (c >= 80 && c <= 82) return 'Chubascos';
    if (c >= 95 && c <= 99) return 'Tormenta';
    return '-';
  }

  /* Se ordena la respuesta de Open-Meteo en una forma simple:
     { actual: { temp, texto, viento }, dias: [ { f: 'AAAA-MM-DD', max, min, lluvia, corto } ] } */
  function normalizarOpenMeteo(data) {
    var cw = data.current_weather;
    var dl = data.daily;
    var dias = [];
    var i;
    for (i = 0; i < dl.time.length; i++) {
      dias.push({ f: dl.time[i], max: dl.temperature_2m_max[i], min: dl.temperature_2m_min[i],
        lluvia: dl.precipitation_probability_max[i], corto: cortaClima(dl.weathercode[i]) });
    }
    return { actual: { temp: cw.temperature, texto: descClima(cw.weathercode), viento: cw.windspeed }, dias: dias };
  }

  function redondeo(v) { return (typeof v === 'number' && isFinite(v)) ? String(Math.round(v)) : '--'; }
  function porcentaje(v) { return (typeof v === 'number' && isFinite(v)) ? Math.round(v) + '%' : '-'; }

  // Muestra el clima actual y 5 dias seguidos (hoy y los 4 siguientes).
  function pintarClima(n, fuente, nota) {
    var hoyS = hoyStr();
    var dias = n.dias;
    var i0 = -1;
    var i, f, h, etiqueta;
    for (i = 0; i < dias.length; i++) { if (dias[i].f === hoyS) { i0 = i; break; } }
    if (i0 < 0) throw new Error('desactualizado');
    h = dias[i0];
    $('temp').innerHTML = redondeo(n.actual.temp) + '&deg;';
    $('desc').innerHTML = esc(n.actual.texto || h.corto);
    $('viento').innerHTML = (typeof n.actual.viento === 'number') ? 'Viento ' + Math.round(n.actual.viento) + ' km/h' : '';
    $('hoyinfo').innerHTML = 'Mín ' + redondeo(h.min) + '&deg; &middot; máx ' + redondeo(h.max) +
      '&deg; &middot; lluvia ' + porcentaje(h.lluvia);
    var filas = '<tr><th class="d">Día</th><th class="c">Cielo</th><th class="r">Lluvia</th><th class="t">Máx / mín</th></tr>';
    for (i = i0; i < i0 + 5 && i < dias.length; i++) {
      f = aFecha(dias[i].f);
      etiqueta = (i === i0) ? 'Hoy' : DIAS_C[f.getUTCDay()] + ' ' + f.getUTCDate();
      filas += '<tr><td class="d">' + etiqueta + '</td>' +
        '<td class="c">' + esc(dias[i].corto) + '</td>' +
        '<td class="r">' + porcentaje(dias[i].lluvia) + '</td>' +
        '<td class="t">' + redondeo(dias[i].max) + '&deg; / ' + redondeo(dias[i].min) + '&deg;</td></tr>';
    }
    $('prox').innerHTML = filas;
    hayClima = true;
    var ahora = ahoraChile();
    $('act').innerHTML = 'Actualizado ' + p2(ahora.getUTCHours()) + ':' + p2(ahora.getUTCMinutes()) +
      ' · Datos: ' + esc(fuente) + (nota ? '<br>' + esc(nota) : '');
  }

  function programar(ms) {
    if (timerClima) clearTimeout(timerClima);
    timerClima = setTimeout(cargarClima, ms);
  }

  function pedir(url, cb) {
    var hecho = false;
    function fin(ok, dato) { if (hecho) return; hecho = true; cb(ok, dato); }
    var x;
    try {
      x = new XMLHttpRequest();
      x.open('GET', url, true);
      try { x.timeout = 20000; } catch (e1) {}
      x.onreadystatechange = function () {
        if (x.readyState !== 4) return;
        if (x.status === 200) fin(true, x.responseText); else fin(false, x.status);
      };
      x.send();
    } catch (e2) {
      fin(false, 0);
    }
  }

  function errorClima(motivo) {
    if (!hayClima) $('desc').innerHTML = 'Sin datos del clima';
    $('act').innerHTML = esc(motivo) + ' Reintentando en 1 minuto.';
    programar(60 * 1000);
  }

  function cargarClima() {
    pedir(URL_DIRECTA + '&t=' + new Date().getTime(), function (ok, txt) {
      if (ok) {
        try {
          pintarClima(normalizarOpenMeteo(JSON.parse(txt)), 'Open-Meteo.com');
          programar(30 * 60 * 1000);
          return;
        } catch (e) {
          errorClima('Los datos del clima llegaron incompletos.');
          return;
        }
      }
      errorClima(txt ? 'Open-Meteo respondió con error ' + txt + '.' : 'No se pudo conectar con Open-Meteo (revisa el Wi-Fi).');
    });
  }
  cargarClima();
})();
</script>
</body>
</html>
