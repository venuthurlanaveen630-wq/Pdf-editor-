<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Sheetwork — PDF Editor</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf-lib/1.17.1/pdf-lib.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400;500&family=Inter:wght@400;500;600&display=swap');

  :root{
    --bg-deep:#12151A;
    --bg-panel:#1A1E24;
    --bg-panel-2:#20252C;
    --line:#2C323B;
    --paper:#F6F3EC;
    --paper-shadow:#00000066;
    --accent:#F2A33C;
    --accent-dim:#8A6428;
    --teal:#5FC7B9;
    --text:#E7E6E1;
    --muted:#8B92A0;
    --danger:#E05B4F;
    --radius:10px;
  }
  *{box-sizing:border-box;}
  html,body{height:100%;}
  body{
    margin:0;
    background:
      radial-gradient(circle at 1px 1px, #ffffff0a 1px, transparent 0) 0 0/22px 22px,
      var(--bg-deep);
    color:var(--text);
    font-family:'Inter',sans-serif;
    display:flex;
    flex-direction:column;
    min-height:100vh;
  }

  /* ---- Header ---- */
  header{
    padding:18px 26px;
    display:flex;
    align-items:center;
    justify-content:space-between;
    border-bottom:1px solid var(--line);
    background:linear-gradient(180deg, var(--bg-panel), var(--bg-deep));
    flex-wrap:wrap;
    gap:12px;
  }
  .brand{
    display:flex;
    align-items:baseline;
    gap:10px;
  }
  .brand .mark{
    font-family:'Space Grotesk',sans-serif;
    font-weight:700;
    font-size:22px;
    letter-spacing:-0.02em;
    color:var(--text);
  }
  .brand .mark span{color:var(--accent);}
  .brand .tag{
    font-family:'IBM Plex Mono',monospace;
    font-size:11px;
    color:var(--muted);
    letter-spacing:.04em;
  }
  .toolbar{display:flex;gap:10px;flex-wrap:wrap;align-items:center;}
  button{
    font-family:'Space Grotesk',sans-serif;
    font-weight:600;
    font-size:13px;
    border-radius:8px;
    border:1px solid var(--line);
    background:var(--bg-panel-2);
    color:var(--text);
    padding:9px 14px;
    cursor:pointer;
    display:flex;
    align-items:center;
    gap:7px;
    transition:border-color .15s, transform .1s, background .15s;
  }
  button:hover{border-color:#454e5b; background:#242a32;}
  button:active{transform:translateY(1px);}
  button:disabled{opacity:.35; cursor:not-allowed;}
  button.primary{
    background:var(--accent);
    border-color:var(--accent);
    color:#20140a;
  }
  button.primary:hover{background:#f5b158;}
  button.danger-outline{border-color:#5a2f2a; color:#f0a99f;}
  button.danger-outline:hover{background:#2a1613;}
  input[type=file]{display:none;}

  /* ---- Main layout ---- */
  main{
    flex:1;
    display:flex;
    flex-direction:column;
    min-height:0;
  }
  .status-row{
    padding:10px 26px;
    font-family:'IBM Plex Mono',monospace;
    font-size:11.5px;
    color:var(--muted);
    display:flex;
    justify-content:space-between;
    border-bottom:1px dashed var(--line);
  }
  .status-row b{color:var(--teal); font-weight:500;}

  .empty-state{
    flex:1;
    display:flex;
    align-items:center;
    justify-content:center;
    padding:40px;
  }
  .drop-card{
    border:1.5px dashed #3a4048;
    border-radius:16px;
    padding:60px 70px;
    text-align:center;
    max-width:480px;
    transition:border-color .15s, background .15s;
  }
  .drop-card.drag{border-color:var(--accent); background:#f2a33c0d;}
  .drop-card h2{
    font-family:'Space Grotesk',sans-serif;
    font-size:20px;
    margin:14px 0 6px;
    font-weight:600;
  }
  .drop-card p{color:var(--muted); font-size:13.5px; line-height:1.5; margin:0 0 20px;}
  .drop-icon{font-size:34px;}

  .board{
    flex:1;
    overflow-y:auto;
    padding:28px 26px 90px;
    display:grid;
    grid-template-columns:repeat(auto-fill, minmax(178px, 1fr));
    gap:22px;
    align-content:start;
  }

  /* ---- Page card ---- */
  .page-card{
    background:var(--bg-panel);
    border:1px solid var(--line);
    border-radius:var(--radius);
    padding:12px;
    position:relative;
    cursor:grab;
    transition:transform .12s, border-color .12s, box-shadow .12s;
    user-select:none;
  }
  .page-card:hover{border-color:#454e5b;}
  .page-card.selected{border-color:var(--accent); box-shadow:0 0 0 1px var(--accent);}
  .page-card.dragging{opacity:.35;}
  .page-card.drag-over{border-color:var(--teal); box-shadow:0 0 0 1px var(--teal);}

  .thumb-wrap{
    background:#0000003a;
    border-radius:6px;
    display:flex;
    align-items:center;
    justify-content:center;
    overflow:hidden;
    margin-bottom:10px;
    aspect-ratio:0.75;
  }
  .thumb-wrap canvas{
    max-width:100%;
    max-height:100%;
    background:var(--paper);
    box-shadow:0 4px 14px var(--paper-shadow);
    transition:transform .2s;
  }
  .thumb-wrap.loading{
    font-family:'IBM Plex Mono',monospace;
    font-size:10px;
    color:var(--muted);
  }

  .card-meta{
    display:flex;
    justify-content:space-between;
    align-items:center;
    font-family:'IBM Plex Mono',monospace;
    font-size:11px;
    color:var(--muted);
    margin-bottom:8px;
  }
  .card-meta .idx{color:var(--text); font-weight:500;}
  .src-chip{
    background:var(--bg-panel-2);
    border:1px solid var(--line);
    border-radius:4px;
    padding:1px 6px;
    font-size:9.5px;
    color:var(--teal);
    max-width:80px;
    overflow:hidden;
    text-overflow:ellipsis;
    white-space:nowrap;
  }

  .card-actions{
    display:flex;
    gap:6px;
  }
  .card-actions button{
    flex:1;
    padding:6px 4px;
    font-size:14px;
    justify-content:center;
  }
  .checkbox{
    position:absolute;
    top:10px;
    left:10px;
    width:17px;
    height:17px;
    border-radius:4px;
    border:1.5px solid #545c68;
    background:#12151acc;
    cursor:pointer;
    z-index:2;
    display:flex;
    align-items:center;
    justify-content:center;
    font-size:11px;
    color:var(--accent);
  }
  .page-card.selected .checkbox{border-color:var(--accent); background:var(--accent); color:#20140a;}

  .drag-handle-hint{
    position:absolute;
    top:10px;
    right:10px;
    font-size:10px;
    color:#4b525c;
    font-family:'IBM Plex Mono',monospace;
  }

  ::-webkit-scrollbar{width:10px; height:10px;}
  ::-webkit-scrollbar-thumb{background:#2c323b; border-radius:5px;}
  ::-webkit-scrollbar-track{background:transparent;}

  .toast{
    position:fixed;
    bottom:22px;
    left:50%;
    transform:translateX(-50%) translateY(20px);
    background:var(--bg-panel-2);
    border:1px solid var(--line);
    color:var(--text);
    padding:11px 18px;
    border-radius:8px;
    font-size:13px;
    font-family:'Space Grotesk',sans-serif;
    opacity:0;
    pointer-events:none;
    transition:opacity .25s, transform .25s;
    z-index:50;
    box-shadow:0 8px 24px #00000055;
  }
  .toast.show{opacity:1; transform:translateX(-50%) translateY(0);}
  .toast.err{border-color:#5a2f2a; color:#f0a99f;}

  .sel-bar{
    position:fixed;
    bottom:22px;
    left:50%;
    transform:translateX(-50%);
    background:var(--bg-panel-2);
    border:1px solid var(--line);
    border-radius:10px;
    padding:8px 10px;
    display:flex;
    gap:8px;
    align-items:center;
    box-shadow:0 8px 24px #00000066;
    z-index:40;
  }
  .sel-bar span{
    font-family:'IBM Plex Mono',monospace;
    font-size:11.5px;
    color:var(--muted);
    padding:0 6px;
  }
</style>
</head>
<body>

<header>
  <div class="brand">
    <div class="mark">Sheet<span>work</span></div>
    <div class="tag">// PAGE-LEVEL PDF EDITOR</div>
  </div>
  <div class="toolbar">
    <button id="addBtn">＋ Add PDF</button>
    <button id="rotateLeftAllBtn" disabled>⟲ Rotate</button>
    <button id="rotateRightAllBtn" disabled>⟳ Rotate</button>
    <button id="deleteBtn" class="danger-outline" disabled>🗑 Delete</button>
    <button id="extractBtn" disabled>⇥ Extract selected</button>
    <button id="clearBtn" disabled>Reset</button>
    <button id="exportBtn" class="primary" disabled>⬇ Export PDF</button>
  </div>
  <input type="file" id="fileInput" accept="application/pdf" multiple>
</header>

<main>
  <div class="status-row" id="statusRow" style="display:none;">
    <span id="statusLeft"></span>
    <span id="statusRight">drag cards to reorder · click a card to select</span>
  </div>

  <div class="empty-state" id="emptyState">
    <div class="drop-card" id="dropCard">
      <div class="drop-icon">📄</div>
      <h2>Drop a PDF to start</h2>
      <p>Reorder, rotate, delete, extract, or merge pages from one or more PDFs — everything runs locally in this tab, nothing is uploaded anywhere.</p>
      <button class="primary" id="emptyAddBtn">Choose PDF file(s)</button>
    </div>
  </div>

  <div class="board" id="board" style="display:none;"></div>
</main>

<div class="toast" id="toast"></div>

<script>
const { PDFDocument, degrees } = PDFLib;
pdfjsLib.GlobalWorkerOptions.workerSrc = "https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js";

// Each entry: { id, srcName, srcBytes (ArrayBuffer), srcPdfjsDoc, pageIndex (0-based in source), rotation (added, degrees), canvasEl }
let pages = [];
let sources = {}; // srcId -> { name, bytes, pdfjsDoc }
let srcCounter = 0;
let selected = new Set();
let dragSrcId = null;

const board = document.getElementById('board');
const emptyState = document.getElementById('emptyState');
const statusRow = document.getElementById('statusRow');
const fileInput = document.getElementById('fileInput');
const toast = document.getElementById('toast');

document.getElementById('addBtn').onclick = () => fileInput.click();
document.getElementById('emptyAddBtn').onclick = () => fileInput.click();
fileInput.onchange = e => handleFiles(e.target.files);

const dropCard = document.getElementById('dropCard');
['dragenter','dragover'].forEach(ev => document.body.addEventListener(ev, e => {
  e.preventDefault();
  dropCard.classList.add('drag');
}));
['dragleave','drop'].forEach(ev => document.body.addEventListener(ev, e => {
  e.preventDefault();
  if (ev === 'drop') {
    const files = [...e.dataTransfer.files].filter(f => f.type === 'application/pdf' || f.name.toLowerCase().endsWith('.pdf'));
    if (files.length) handleFiles(files);
  }
  dropCard.classList.remove('drag');
}));

function showToast(msg, isErr) {
  toast.textContent = msg;
  toast.className = 'toast show' + (isErr ? ' err' : '');
  clearTimeout(showToast._t);
  showToast._t = setTimeout(() => toast.classList.remove('show'), 2600);
}

async function handleFiles(fileList) {
  for (const file of fileList) {
    try {
      const buf = await file.arrayBuffer();
      const srcId = 's' + (srcCounter++);
      const pdfjsDoc = await pdfjsLib.getDocument({ data: buf.slice(0) }).promise;
      sources[srcId] = { name: file.name, bytes: buf, pdfjsDoc };
      const n = pdfjsDoc.numPages;
      for (let i = 0; i < n; i++) {
        pages.push({
          id: srcId + '-p' + i,
          srcId,
          srcName: file.name,
          pageIndex: i,
          rotation: 0
        });
      }
    } catch (err) {
      showToast('Could not read ' + file.name + ' — is it a valid PDF?', true);
      console.error(err);
    }
  }
  fileInput.value = '';
  render();
}

function updateToolbarState() {
  const has = pages.length > 0;
  const hasSel = selected.size > 0;
  document.getElementById('deleteBtn').disabled = !hasSel;
  document.getElementById('extractBtn').disabled = !hasSel;
  document.getElementById('rotateLeftAllBtn').disabled = !hasSel;
  document.getElementById('rotateRightAllBtn').disabled = !hasSel;
  document.getElementById('clearBtn').disabled = !has;
  document.getElementById('exportBtn').disabled = !has;
}

function render() {
  const has = pages.length > 0;
  emptyState.style.display = has ? 'none' : 'flex';
  board.style.display = has ? 'grid' : 'none';
  statusRow.style.display = has ? 'flex' : 'none';

  const srcCount = new Set(pages.map(p => p.srcId)).size;
  document.getElementById('statusLeft').innerHTML =
    `<b>${pages.length}</b> page${pages.length===1?'':'s'} · <b>${srcCount}</b> source file${srcCount===1?'':'s'}` +
    (selected.size ? ` · <b>${selected.size}</b> selected` : '');

  board.innerHTML = '';
  pages.forEach((p, idx) => {
    const card = document.createElement('div');
    card.className = 'page-card' + (selected.has(p.id) ? ' selected' : '');
    card.draggable = true;
    card.dataset.id = p.id;

    card.innerHTML = `
      <div class="checkbox">${selected.has(p.id) ? '✓' : ''}</div>
      <div class="drag-handle-hint">⋮⋮</div>
      <div class="thumb-wrap loading" data-id="${p.id}">rendering…</div>
      <div class="card-meta">
        <span class="idx">Page ${idx + 1}</span>
        <span class="src-chip" title="${p.srcName}">${p.srcName}</span>
      </div>
      <div class="card-actions">
        <button data-act="rotL" title="Rotate left">⟲</button>
        <button data-act="rotR" title="Rotate right">⟳</button>
        <button data-act="del" title="Delete page">🗑</button>
      </div>
    `;

    card.querySelector('.checkbox').onclick = (e) => { e.stopPropagation(); toggleSelect(p.id); };
    card.onclick = () => toggleSelect(p.id);
    card.querySelector('[data-act=rotL]').onclick = (e) => { e.stopPropagation(); rotatePage(p.id, -90); };
    card.querySelector('[data-act=rotR]').onclick = (e) => { e.stopPropagation(); rotatePage(p.id, 90); };
    card.querySelector('[data-act=del]').onclick = (e) => { e.stopPropagation(); deletePages([p.id]); };

    card.addEventListener('dragstart', e => {
      dragSrcId = p.id;
      card.classList.add('dragging');
      e.dataTransfer.effectAllowed = 'move';
    });
    card.addEventListener('dragend', () => card.classList.remove('dragging'));
    card.addEventListener('dragover', e => { e.preventDefault(); card.classList.add('drag-over'); });
    card.addEventListener('dragleave', () => card.classList.remove('drag-over'));
    card.addEventListener('drop', e => {
      e.preventDefault();
      card.classList.remove('drag-over');
      if (!dragSrcId || dragSrcId === p.id) return;
      const fromIdx = pages.findIndex(x => x.id === dragSrcId);
      const toIdx = pages.findIndex(x => x.id === p.id);
      const [moved] = pages.splice(fromIdx, 1);
      pages.splice(toIdx, 0, moved);
      dragSrcId = null;
      render();
    });

    board.appendChild(card);
    renderThumb(p, card.querySelector('.thumb-wrap'));
  });

  updateToolbarState();
}

async function renderThumb(p, container) {
  try {
    const doc = sources[p.srcId].pdfjsDoc;
    const pdfPage = await doc.getPage(p.pageIndex + 1);
    const baseViewport = pdfPage.getViewport({ scale: 1, rotation: p.rotation });
    const scale = 260 / Math.max(baseViewport.width, baseViewport.height);
    const viewport = pdfPage.getViewport({ scale, rotation: p.rotation });
    const canvas = document.createElement('canvas');
    canvas.width = viewport.width;
    canvas.height = viewport.height;
    const ctx = canvas.getContext('2d');
    await pdfPage.render({ canvasContext: ctx, viewport }).promise;
    container.classList.remove('loading');
    container.innerHTML = '';
    container.appendChild(canvas);
  } catch (err) {
    container.textContent = 'preview failed';
    console.error(err);
  }
}

function toggleSelect(id) {
  if (selected.has(id)) selected.delete(id); else selected.add(id);
  render();
}

function rotatePage(id, delta) {
  const p = pages.find(x => x.id === id);
  if (!p) return;
  p.rotation = ((p.rotation + delta) % 360 + 360) % 360;
  render();
}

document.getElementById('rotateLeftAllBtn').onclick = () => {
  selected.forEach(id => {
    const p = pages.find(x => x.id === id);
    if (p) p.rotation = ((p.rotation - 90) % 360 + 360) % 360;
  });
  render();
};
document.getElementById('rotateRightAllBtn').onclick = () => {
  selected.forEach(id => {
    const p = pages.find(x => x.id === id);
    if (p) p.rotation = ((p.rotation + 90) % 360 + 360) % 360;
  });
  render();
};

function deletePages(ids) {
  const idSet = new Set(ids);
  pages = pages.filter(p => !idSet.has(p.id));
  ids.forEach(id => selected.delete(id));
  render();
}

document.getElementById('deleteBtn').onclick = () => {
  if (!selected.size) return;
  deletePages([...selected]);
  showToast('Deleted selected pages');
};

document.getElementById('clearBtn').onclick = () => {
  if (!confirm('Reset and remove all loaded PDFs?')) return;
  pages = [];
  sources = {};
  selected.clear();
  render();
};

document.getElementById('extractBtn').onclick = async () => {
  if (!selected.size) return;
  const subset = pages.filter(p => selected.has(p.id));
  await buildAndDownload(subset, 'extracted-pages.pdf');
};

document.getElementById('exportBtn').onclick = async () => {
  await buildAndDownload(pages, 'edited.pdf');
};

async function buildAndDownload(pageList, filename) {
  if (!pageList.length) return;
  try {
    showToast('Building PDF…');
    const outDoc = await PDFDocument.create();
    // Cache one PDFDocument (pdf-lib) per source to avoid re-parsing repeatedly
    const libDocCache = {};
    for (const srcId of new Set(pageList.map(p => p.srcId))) {
      libDocCache[srcId] = await PDFDocument.load(sources[srcId].bytes.slice(0));
    }
    for (const p of pageList) {
      const [copied] = await outDoc.copyPages(libDocCache[p.srcId], [p.pageIndex]);
      if (p.rotation) {
        const current = copied.getRotation().angle || 0;
        copied.setRotation(degrees((current + p.rotation) % 360));
      }
      outDoc.addPage(copied);
    }
    const bytes = await outDoc.save();
    const blob = new Blob([bytes], { type: 'application/pdf' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = filename;
    document.body.appendChild(a);
    a.click();
    a.remove();
    setTimeout(() => URL.revokeObjectURL(url), 4000);
    showToast('Downloaded ' + filename);
  } catch (err) {
    console.error(err);
    showToast('Export failed — see console for details', true);
  }
}
</script>
</body>
</html>
