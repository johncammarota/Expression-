// --- Simple state layer (localStorage) ---
const STORE_KEY = "myspaceish:v1";
const defaultState = {
  profile: {
    name: "Your Name",
    tagline: "“Your iconic tagline goes here”",
    avatar: "https://picsum.photos/200?grayscale",
    about: "",
    songUrl: ""
  },
  comments: [],
  friends: [], // {id, name, avatar}
  posts: [],   // {id, title, body, createdAt}
  theme: {
    bg: "#0b0c10",
    text: "#e8eaed",
    accent: "#5ce1e6",
    bgImage: "",
    customCSS: ""
  }
};

let state = loadState();

function loadState(){
  const raw = localStorage.getItem(STORE_KEY);
  try { return raw ? JSON.parse(raw) : structuredClone(defaultState); }
  catch { return structuredClone(defaultState); }
}
function saveState(){
  localStorage.setItem(STORE_KEY, JSON.stringify(state));
}

// --- DOM helpers ---
const $ = (sel) => document.querySelector(sel);
const $$ = (sel) => Array.from(document.querySelectorAll(sel));

function fmtDate(ts){
  const d = new Date(ts);
  return d.toLocaleString();
}

function setHeader(){
  $("#profileName").textContent = state.profile.name || "Your Name";
  $("#profileTagline").textContent = state.profile.tagline || "";
  $("#profileAvatar").src = state.profile.avatar || "https://picsum.photos/200?grayscale";
  const song = $("#profileSong");
  song.src = state.profile.songUrl || "";
}

function renderProfile(){
  $("#aboutMe").value = state.profile.about || "";
  $("#nameInput").value = state.profile.name || "";
  $("#taglineInput").value = state.profile.tagline || "";
  $("#avatarInput").value = state.profile.avatar || "";
  $("#songInput").value = state.profile.songUrl || "";

  const list = $("#commentsList");
  list.innerHTML = "";
  state.comments
    .slice()
    .sort((a,b)=>a.createdAt - b.createdAt)
    .forEach(c=>{
      const div = document.createElement("div");
      div.className = "comment";
      div.innerHTML = `
        <div class="meta">${c.author} • ${fmtDate(c.createdAt)}</div>
        <div>${escapeHTML(c.text)}</div>
      `;
      list.appendChild(div);
    });
}

function renderFriends(){
  const grid = $("#friendsGrid");
  grid.innerHTML = "";
  state.friends.slice(0, 8).forEach(f=>{
    const li = document.createElement("li");
    li.className = "friend";
    li.draggable = true;
    li.dataset.id = f.id;
    li.innerHTML = `
      <img alt="${escapeHTML(f.name)}" src="${escapeAttr(f.avatar || "https://picsum.photos/300?random="+f.id)}" />
      <div class="name">${escapeHTML(f.name)}</div>
    `;
    grid.appendChild(li);
  });

  // Drag & drop reorder
  let draggedId = null;
  grid.addEventListener("dragstart", (e)=>{
    const item = e.target.closest(".friend");
    if(!item) return;
    draggedId = item.dataset.id;
    e.dataTransfer.setData("text/plain", draggedId);
  });

  grid.addEventListener("dragover", (e)=> e.preventDefault());

  grid.addEventListener("drop", (e)=>{
    e.preventDefault();
    const dropItem = e.target.closest(".friend");
    if(!dropItem || !draggedId) return;
    const draggedIdx = state.friends.findIndex(f=> String(f.id) === String(draggedId));
    const dropIdx = state.friends.findIndex(f=> String(f.id) === String(dropItem.dataset.id));
    if(draggedIdx < 0 || dropIdx < 0) return;

    const item = state.friends.splice(draggedIdx, 1)[0];
    state.friends.splice(dropIdx, 0, item);
    saveState();
    renderFriends();
  });
}

function renderPosts(){
  const container = $("#postsList");
  container.innerHTML = "";
  state.posts
    .slice()
    .sort((a,b)=>b.createdAt - a.createdAt)
    .forEach(p=>{
      const el = document.createElement("article");
      el.className = "post";
      el.innerHTML = `
        <h4 class="title">${escapeHTML(p.title || "(untitled)")}</h4>
        <div class="meta">Posted ${fmtDate(p.createdAt)}</div>
        <div class="body">${nl2br(escapeHTML(p.body || ""))}</div>
      `;
      container.appendChild(el);
    });
}

function applyTheme(){
  const r = document.documentElement;
  r.style.setProperty("--bg", state.theme.bg || "#0b0c10");
  r.style.setProperty("--text", state.theme.text || "#e8eaed");
  r.style.setProperty("--accent", state.theme.accent || "#5ce1e6");

  if(state.theme.bgImage){
    document.body.style.backgroundImage = `url("${escapeAttr(state.theme.bgImage)}")`;
  } else {
    document.body.style.backgroundImage = "none";
  }

  $("#bgColor").value = state.theme.bg || "#0b0c10";
  $("#textColor").value = state.theme.text || "#e8eaed";
  $("#accentColor").value = state.theme.accent || "#5ce1e6";
  $("#bgImage").value = state.theme.bgImage || "";
  $("#customCSS").value = state.theme.customCSS || "";
  $("#customCSSBlock").textContent = state.theme.customCSS || "";
}

// --- Safe text helpers ---
function escapeHTML(str=""){
  return String(str)
    .replaceAll("&","&amp;")
    .replaceAll("<","&lt;")
    .replaceAll(">","
