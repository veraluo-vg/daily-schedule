[Uploading index.html…]()
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>夥伴一週工作排程</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+TC:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400;500&display=swap');

* { box-sizing: border-box; }
body {
  margin: 0;
  font-family: 'IBM Plex Sans TC', 'IBM Plex Sans', sans-serif;
  background: #EDEBE3;
  color: #2A2A26;
}
#app {
  max-width: 1180px;
  margin: 20px auto;
  background: #F6F5F1;
  border-radius: 12px;
  padding: 20px;
}
.offline-note {
  max-width: 1180px;
  margin: 0 auto 8px;
  font-size: 11px;
  color: #9B9890;
  padding: 0 4px;
}

.topbar { display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:12px; margin-bottom:16px; }
.topbar-left { display:flex; align-items:center; gap:18px; flex-wrap:wrap; }
.brand { font-weight:700; font-size:18px; letter-spacing:0.5px; }
.week-nav { display:flex; align-items:center; gap:6px; font-family:'IBM Plex Mono', monospace; }
.week-nav button { background:#fff; border:1px solid #DEDBD2; border-radius:6px; width:26px; height:26px; cursor:pointer; font-size:14px; }
.week-range { font-size:13px; font-weight:600; padding:0 4px; min-width:90px; text-align:center; }
.today-btn { margin-left:6px; width:auto !important; padding:0 10px !important; font-family:inherit; }
.topbar-right { display:flex; align-items:center; gap:14px; flex-wrap:wrap; }
.week-total { font-size:13px; font-family:'IBM Plex Mono', monospace; background:#fff; border:1px solid #DEDBD2; border-radius:8px; padding:6px 12px; }
.week-total .neg { color:#B3392C; }
.ghost-btn { background:#fff; border:1px solid #DEDBD2; border-radius:6px; padding:6px 12px; font-size:12px; cursor:pointer; color:#2A2A26; }
.ghost-btn.small { padding:4px 8px; }
.primary-btn { background:#2A2A26; color:#fff; border:none; border-radius:6px; padding:6px 14px; font-size:12px; cursor:pointer; }
.primary-btn.small { padding:4px 10px; }
.danger-btn { background:#fff; color:#B3392C; border:1px solid #B3392C; border-radius:6px; padding:6px 12px; font-size:12px; cursor:pointer; margin-right:auto; }
.text-btn { background:none; border:none; color:#8A8A80; font-size:11px; cursor:pointer; text-decoration:underline; }

.board { display:flex; gap:16px; align-items:flex-start; }
.pool { width:230px; flex-shrink:0; background:#fff; border:1px solid #E5E2D9; border-radius:10px; padding:12px; }
.pool-title { font-weight:600; font-size:13px; margin-bottom:8px; }
.pool-list { display:flex; flex-direction:column; gap:10px; min-height:60px; }
.pool-empty { font-size:11px; color:#9B9890; padding:8px 0; }
.add-unscheduled-btn { width:100%; margin-top:10px; background:none; border:1px dashed #C7C3B6; border-radius:6px; padding:6px; font-size:11px; color:#6b6b63; cursor:pointer; }

.task-chip { display:flex; flex-direction:column; gap:6px; background:#fff; border:1px solid #E5E2D9; border-radius:8px; padding:8px 10px; font-size:11px; cursor:grab; box-shadow:0 1px 2px rgba(0,0,0,0.05); }
.chip-top { display:flex; justify-content:space-between; align-items:center; gap:6px; }
.chip-badges { display:flex; align-items:center; gap:6px; }
.chip-pr { font-family:'IBM Plex Mono', monospace; font-weight:700; font-size:10px; padding:1px 7px; border-radius:10px; }
.chip-type { font-size:9px; color:#8A8A80; background:#F0EEE7; padding:2px 6px; border-radius:4px; }
.chip-hr { font-family:'IBM Plex Mono', monospace; font-size:11px; font-weight:600; color:#6b6b63; flex-shrink:0; }
.chip-name { font-size:12px; line-height:1.45; color:#2A2A26; white-space:normal; word-break:break-word; }

.week-view { flex:1; min-width:0; background:#fff; border:1px solid #E5E2D9; border-radius:10px; overflow:hidden; }
.week-scroll { overflow-x:auto; }
.grid-cols { grid-template-columns:60px repeat(5, minmax(150px, 1fr)); }
.day-headers { display:grid; border-bottom:1px solid #E5E2D9; }
.corner { border-right:1px solid #F0EEE7; }
.day-header { border-left:1px solid #F0EEE7; padding:8px 8px 10px; min-height:60px; }
.day-header.holiday { background: repeating-linear-gradient(45deg, #EFEDE7, #EFEDE7 6px, #E7E5DE 6px, #E7E5DE 12px); }
.day-head-top { display:flex; justify-content:space-between; font-size:12px; font-weight:600; margin-bottom:4px; }
.day-date { font-family:'IBM Plex Mono', monospace; color:#8A8A80; }
.holiday-tag { font-size:11px; color:#9B9890; margin-top:8px; text-align:center; }
.day-light { font-size:12px; font-weight:600; font-family:'IBM Plex Mono', monospace; }
.day-breakdown { font-size:10px; color:#8A8A80; margin-top:2px; }
.overload-banner { margin-top:6px; font-size:10px; color:#B3392C; background:#FBEAE8; border-radius:5px; padding:4px 6px; line-height:1.4; }
.overload-suggest { margin-top:2px; color:#8A5A20; }

.scroll-area { max-height:560px; overflow-y:auto; }
.slot-grid { display:grid; position:relative; }
.time-label { font-family:'IBM Plex Mono', monospace; font-size:10px; color:#9B9890; display:flex; align-items:flex-start; justify-content:flex-end; padding:2px 6px 0 0; border-top:1px solid #F0EEE7; }
.slot-cell { border-top:1px solid #F0EEE7; border-left:1px solid #F0EEE7; cursor:pointer; }
.slot-cell:hover { background:#FAFAF5; }
.slot-cell.holiday { background: repeating-linear-gradient(45deg, #EFEDE7, #EFEDE7 6px, #E7E5DE 6px, #E7E5DE 12px); cursor:not-allowed; }
.break-bar { text-align:center; font-size:11px; color:#9B9890; background:#F0EEE7; padding:6px; border-top:1px solid #E5E2D9; border-bottom:1px solid #E5E2D9; }

.task-block { border-radius:6px; margin:1px 3px; padding:3px 6px; font-size:11px; cursor:grab; overflow:visible; position:relative; z-index:2; box-shadow:0 1px 3px rgba(0,0,0,0.06); }
.task-block.dragging { opacity:0.4; }
.task-block.done { opacity:0.55; }
.task-block-top { display:flex; align-items:flex-start; gap:4px; cursor:pointer; flex-wrap:wrap; }
.task-pr { font-family:'IBM Plex Mono', monospace; font-weight:700; font-size:10px; flex-shrink:0; margin-top:1px; }
.task-name { font-weight:600; white-space:normal; word-break:break-word; line-height:1.35; flex:1; min-width:60px; }
.task-name.strike { text-decoration: line-through; }
.task-type-tag { font-size:9px; background:rgba(0,0,0,0.08); border-radius:4px; padding:0 4px; }
.task-block-bottom { display:flex; align-items:center; justify-content:space-between; margin-top:2px; }
.task-hours { font-family:'IBM Plex Mono', monospace; font-size:10px; color:#6b6b63; }
.status-select { font-size:9px; border:none; background:rgba(255,255,255,0.7); border-radius:4px; }
.resize-handle { position:absolute; left:0; right:0; bottom:0; height:6px; cursor:ns-resize; }

.quick-add { z-index:5; background:#fff; border:1px solid #2A2A26; border-radius:8px; padding:8px; box-shadow:0 6px 18px rgba(0,0,0,0.12); display:flex; flex-direction:column; gap:6px; }
.quick-add input, .quick-add select { font-size:11px; border:1px solid #DEDBD2; border-radius:5px; padding:4px 6px; }
.quick-add-row { display:flex; gap:4px; align-items:center; }
.hr-input { width:44px; }
.hr-suffix { font-size:10px; color:#8A8A80; }
.quick-add-actions { display:flex; justify-content:flex-end; gap:6px; }

.modal-backdrop { position:fixed; inset:0; background:rgba(20,18,12,0.35); display:flex; align-items:center; justify-content:center; z-index:50; }
.modal-box { background:#fff; border-radius:10px; padding:18px; width:320px; box-shadow:0 12px 30px rgba(0,0,0,0.2); }
.modal-msg { font-size:13px; margin-bottom:14px; line-height:1.5; }
.modal-actions { display:flex; justify-content:flex-end; gap:8px; margin-top:12px; }
.edit-box { width:340px; }
.edit-title { font-weight:700; margin-bottom:10px; }
.edit-box label { display:flex; flex-direction:column; gap:4px; font-size:11px; color:#6b6b63; margin-bottom:10px; }
.edit-box input, .edit-box select, .edit-box textarea { font-size:13px; border:1px solid #DEDBD2; border-radius:6px; padding:6px 8px; font-family:inherit; }
.edit-row { display:flex; gap:8px; }
.edit-row label { flex:1; }

.holiday-panel { background:#fff; border:1px solid #E5E2D9; border-radius:10px; padding:12px; margin-bottom:14px; font-size:12px; }
.holiday-panel-head { display:flex; justify-content:space-between; align-items:center; font-weight:600; margin-bottom:8px; }
.holiday-list { max-height:160px; overflow-y:auto; display:flex; flex-direction:column; gap:4px; margin-bottom:10px; }
.holiday-row { display:flex; gap:8px; align-items:center; }
.holiday-date { font-family:'IBM Plex Mono', monospace; color:#6b6b63; width:90px; }
.holiday-name { flex:1; }
.holiday-add-row { display:flex; gap:6px; }
.holiday-add-row input { font-size:12px; border:1px solid #DEDBD2; border-radius:5px; padding:4px 6px; }

.toast { position:fixed; bottom:20px; left:50%; transform:translateX(-50%); background:#2A2A26; color:#fff; padding:10px 16px; border-radius:8px; font-size:12px; z-index:60; box-shadow:0 8px 20px rgba(0,0,0,0.25); }
</style>
</head>
<body>
<div class="offline-note">此檔案為單機版本，資料只會儲存在「這台電腦、這個瀏覽器」裡，不會同步給其他人。</div>
<div id="app"></div>

<script>
/* =================================================================
   常數與工具函式
================================================================= */
const ROW_H = 30;
const DAY_NAMES = ["一", "二", "三", "四", "五"];
const PRIORITY_META = {
  P0: { color: "#B3392C", bg: "#FBEAE8", label: "P0 最優先" },
  P1: { color: "#B3791E", bg: "#FBF1E2", label: "P1 一般優先" },
  P2: { color: "#2F7A54", bg: "#E9F5EE", label: "P2 可延後" },
};
const REPAIR_META = { color: "#6B6B63", bg: "#EDEBE6", label: "反修" };
function colorMetaFor(t) {
  return t.type === "反修" ? REPAIR_META : (PRIORITY_META[t.priority] || PRIORITY_META.P2);
}
const STATUS_OPTIONS = ["未開始", "進行中", "已完成", "待反修", "已完成反修"];
const DONE_STATUSES = ["已完成", "已完成反修"];

const DEFAULT_HOLIDAYS = [
  { date: "2026-01-01", name: "元旦" },
  { date: "2026-02-16", name: "春節連假" },
  { date: "2026-02-17", name: "春節連假" },
  { date: "2026-02-18", name: "春節連假" },
  { date: "2026-02-19", name: "春節連假" },
  { date: "2026-02-20", name: "春節連假" },
  { date: "2026-05-01", name: "勞動節" },
  { date: "2026-06-19", name: "端午節" },
  { date: "2026-09-25", name: "中秋節" },
  { date: "2026-09-28", name: "教師節" },
  { date: "2026-10-09", name: "國慶日補假" },
  { date: "2026-10-26", name: "光復節補假" },
  { date: "2026-12-25", name: "行憲紀念日" },
];

const WORK_SLOTS = (() => {
  const slots = [];
  for (let i = 0; i < 7; i++) slots.push({ index: i, start: 9 + i * 0.5, section: "morning", sectionRow: i + 1 });
  for (let i = 0; i < 10; i++) slots.push({ index: i + 7, start: 14 + i * 0.5, section: "afternoon", sectionRow: i + 1 });
  return slots;
})();
const MORNING_SLOTS = WORK_SLOTS.filter(s => s.section === "morning");
const AFTERNOON_SLOTS = WORK_SLOTS.filter(s => s.section === "afternoon");

function pad(n) { return n < 10 ? "0" + n : "" + n; }
function hourLabel(h) { const hh = Math.floor(h); const mm = h % 1 === 0 ? 0 : 30; return `${pad(hh)}:${pad(mm)}`; }
function fmtDate(d) { return `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}`; }
function mdLabel(d) { return `${d.getMonth() + 1}/${d.getDate()}`; }
function getMonday(date) {
  const d = new Date(date);
  const day = d.getDay();
  const diff = day === 0 ? -6 : 1 - day;
  d.setDate(d.getDate() + diff);
  d.setHours(0, 0, 0, 0);
  return d;
}
function addDays(date, n) { const d = new Date(date); d.setDate(d.getDate() + n); return d; }
function genId() { return "t_" + Math.random().toString(36).slice(2, 10) + Date.now().toString(36); }
function segmentsFor(startIndex, endIndex) {
  const segs = [];
  const mS = Math.max(startIndex, 0), mE = Math.min(endIndex, 7);
  if (mE > mS) segs.push({ section: "morning", sectionRowStart: mS + 1, span: mE - mS });
  const aS = Math.max(startIndex, 7), aE = Math.min(endIndex, 17);
  if (aE > aS) segs.push({ section: "afternoon", sectionRowStart: aS - 7 + 1, span: aE - aS });
  return segs;
}
function lightFor(total) {
  if (total > 7) return { emoji: "🔴", color: "#B3392C" };
  if (total > 6) return { emoji: "🟠", color: "#B3791E" };
  return { emoji: "🟢", color: "#2F7A54" };
}
function escapeHtml(s) {
  return String(s ?? "").replace(/[&<>"']/g, c => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[c]));
}

/* =================================================================
   狀態管理（localStorage 持久化，僅存在本機瀏覽器）
================================================================= */
const STORAGE_TASKS = "pm_scheduler_tasks_v1";
const STORAGE_HOLIDAYS = "pm_scheduler_holidays_v1";

function loadTasks() {
  try {
    const raw = localStorage.getItem(STORAGE_TASKS);
    if (raw) return JSON.parse(raw);
  } catch (e) {}
  return [
    { id: genId(), name: "蝦大主視覺", type: "新單", priority: "P0", duration: 2, status: "未開始", date: null, startIndex: null, note: "" },
    { id: genId(), name: "活動 BN", type: "新單", priority: "P1", duration: 1, status: "未開始", date: null, startIndex: null, note: "" },
    { id: genId(), name: "反修", type: "反修", priority: "P1", duration: 0.5, status: "未開始", date: null, startIndex: null, note: "" },
    { id: genId(), name: "社群素材", type: "其他", priority: "P2", duration: 1.5, status: "未開始", date: null, startIndex: null, note: "" },
  ];
}
function loadHolidays() {
  try {
    const raw = localStorage.getItem(STORAGE_HOLIDAYS);
    if (raw) return JSON.parse(raw);
  } catch (e) {}
  return DEFAULT_HOLIDAYS.slice();
}
function saveTasks() { try { localStorage.setItem(STORAGE_TASKS, JSON.stringify(state.tasks)); } catch (e) {} }
function saveHolidays() { try { localStorage.setItem(STORAGE_HOLIDAYS, JSON.stringify(state.holidays)); } catch (e) {} }

const state = {
  tasks: loadTasks(),
  holidays: loadHolidays(),
  anchor: new Date(),
  addingCell: null,       // {date, startIndex}
  editingTaskId: null,    // taskId | "__new__" | null
  draggingId: null,
  confirmState: null,     // {message, onYes}
  toast: null,
  showHolidayPanel: false,
};
let resizing = null;          // {taskId, startY, startDuration}
let previewDuration = null;   // {taskId, duration}
let toastTimer = null;
let rafPending = false;

function scheduleRender() {
  if (rafPending) return;
  rafPending = true;
  requestAnimationFrame(() => { rafPending = false; render(); });
}
function showToast(msg) {
  state.toast = msg;
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => { state.toast = null; render(); }, 3200);
  render();
}

/* =================================================================
   衍生資料
================================================================= */
function getWeekDates() {
  const monday = getMonday(state.anchor);
  return [0, 1, 2, 3, 4].map(i => addDays(monday, i));
}
function isHoliday(dateStr) { return state.holidays.some(h => h.date === dateStr); }
function holidayName(dateStr) { const h = state.holidays.find(h => h.date === dateStr); return h ? h.name : "假日"; }

function tasksOnDate(dateStr) { return state.tasks.filter(t => t.date === dateStr); }
function effectiveDuration(t) {
  if (previewDuration && previewDuration.taskId === t.id) return previewDuration.duration;
  return t.duration;
}
function dailyStats(dateStr) {
  const list = tasksOnDate(dateStr);
  let n = 0, f = 0, o = 0;
  list.forEach(t => {
    const d = effectiveDuration(t);
    if (t.type === "新單") n += d;
    else if (t.type === "反修") f += d;
    else o += d;
  });
  const total = n + f + o;
  return { 新單: n, 反修: f, 其他: o, total, count: list.length, remaining: 7 - total };
}
function deferSuggestion(dateStr) {
  const stats = dailyStats(dateStr);
  if (stats.total <= 7) return null;
  const over = stats.total - 7;
  const list = tasksOnDate(dateStr);
  const byPriority = p => list.filter(t => t.priority === p).sort((a, b) => a.duration - b.duration);
  const candidates = [...byPriority("P2"), ...byPriority("P1")];
  const covering = candidates.find(t => t.duration >= over);
  const pick = covering || candidates[candidates.length - 1];
  return pick ? { over, pick } : null;
}

/* =================================================================
   核心操作
================================================================= */
function findConflict(list, taskIdExcl, startIndex, endIndex) {
  return list.find(t => t.id !== taskIdExcl && !(endIndex <= t.startIndex || startIndex >= t.startIndex + t.duration * 2));
}
function doMove(taskId, dateStr, startIndex, newDuration) {
  const task = state.tasks.find(t => t.id === taskId);
  if (!task) return;
  const durationSlots = Math.round((newDuration ?? task.duration) * 2);
  const endIndex = startIndex + durationSlots;
  if (isHoliday(dateStr)) { showToast("國定假日不可安排工單，請選擇其他日期。"); render(); return; }
  if (startIndex < 0 || endIndex > 17) { showToast("超出當日工作時間（09:00–19:00），請調整時間或工時。"); render(); return; }
  const dayList = tasksOnDate(dateStr);
  const conflict = findConflict(dayList, taskId, startIndex, endIndex);
  if (conflict) {
    state.confirmState = {
      message: `此時段已有其他工單「${escapeHtml(conflict.name)}」，是否仍要調整？`,
      onYes: () => commitMove(taskId, dateStr, startIndex, newDuration),
    };
    render();
    return;
  }
  commitMove(taskId, dateStr, startIndex, newDuration);
}
function commitMove(taskId, dateStr, startIndex, newDuration) {
  state.tasks = state.tasks.map(t => t.id === taskId ? { ...t, date: dateStr, startIndex, duration: newDuration ?? t.duration } : t);
  saveTasks();
  render();
}
function unschedule(taskId) {
  state.tasks = state.tasks.map(t => t.id === taskId ? { ...t, date: null, startIndex: null } : t);
  saveTasks();
  render();
}
function addTask(dateStr, startIndex, data) {
  const durationSlots = Math.round(data.duration * 2);
  const endIndex = startIndex + durationSlots;
  if (isHoliday(dateStr)) { showToast("國定假日不可安排工單。"); return; }
  if (endIndex > 17) { showToast("工時超出當日可排程時間（最晚 19:00），請縮短工時。"); return; }
  const dayList = tasksOnDate(dateStr);
  const conflict = findConflict(dayList, null, startIndex, endIndex);
  const create = () => {
    state.tasks.push({ id: genId(), name: data.name || "未命名工單", type: data.type, priority: data.priority, duration: data.duration, status: "未開始", date: dateStr, startIndex, note: data.note || "" });
    saveTasks();
    state.addingCell = null;
    render();
  };
  if (conflict) {
    state.confirmState = { message: `此時段已有其他工單「${escapeHtml(conflict.name)}」，是否仍要新增？`, onYes: create };
    render();
  } else {
    create();
  }
}
function addUnscheduledTask(data) {
  state.tasks.push({ id: genId(), name: data.name || "未命名工單", type: data.type, priority: data.priority, duration: data.duration, status: "未開始", date: null, startIndex: null, note: data.note || "" });
  saveTasks();
  state.editingTaskId = null;
  render();
}
function updateTask(taskId, patch) {
  state.tasks = state.tasks.map(t => t.id === taskId ? { ...t, ...patch } : t);
  saveTasks();
  render();
}
function deleteTask(taskId) {
  state.tasks = state.tasks.filter(t => t.id !== taskId);
  saveTasks();
  state.editingTaskId = null;
  render();
}
function setStatus(taskId, status) {
  updateTask(taskId, { status });
}
function addHoliday(date, name) {
  if (!date) return;
  state.holidays = [...state.holidays.filter(h => h.date !== date), { date, name: name || "假日" }];
  saveHolidays();
  render();
}
function removeHoliday(date) {
  state.holidays = state.holidays.filter(h => h.date !== date);
  saveHolidays();
  render();
}

/* =================================================================
   Render
================================================================= */
function render() {
  const weekDates = getWeekDates();
  const weekDateStrs = weekDates.map(fmtDate);
  const weekTotal = weekDateStrs.reduce((sum, d) => sum + dailyStats(d).total, 0);
  const weekBudget = 35;
  const unscheduled = state.tasks.filter(t => !t.date);

  const html = `
    <div class="topbar">
      <div class="topbar-left">
        <div class="brand">夥伴一週工作排程</div>
        <div class="week-nav">
          <button onclick="navWeek(-7)">‹</button>
          <span class="week-range">${mdLabel(weekDates[0])} – ${mdLabel(weekDates[4])}</span>
          <button onclick="navWeek(7)">›</button>
          <button class="ghost-btn today-btn" onclick="navToday()">本週</button>
        </div>
      </div>
      <div class="topbar-right">
        <div class="week-total">本週已安排 <b>${weekTotal.toFixed(1)}</b> hr ／ 剩餘 <b class="${weekTotal > weekBudget ? "neg" : ""}">${(weekBudget - weekTotal).toFixed(1)}</b> hr</div>
        <button class="ghost-btn" onclick="toggleHolidayPanel()">國定假日設定</button>
      </div>
    </div>

    ${state.showHolidayPanel ? renderHolidayPanel() : ""}

    <div class="board">
      <aside class="pool">
        <div class="pool-title">待安排工單</div>
        <div class="pool-list" ondragover="event.preventDefault()" ondrop="onPoolDrop(event)">
          ${unscheduled.length === 0 ? `<div class="pool-empty">目前沒有待安排工單。</div>` : unscheduled.map(renderChip).join("")}
        </div>
        <button class="add-unscheduled-btn" onclick="openEdit('__new__')">+ 新增待安排工單</button>
      </aside>

      <div class="week-view">
        <div class="week-scroll">
          <div class="week-inner" style="min-width:810px">
            <div class="day-headers grid-cols">
              <div class="corner"></div>
              ${weekDates.map((d, i) => renderDayHeader(d, i, weekDateStrs[i])).join("")}
            </div>
            <div class="scroll-area">
              ${renderSlotSection(MORNING_SLOTS, weekDateStrs)}
              <div class="break-bar">12:30 – 14:00 休息（不可排入工單）</div>
              ${renderSlotSection(AFTERNOON_SLOTS, weekDateStrs)}
            </div>
          </div>
        </div>
      </div>
    </div>

    ${state.editingTaskId ? renderEditModal() : ""}
    ${state.confirmState ? renderConfirmModal() : ""}
    ${state.toast ? `<div class="toast">${escapeHtml(state.toast)}</div>` : ""}
  `;
  document.getElementById("app").innerHTML = html;
  attachResizeHandles();
}

function renderDayHeader(d, i, ds) {
  const holiday = isHoliday(ds);
  if (holiday) {
    return `<div class="day-header holiday">
      <div class="day-head-top"><span>週${DAY_NAMES[i]}</span><span class="day-date">${mdLabel(d)}</span></div>
      <div class="holiday-tag">${escapeHtml(holidayName(ds))}</div>
    </div>`;
  }
  const stats = dailyStats(ds);
  const light = lightFor(stats.total);
  const suggestion = deferSuggestion(ds);
  return `<div class="day-header">
    <div class="day-head-top"><span>週${DAY_NAMES[i]}</span><span class="day-date">${mdLabel(d)}</span></div>
    <div class="day-light" style="color:${light.color}">${light.emoji} ${stats.total.toFixed(1)} hr ／ 剩餘 ${stats.remaining.toFixed(1)} hr</div>
    <div class="day-breakdown">新單 ${stats.新單.toFixed(1)}・反修 ${stats.反修.toFixed(1)}・其他 ${stats.其他.toFixed(1)}　｜　${stats.count} 張</div>
    ${stats.total > 7 ? `<div class="overload-banner">今日已超過 7hr，請確認是否需要移動部分工單。
      ${suggestion ? `<div class="overload-suggest">建議延至其他日期：${suggestion.pick.priority}－${escapeHtml(suggestion.pick.name)}（${suggestion.pick.duration}hr）</div>` : ""}
    </div>` : ""}
  </div>`;
}

function renderSlotSection(slots, weekDateStrs) {
  const sectionKey = slots[0].section;
  const rowCount = slots.length;
  let html = `<div class="slot-grid grid-cols" style="grid-template-rows:repeat(${rowCount}, minmax(${ROW_H}px, auto))">`;

  slots.forEach(s => {
    html += `<div class="time-label" style="grid-column:1;grid-row:${s.sectionRow}">${hourLabel(s.start)}</div>`;
  });

  weekDateStrs.forEach((dateStr, dayIdx) => {
    const holiday = isHoliday(dateStr);
    slots.forEach(s => {
      html += `<div class="slot-cell ${holiday ? "holiday" : ""}" style="grid-column:${dayIdx + 2};grid-row:${s.sectionRow}"
        ondragover="${holiday ? "" : "event.preventDefault()"}"
        ondrop="${holiday ? "" : `onSlotDrop(event,'${dateStr}',${s.index})`}"
        onclick="${holiday ? "" : `onCellClick('${dateStr}',${s.index})`}"
      ></div>`;
    });
  });

  weekDateStrs.forEach((dateStr, dayIdx) => {
    tasksOnDate(dateStr).forEach(t => {
      const dur = effectiveDuration(t);
      const endIndex = t.startIndex + Math.round(dur * 2);
      const allSegs = segmentsFor(t.startIndex, endIndex);
      const segs = allSegs.filter(seg => seg.section === sectionKey);
      const isSplit = allSegs.length > 1;
      segs.forEach((seg) => {
        const isLastOverall = seg === allSegs[allSegs.length - 1];
        html += renderTaskBlock(t, seg, dayIdx, isLastOverall, isSplit);
      });
    });
  });

  if (state.addingCell && slots.some(s => s.index === state.addingCell.startIndex) && weekDateStrs.includes(state.addingCell.date)) {
    const dayIdx = weekDateStrs.indexOf(state.addingCell.date);
    const row = slots.find(s => s.index === state.addingCell.startIndex).sectionRow;
    html += renderQuickAdd(dayIdx, row);
  }

  html += `</div>`;
  return html;
}

function renderTaskBlock(t, seg, dayIdx, isLastSeg, isSplit) {
  const meta = colorMetaFor(t);
  const done = DONE_STATUSES.includes(t.status);
  const segHours = seg.span * 0.5;
  const hoursText = isSplit ? `${segHours}hr（共${t.duration}hr）` : `${segHours}hr`;
  return `<div class="task-block ${state.draggingId === t.id ? "dragging" : ""} ${done ? "done" : ""}"
      id="seg-${t.id}"
      draggable="true"
      ondragstart="onTaskDragStart(event,'${t.id}')"
      ondragend="onTaskDragEnd()"
      style="grid-column:${dayIdx + 2};grid-row:${seg.sectionRowStart} / span ${seg.span};background:${meta.bg};border-left:3px solid ${meta.color}">
    <div class="task-block-top" onclick="openEdit('${t.id}')">
      <span class="task-pr" style="color:${meta.color}">${t.priority}</span>
      <span class="task-name ${done ? "strike" : ""}" title="${escapeHtml(t.name)}">${escapeHtml(t.name)}</span>
      ${t.type === "反修" ? `<span class="task-type-tag">反修</span>` : ""}
    </div>
    <div class="task-block-bottom">
      <span class="task-hours">${hoursText}</span>
      <select class="status-select" draggable="false" onmousedown="event.stopPropagation()" onclick="event.stopPropagation()" onchange="setStatus('${t.id}',this.value)">
        ${STATUS_OPTIONS.map(s => `<option value="${s}" ${s === t.status ? "selected" : ""}>${s}</option>`).join("")}
      </select>
    </div>
    ${isLastSeg ? `<div class="resize-handle" draggable="false" data-task-id="${t.id}" data-start-duration="${t.duration}" data-seg-span="${seg.span}"></div>` : ""}
  </div>`;
}

function renderChip(t) {
  const meta = colorMetaFor(t);
  return `<div class="task-chip" draggable="true" ondragstart="onTaskDragStart(event,'${t.id}')" ondragend="onTaskDragEnd()" onclick="openEdit('${t.id}')">
    <div class="chip-top">
      <div class="chip-badges">
        <span class="chip-pr" style="color:${meta.color};background:${meta.bg}">${t.priority}</span>
        <span class="chip-type">${t.type}</span>
      </div>
      <span class="chip-hr">${t.duration}hr</span>
    </div>
    <div class="chip-name" title="${escapeHtml(t.name)}">${escapeHtml(t.name)}</div>
  </div>`;
}

function renderQuickAdd(dayIdx, row) {
  return `<div class="quick-add" style="grid-column:${dayIdx + 2};grid-row:${row}">
    <input id="qa-name" placeholder="工單名稱" onkeydown="if(event.key==='Enter')submitQuickAdd(); if(event.key==='Escape')cancelQuickAdd();" />
    <div class="quick-add-row">
      <select id="qa-type"><option value="新單">新單</option><option value="反修">反修</option><option value="其他">其他</option></select>
      <select id="qa-priority"><option value="P0">P0</option><option value="P1" selected>P1</option><option value="P2">P2</option></select>
      <input id="qa-duration" type="number" min="0.5" step="0.5" value="1" class="hr-input" />
      <span class="hr-suffix">hr</span>
    </div>
    <div class="quick-add-actions">
      <button class="ghost-btn small" onclick="cancelQuickAdd()">取消</button>
      <button class="primary-btn small" onclick="submitQuickAdd()">新增</button>
    </div>
  </div>`;
}

function renderEditModal() {
  const isNew = state.editingTaskId === "__new__";
  const t = isNew ? null : state.tasks.find(x => x.id === state.editingTaskId);
  if (!isNew && !t) { state.editingTaskId = null; return ""; }
  const name = t ? t.name : "", duration = t ? t.duration : 1, type = t ? t.type : "新單", priority = t ? t.priority : "P1", status = t ? t.status : "未開始", note = t ? t.note : "";
  return `<div class="modal-backdrop" onclick="if(event.target===this) closeEdit()">
    <div class="modal-box edit-box" onclick="event.stopPropagation()">
      <div class="edit-title">${isNew ? "新增待安排工單" : "編輯工單"}</div>
      <label>工單名稱／備註<input id="ed-name" value="${escapeHtml(name)}" /></label>
      <div class="edit-row">
        <label>類型<select id="ed-type">
          <option value="新單" ${type === "新單" ? "selected" : ""}>新單</option>
          <option value="反修" ${type === "反修" ? "selected" : ""}>反修</option>
          <option value="其他" ${type === "其他" ? "selected" : ""}>其他</option>
        </select></label>
        <label>優先順序<select id="ed-priority">
          <option value="P0" ${priority === "P0" ? "selected" : ""}>P0</option>
          <option value="P1" ${priority === "P1" ? "selected" : ""}>P1</option>
          <option value="P2" ${priority === "P2" ? "selected" : ""}>P2</option>
        </select></label>
        <label>預計工時<input id="ed-duration" type="number" min="0.5" step="0.5" value="${duration}" /></label>
      </div>
      ${t ? `<label>狀態<select id="ed-status">${STATUS_OPTIONS.map(s => `<option value="${s}" ${s === status ? "selected" : ""}>${s}</option>`).join("")}</select></label>` : ""}
      <label>備註（選填）<textarea id="ed-note" rows="2">${escapeHtml(note)}</textarea></label>
      <div class="modal-actions">
        ${t ? `<button class="danger-btn" onclick="deleteTask('${t.id}')">刪除</button>` : ""}
        <button class="ghost-btn" onclick="closeEdit()">取消</button>
        <button class="primary-btn" onclick="saveEdit()">儲存</button>
      </div>
    </div>
  </div>`;
}

function renderConfirmModal() {
  return `<div class="modal-backdrop">
    <div class="modal-box">
      <div class="modal-msg">${state.confirmState.message}</div>
      <div class="modal-actions">
        <button class="ghost-btn" onclick="cancelConfirm()">取消</button>
        <button class="primary-btn" onclick="acceptConfirm()">仍要調整</button>
      </div>
    </div>
  </div>`;
}

function renderHolidayPanel() {
  const sorted = state.holidays.slice().sort((a, b) => a.date < b.date ? -1 : 1);
  return `<div class="holiday-panel">
    <div class="holiday-panel-head"><span>國定假日設定區（可自行維護）</span><button class="ghost-btn small" onclick="toggleHolidayPanel()">關閉</button></div>
    <div class="holiday-list">
      ${sorted.map(h => `<div class="holiday-row"><span class="holiday-date">${h.date}</span><span class="holiday-name">${escapeHtml(h.name)}</span><button class="text-btn" onclick="removeHoliday('${h.date}')">移除</button></div>`).join("")}
    </div>
    <div class="holiday-add-row">
      <input id="hol-date" type="date" />
      <input id="hol-name" placeholder="假日名稱" />
      <button class="primary-btn small" onclick="submitHoliday()">新增</button>
    </div>
  </div>`;
}

/* =================================================================
   事件處理（掛在 window 上，供 inline handler 呼叫）
================================================================= */
window.navWeek = (n) => { state.anchor = addDays(getMonday(state.anchor), n); render(); };
window.navToday = () => { state.anchor = new Date(); render(); };
window.toggleHolidayPanel = () => { state.showHolidayPanel = !state.showHolidayPanel; render(); };

window.onCellClick = (dateStr, startIndex) => { state.addingCell = { date: dateStr, startIndex }; render(); };
window.cancelQuickAdd = () => { state.addingCell = null; render(); };
window.submitQuickAdd = () => {
  const name = document.getElementById("qa-name").value;
  const type = document.getElementById("qa-type").value;
  const priority = document.getElementById("qa-priority").value;
  const duration = Number(document.getElementById("qa-duration").value) || 0.5;
  addTask(state.addingCell.date, state.addingCell.startIndex, { name, type, priority, duration });
};

window.openEdit = (id) => { state.editingTaskId = id; render(); };
window.closeEdit = () => { state.editingTaskId = null; render(); };
window.saveEdit = () => {
  const name = document.getElementById("ed-name").value;
  const type = document.getElementById("ed-type").value;
  const priority = document.getElementById("ed-priority").value;
  const duration = Number(document.getElementById("ed-duration").value) || 0.5;
  const note = document.getElementById("ed-note").value;
  const statusEl = document.getElementById("ed-status");
  if (state.editingTaskId === "__new__") {
    addUnscheduledTask({ name, type, priority, duration, note });
  } else {
    updateTask(state.editingTaskId, { name, type, priority, duration, note, status: statusEl ? statusEl.value : undefined });
    state.editingTaskId = null;
    render();
  }
};

window.setStatus = setStatus;
window.deleteTask = deleteTask;
window.removeHoliday = removeHoliday;
window.submitHoliday = () => {
  const date = document.getElementById("hol-date").value;
  const name = document.getElementById("hol-name").value;
  addHoliday(date, name);
};

window.cancelConfirm = () => { state.confirmState = null; render(); };
window.acceptConfirm = () => { const cs = state.confirmState; state.confirmState = null; if (cs) cs.onYes(); };

window.onTaskDragStart = (e, id) => { state.draggingId = id; e.dataTransfer.setData("text/plain", id); };
window.onTaskDragEnd = () => { state.draggingId = null; render(); };
window.onSlotDrop = (e, dateStr, startIndex) => {
  e.preventDefault();
  const id = e.dataTransfer.getData("text/plain") || state.draggingId;
  if (id) doMove(id, dateStr, startIndex);
};
window.onPoolDrop = (e) => {
  e.preventDefault();
  const id = e.dataTransfer.getData("text/plain") || state.draggingId;
  if (id) unschedule(id);
};

/* ---------- resize（拖曳區塊下緣調整工時） ---------- */
function attachResizeHandles() {
  document.querySelectorAll(".resize-handle").forEach(el => {
    el.onmousedown = (e) => {
      e.stopPropagation();
      e.preventDefault();
      const taskId = el.getAttribute("data-task-id");
      const startDuration = Number(el.getAttribute("data-start-duration"));
      const segSpan = Number(el.getAttribute("data-seg-span")) || 1;
      // 用這個區塊「目前實際渲染高度 ÷ 目前這段佔用的格數」，量出這裡真正的每格像素，
      // 這樣即使某一列因為別的工單名稱換行而變高，拉伸的判斷還是準確的。
      const blockEl = el.closest(".task-block");
      const rect = blockEl ? blockEl.getBoundingClientRect() : null;
      const pxPerSlot = rect ? rect.height / segSpan : ROW_H;
      resizing = { taskId, startY: e.clientY, startDuration, pxPerSlot };
      window.addEventListener("mousemove", onResizeMove);
      window.addEventListener("mouseup", onResizeUp);
    };
  });
}
function onResizeMove(e) {
  if (!resizing) return;
  const dy = e.clientY - resizing.startY;
  const deltaSlots = Math.round(dy / (resizing.pxPerSlot || ROW_H));
  let newDuration = resizing.startDuration + deltaSlots * 0.5;
  newDuration = Math.max(0.5, Math.min(newDuration, 8.5));
  previewDuration = { taskId: resizing.taskId, duration: newDuration };
  scheduleRender();
}
function onResizeUp() {
  window.removeEventListener("mousemove", onResizeMove);
  window.removeEventListener("mouseup", onResizeUp);
  if (resizing && previewDuration && previewDuration.taskId === resizing.taskId) {
    const task = state.tasks.find(t => t.id === resizing.taskId);
    const finalDuration = previewDuration.duration;
    resizing = null;
    previewDuration = null;
    if (task) doMove(task.id, task.date, task.startIndex, finalDuration);
    else render();
  } else {
    resizing = null;
    previewDuration = null;
    render();
  }
}

/* =================================================================
   初始化
================================================================= */
render();
</script>
</body>
</html>
