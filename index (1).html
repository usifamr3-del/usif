<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>بنصيع </title>
<style>
*{box-sizing:border-box;margin:0;padding:0;font-family:'Segoe UI',Tahoma,sans-serif}
body{background:linear-gradient(135deg,#667eea,#764ba2);height:100vh;display:flex;justify-content:center;align-items:center;overflow:hidden}
.app{width:100%;max-width:1000px;height:95vh;background:#fff;border-radius:15px;box-shadow:0 20px 60px rgba(0,0,0,.3);display:flex;overflow:hidden}
.login-screen{width:100%;display:flex;flex-direction:column;justify-content:center;align-items:center;background:linear-gradient(135deg,#667eea,#764ba2);color:#fff;padding:30px}
.login-screen h1{font-size:56px;margin-bottom:10px;letter-spacing:3px}
.login-screen p{margin-bottom:30px;opacity:.9;font-size:18px}
.login-screen input{padding:14px 30px;width:320px;max-width:100%;border:none;border-radius:30px;font-size:16px;margin-bottom:14px;text-align:center;outline:none}
.btns{display:flex;gap:10px;margin-top:6px}
.login-screen button{padding:13px 34px;background:#fff;color:#667eea;border:none;border-radius:30px;font-size:17px;font-weight:bold;cursor:pointer}
.login-screen button.alt{background:transparent;color:#fff;border:2px solid #fff}
.app-screen{display:none;width:100%}
.sidebar{width:320px;background:#f8f9fa;border-left:1px solid #e0e0e0;display:flex;flex-direction:column}
.sidebar-header{background:#667eea;color:#fff;padding:20px;text-align:center}
.sidebar-header h2{font-size:26px;letter-spacing:2px;margin-bottom:5px}
.sidebar-header button{margin-top:8px;background:rgba(255,255,255,.2);color:#fff;border:none;border-radius:15px;padding:4px 14px;cursor:pointer;font-size:12px}
.users-list{flex:1;overflow-y:auto;padding:10px}
.user-item{padding:12px 15px;margin-bottom:8px;background:#fff;border-radius:12px;cursor:pointer;display:flex;align-items:center;gap:12px}
.user-item:hover{background:#f0f0f0}
.user-item.active{background:#667eea;color:#fff}
.avatar{width:45px;height:45px;border-radius:50%;background:#667eea;color:#fff;display:flex;align-items:center;justify-content:center;font-weight:bold;font-size:20px;flex-shrink:0}
.user-item.active .avatar{background:#fff;color:#667eea}
.user-info{flex:1;min-width:0}.user-name{font-weight:bold;margin-bottom:3px}.user-status{font-size:12px;opacity:.7}
.status-dot{width:10px;height:10px;border-radius:50%;background:#bbb}
.status-dot.on{background:#4caf50;box-shadow:0 0 5px #4caf50}
.badge{background:#e53935;color:#fff;border-radius:12px;min-width:22px;height:22px;display:flex;align-items:center;justify-content:center;font-size:12px;padding:0 6px}
.chat-area{flex:1;display:flex;flex-direction:column;background:#e5ddd5;min-width:0}
.no-chat{flex:1;display:flex;flex-direction:column;justify-content:center;align-items:center;color:#999}
.no-chat h2{font-size:48px;margin-bottom:10px}
.chat-view{display:none;flex-direction:column;height:100%}
.chat-header{background:#667eea;color:#fff;padding:15px 20px;display:flex;align-items:center;gap:15px}
.chat-header .avatar{background:#fff;color:#667eea}
.messages{flex:1;overflow-y:auto;padding:20px;display:flex;flex-direction:column}
.message{margin-bottom:10px;max-width:70%;padding:10px 15px;border-radius:15px;box-shadow:0 1px 2px rgba(0,0,0,.1);word-wrap:break-word}
.message.sent{align-self:flex-end;background:#dcf8c6;border-top-right-radius:3px}
.message.received{align-self:flex-start;background:#fff;border-top-left-radius:3px}
.msg-text{font-size:14px;line-height:1.4}
.msg-time{font-size:10px;color:#667781;margin-top:5px;text-align:left}
.input-area{background:#f0f0f0;padding:15px;display:flex;gap:10px}
#msgInput{flex:1;padding:12px 20px;border:none;border-radius:25px;font-size:15px;outline:none}
.send-btn{width:45px;height:45px;background:#667eea;color:#fff;border:none;border-radius:50%;cursor:pointer;font-size:20px}
.toast{position:fixed;top:20px;left:50%;transform:translateX(-50%);background:#333;color:#fff;padding:12px 25px;border-radius:25px;opacity:0;transition:opacity .3s;z-index:1000;pointer-events:none}
.toast.show{opacity:1}
@media(max-width:768px){.app{flex-direction:column;height:100vh;border-radius:0}.app-screen{flex-direction:column}.sidebar{width:100%;height:35%}.chat-area{height:65%}}
</style>
</head>
<body>
<div class="app">
  <div class="login-screen" id="loginScreen">
    <h1>u&S</h1>
    <p>تطبيق المحادثات الفوري</p>
    <input type="text" id="usernameInput" placeholder="اسم المستخدم" maxlength="20" autocomplete="username">
    <input type="password" id="passInput" placeholder="كلمة السر" autocomplete="current-password">
    <div class="btns">
      <button id="loginBtn">دخول</button>
      <button id="regBtn" class="alt">حساب جديد</button>
    </div>
  </div>
  <div class="app-screen" id="appScreen">
    <div class="sidebar">
      <div class="sidebar-header">
        <h2>u&S</h2><p>مرحباً، <span id="myName"></span></p>
        <button id="logoutBtn">تسجيل خروج</button>
      </div>
      <div class="users-list" id="usersList"></div>
    </div>
    <div class="chat-area">
      <div class="no-chat" id="noChat"><h2>💬</h2><p>اختر شخص من القائمة عشان تكلمه</p></div>
      <div class="chat-view" id="chatView">
        <div class="chat-header"><div class="avatar" id="chatAvatar"></div><h3 id="chatName"></h3></div>
        <div class="messages" id="messages"></div>
        <div class="input-area">
          <input type="text" id="msgInput" placeholder="اكتب رسالة..." autocomplete="off">
          <button class="send-btn" id="sendBtn">➤</button>
        </div>
      </div>
    </div>
  </div>
</div>
<div class="toast" id="toast"></div>

<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-database-compat.js"></script>
<script>
firebase.initializeApp({
  databaseURL: "https://uuss-6e79a-default-rtdb.firebaseio.com",
  projectId: "uuss-6e79a"
});
const db = firebase.database();
const TS = firebase.database.ServerValue.TIMESTAMP;

let me = '', current = null, profiles = {}, online = {}, unread = {}, known = null, chatRef = null;
const $ = id => document.getElementById(id);
const chatId = (a, b) => [a, b].sort().join('__');

function toast(msg) {
  const t = $('toast'); t.textContent = msg; t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 2500);
}
async function sha(s) {
  const b = await crypto.subtle.digest('SHA-256', new TextEncoder().encode(s));
  return [...new Uint8Array(b)].map(x => x.toString(16).padStart(2, '0')).join('');
}
function readForm() {
  const name = $('usernameInput').value.trim(), pass = $('passInput').value;
  if (!name || !pass) { toast('⚠️ اكتب الاسم وكلمة السر'); return null; }
  if (/[.$#\[\]\/\s]/.test(name)) { toast('⚠️ الاسم فيه رموز أو مسافات غير مسموحة'); return null; }
  return { name, pass };
}

async function register() {
  const f = readForm(); if (!f) return;
  if (f.pass.length < 4) return toast('⚠️ كلمة السر لازم 4 أحرف على الأقل');
  try {
    if ((await db.ref('accounts/' + f.name).once('value')).exists()) return toast('⚠️ الاسم ده مستخدم، جرب اسم تاني');
    const salt = [...crypto.getRandomValues(new Uint8Array(8))].map(x => x.toString(16).padStart(2, '0')).join('');
    const hash = await sha(salt + f.pass);
    await db.ref('accounts/' + f.name).set({ salt, hash });
    await db.ref('profiles/' + f.name).set(true);
    start(f.name, hash);
  } catch (e) { toast('❌ مش قادر أتصل بقاعدة البيانات'); }
}

async function signIn() {
  const f = readForm(); if (!f) return;
  try {
    const acc = (await db.ref('accounts/' + f.name).once('value')).val();
    if (!acc) return toast('⚠️ الحساب ده مش موجود');
    const hash = await sha(acc.salt + f.pass);
    if (hash !== acc.hash) return toast('⚠️ كلمة السر غلط');
    start(f.name, hash);
  } catch (e) { toast('❌ مش قادر أتصل بقاعدة البيانات'); }
}

function start(name, hash) {
  me = name;
  try { localStorage.setItem('us_session', JSON.stringify({ name, hash })); } catch (e) {}
  $('loginScreen').style.display = 'none';
  $('appScreen').style.display = 'flex';
  $('myName').textContent = me;

  const pres = db.ref('presence/' + me);
  db.ref('.info/connected').on('value', s => {
    if (s.val()) { pres.onDisconnect().remove(); pres.set(true); }
  });
  db.ref('profiles').on('value', s => { profiles = s.val() || {}; renderUsers(); });
  db.ref('presence').on('value', s => { online = s.val() || {}; renderUsers(); });

  // الرسايل غير المقروءة (بتفضل محفوظة لحد ما تفتح المحادثة)
  const nref = db.ref('notify/' + me);
  nref.on('value', s => {
    const v = s.val() || {}, keys = Object.keys(v);
    unread = {};
    keys.forEach(k => {
      const from = v[k].from;
      if (from === current) { nref.child(k).remove(); return; }
      unread[from] = (unread[from] || 0) + 1;
    });
    if (known === null) {
      if (keys.length) toast('💬 عندك رسايل جديدة');
    } else {
      keys.forEach(k => { if (!known.has(k) && v[k].from !== current) toast('💬 رسالة جديدة من ' + v[k].from); });
    }
    known = new Set(keys);
    renderUsers();
  });
}

function logout() {
  try { localStorage.removeItem('us_session'); } catch (e) {}
  db.ref('presence/' + me).remove();
  location.reload();
}

function renderUsers() {
  if (!me) return;
  const list = $('usersList'); list.innerHTML = '';
  const others = Object.keys(profiles).filter(u => u !== me)
    .sort((a, b) => (!!online[b] - !!online[a]) || a.localeCompare(b));
  if (!others.length) {
    const p = document.createElement('p');
    p.style.cssText = 'text-align:center;padding:20px;color:#999';
    p.textContent = 'مفيش مستخدمين لسه. ابعت اللينك لصاحبك عشان يعمل حساب';
    list.appendChild(p); return;
  }
  others.forEach(u => {
    const item = document.createElement('div');
    item.className = 'user-item' + (u === current ? ' active' : '');
    item.innerHTML = '<div class="avatar"></div><div class="user-info"><div class="user-name"></div><div class="user-status"></div></div><span class="badge" style="display:none"></span><div class="status-dot"></div>';
    item.querySelector('.avatar').textContent = u.charAt(0).toUpperCase();
    item.querySelector('.user-name').textContent = u;
    item.querySelector('.user-status').textContent = online[u] ? 'متصل الآن' : 'غير متصل';
    if (online[u]) item.querySelector('.status-dot').classList.add('on');
    if (unread[u]) { const b = item.querySelector('.badge'); b.style.display = 'flex'; b.textContent = unread[u]; }
    item.onclick = () => openChat(u);
    list.appendChild(item);
  });
}

function openChat(user) {
  if (chatRef) chatRef.off();
  current = user;
  $('noChat').style.display = 'none';
  $('chatView').style.display = 'flex';
  $('chatName').textContent = user;
  $('chatAvatar').textContent = user.charAt(0).toUpperCase();
  $('messages').innerHTML = '';
  // مسح إشعارات المحادثة دي
  db.ref('notify/' + me).once('value').then(s => {
    const v = s.val() || {};
    Object.keys(v).forEach(k => { if (v[k].from === user) db.ref('notify/' + me + '/' + k).remove(); });
  });
  renderUsers();
  chatRef = db.ref('chats/' + chatId(me, user)).orderByChild('time').limitToLast(200);
  chatRef.on('child_added', s => addMsg(s.val()));
  $('msgInput').focus();
}

function sendMessage() {
  const input = $('msgInput'), text = input.value.trim();
  if (!text || !current) return;
  db.ref('chats/' + chatId(me, current)).push({ from: me, text, time: TS });
  db.ref('notify/' + current).push({ from: me, time: TS });
  input.value = ''; input.focus();
}

function addMsg(m) {
  const c = $('messages'), d = document.createElement('div');
  d.className = 'message ' + (m.from === me ? 'sent' : 'received');
  const t = document.createElement('div'); t.className = 'msg-text'; t.textContent = m.text;
  const tm = document.createElement('div'); tm.className = 'msg-time';
  tm.textContent = new Date(m.time || Date.now()).toLocaleString('ar-EG', { day: 'numeric', month: 'short', hour: '2-digit', minute: '2-digit' });
  d.append(t, tm); c.appendChild(d); c.scrollTop = c.scrollHeight;
}

$('loginBtn').onclick = signIn;
$('regBtn').onclick = register;
$('logoutBtn').onclick = logout;
$('sendBtn').onclick = sendMessage;
$('passInput').addEventListener('keypress', e => e.key === 'Enter' && signIn());
$('msgInput').addEventListener('keypress', e => e.key === 'Enter' && sendMessage());

// دخول تلقائي لو كنت داخل قبل كده على نفس الجهاز
(async () => {
  try {
    const s = JSON.parse(localStorage.getItem('us_session') || 'null');
    if (!s) return;
    const acc = (await db.ref('accounts/' + s.name).once('value')).val();
    if (acc && acc.hash === s.hash) start(s.name, s.hash);
  } catch (e) {}
})();
</script>
</body>
</html>
